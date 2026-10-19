# biliscript 定位过程

> **本文记录**：biliscript 的语法定义是从 M8RE 哪个文件里、怎么挖出来的。  
> **语言定义本身见** [biliscript 语法参考](https://github.com/2923fzyxfkj/Research-on-Bilibili/wiki/bilibiliscript%E8%AF%AD%E6%B3%95)。

---

## 摘要

**biliscript 的定义不在 B 站官方代码里**，而在第三方扩展 **M8RE 0.1.0** 里——它用 JavaScript 复刻了 Flash 时代的 M8虚拟机。

所以「分析 biliscript」这件事的实质是**读一个 9272 行的第三方实现**，从中反推语言规格。

本文记录：

| 环节   | 做法                                            |
| ---- | --------------------------------------------- |
| 分析对象 | M8RE 0.1.0（Chrome 扩展，GPL-3.0）                 |
| 方法   | 静态读源码 + **把它的 Scanner/Parser/VM 拉到 Node 里实测** |
| 验证   | 每条语义结论都有实测输出或源码行号支撑                           |
| 最终   | 61 opcode / 24 关键字 / 22 宿主全局，全部提取完毕           |

**关键教训**：分析前必须先确认「说的是哪个运行时」。本文档记录了一次真实的误判——我曾拿 Web 播放器 chunk 200 的语法表去评判 biliscript 的能力边界，问错了对象。

---

## 一、分析对象：M8RE 0.1.0

### 1.1 为什么是它

M8RE 的自我定位（README）：

> Bilibili Mode 8 Danmaku JS Runtime Environment (OR Emulator).  
> M8RE is a Chrome extension that revives the Flash-era **M8 code danmaku** (mode 8, a.k.a. *biliscript*) on the modern bilibili HTML5 player.

**注意这层关系**：

```text
Flash 时代的 M8 虚拟机（已随Flash 退役）
        ↓ 从零复刻
M8RE 扩展（本分析对象）
        ↓ 读取
mode 8 弹幕 + //M8v1 载体
```

所以 M8RE 不是「B 站官方代码」，而是**考古复原**。它的忠实度直接决定本文档结论的可信度——这也是我坚持每条都实测的原因。

### 1.2 文件结构与职责

9272 行，15 个 content script 按序加载（无构建步骤，直接 `<script>` 拼接）：

| 文件                | 行数   | 职责                                          | 对应原始文件                        |
| ----------------- | ---- | ------------------------------------------- | ----------------------------- |
| `00_ns.js`        | 166  | 命名空间、AS3 兼容层（`int`/`uint`/`sortOn`/`clone`） | —                             |
| `01_scanner.js`   | 337  | **词法分析器**                                   | `scripting/Scanner.as`        |
| `02_expr.js`      | 87   | 运算符优先级                                      | —                             |
| `03_codegen.js`   | 533  | 字节码生成                                       | —                             |
| `04_parser.js`    | 1600 | **语法分析器**（递归下降）                             | —                             |
| `05_vm.js`        | 674  | **字节码虚拟机**                                  | `scripting/VirtualMachine.as` |
| `06_tween.js`     | 579  | 补间 + 全局帧循环                                  | —                             |
| `07_bytearray.js` | 320  | ByteArray                                   | —                             |
| `08_graphics.js`  | 377  | **Graphics API**（canvas 2D）                 | —                             |
| `09_elements.js`  | 1557 | 显示元素（DisplayObject体系）                       | —                             |
| `10_motion.js`    | 281  | Motion（缓动封装）                                | —                             |
| `11_hostapi.js`   | 1289 | **宿主 API 注入**                               | —                             |
| `12_protobuf.js`  | 133  | 弹幕 protobuf 解析                              | —                             |
| `13_fetcher.js`   | 316  | 弹幕抓取 + **载体识别**                             | —                             |
| `14_main.js`      | 897  | 调度 + 帧循环                                    | —                             |
| `inject.js`       | 44   | 页面注入                                        | —                             |

**语言相关的只有 5 个文件**：`01` / `02` / `03` / `04` / `05`。

### 1.3 源码里自带的溯源信息

M8RE 的注释意外地保留了大量原始出处，这是定位工作最大的助力：

```js
/* M8 VM - port of scripting/VirtualMachine.as (61 ops) */
```

```js
/* M8 lexer - line-by-line port of swf_source/scripts/scripting/Scanner.as */
```

```js
// Legacy protobuf path (CommentDataParser L185-191) applies no
// normalization to mode 8 text (text_string is mode<7 only)
```

**结论**：不用猜，只需读。

---

## 二、核心方法：把VM 拉到 Node 里跑

光读源码不够——读到的东西对不对，必须验证。M8RE 的模块设计恰好适合这么做（全部挂在 `M8RE` 命名空间下，无外部依赖）。

### 2.1 最小加载序列

```js
globalThis.window = globalThis;
globalThis.document = { createElement: () => ({ getContext: () => ({}) }) };

for (const f of ['00_ns.js','01_scanner.js','02_expr.js','03_codegen.js','04_parser.js','05_vm.js']) {
  (0, eval)(fs.readFileSync('content/' + f, 'utf8'));
}
const M8 = globalThis.M8RE;
```

这 6 个文件只需要 `window` / `document` 的极小桩。

### 2.2 跑一段脚本

```js
const vm = new M8.VirtualMachine();
vm.getGlobalObject().trace = console.log;      // ⚠️ 必须注入宿主全局
const p = new M8.Parser(new M8.Scanner(src));
vm.rewind();
vm.setByteCode(p.parse(vm));
vm.execute();
```

### 2.3 第一个坑：宿主全局必须手动注入

直接跑会失败：

```text
FAIL: 1006: trace is not a function (undefined)
```

原因：`trace` / `getTimer` / `Player` / `$` 这些**不是语言内建**，是宿主注入的（见 `11_hostapi.js` 的 `installGlobals`）。裸 VM 里没有。

**注入清单**（对照 `11_hostapi.js:1022` 的 `globals` 对象）：

```js
const HOST = {
  trace: function(){...}, int: ..., Math: Math, String: String,
  parseInt: parseInt, parseFloat: parseFloat, getTimer: ...,
  // 完整的有 22 个，语言层面只需 trace + 几个内建
};
for (const k in HOST) vm.getGlobalObject()[k] = HOST[k];
```

### 2.4 第二个坑：JS 模板字符串会吃掉待测的转义

写「测字符串转义」的用例时：

```js
// ❌ 宿主 JS 先把 \t \n \x41 解析掉了，测的不是 biliscript 的行为
run('转义', `trace('a\tb\nc\x41');`);
```

**修法**：用拼接构造，把待测内容原样喂进去：

```js
run('转义', "trace('a\\tb\\nc\\x41d\\101');");
```

### 2.5 这套方法的产出

工具留在项目里，可复用：

| 文件                  | 用途                          |
| ------------------- | --------------------------- |
| `m8re_semantics.js` | 测基础语义（运算、函数、循环、错误码、转义）      |
| `m8re_this.js`      | 测 `this` 绑定、隐式全局、strict 比较  |
| `m8re_probe.js`     | 测 biliscript 与 BAS DSL 的互斥性 |

---

## 三、定位链：从入口到 opcode

### 3.1 入口：一个正则

`13_fetcher.js:67`：

```js
M8.BasCarrier = (function () {
  const RAW_RE = /^\s*\/\/M8v1/;
  function extract(entries) {
    const out = [];
    for (const e of entries) {
      const c = String(e.content || '');
      if (RAW_RE.test(c)) {
        out.push({ id: 'bas-' + (e.idStr || e.id), progress: e.progress, content: c, mode: 8 });
      }
    }
    return { extract: extract };
  })();
});
```

**这一个正则就是「M8v1 是投递标记」的证据**：匹配即整段按 mode 8 处理，无任何语法解析。

注释里还留了一条设计说明：

```js
// Carrier convention: content starts with "//M8v1" -> the whole content
// is M8 source and fires at the danmaku's own progress. "//" is a comment
// in biliscript (harmless to the VM) and a lexer error in the official BAS
// renderer, so plain viewers see nothing.
```

### 3.2 执行入口：`CommentScriptFactory.exec()`

`11_hostapi.js:1067`，从脚本文本到字节码的完整流程：

```js
script = String(script);
if (script.indexOf('\n') < 0 && script.indexOf('\r') < 0 && script.indexOf('/n') >= 0) {
  script = script.replace(/\/n/g, '\n');// 2012 老脚本的换行丢失问题
}
script = script.replace(/\r\n?/g, '\n');

const vm = new M8.VirtualMachine();
this.installGlobals(vm);
const s = new M8.Scanner(script);
const p = new M8.Parser(s);
vm.rewind();
vm.setByteCode(p.parse(vm));
const ret = vm.execute();
if (M8.Graphics && M8.Graphics.flushAll) M8.Graphics.flushAll();
```

**结论**：`Scanner → Parser → 字节码 → VM`，标准编译器四段式，全部在 `01`/`04`/`05` 三个文件里。

### 3.3 关键字表的位置

`01_scanner.js:96`，`getToken()` 里的一个 `switch`：

```js
const k = s.toLowerCase();
switch (k) {
  case "break": case "case": case "continue": case "default":
  case "delete": case "do": case "else": case "for": case "function":
  case "if": case "instanceof": case "new": case "return": case "switch":
  case "this": case "typeof": case "var": case "while": case "with":
  // ↓ AS3 协程专有
  case "coroutine": case "suspend": case "yield": case "loop":
    return new Token(k, null);
  case "null":     return new Token("null", null);
  case "undefined": return new Token("undefined", undefined);
  case "true":  return new Token("bool", true);
  case "false": return new Token("bool", false);
  default: return new Token("identifier", s);
}
```

**一条 switch 拿到全部 24 个关键字**。同时「查不到`try`/`catch`/`const`/`let`/`class`」也就自动确认了——它们落到 `default` 分支被当普通标识符。

### 3.4 opcode 表的位置

`05_vm.js:24`，`OP_NAMES` 数组，注释标明 `1:1 with scripting/VirtualMachine.as public methods`：

```js
const OP_NAMES = [
  "NOP", "SPD", "LIT", "CALL", "CALLL", "CALLM", "CALLF", "RET", "CRET",
  "FUNC", "COR", "ARG", "JMP", "IF", "NIF",
  "ADD", "SUB", "MUL", "DIV", "MOD", "AND", "OR", "XOR", "NOT", "LNOT",
  "LSH", "RSH", "URSH", "INC", "DEC",
  "CEQ", "CSEQ", "CNE", "CSNE", "CLT", "CGT", "CLE", "CGE",
  "DUP", "THIS", "ARRAY", "OBJ",
  "SETL", "GETL", "SET", "GET", "SETM", "GETM", "GETMV", "NEW",
  "DEL", "DELL", "DELM", "TYPEOF", "INSOF", "NUM", "STR", "WITH", "EWITH",
  "PUSH", "POP"
];
```

调度机制：

```js
// Dispatch: this[code[pc]](code, pc) -> next pc or null (SPD halts)
const next = fn(code, pc);
if (next == null) { /* 停机 */ return true; }
pc = next;
```

**每条opcode 是一个返回「下一条 pc」的方法**，返回 `null` 表示停机。所以 opcode 语义**必须读方法体**，光看名字会错——这也是我下面几节的重点。

---

## 四、几个必须读方法体才能定论的点

这一节记录「光看名字会猜错」的地方，也是本文档最有价值的部分。

### 4.1 `CS` 前缀 = strict，不是「浅比较」

**猜错的版本**：我以为 `CSEQ` 是某种「浅比较/sequence 比较」（AS3 有 `SEQUENCE_EQUALS` 比较模式，容易联想）。

**实读方法体**：

```js
CEQ(code, pc)  { code[code[pc+3]] = code[pc+1] ==  code[pc+2]; return pc+4; }
CSEQ(code, pc) { code[code[pc+3]] = code[pc+1] === code[pc+2]; return pc+4; }
CNE(code, pc)  { code[code[pc+1]] !=  code[pc+2]; ... }
CSNE(code, pc) { code[code[pc+1]] !== code[pc+2]; ... }
```

**就是 JS 的 `==` vs `===`。** ES3 时代的经典区分，没有任何额外语义。

实测确认：

```text
1 == "1"   → true     （CEQ）
1 === "1"  → false    （CSEQ）
```

### 4.2 四种调用的分工：`M` 后缀 = method（唯一绑 this）

**猜错的版本**：以为 `CALLM` 是「method call」泛指，`CALL` 也是。

**实读方法体**，四个都读一遍才清楚：

| opcode  | 查找方式                | 实现要点                                                                                  |
| ------- | ------------------- | ------------------------------------------------------------------------------------- |
| `CALL`  | 沿 `__scope` 链上溯     | `while (scope != null) { if (hasOwn(scope,name)) ...; scope = scope.__scope; }`       |
| `CALLL` | 只查 `localObject` 一层 | `const fn = this.localObject[code[pc+1]]`                                             |
| `CALLM` | 从对象取属性              | `const obj = code[pc+1]; const method = obj[code[pc+2]];` → `method.apply(obj, args)` |
| `CALLF` | 值已在槽里               | `const fn = code[pc+1];` → `fn.apply(this.global, args)`                              |

**只有 `CALLM` 把 `this` 绑到对象**，其余三个全绑 `global`。

实测确认：

```text
var o = { tag:"OBJ", who: function(){ trace(this.tag); } };
o.who();               → OBJ          （CALLM）
var f = o.who; f();   → undefined    （CALL，this = global）
```

### 4.3 `SET` 会静默创建全局变量（JS 没有的行为）

**猜错的版本**：以为变量赋值失败会抛 `ReferenceError`。

**实读方法体**：

```js
SET(code, pc) {
  const name = code[pc+1];
  if (name == "__scope") throw new Error("cannot assign __scope!");
  let scope = this.localObject;
  while (scope != null) {
    if (hasOwn(scope, name)) { scope[name] = code[code[pc+3]] = code[pc+2]; return pc+4; }
    scope = scope.__scope;
  }
  this.global[name] = code[code[pc+3]] = code[pc+2];   // ← 找不到就落global
  return pc+4;
}
```

**沿作用域链找不到就写global，不报错。**

`SETM` 对比：

```js
SETM(code, pc) {
  if (String(code[pc+2]) == "__scope") throw new Error("cannot assign __scope!");
  code[pc+1][code[pc+2]] = code[code[pc+4]] = code[pc+3];   // 直接写属性
  return pc+5;
}
```

实测确认：

```text
undeclaredVar = 99;  trace(undeclaredVar);       → 读到=99      （不报错）
function f(){ inner = 7; } f(); trace(inner);  → inner=7     （函数内也落 global）
```

**对写游戏的实际影响**：拼错变量名会静默污染全局作用域，老代码里这个坑很常见。必须警惕。

### 4.4 递归重入补丁（一个真实历史 bug）

源码注释直接说明了问题：

```js
// Re-entrancy depth map: original VM keeps operand slots in the shared
// bytecode array, so recursion overwrites outer operands (real legacy bug).
// We snapshot/restore bytecode on re-entry; non-reentrant path is free.
this._fnDepth = new Map();
```

**原版VM 把操作数存在共享字节码数组里，递归会覆盖外层操作数**——这是 Flash 时代的真实 bug。M8RE 用快照/恢复绕过，副作用是非递归路径零开销。

这类信息**只可能在源码注释里**，搜索引擎查不到。

### 4.5 执行预算是挂钟时间，不是指令数

```js
const EXEC_TIME_BUDGET_MS = 10 * 1000;
const BUDGET_CHECK_INTERVAL = 0x10000;   // 每 65536 条指令查一次

// Legacy games iterate Player.commentList during exec (long valid loops),
// so an instruction cap would false-kill them. Wall-clock budget instead:
// Real infinite loops still abort within ~10s.
```


**为什么这么设计**：老游戏在 exec 阶段遍历 `Player.commentList` 是合法做法，可能跑很久。设指令上限会误杀。改用挂钟时间后真的死循环仍在~10s 内中断。

实测：

```text
loop { var x = 1; }
→ VirtualMachine [OutOfTime] : exceeded 10000ms, suspected infinite loop at pc1
```

### 4.6 `function` 不能写在语句位置

`04_parser.js:357`：

```js
case "function":
  this.causeSyntaxError("Functions are not defined in statements");
  break;
```

即**IIFE 不可用**，`function` 只能是顶层声明。顺带 `isStatementFirst` 里也把 `function` 和 `coroutine` 排除：

```js
isStatementFirst(type) {
  return type == "{" || type == "var" || ... ||
         (type != "function" && type != "coroutine" && this.isExpressionFirst(type));
}
```

### 4.7 `yield` / `suspend` 是语句，且只能在协程内

`04_parser.js:786` `parse_yieldStatement` 的完整实现：

```js
parse_yieldStatement() {
  if (!this.isToken("yield"))   this.causeSyntaxError("'yield' not found in yield statement");
  if (!this.isNextToken(";"))  this.causeSyntaxError("';' not found in yield statement");
  if (this.isInFunction())     this.causeSyntaxError("yield statement can only be used in a coroutine");
  this.generator.putSuspend();     // → SPD
  this.nextToken();
}
```

**第一处结论**：两个词后面直接跟 `;`，**不带表达式**。所以早先那版实测样例

```text
var got = yield a + b;→ unexpected token (yield)
```

报的不是「协程限制」，而是**语法本身不成立**——`yield` 不能出现在表达式位置。判定条件里第一个就卡住了。

**第二处结论**：判协程用的是 `isInFunction()`，看`functionStack` 栈顶：

```js
beginFunction()  { this.functionStack.unshift(true); }
beginCoroutine() { this.functionStack.unshift(false); }
isInFunction()   { return this.functionStack.length > 0 && !!this.functionStack[0]; }
```

普通函数压 `true`、协程压 `false`，所以只有普通函数被拦。

**第三处结论**：`putSuspend()` 生成的 opcode 是 `SPD`，而 `SPD(code, pc) { return null; }`——`execute()` 拿到 `null` 就停机返回 `true`。**`yield` 和 `suspend` 编译成同一条指令，是同一个动作的两个名字。**

**修正后的实测**（`co_test.js`）：

```text
coroutine job(a,b) { trace("step1 "+(a+b)); yield; trace("step2"); yield; trace("step3"); return "done"; }
→ parse OK, 字节码 50 条
→ vm.runCoroutine("job",[3,4])   依次打出 step1 7 / step2 / step3

function f(){ yield; }    → yield statement can only be used in a coroutine
function f(){ suspend; }  → suspend statement can only be used in a coroutine
```

顺带确认协程的驱动语义：`runCoroutine` 的实现是 `executeFunction(...)`，内部 `while (this.execute()) { }`，**一口气跑到底，没有 `resume()` 之类的恢复接口**。所以协程不是分时调度，是「能提前中断」。

### 4.8 `loop` 是 `while(true)` 的语法糖

`parse_loopStatement` 实现揭示了结构——`continue` 回到 body，无条件跳回：

```js
parse_loopStatement() {
  const bodyLabel = new Label();
  const endLabel  = new Label();
  this.pushBreakLabel(endLabel);
  this.pushContinueLabel(bodyLabel);      // continue → body
  this.generator.setLabel(bodyLabel);
  this.parse_statement();
  this.generator.putJump(bodyLabel);     // 无条件跳回
  this.generator.setLabel(endLabel);
}
```

实测（`loop { i++; if (i>3) break; }`，起始 `i=0`）：`i=4`，即 `break` 正常跳出。

### 4.9 `with` 被解析器直接禁用（VM 侧的 `WITH`/`EWITH` 是死代码）

一开始把 `WITH` / `EWITH` 当成「还没核对的语义」，实际读 `04_parser.js:677` 就结束了：

```js
parse_withStatement() {
  if (!this.isToken("with"))  this.causeSyntaxError("'with' not found in with statement");
  if (!this.isNextToken("(")) this.causeSyntaxError("'(' not found in with statement");
  throw new Error("with is not allowed!");
}
```

**实测**：`with (o) { ... }` → `FAIL: with is not allowed!`

三个附带结论：

1. 这三个 token 检查全是**死代码**——`isStatementFirst` 里虽然列了 `"with"`，但分派到 `parse_withStatement` 之后就必然抛错。
2. `throw new Error(...)` 是**普通 `Error`**，不是带行号的 `causeSyntaxError`，所以它不会被语法高亮捕获，报错形态和其他语法问题不一样（排查时容易误以为是 VM 崩了）。
3. VM 里的 `WITH` / `EWITH` 实现（临时把 `localObject` 换成目标对象、原作用域挂到 `obj.__scope`，`EWITH` 反向恢复）**永远不会被字节码触发**——codegen 的 `putWith` / `putEndWith` 没有任何调用方。属于从原版 AS3 一起搬过来的遗留实现。

所以这一项不需要「继续核对」：语言层面就没有 `with`，替代方案是显式成员访问或解构到局部变量。

### 4.10 位移指令：`RSH` / `URSH` 的实测边界

`05_vm.js` 里三条指令的实现就是对应的 JS 运算符，没有额外语义：

```js
LSH(code, pc)  { code[code[pc+3]] = code[pc+1] <<code[pc+2]; return pc+4; }
RSH(code, pc)  { code[code[pc+3]] = code[pc+1] >>  code[pc+2]; return pc+4; }
URSH(code, pc) { code[code[pc+3]] = code[pc+1] >>> code[pc+2]; return pc+4; }
```

跑边界值（`m8re_semantics.js`）：

```text
(-8 >> 1)   → -4有符号右移，符号位保留
(-8 >>> 1)  → 2147483644            无符号右移 = 0xFFFFFFFC
(-1 >>> 28) → 15                   经典 JS 有符号溢出写法
(1 << 31)   → -2147483648          int32 溢出成负数
(5 >> 0)    → 5
(-8 / 2)    → -4                   除法不向零取整
(-7 % 3)    → -1                   取模跟随被除数符号（不是 C 语义）
int(-3.7)   → -3                   Math.trunc 向零取整
```

最后一行容易忽略：`int()` 是 `Math.trunc`，**向零取整**，不是 `floor`。`int(-3.7) = -3` 而不是 `-4`。

---

## 五、宿主 API 的定位

`11_hostapi.js:1022`，`initial()` 末尾的 `globals` 字面量——**22 个全局对象一次性列出**：

```js
this.globals = {
  "trace": ..., "clear": ..., "getTimer": ..., "clearTimeout": ...,
  "parseInt": ..., "parseFloat": ..., "Math": Math, "String": String,
  "interval": ..., "timer": ..., "clone": ..., "foreach": ...,
  "Utils": this._utils, "Player": this._player, "Display": this._display,
  "$": this._display, "Global": this._global, "$G": this._global,
  "ScriptManager": this._scriptManager,
  "Tween": M8.BetweenAS3, "TweenEasing": M8.TweenEasingLib
};
this.globals.Bitmap = new ScriptBitmap(...);
```

然后 `installGlobals(vm)` 灌进 VM：

```js
installGlobals(vm) {
  const g = vm.getGlobalObject();
  for (const k in this.globals) g[k] = this.globals[k];
}
```

**这解释了 2.3 节那个「必须注入宿主全局」的错误**——全局是运行时注入的，VM 里本来没有。

各子系统的进一步定位：

| 想找       | 去哪                                                                                 |
| -------- | ---------------------------------------------------------------------------------- |
| 键盘输入     | `11_hostapi.js:756` `keyTrigger` → `addKeyboardHook` → `:462` `keyCode`            |
| 帧循环      | `14_main.js:631` `dispatchEvent('enterFrame',...)`                                 |
| Graphics | `08_graphics.js:52` `beginFill` / `:136` `drawPath`                                |
| 元素创建     | `11_hostapi.js:594` `createComment` / `:619` `createShape` / `:632` `createCanvas` |
| 脚本调度     | `14_main.js:756` `while (progress/1000 <= t)` 顺序触发                                 |
| 定时器 / 补间 | `06_tween.js:98` 全局帧循环                                                             |

---

## 六、数值语义：实测才敢写

源码里 `int` / `uint` 被明确标注为 AS3 兼容层：

```js
// 00_ns.js
// AS3 int()/uint() semantics
M8.int  = function (v) { return Math.trunc(Number(v)) || 0; };
M8.uint = function (v) { return Number(v) >>> 0; };
```

**那`trace(10/3)` 到底输出什么？不能猜，去跑**：

```text
trace(10/3)     → 3.3333333333333335
trace(10%3)     → 1
trace(10<<2)    → 40
trace(int(3.7)) → int=3
```

**结论：biliscript 的数字是 float64，不是 AS3 的 int。** 要整数语义必须显式 `int()`。

这个结论对写游戏要命：分数、坐标、索引都得`int()` 包一遍。

---

## 七、biliscript 与 BAS DSL 的互斥验证

这是本次分析最关键的一次纠错。

### 7.1 误判是怎么发生的

时间线：

1. 早先分析了官方 chunk 200（`npd.200.8f4f679a.js`），提取出 29 个终结符的声明式 DSL
2. 那套语法里有 `def text` / `set` / `let`，没有 `if`/`var`/`function`
3. 于是得出「M8v1 是纯声明式，不能做交互」的结论
4. 用户给出 M8RE，README 写明「executes them **as M8 scripts**」——**M8 scripts 是 biliscript**

**错在哪**：第 3 步问的是「chunk 200 的 DSL 能不能写 if」，但用户要写的是「用 `//M8v1` 投递的脚本」。**这两个是不同的运行时。**

### 7.2 实测互斥

用 M8RE 自己的解析器跑两段文本：

```text
===== 官方 BAS DSL: def text / set =====
PARSE FAIL: Parser [causeSyntaxError] on line 1
 ';' not found in expression statement (identifier) def text title {

===== biliscript: var/function/Player/enterFrame =====
PARSE OK, 字节码条数 = 57
```

**双向确认**：`def` 不在 biliscript 关键字表（落到 `default` 当标识符），于是被当表达式语句解析，遇到 `{` 就报错。

### 7.3 正确的关系图

```text
Flash 时代 M8 虚拟机（随 Flash 退役）
        ↓ 复刻
M8RE 0.1.0（本次分析对象）
        ↓ 读取
mode 8 弹幕（原生）
mode 9 弹幕 + 首行 //M8v1（载体，13_fetcher.js:68）
        ↓ 执行
biliscript 源码（var/function/if/for/Player.keyTrigger/enterFrame）
```

并行存在的另一套（**完全无关**）：

```text
Web 播放器
        ↓ chunk 200
BAS DSL（def/set/let，声明式，CSS keyframes）
```

**「M8v1 套 mode 9 的壳」这句话成立**，但壳里装的是 biliscript。`M8v1` 的 `v1` 是**载具格式版本号**，不是语言版本号。

---

## 八、踩过的坑

| 坑                   | 现象                               | 解法                                  |
| ------------------- | -------------------------------- | ----------------------------------- |
| **宿主全局未注入**         | `1006: trace is not a function`  | 注入 `trace` / `int` / `Math` 等，见 2.3 |
| **JS 模板字符串吃掉转义**    | 测`\t` `\x41` 时测的不是 biliscript    | 用字符串拼接喂原文，见 2.4                     |
| **拿错运行时的语法表**       | 误判 M8v1 能力边界                     | 确认是哪个运行时，见第七节                       |
| **只读文档不下结论**        | 差点写出「CSEQ 是浅比较」                  | 读方法体 + 实测                           |
| **字符串八进制转义**        | `\101` 实际只吃两位，输出 `d101`          | 见 [biliscript 语法参考](todo) §2.3      |
| **以为 `yield` 是表达式** | 写成 `yield a+b`，报unexpected token | `yield;` / `suspend;` 是纯语句，见 4.7    |

---

## 附录：配套文件资源

### 本地实测脚本（Node.js，可直接重跑）

| 文件                  | 覆盖本文第几节                                                     | 运行方式                     |
| ------------------- | ----------------------------------------------------------- | ------------------------ |
| `m8re_semantics.js` | §4.10 位移边界、§八全部坑、[biliscript 语法参考](todo) §5 数值语义            | `node m8re_semantics.js` |
| `co_test.js`        | §4.7 协程全流程、`yield;` / `suspend;` 语法、普通函数中的报错                | `node co_test.js`        |
| `m8re_this.js`      | §4.2 `CALLM` vs `CALL` 的 `this` 绑定、§4.3 隐式全局、§4.1 strict 比较 | `node m8re_this.js`      |
| `m8re_probe.js`     | §7.2 双向互斥验证                                                 | `node m8re_probe.js`     |
| `m8v1_harness.js`   | §2 加载序列、§八 webpack 桩的坑（另一条线，跑官方 chunk 200）                  | `node m8v1_harness.js`   |

`m8v1_harness.js` 走的完全是另一条路径——加载官方 chunk 200 + 桩 webpack 运行时，跑官方自己的 `parse()`，用来证明「官方解析器接受 biliscript」。它踩的坑：

```text
模块 56239—— 只是 css 收集模块（t.A = css 数组）
带 parse 的类—— 在模块 90891 的 default 导出
需要桩的 webpack API: r / d / o / n
顶层会 new Worker(URL.createObjectURL(new Blob([src]))) → 必须设 workerDisabled
Babel helper 54712 需要完整 set（_ / s / d / n / o / p / r / e / t / g / a）
```

### 官方侧产物

| 文件                       | 作用                       |
| ------------------------ | ------------------------ |
| `m8v1-parser.js`         | 从官方播放器 chunk 200 抽出的解析器  |
| `m8v1_grammar_tables.js` | 从 chunk 200 抽出的关键字 / 符号表 |
| `m8v1-worker-loader.js`  | 官方 Worker 加载器片段          |
| `m8v1_defaults.txt`      | 默认配置文本                   |
