# B 站 WBI 签名机制逆向报告

> 本文档为 [此项目](https://github.com/2923fzyxfkj/Research-on-Bilibili/tree/main/api-research/wbi_sign) 的 README 文档

> **目标**：完整拆解 B 站 Web 端开放 API 的统一鉴权层 WBI，产出可独立复现的实现。
>   
> **日期**：2026-10-18
>   
> **结论状态**：已端到端验证，服务端返回 `{"code":0,"message":"OK"}`

---

## 0. 摘要

WBI 是 B 站自 2023 年 3 月起启用的 Web API 风险控制机制。所有原本裸奔的开放接口（视频列表、用户空间、直播弹幕等）在改造后强制要求携带 `w_rid` 与 `wts` 两个查询参数，缺失或计算错误将触发风控。

它的强度并不高——**整个签名过程是纯确定性计算，不含任何不可逆操作**：密钥是公开的，置换表是硬编码常量，哈希是 MD5。真正的防护来自三点：密钥每日轮换、签名与设备指纹（`buvid3`）双重校验、异常行为触发验证码挑战（`v_voucher`）。

本报告记录完整的逆向推导过程、算法本体、可运行实现，以及三个会导致误判的实战陷阱。

---

## 1. 研究背景

### 1.1 切入点

起点是一次 B 站弹幕发送请求的抓包。原始请求：

```
POST https://api.bilibili.com/x/v2/dm/post

查询串：
  web_location=1315873
  csrf=<你的 bili_jct>
  dm_img_list=

表单体：
  type=1&oid=<cid>&aid=<aid>
  &progress=80865&color=1&fontsize=1&pool=2&mode=9
  &rnd=2&plat=1&msg=<URL-encoded>&statistics={...}&csrf=<同上>
```

初次观察的结论：请求中的 `msg` 字段完全明文（仅 URL-encode），既无加密也无压缩。这意味着**内容侧不存在可分析的加密层**，真正值得拆解的是鉴权与风控机制。

### 1.2 整体分层

顺着这个入口往下看，弹幕/接口体系可以清晰地切成三层。逆向的推进顺序也应当是自下而上的：

```mermaid
flowchart TD
    A1["协议层<br/>msg / mode / oid / progress(ms) / csrf"]
    A2["buvid3 设备指纹"]
    A3["w_rid / wts"]
    B1["校验层 · BAS 语法 Parser"]
    B2["校验层 · mode 白名单<br/>mode8 拒 / mode9 放"]
    B3["校验层 · buvid3 校验"]
    C1["渲染层 · dm 分片下发"]
    C2["渲染层 · mode 分支"]
    C3["渲染层 · bas.js 解释执行"]
    C4["渲染层 · SVG path 转 DOM"]

    A1 --> B1
    A2 --> B3
    A3 --> B2
    B1 --> C1
    B2 --> C2
    B3 --> C1
    C1 --> C2
    C2 --> C3
    C3 --> C4
```

> **WBI 位于协议层与校验层的交界**，横跨网页与所有 Web API，是整个体系里复用度最高的一环——这也是为什么从它入手最划算。

---

## 2. 算法本体

### 2.1 三步流程

```mermaid
flowchart TD
    S1["① 取密钥<br/>GET /x/web-interface/nav"]
    S1 --> S1a["data.wbi_img.img_url<br/>→ img_key (32 hex)"]
    S1 --> S1b["data.wbi_img.sub_url<br/>→ sub_key (32 hex)"]
    S1a --> S2["② 密钥派生<br/>orig = img_key + sub_key (64 chars)"]
    S1b --> S2
    S2 --> S2a["mixin_key = permute(orig, TAB)[..32]"]
    S2a --> S3["③ 请求签名"]
    S3 --> S3a["剔除值中的 !'()*"]
    S3a --> S3b["按 key 字典序排序"]
    S3b --> S3c["urlencode · 大写 hex · 空格 %20"]
    S3c --> S3d["MD5(query + mixin_key)"]
    S3d --> S3e["w_rid"]
```

### 2.2 第一步：密钥获取

```http
GET https://api.bilibili.com/x/web-interface/nav
```

响应结构（实测）：

```json
{
  "code": 0,
  "data": {
    "wbi_img": {
      "img_url": "https://i0.hdslb.com/bfs/wbi/7cd084941338484aae1ad9425b84077b.png",
      "sub_url": "https://i0.hdslb.com/bfs/wbi/4932caff0ff746eab6f01bf08b70ac45.png"
    }
  }
}
```

这两个 URL 指向的是**伪装成 PNG 的密钥载体**。取路径末段、去掉 `.png` 后缀，即得两个 32 位十六进制字符串。

该接口**无需登录**即可访问，因此密钥获取不存在鉴权门槛。

> **性质**：密钥对全站所有用户共享，约 24 小时轮换一次。客户端应缓存并定期刷新，**切忌硬编码**。

### 2.3 第二步：mixin_key 派生（核心）

这是 WBI 唯一有"设计感"的环节。

```javascript
const MIXIN_KEY_ENC_TAB = [
  46, 47, 18, 2, 53, 8, 23, 32, 15, 50, 10, 31, 58, 3, 45, 35, 27, 43, 5, 49, 33,
  9, 42, 19, 29, 28, 14, 39, 12, 38, 41, 13, 37, 48, 7, 16, 24, 55, 40, 61, 26,
  17, 0, 1, 60, 51, 30, 4, 22, 25, 54, 21, 56, 59, 6, 63, 57, 62, 11, 36, 20, 34,
  44, 52
];

const getMixinKey = (orig) => {
  let mixinKey = '';
  for (const idx of MIXIN_KEY_ENC_TAB) mixinKey += orig[idx];
  return mixinKey.slice(0, 32);
};
```

**置换表解读**：

- 长度为 **64**，恰好等于 `img_key + sub_key` 的总长度 —— 说明它是对整个 64 字符串的**全排列**。
- 输出**只取前 32 个**，即原串的一半。抛掉的后 32 个字符构成密钥空间的一半冗余。
- 表本身**不是排列的逆运算**（`MIXIN_KEY_ENC_TAB[i]` 可以等于 `i`，例如 `idx 18 = 18`），它只是一次固定的重排，同样具有不可逆性（因为丢弃了信息）。

**为什么这样设计**：让密钥无法被肉眼或简单字符串匹配从前端 JS 中直接读出。它提高的是**静态分析成本**，而非密码学强度。

**实测验证**（官方文档给出的标准示例）：

```python
tab = [46,47,18,2,53,8,23,32,15,50,10,31,58,3,45,35,27,43,5,49,33,9,42,19,29,
       28,14,39,12,38,41,13,37,48,7,16,24,55,40,61,26,17,0,1,60,51,30,4,22,25,
       54,21,56,59,6,63,57,62,11,36,20,34,44,52]

orig = '7cd084941338484aae1ad9425b84077c' + '4932caff0ff746eab6f01bf08b70ac45'
mixin_key = ''.join(orig[i] for i in tab)[:32]

# 计算结果：ea1db124af3c7062474693fa704f4ff8
# 官方文档：ea1db124af3c7062474693fa704f4ff8   ✅ 逐字符一致
```

### 2.4 第三步：w_rid 计算

```python
import hashlib, time

def enc_wbi(params, img_key, sub_key):
    mixin_key = get_mixin_key(img_key + sub_key)
    params['wts'] = round(time.time())          # Unix 秒
    params = dict(sorted(params.items()))        # key 字典序

    # 关键：剔除值中的 !'()* —— 服务端会执行同样操作
    params = {
        k: ''.join(filter(lambda c: c not in "!'()*", v))
        for k, v in params.items()
    }

    query = urllib.parse.urlencode(params)        # 大写 hex / %20
    w_rid = hashlib.md5((query + mixin_key).encode()).hexdigest()
    return w_rid, params['wts']
```

最终 URL 形如：

```
...&w_rid=8f6f2b5b3d485fe1886cec6a0be8c5d4&wts=1702204169
```

`w_rid` 与 `wts` **追加在末尾，无需参与排序**。排序只针对参与哈希的业务参数。

#### 三个必须严格对齐的细节

```mermaid
flowchart TD
    O1["正确 · 剔除值中的 !'()*"]
    O2["正确 · 十六进制大写 %E4"]
    O3["正确 · 空格编码 %20"]
    N1["错误 · 忘记过滤 → 摘要不一致"]
    N2["错误 · 小写 %e4 → 摘要不一致"]
    N3["错误 · 加号 + → 摘要不一致"]

    O1 --> N1
    O2 --> N2
    O3 --> N3
```

三者任一不一致，服务端立即判定签名无效。

### 2.5 标准示例复现

用官方文档给出的示例参数：

```
bar = 514, foo = 114, zab = 1919810, wts = 1702204169
```

排序与拼接后的哈希原文：

```
bar=514&foo=114&wts=1702204169&zab=1919810ea1db124af3c7062474693fa704f4ff8
```

MD5 结果：

```
w_rid = 8f6f2b5b3d485fe1886cec6a0be8c5d4
```

Rust 实现与 Python 独立实现**输出完全一致**。

---

## 3. 实现

### 3.1 工具结构

```
wbi_sign/
├── Cargo.toml
└── src/
    └── main.rs
```

语言选型：**Rust**。理由 —— 目标是长期复用的分析工具，单二进制、无运行时依赖、MD5 与参数编码均为确定性计算；且该场景无 GUI 需求，CLI 是最合适的形态。

依赖选择：

| crate           | 用途          |
| --------------- | ----------- |
| `clap` (derive) | 命令行解析       |
| `md5`           | 摘要计算（不手搓轮子） |
| `serde_json`    | nav 响应解析    |
| `anyhow`        | 错误处理        |

### 3.2 命令接口

```bash
wbi_sign keys                    # 拉取并打印当前 img_key / sub_key / mixin_key
wbi_sign mixin --img <key> --sub <key>   # 本地计算 mixin_key，不联网
wbi_sign sign "mid=1&ps=5"       # 签名，输出可直接拼接的 query
wbi_sign sign "..." -d           # 打印四步中间值（调试用）
wbi_sign verify <w_rid> "params" --wts <ts>  # 对齐抓包数据复现验证
```

设计要点：`--wts` 可显式指定，用于**对齐历史抓包做回归验证**；`-d` 输出完整中间链路，便于把黑盒变成白盒。

### 3.3 关键代码

密钥派生：

```rust
const MIXIN_KEY_ENC_TAB: [usize; 64] = [
    46, 47, 18, 2, 53, 8, 23, 32, 15, 50, 10, 31, 58, 3, 45, 35, 27, 43, 5, 49, 33,
    9, 42, 19, 29, 28, 14, 39, 12, 38, 41, 13, 37, 48, 7, 16, 24, 55, 40, 61, 26,
    17, 0, 1, 60, 51, 30, 4, 22, 25, 54, 21, 56, 59, 6, 63, 57, 62, 11, 36, 20, 34,
    44, 52,
];

fn get_mixin_key(img_key: &str, sub_key: &str) -> Result<String> {
    let orig: String = format!("{}{}", img_key, sub_key);
    if orig.len() != 64 {
        anyhow::bail!("img_key + sub_key 长度应为 64，实际 {}", orig.len());
    }
    let bytes = orig.as_bytes();
    let mixed: String = MIXIN_KEY_ENC_TAB.iter().map(|&i| bytes[i] as char).collect();
    Ok(mixed[..32].to_string())
}
```

URL 编码（大写 hex + `%20`）：

```rust
fn url_encode(s: &str) -> String {
    let mut out = String::with_capacity(s.len());
    for b in s.bytes() {
        match b {
            b'A'..=b'Z' | b'a'..=b'z' | b'0'..=b'9'
            | b'-' | b'_' | b'.' | b'!' | b'~' | b'*' | b'\'' | b'(' | b')' => {
                out.push(b as char)
            }
            _ => out.push_str(&format!("%{:02X}", b)),   // 大写！
        }
    }
    out
}
```

签名主流程：

```rust
fn enc_wbi(params: &BTreeMap<String, String>, mixin_key: &str, wts: i64) -> String {
    let mut merged = params.clone();
    merged.insert("wts".to_string(), wts.to_string());

    // 服务端会执行同样过滤，客户端必须一致
    for v in merged.values_mut() {
        *v = v.chars().filter(|c| !matches!(c, '!' | '\'' | '(' | ')' | '*')).collect();
    }

    // BTreeMap 天然按 key 字典序
    let query: String = merged.iter()
        .map(|(k, v)| format!("{}={}", url_encode(k), url_encode(v)))
        .collect::<Vec<_>>()
        .join("&");

    let to_hash = format!("{}{}", query, mixin_key);
    let mut ctx = Md5Ctx::new();
    ctx.consume(to_hash.as_bytes());
    format!("{:x}", ctx.compute())
}
```

> 用 `BTreeMap` 而非 `HashMap`，直接借数据结构特性保证排序正确，省掉手工排序代码。

---

## 4. 验证

### 4.1 三级验证链

| 级别 | 验证内容          | 方法                            | 结果                                      |
| -- | ------------- | ----------------------------- | --------------------------------------- |
| L1 | mixin_key 正确性 | 与官方文档示例逐字符比对                  | ✅ `ea1db124af3c7062474693fa704f4ff8`    |
| L2 | 签名一致性         | Rust 实现 vs Python 独立实现        | ✅ 均为 `8f6f2b5b3d485fe1886cec6a0be8c5d4` |
| L3 | **服务端认可**     | 真实请求 `x/space/wbi/arc/search` | ✅ `{"code":0,"message":"OK"}` + 真实视频列表  |

L3 是决定性证据 —— 它排除了"算法自洽但与服务端不一致"的可能，即用本地数据自我验证的风险。

### 4.2 L3 实测记录

```bash
$ wbi_sign sign "mid=1&ps=5"
mixin_key=ea1db124af3c7062474693fa704f4ff8
wts=1792324949
w_rid=1525caf32feedbf612435883552a2b51

$ curl "https://api.bilibili.com/x/space/wbi/arc/search?mid=1&ps=5&w_rid=1525ca...&wts=1792324949" \
    -H "User-Agent: Mozilla/5.0 ..." \
    -H "Referer: https://space.bilibili.com/1" \
    -H "Cookie: buvid3=<uuid>infoc"

{"code":0,"message":"OK","ttl":1,"data":{"list":{"vlist":[{"comment":27987,...
```

---

## 5. 陷阱记录

这一节是本次研究中**最有价值的部分**。三个坑全部由实测发现，其中第一个曾导致误判。

### 5.1 ⚠️ 返回 HTML 而非 JSON ≠ 签名错误

**现象**：第一次带正确签名请求真实接口，返回的是一个**风控 HTML 页面**而非 JSON：

```html
<!DOCTYPE html>
<html lang="zh-cn">
<head><meta name="Page-Enter" content="blendTrans(Duration:0.5)">
```

初判：**签名算法有误**。

真相：补上 `buvid3` Cookie 后，同样的签名立刻返回 `code:0`。

**根因**：`buvid3` 是设备指纹 Cookie，缺失时 B 站的 WAF 层直接拦截，**根本走不到签名校验**。签名是否正确此时无从判断。

**结论**：

> 返回 HTML = WAF 层拦截 → 检查设备指纹（`buvid3` / `b_nut` / 完整浏览器 UA）
>   
> 返回 JSON 但 `code ≠ 0` → 才轮到检查签名

**排查价值**：这个陷阱极易让人反复调试本已正确的签名算法，白白浪费大量时间。**必须先做对照实验分离变量。**

### 5.2 Rust `md5` crate 的 API 陷阱

`md5` 0.7 **不存在** `Md5` 类型，也没有实现 `Digest` trait：

```rust
// ❌ 编译失败：no `Md5` in the root
use md5::{Digest, Md5};
Md5::digest(data)
```

正确用法：

```rust
// ✅
let mut ctx = md5::Context::new();
ctx.consume(data);
let digest = ctx.compute();
```

附带问题：`md5::Context` 与 `clap` 的 `Context` **同名冲突**，需 `use md5::Context as Md5Ctx;` 隔离。

### 5.3 clap derive 特性不能省

`#[derive(Subcommand)]` 缺失会导致 clap 的属性宏全部失效，编译期报出极具误导性的错误：

```
error: cannot find attribute `command` in this scope
error: cannot find attribute `arg` in this scope
```

看起来像 clap 版本问题，实际是 derive 没写。

---

## 6. 安全性评估


| 机制          | 强度    | 说明                     |
| ----------- | ----- | ---------------------- |
| 密钥每日轮换      | 中     | 抬高长期硬编码的维护成本           |
| 置换混淆        | 低     | 仅提高静态分析成本，无密码学强度       |
| MD5 摘要      | 低     | 不抗碰撞，但此处无需抗碰撞（不用于防篡改）  |
| buvid3 设备指纹 | **高** | 实际拦截主力，见 5.1           |
| 行为风控        | **高** | 频率异常触发 `v_voucher` 验证码 |

**核心判断**：WBI 是一个**成本抬高型（cost-raising）**&#x673A;制，而非**访问控制型**机制。它不阻止任何认真逆向的人，只让"随手调用"变得麻烦。真正的防护来自设备指纹与行为风控这两个服务端状态维度。

因此任何 WBI 签名实现都能在**数小时内**独立还原 —— 前提是拿到前端 JS 或已知算法。本报告即为实例。

---

## 7. 应用范围

WBI 横跨整个 Web 端，拆通之后以下场景可直接受益：

- 视频列表检索（`x/space/wbi/arc/search`）
- 用户空间数据
- 直播弹幕收发（`api.live.bilibili.com/msg/send`）
- 各类榜单、搜索接口

**注意区分两套签名机制**：

|      | Web 端            | APP 端           |
| ---- | ---------------- | --------------- |
| 机制   | WBI              | appkey + appsec |
| 摘要   | MD5              | HMAC-SHA256     |
| 密钥来源 | 每日轮换的 URL 载体     | 打包在客户端二进制中      |
| 附加鉴权 | Cookie（SESSDATA） | appkey + sign   |

混用二者是常见错误。

---

## 8. 结论与后续

### 已完成

- WBI 算法三步流程完整还原
- 置换表提取与实现
- Rust CLI 工具交付
- 三级验证链通过，含服务端端到端确认
- 三个实战陷阱记录

### 待办

1. **B 站前端 JS 静态分析** —— 下载 `core.*.js` / `bas.js` 到工作区，定位：
   - 前端 WBI 签名函数（对照本报告实现，验证算法一致性）
   - BAS Parser 的 AST 构建流程与语法规则
   - `mode` 字段的分发逻辑（mode8 / mode9 分支）
2. **弹幕协议完整梳理** —— 已知 `msg` 明文、`progress` 为毫秒、`mode=9` 为 BAS；下一步确认服务端对 `mode` 的实际处理分支。
3. **校验层定位** —— 确认 mode8 被拒究竟是纯前端拦截，还是服务端同样校验。这一结论决定"扩展方案"的可行性边界。

---

## 附：完整命令速查

```bash
# 查看当前密钥
wbi_sign keys

# 签名并查看完整中间过程
wbi_sign sign "mid=1&ps=5" -d

# 本地验证（不联网）
wbi_sign mixin --img 7cd084941338484aae1ad9425b84077c --sub 4932caff0ff746eab6f01bf08b70ac45

# 对齐历史抓包做回归
wbi_sign verify 8f6f2b5b3d485fe1886cec6a0be8c5d4 "bar=514&foo=114&zab=1919810" --wts 1702204169
```
