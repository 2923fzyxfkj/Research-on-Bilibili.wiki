# BAS 弹幕（mode8/9）逆向分析报告

## 样例视频

| 项       | 值                                                   |
| ------- | --------------------------------------------------- |
| 链接      | <https://www.bilibili.com/video/BV1sSH76EE5y>       |
| BV号     | `BV1sSH76EE5y`                                      |
| aid     | `117382831934012`                                   |
| cid     | `42460317720`                                       |
| 时长      | 105 s                                               |
| 弹幕内容    | UP `bilibili@mtdcmz` 用 BAS 弹幕发布的 **Flappy Sina** 游戏 |
| BAS 弹幕数 | 3 条（mode 9 @0.1s / 0.2s / 103s）                     |

本报告所有接口、字段、脚本片段均以该视频为唯一样本得出。

---

## 摘要

B 站的「BAS 弹幕」并不存放在普通弹幕接口里。播放器通过**两条完全独立的网络通道**分别拉取：

- **通道 A** `x/v2/dm/wbi/web/seg.so` → 普通弹幕（mode 1/4/5），**永远不含 mode 8/9**
- **通道 B** `x/v2/dm/web/view` → 返回一个 `specialDms` CDN 直链，直链指向的 `.bin` 里才是 BAS 弹幕，**content 字段是纯明文 JS 源码**

本次分析成功从通道 B 提取到 3 条 mode 9 弹幕的完整明文脚本（合计 21.4 KB），内容为一个可运行的 Flappy Sina 游戏实现。

关键结论：

| 项           | 值                                                                                          |
| ----------- | ------------------------------------------------------------------------------------------ |
| BAS 弹幕存储形态  | **明文 JS 文本**，首行 `//M8v1` 为版本标记                                                             |
| 存放位置        | CDN 直链 `.bin`（裸 protobuf），非弹幕主接口                                                           |
| 是否需要 WBI 签名 | **不需要**（`fetchDmBas` 走 `withCredentials:false`，无 Cookie）                                   |
| 是否需要登录      | **不需要**                                                                                    |
| 解释器位置       | **不在 `core.js` 内**（该文件对 `createComment` / `keyTrigger` / `ScriptManager` / `Bitmap` 全部零命中） |

---

## 一、起因：为什么一直抓不到

从弹幕列表面板能看到 3 条 BAS 弹幕（时间栏空白，复制出来显示 `<? 高级弹幕 />`），但无论怎么翻 `list.so` / `seg.so` 的原始字节、解压后的 XML，都搜不到 `M8v1`。

前期的三次错误假设：

1. **假设 mode8 是 AS3 编译字节码** —— 错误。mode8/9 是明文文本脚本。
2. **假设 mode8 内容混在 seg.so 的某个 protobuf 字段里** —— 错误。mode 分布实测 `{1:761, 4:7, 5:25}`，8/9 为 0。
3. **假设 `M8v1` 关键词在原始字节里被 gzip 压掉了** —— 错误。`list.so` 的 JSON 段、gzip XML 段、`seg.so` 原始字节全部零命中，说明**数据根本不在这个数据集里**。

第 3 点才是真正的转折点：不在数据集里，说明走的是另一个接口。定位入口只能从代码来。

---

## 二、入口定位：从 core.js 反查

### 2.1 拿到播放器主包

页面 HTML 里preload 了播放器主包：

```html
<link rel="preload" href="//s1.hdslb.com/bfs/static/player/main/core.147ce847.js" as="script">
<script type="text/javascript" src="//s1.hdslb.com/bfs/static/player/main/core.147ce847.js"></script>
```

抓取命令（**`--compressed` 是必需的**，第一次缺这个参数拿到 0 字节）：

```bash
curl -sL --compressed "https://s1.hdslb.com/bfs/static/player/main/core.147ce847.js" -H "User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/120.0.0.0" -H "Referer: https://www.bilibili.com/" -o core.js
```

得到 611 KB单行压缩文件（2 036 184 字符）。

### 2.2 定位 DanmakuStore

```js
var tk = function (n) {
  var i = {
    tag: "DanmakuStore",
    host: "//api.bilibili.com/x/v2/dm/web/",
    basSegment: {},      // ← 独立的 BAS 缓存
    allSegment: {},      // ← 普通弹幕缓存
    pageSize: 360,
    ...
  }
}
```

`basSegment` 和 `allSegment` 是**两个并列的字段**。这是第一个明确信号：BAS 弹幕走独立通道，且**独立缓存**。

### 2.3 找到 specialDms → loadBasPb

```js
this.loadDmPb(segment)                                       // 通道 A
Array.isArray(n.specialDms) && this.loadBasPb(n.specialDms)   // 通道 B

i.loadBasPb = function (n) {
  for (var o = 0; o < n.length; o++)
    n[o] && (i = n[o].replace("http://", "//"),
      this.basSegment[i] || (this.dmTrack.allbas++,
        this.basSegment[i] = this.fetchDmBas(i).then(function (n) {
          ...
          return n.details && r.dmListStore.appendDm(n.details.elems)
        })))
}

i.fetchDmBas = function (n) {
  return new tR.SF(this.rootPlayer).r(null, {
    url: n, retryCount: 1, withCredentials: false     // ← 不带 Cookie
  })
}
```

关键点：

- `loadDmPb` 和 `loadBasPb` 是两个函数，前者拿普通弹幕，后者拿 `specialDms`
- `specialDms` 是**从通道 A 的响应里拿到的**（同一个 `n` 对象），也就是说通道 A 的响应除弹幕本身外还携带一个 CDN 直链
- `fetchDmBas` 的 `withCredentials: false` → 解释了为什么 BAS 直链**不需要登录态**

---

## 三、完整数据链路

```mermaid
flowchart TD
A["播放器启动"] --> B["GET /x/v2/dm/wbi/web/seg.so<br/>oid=cid, pid=aid, segment_index=N"]
B --> C["通道A: 普通弹幕<br/>protobuf field 1 = repeated DmElem<br/>mode 1 / 4 / 5"]
B --> D["同一响应内specialDms 字段<br/>= CDN 直链数组"]
D --> E["GET /x/v2/dm/web/view<br/>oid=cid"]
E --> F["protobuf field 6 = specialDms<br/>http://i0.hdslb.com/bfs/dm/xxx.bin"]
F --> G["GET https://i0.hdslb.com/bfs/dm/xxx.bin<br/>withCredentials: false"]
G --> H["通道B: BAS 弹幕<br/>裸 protobuf, 3 条 mode 9"]
H --> I["content = 纯明文 JS 源码<br/>首行 //M8v1"]
I --> J["追加进 dmListStore<br/>与普通弹幕合并渲染"]
```

### 3.1 接口清单

| 用途       | 方法  | 路径                          | 签名        | Cookie  |
| -------- | --- | --------------------------- | --------- | ------- |
| 通道 A 主弹幕 | GET | `/x/v2/dm/wbi/web/seg.so`   | **需 WBI** | 需要      |
| 通道 B 索引  | GET | `/x/v2/dm/web/view`         | 不需要       | 可选      |
| 通道 B 实体  | GET | `i0.hdslb.com/bfs/dm/*.bin` | 不需要       | **不需要** |

### 3.2 WBI 白名单

`core.js` 里两个数组决定了哪些请求走统一请求层（含 WBI 签名）：

```js
r2 = ["api.bilibili.com/x/player/wbi/playurl",
      "api.bilibili.com/x/player/wbi/v2",
      "api.bilibili.com/x/web-interface/wbi/view/detail",
      "api.bilibili.com/x/v2/dm/post"]

r3 = ["api.bilibili.com/x/player/wbi/playurl",
      "api.bilibili.com/x/player/wbi/v2",
      "api.bilibili.com/x/web-interface/wbi/view/detail",
      "api.bilibili.com/x/v2/dm/post",
      "api.bilibili.com/x/v2/subtitle/web/view",
      "api.bilibili.com/x/v2/dm/web/view",              // ← 通道B 索引
      "api.bilibili.com/x/v2/dm/wbi/web/seg.so"]        // ← 通道A 主弹幕
```

`r3` 命中时，除WBI 签名外还会附加设备指纹：

```js
web_location = 1315873
mobiApp      = <动态函数 n$()>
encWbiKeys   = { wbiImgKey, wbiSubKey }
```

命中 `/wbi/` 的 URL 会被`getGaiaRisk` 加上 `w_rid` / `wts`，并可能触发 GAIA 风控（返回 `v_voucher` 时需弹验证码）。

### 3.3 实际抓取命令

```bash
CID=42460317720
AID=117382831934012
SD=$(python -c "import urllib.parse;print(urllib.parse.unquote(open('sessdata.txt').read().strip()))")

# 通道 A
curl -s --compressed "https://api.bilibili.com/x/v2/dm/wbi/web/seg.so?type=1&oid=$CID&pid=$AID&segment_index=1&web_location=1315873" -H "User-Agent: Mozilla/5.0 Chrome/120.0.0.0" -H "Referer: https://www.bilibili.com/video/BV1sSH76EE5y" -H "Cookie: SESSDATA=$SD" -o wbi_seg1.so

# 通道 B 索引
curl -s --compressed "https://api.bilibili.com/x/v2/dm/web/view?oid=$CID&type=1&web_location=1315873" -H "User-Agent: Mozilla/5.0 Chrome/120.0.0.0" -H "Referer: https://www.bilibili.com/video/BV1sSH76EE5y" -H "Cookie: SESSDATA=$SD" -o dm_web_view.json

# 通道 B 实体（无需 Cookie）
curl -s --compressed "https://i0.hdslb.com/bfs/dm/94500c96dbc4bab65221bd4609fade4a7b2cf7ed.bin" -H "Referer: https://www.bilibili.com/" -o bas.bin
```

---

## 四、Protobuf 结构

### 4.1 通道 B 索引响应（`dm/web/view`，487 B）

```
#4  bytes(6)       #1: 360000 / #2: 100        （段时长 / 每段条数）
#5  str            弹幕展示提示文本
#6  str            ← specialDms：CDN 直链
                    "http://i0.hdslb.com/bfs/dm/94500c96...bin"
#8  num            816                          （总弹幕数）
#10 bytes(100)     默认弹幕样式
#12 bytes(236)     活动弹幕配置（前方高能等）
#20 str
```

**#6 就是整条链路的钥匙。**

### 4.2 通道 A 响应（`seg.so`，82 160 B）

```
#1  repeated DmElem   × 793     弹幕列表
#4  bytes            × 1
#5  bytes            × 1
```

DmElem 常用字段：

| 字段号 | 含义           |
| --- | ------------ |
| 1   | dmid（字符串 id） |
| 2   | progress（毫秒） |
| 3   | mode         |
| 7   | content      |
| 13  | attr         |
| 20  | flag         |

实测 mode 分布：`{1: 761, 4: 7, 5: 25}` —— **无 8/9**。

### 4.3 通道 B 实体（`bas.bin`，21 575 B）

同样结构，**顶层 field 1 = repeated DmElem**：

| # | mode | progress   | content 长度 |
| - | ---- | ---------- | ---------- |
| 1 | 9    | 100 ms     | 963 B      |
| 2 | 9    | 200 ms     | 20 366 B   |
| 3 | 9    | 103 000 ms | 24 B       |

注意 #2 的 `progress=200ms` 与 `list.so` 中 `#4=360000` 恰好等于 pageSize —— 说明这两条脚本在**第 0 段的起始时刻**触发，配合 `Global._get/set` 做一次性初始化。

---

## 五、M8v1 脚本本体

### 5.1 三条脚本全文

**#1 @ 0.1s —— 标题画面**

```js
//M8v1
/* Flappy Sina - script 1 (place at 0.1s): pause + title screen */
if (!Global._get("fs_running"))
{
    ScriptManager.clearTimer();
    ScriptManager.clearEl();
    ScriptManager.clearTrigger();
    $.frameRate = 24;

    var tMain = $.createComment("Flappy Sina", {x:0, y:0, lifeTime:0, fontsize:60, color:0xFFFFFF});
    tMain.x = (Player.width - tMain.width) / 2;
    tMain.y = Player.height * 0.25;

    var tPrompt = $.createComment("点击播放键开始游戏", {x:0, y:0, lifeTime:0, fontsize:28, color:0xFFFF00});
    tPrompt.x = (Player.width - tPrompt.width) / 2;
    tPrompt.y = Player.height * 0.5;

    var tCredit = $.createComment("2026 bilibili@mtdcmz", {x:0, y:0, lifeTime:0, fontsize:16, color:0xFFFFFF});
    tCredit.x = (Player.width - tCredit.width) / 2;
    tCredit.y = Player.height * 0.85;

    Global._set("fs_tMain", tMain);
    Global._set("fs_tPrompt", tPrompt);
    Global._set("fs_tCredit", tCredit);

    Player.pause();
}
```

**#2 @ 0.2s —— 游戏主体（20 KB）**

`Flappy Sina` 完整实现，含物理、碰撞、渲染、素材内嵌。素材以**自定义 Base64 变体**内嵌：

```js
var BASE64_CHARS = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+-=";

function extract(data) {
    data = (data.split("\r")).join("");
    data = (data.split("\n")).join("");
    // ... 手动位运算解 base64（末组用 == / = 判定截断）
    output.inflate();
    output.position = 0;
    return output;
}
function loadBitmapData(width, height, raw) {
    var bmd = Bitmap.createBitmapData(width, height);
    bmd.setPixels(bmd.rect, extract(raw));
    return bmd;
}
```

三段素材：`RAW_bird`（32×32）、`RAW_pipeUp`（78×480）、`RAW_pipeDown`（78×480）。

**#3 @ 103s —— 收尾**

```js
//M8v1
Player.seek(300);
```

---

### 5.2 M8v1 API 清单（从脚本反推）

| 分类      | API                                            | 说明                  |
| ------- | ---------------------------------------------- | ------------------- |
| **播放器** | `Player.width` / `Player.height`               | 播放器尺寸               |
|         | `Player.pause()` / `Player.state`              | 暂停 / `"playing"` 状态 |
|         | `Player.keyTrigger(fn, layer, isUp)`           | 键盘事件注册              |
|         | `Player.seek(ms)`                              | 跳转                  |
| **文本**  | `$.createComment(text, opts)`                  | 创建元素                |
|         | `$.frameRate = n`                              | 帧率                  |
|         | `$.root.addEventListener("enterFrame", fn)`    | 逐帧回调                |
| **图形**  | `Bitmap.createBitmap({bitmapData, lifeTime})`  | 位图对象                |
|         | `Bitmap.createBitmapData(w, h)`                | 位图数据                |
|         | `.setPixels()` / `.getPixels()` / `.inflate()` | 像素操作                |
| **元素**  | `.x` / `.y` / `.scaleX` / `.scaleY`            | 变换属性                |
|         | `.width` / `.height`                           | 尺寸                  |
|         | `.text`                                        | 文本赋值                |
|         | `.addEventListener()` / `.remove()`            | 事件 / 销毁             |
| **全局**  | `Global._get(key)` / `Global._set(k, v)`       | 跨脚本持久变量             |
|         | `ScriptManager.clearTimer()`                   | 清定时器                |
|         | `ScriptManager.clearEl()`                      | 清元素                 |
|         | `ScriptManager.clearTrigger()`                 | 清触发器                |

---

## 六、坑位记录

| 坑                             | 现象                                                                  | 正解                                                                           |
| ----------------------------- | ------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| **下载 core.js 得 0 字节**         | HTTP 200但 size=0                                                    | curl 必须加 `--compressed`，否则响应体是空的                                             |
| **`oid` 误用 aid**              | HTTP 200，0 字节                                                       | `oid` 是**cid**，不是 aid                                                        |
| **老接口全部被拦**                   | `x/v2/dm/list` / `history` / `web/list` / `web/history` 返回 HTML 风控页 | 换新版路径 + 加 `.so` 后缀                                                           |
| **`json.loads` 报 Extra data** | JSON 后跟 protobuf 尾部                                                 | 用 `json.JSONDecoder().raw_decode()`                                          |
| **gzip 解压失败**                 | 首字节 `baa7e7ad`，不是 `1f 8b 08`                                        | gzip 头在**offset +34** 处，用 `bytes.find(b'\x1f\x8b\x08')` 定位                   |
| **XML `p` 属性误当 id**           | 第 1 位不是 id                                                          | 格式为 `id,pool,time,mode,fontsize,color,ctime,weight,midHash`，**第 4 位才是 mode** |
| **WBI 接口返回 HTML**             | 误判为签名错误                                                             | 缺 `buvid3` 设备指纹，补上即返回 `{"code":0}`                                           |
| **`core.js` 单行压缩**            | Grep 只返回 1 行超长内容                                                    | 用 Python 正则切片读带上下文的片段                                                        |



---

## 七、安全性观察

1. **BAS 直链完全无鉴权** —— `withCredentials:false`，任意人拿到 `.bin` URL 即可下载全部明文脚本。这对脚本作者来说是**署名即公开**，没有任何防盗能力。
2. **脚本内容明文传输** —— 无加密、无混淆（`//M8v1` 版本标记裸奔），中间人可完整读取。
3. **`Global._set` 无隔离** —— 多条 BAS 弹幕共享全局命名空间（本例用 `fs_running` 做幂等锁），互相踩变量是可行的攻击面。
4. **解释器未在 `core.js` 中** —— 对 `createComment` / `keyTrigger` / `ScriptManager` / `Bitmap` 全部零命中。沙箱实现应在独立资源包或运行时动态加载，**这层才是真正的研究目标**（沙箱逃逸、CPU/内存配额、`Player.seek` 是否可跨视频等）。

---

## 附录：[产物清单](https://github.com/2923fzyxfkj/Research-on-Bilibili/tree/main/api-research/BAS_acquisition_interface)

| 文件 | 大小 | 内容 |
|---|---|---|
| `core.js` | 611 KB | 播放器主包（单行压缩） |
| `wbi_seg1.so` | 26 KB | 通道 A 第 1 段，793 条普通弹幕 |
| `dm_web_view.json` | 487 B | 通道 B 索引，含 specialDms 直链 |
| `bas.bin` | 21 575 B | 通道 B 实体，3 条 mode9 明文脚本 |
