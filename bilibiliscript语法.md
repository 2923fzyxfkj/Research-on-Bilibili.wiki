# biliscript（M8）语法参考

> **一句话**：B 站 Flash 时代 mode 8 代码弹幕的脚本语言，一种 ECMAScript 方言，由 61 条 opcode 的字节码 VM 执行。  
> **本文是语言定义参考**，不涉及逆向过程。

> **分析过程**: https://github.com/2923fzyxfkj/Research-on-Bilibili/wiki/biliscript%E7%A0%94%E7%A9%B6%E6%96%87%E6%A1%A3

---

## 速览

| 内容            | 规模                           |
| ------------- | ---------------------------- |
| 关键字           | 24 个                         |
| 字节码指令         | **61 条 opcode**              |
| 顶层宿主全局        | 22 个                         |
| 显示元素创建方法      | 5 个                          |
| Graphics 绘制方法 | 6 个                          |
| 异常码           | Flash AVM2 风格（1006 / 1009 …） |

**核心特征：biliscript ≈ ES3 +协程，没有异常处理、没有类、没有模块系统。** 交互能力全部来自宿主注入的全局对象（`Player.keyTrigger`、`$.root.addEventListener`），语言本身没有。

---

## 一、和BAS DSL 的关系（先澄清）

B 站有**两套完全不同的脚本系统**，极易混淆：

|      | biliscript（本文）                                                                                                                                       | BAS DSL                               |
| ---- | ---------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------- |
| 关键字  | `var` `function` `if` `for` `while` `new` `delete` `typeof` `instanceof` `switch` `do` `with` `return` `this` `coroutine` `suspend` `yield` `loop` … | `set` `def` `let` `apply` `then` `id` |
| 编译目标 | 61 条 opcode 的字节码 VM                                                                                                                                  | CSS `@keyframes`                      |
| 结构   | `function f(){}` / `var x = 1;`                                                                                                                      | `def text 名字 { 属性 }`                  |
| 交互   | `Player.keyTrigger` / `enterFrame`                                                                                                                   | 仅 button 的 `click`                    |

两者**语法互斥**：BAS DSL 的 `def` / `set` 在 biliscript 解析器里直接语法错误（`def` 不在关键字表内）。

### `//M8v1` 是什么

**不是语言名，是投递标记**。识别逻辑就一个正则：

```js
const RAW_RE = /^\s*\/\/M8v1/;
// 匹配 → push({ ...content: 整段原文, mode: 8 })
```

| 角色     | 内容                                         |
| ------ | ------------------------------------------ |
| **载具** | mode 9 弹幕（BAS 通道），发送时 `mode=9` / `pool=2`  |
| **标记** | 首行 `//M8v1`，在 biliscript 里是合法注释，VM 无感      |
| **载荷** | 首行之后的全部内容，是**完整的 biliscript 源码**           |
| **效果** | 官方播放器见 `//` 词法报错 → 什么都看不见；装了 M8RE 的人看到完整游戏 |

所以「M8v1 套 mode 9 的壳」成立，但**壳里装的是 biliscript，不是 BAS DSL**。`M8v1` 的 `v1` 是**载具格式版本号**，不是语言版本号。

---

## 二、词法（Scanner）

`01_scanner.js` 是 `swf_source/scripts/scripting/Scanner.as` 的逐行移植。

### 2.1 关键字表（24 个）

从 `getToken()` 的 `switch` 逐条提取：

| 类别             | 关键字                                                                                  |
| -------------- | ------------------------------------------------------------------------------------ |
| 控制流            | `if` `else` `for` `while` `do` `switch` `case` `default` `break` `continue` `return` |
| 声明             | `var` `function`                                                                     |
| 运算符            | `new` `delete` `typeof` `instanceof` `in`                                            |
| 对象             | `this` `with`                                                                        |
| 字面量            | `null` `undefined` `true` `false`                                                    |
| **协程（AS3 特有）** | `coroutine` `suspend` `yield` `loop`                                                 |

**不存在的关键字**（写代码时别用）：

`try` `catch` `finally` `throw` `const` `let` `class` `extends` `super` `import` `export` `package` `enum` `interface` `implements` `static` `public` `private` `protected`

> 没有异常处理、没有类、没有模块、没有ES6 任何东西。这是 ES3 时代的语言。

### 2.2 标识符与数字

| 规则     | 说明                                 |
| ------ | ---------------------------------- |
| 标识符    | `[A-Za-z_$]` 开头，后续 `[A-Za-z0-9_$]` |
| 数字（整数） | `parseInt(s)`                      |
| 数字（浮点） | 见到 `.` 就 `parseFloat(s)`           |
| 十六进制   | `0x` / `0X` 开头，逐位收`isHex` 字符       |

**注意**：源码注释里写明了这是刻意的 AS3 兼容设计——

```js
// AS3 parseInt("0x..") auto-detects hex; JS parseInt matches without radix
return new Token("number", parseInt(s));
```

### 2.3 字符串

`_stringToken(quote)` 对单引号和双引号**完全同构**（这点和 AS3 不同，AS3 里单引号是String 对象）。

支持的转义：

| 转义             | 行为                                              |
| -------------- | ----------------------------------------------- |
| `\n` `\t` `\r` | 常规转义                                            |
| `\xNN`         | `String.fromCharCode(parseInt("0x"+c1+c2, 16))` |
| `\0NN`         | **八进制**，`parseInt(c1+c2, 8)`                    |
| `\\`           | 反斜杠本身                                           |
| 其他             | 原样保留（`s += c`）                                  |

**未闭合会抛异常**：

```js
if (c != quote) {
    throw new VMSyntaxError("String literal is not closed.");
}
```

实测：

```text
trace('a\tb\nc\x41d\101');
→ 实际输出 "a<TAB>b<换行>cAd101"
```

`\x41` = `A`，`\101` 八进制 = 65 = `A`（输出里的 `d101` 说明 `\101` 后面那个 `1` 被当成普通字符吞进八进制解析了——**八进制转义只吃两位**）。

### 2.4 注释

| 形式      | 处理        |
| ------- | --------- |
| `//`    | 跳到`\n` 为止 |
| `/* */` | 跳到`*/`    |

`//M8v1` 能被识别为注释，这就是载具机制成立的前提。

### 2.5 运算符（含复合赋值）

分两段实现（`getToken` 里的连续 `if`）：

| 组         | 支持                                                           |
| --------- | ------------------------------------------------------------ |
| 单字符 + `=` | `/=` `*=` `%=` `^=` `+=` `-=` `\|=` `&=` `==` `!=` `<=` `>=` |
| 双字符       | `++` `--` `**` `\|\|` `&&` `>>` `<<`                         |
| 特殊        | `>>>`（`>` + `>>` 合并而来）                                       |

---

## 三、语法（Parser）

`04_parser.js` 是递归下降解析器，约 1600 行。

### 3.1 语句层 productions

`parse_statement()` 的完整分支：

| 语句                     | 解析方法                        |
| ---------------------- | --------------------------- |
| `{ ... }`              | `parse_block`               |
| `var a = 1, b;`        | `parse_variableStatement`   |
| `;`（空语句）               | `parse_emptyStatement`      |
| `if` / `else`          | `parse_ifStatement`         |
| `do` / `while` / `for` | `parse_iterationStatement`  |
| `continue`             | `parse_continueStatement`   |
| `break`                | `parse_breakStatement`      |
| `return`               | `parse_returnStatement`     |
| `with`                 | `parse_withStatement`       |
| `switch`               | `parse_switchStatement`     |
| `yield`                | `parse_yieldStatement`      |
| `suspend`              | `parse_suspendStatement`    |
| `loop`                 | `parse_loopStatement`       |
| 表达式语句                  | `parse_expressionStatement` |

### 3.2 `function` 不能出现在语句位置

这是个显著特征，源码明确报错：

```js
case "function":
    this.causeSyntaxError("Functions are not defined in statements");
    break;
```

即 `function` 只能作为**顶层声明**，不能写成 IIFE：

```javascript
// ✅ 可以
function main() { main(); }

// ❌ 报错
(function () { ... })();
```

### 3.3 `loop` = 无限循环

`parse_loopStatement` 的实现揭示了它是 `while(true)` 的语法糖：

```js
parse_loopStatement() {
    const bodyLabel = new Label();
    const endLabel = new Label();
    this.pushBreakLabel(endLabel);
    this.pushContinueLabel(bodyLabel);   // continue 回到 body
    this.generator.setLabel(bodyLabel);
    this.parse_statement();
    this.generator.putJump(bodyLabel);  // 无条件跳回
    this.generator.setLabel(endLabel);
}
```

### 3.4 `yield` / `suspend`：语句而非表达式，且只能在协程里

这两个词是**关键字语句**，写法是 `yield;` / `suspend;`——**后面直接跟分号，不带表达式**。写成 `yield a + b` 会被判为语法错误。

```js
// 04_parser.js:786
parse_yieldStatement() {
    if (!this.isToken("yield")) this.causeSyntaxError("'yield' not found in yield statement");
    if (!this.isNextToken(";"))  this.causeSyntaxError("';' not found in yield statement");
    if (this.isInFunction())     this.causeSyntaxError("yield statement can only be used in a coroutine");
    this.generator.putSuspend();     // → SPD 指令
    this.nextToken();
}
```

`isInFunction()` 判的是栈顶是不是 `beginFunction()` 压入的 `true`；`beginCoroutine()` 压入的是 `false`，所以协程内合法。**两个关键字都编译成同一条 `SPD` 指令**，`yield` 只是给同一个动作起了个名字。

`SPD` 的实现是 `return null`，而 `execute()` 见到 `null` 就停机并返回 `true`——所以 suspend 就是「VM 主动让出」。

**实测确认**：

```text
coroutine job(a,b) { trace("step1 "+(a+b)); yield; trace("step2"); yield; trace("step3"); return "done"; }
  → parse OK, 字节码 50 条
  → vm.runCoroutine("job",[3,4]) 依次打出 step1 7 / step2 / step3

function f(){ yield; }    → yield statement can only be used in a coroutine
function f(){ suspend; }  → suspend statement can only be used in a coroutine
```

注意协程的驱动方式：`yield` 不是阻塞调用，`runCoroutine` 会一口气把协程跑到底（`while (this.execute()) { }`），**没有 `resume()` 之类的恢复接口**。协程的价值不在分时调度，而在「能用 `suspend;` 提前中断一段可能很长的逻辑」——比如等宿主回调返回后再继续。

### 3.5 `with` 被语言层面禁用

VM 有 `WITH` / `EWITH` 两条指令，但解析器直接抛错，**源码里写不出 `with`**：

```js
// 04_parser.js:677
parse_withStatement() {
    if (!this.isToken("with"))       this.causeSyntaxError("'with' not found in with statement");
    if (!this.isNextToken("("))      this.causeSyntaxError("'(' not found in with statement");
    throw new Error("with is not allowed!");
}
```

**实测确认**：

```text
with (o) { ... }
→ FAIL: with is not allowed!
```

注意最后一个是**普通 `Error`**，不是带行号的 `causeSyntaxError`——所以它不会出现在语法错误的高亮里，报错形态和其他语法问题不一样。

替代写法是显式成员访问，或者直接解构到局部变量。

### 3.6 表达式优先级

`isExpressionFirst` / `isPrimaryExpressionFirst` 定义了表达式起始token 集合，包含 `new` / `function` / 一元运算符 / 字面量 / 标识符等。`02_expr.js` 专门处理运算符优先级。

---

---

## 四、字节码 VM

`05_vm.js`，注释标明是 `scripting/VirtualMachine.as`（61 ops）的移植。

### 4.1 调度机制

```js
// Dispatch: this[code[pc]](code, pc) -> next pc or null (SPD halts)
const next = fn(code, pc);
if (next == null) {
    this.programCounter = pc + 1;
    delete code[0];
    return true;      // execute() 返回 true = 正常停机
}
pc = next;
```

每条指令是一个返回「下一条 pc」的方法；返回 `null` 表示停机（`SPD` 指令负责）。

### 4.2 完整 opcode 表（61 条）

从 `OP_NAMES` 逐条提取：

| 组        | opcode                                            |
| -------- | ------------------------------------------------- |
| **控制流**  | `NOP` `SPD` `JMP` `IF` `NIF` `RET` `CRET`         |
| **调用**   | `CALL` `CALLL` `CALLM` `CALLF` `FUNC` `COR` `ARG` |
| **常量**   | `LIT`                                             |
| **算术**   | `ADD` `SUB` `MUL` `DIV` `MOD`                     |
| **位运算**  | `AND` `OR` `XOR` `NOT` `LNOT` `LSH` `RSH` `URSH`  |
| **自增减**  | `INC` `DEC`                                       |
| **比较**   | `CEQ` `CSEQ` `CNE` `CSNE` `CLT` `CGT` `CLE` `CGE` |
| **栈/对象** | `DUP` `THIS` `ARRAY` `OBJ` `PUSH` `POP`           |
| **变量访问** | `SETL` `GETL` `SET` `GET` `SETM` `GETM` `GETMV`   |
| **对象操作** | `NEW` `DEL` `DELL` `DELM` `WITH` `EWITH`          |
| **类型**   | `TYPEOF` `INSOF` `NUM` `STR`                      |

> `LSH`/`RSH` = 左移/右移，`URSH` = 无符号右移（`>>>`）  
> `CS` 前缀 = **strict**比较（`===` / `!==`），无前缀是宽松比较（`==` / `!=`），即 ES3 的老区分

### 4.2.1 比较指令实测对照

源码直读，四条指令的实现就是对应的 JS 运算符：

```js
CEQ(code, pc)  { code[code[pc+3]] = code[pc+1] ==  code[pc+2]; return pc+4; }
CSEQ(code, pc) { code[code[pc+3]] = code[pc+1] === code[pc+2]; return pc+4; }
CNE(code, pc)  { code[code[pc+1]] !=  code[pc+2]; ... }   // 实际为 code[pc+1] != code[pc+2]
CSNE(code, pc) { code[code[pc+1]] !== code[pc+2]; ... }
```

| opcode | 语义    |
| ------ | ----- |
| `CEQ`  | `==`  |
| `CSEQ` | `===` |
| `CNE`  | `!=`  |
| `CSNE` | `!==` |

#### 位移指令：`RSH` vs `URSH`

三条指令的实现就是对应的 JS 位运算，**没有额外语义**：

```js
LSH(code, pc)  { code[code[pc+3]] = code[pc+1] <<  code[pc+2]; return pc+4; }
RSH(code, pc)  { code[code[pc+3]] = code[pc+1] >>  code[pc+2]; return pc+4; }
URSH(code, pc) { code[code[pc+3]] = code[pc+1] >>> code[pc+2]; return pc+4; }
```

即`>>` 有符号、`>>>` 无符号（补零）。JS 位运算会先把操作数 `ToInt32`，所以负数右移是补零的。

**实测边界值**：

| 表达式           | 结果            | 说明                   |
| ------------- | ------------- | -------------------- |
| `(-8 >> 1)`   | `-4`          | 有符号右移，符号位保留          |
| `(-8 >>> 1)`  | `2147483644`  | 无符号右移 = `0xFFFFFFFC` |
| `(-1 >>> 28)` | `15`          | 经典 JS 有符号溢出写法        |
| `(1 << 31)`   | `-2147483648` | int32 溢出成负数          |
| `(5 >> 0)`    | `5`           | 位数超过宽度时取低 32 位       |
| `(-8 / 2)`    | `-4`          | 除法不向零取整              |
| `(-7 % 3)`    | `-1`          | 取模跟随被除数符号（不是 C 的语义）  |

> `(-7 % 3) = -1` 而不是 `2`——这是 JS 语义，从 C 迁过来最容易踩的一条。

### 4.2.2 四种调用的分工（已确认）

全部读实现验证过，这是文档里最实用的一张表：

| opcode  | 形式          | 查找方式                                                | `this` 绑定                            |
| ------- | ----------- | --------------------------------------------------- | ------------------------------------ |
| `CALL`  | `f(a)`      | **沿作用域链**查（`localObject` → `__scope` → …→ `global`） | 绑到 `global`                          |
| `CALLL` | 局部变量直接调用    | 只查 `localObject` 一层                                 | 绑到 `global`                          |
| `CALLM` | `obj.m(a)`  | 从 `code[pc+1]`（对象）取属性                               | **绑到该对象**（`method.apply(obj, args)`） |
| `CALLF` | `(expr)(a)` | 值已经在栈/槽里                                            | 绑到 `global`                          |

四者共用同一套「先看是不是 biliscript 闭包（`__entryPoint`）、是就切作用域跳转，否则 `fn.apply`」的分支。

`CALL` 的作用域链查找：

```js
let scope = this.localObject;
while (scope != null) {
    if (hasOwn(scope, name)) { fn = scope[name]; break; }
    scope = scope.__scope;      // 沿 __scope 链上溯
}
```

`CALLM` 是唯一带方法接收者的：

```js
const obj = code[pc + 1];
const method = obj[code[pc + 2]];
...
code[code[pc + 4]] = method.apply(obj, args);   // this = obj
```

**实测确认**：

```text
var o = { tag: "OBJ", who: function() { trace("this.tag=" + this.tag); } };
o.who();          → this.tag=OBJ        （CALLM，this = o）
var f = o.who; f();  → this.tag=undefined （CALL，this = global）
```


切换作用域时，三件事被压栈保存（返回地址 / 旧 this / 旧 local）：

```js
stack.push(pc + 4);                    // 返回地址
stack.push(this.thisObject);
stack.push(this.localObject);
this.thisObject = this.global;         // CALLM 则是 obj
this.localObject = { arguments: args, __scope: fn.__scope };
return fn.__entryPoint;                // 直接跳进函数体
```

### 4.2.3 变量赋值的两种语义

| opcode | 形式          | 行为                                                              |
| ------ | ----------- | --------------------------------------------------------------- |
| `SET`  | `x = v`     | **先沿作用域链找**已存在的变量，找到就写那；找不到就**隐式声明为全局** `this.global[name] = v` |
| `SETM` | `obj.p = v` | 直接写属性                                                           |

`SET` 的隐式全局声明（JS 里没有的行为）：

```js
let scope = this.localObject;
while (scope != null) {
    if (hasOwn(scope, name)) { scope[name] = ...; return pc + 4; }
    scope = scope.__scope;
}
this.global[name] = ...;      // 找不到 -> 落global
```

两者都**禁止给 `__scope` 赋值**：

```js
if (name == "__scope") throw new Error("cannot assign __scope!");
```

> 这条对写代码有实际影响：**biliscript 里不声明就赋值不会报错，会静默变成全局变量**。拼错变量名不会像JS 那样抛 `ReferenceError`，而是悄悄污染全局——老代码里这个坑很常见。

**实测确认**：

```text
undeclaredVar = 99;  trace(undeclaredVar);        → 读到=99      （不报错）
function f() { inner = 7; } f(); trace(inner);   → inner=7      （函数内也落 global）
1 == "1"   → true        （CEQ）
1 === "1"  → false       （CSEQ，类型严格）
```

### 4.3 作用域链

VM 维护三个对象引用：

```js
this.global       = {};      this.global.__scope = null;
this.localObject  = this.global;   // 当前作用域
this.thisObject   = this.global;
```

`FUNC` 指令把函数体编译成闭包，捕获定义时的 `localObject`：

```js
FUNC(code, pc) {
    const entryPoint = pc + 3;
    const scope = this.localObject;                    // 闭包捕获
    code[code[pc + 2]] = function () {
        return vm.executeFunction(this, Array.prototype.slice.call(arguments), entryPoint, scope);
    };
}
```

`ARG` 指令做参数绑定：

```js
ARG(code, pc) {
    this.localObject[code[pc + 2]] = this.localObject.arguments[code[pc + 1]];
    if (this.localObject.parameters === undefined) this.localObject.parameters = [];
    this.localObject.parameters.push(code[pc + 2]);
}
```

注意 `this.parameters` —— **函数的 `arguments` 和 `parameters` 都挂在localObject 上**，是宿主对象而非纯数组。

### 4.4 递归重入补丁

源码注释记录了一个真实的历史 bug：

```js
// Re-entrancy depth map: original VM keeps operand slots in the shared
// bytecode array, so recursion overwrites outer operands (real legacy bug).
// We snapshot/restore bytecode on re-entry; non-reentrant path is free.
this._fnDepth = new Map();
```

原版 VM 把操作数存在共享的字节码数组里，递归会覆盖外层操作数——**M8RE 通过快照/恢复绕过了这个 bug**，副作用是非递归路径零开销（真实性能优化）。

### 4.5 执行时间预算

```js
const EXEC_TIME_BUDGET_MS = 10 * 1000;
const BUDGET_CHECK_INTERVAL = 0x10000;   // 每 65536 条指令查一次
```

设计意图有注释说明：

```js
// Legacy games iterate Player.commentList during exec (long valid loops),
// so an instruction cap would false-kill them. Wall-clock budget instead.
```

**用挂钟时间而非指令数**，因为老游戏里存在合法的长时间循环。实测：

```text
loop { var x = 1; }
→ VirtualMachine [OutOfTime] : exceeded 10000ms, suspected infinite loop at pc1
```

### 4.6 错误码（Flash AVM2 风格）

| 码                  | 触发条件                            | 源码位置                               |
| ------------------ | ------------------------------- | ---------------------------------- |
| `1006`             | 调用非函数（全局 / 局部 / 表达式 / `new` 目标） | `05_vm.js:184,203,219,231,269,595` |
| `1009`             | 方法不存在 / 属性不是函数                  | `05_vm.js:241,260`                 |
| `OutOfTime`        | 超过 10s 预算                       | `05_vm.js` execute 循环              |
| `UnknownOperation` | 未知 opcode                       | `05_vm.js` execute 循环              |
| `VMSyntaxError`    | 词法/语法错误（带行号）                    | `01_scanner.js` / `04_parser.js`   |

实测样例：

```text
var o = {}; o.f();
→ 1009: method f does not exist
```

---

---

## 五、数值语义（重要的坑）

**biliscript 的数字是 float64，不是 AS3 的 int。** 实测：

```text
trace(10/3);
→ 3.3333333333333335          ← JS/AS3 Number 语义
trace(10%3);
→ 1
trace(10<<2);
→ 40
```

要拿到整数语义必须用 `int()`（`M8.int = Math.trunc(Number(v)) || 0`）或 `uint()`（`Number(v) >>> 0`）。

这一点对写游戏很要紧：分数、坐标、索引全都要自己 `int()` 包一下，否则会攒出浮点误差。

**四个容易踩的细节**（全部实测）：

| 表达式          | 结果           | 坑                                 |
| ------------ | ------------ | --------------------------------- |
| `(-7 % 3)`   | `-1`         | 取模跟随**被除数**符号，不是 C 的语义（C 会给 `2`）  |
| `(-8 / 2)`   | `-4`         | 除法不向零取整                           |
| `int(-3.7)`  | `-3`         | `Math.trunc` 是**向零**取整，不是 `floor` |
| `(-8 >>> 1)` | `2147483644` | 位运算先 `ToInt32`，`>>>` 补零不是「保持负数」   |

---

## 六、宿主 API

**语言本身没有交互能力**。所有键盘、帧循环、绘图都是宿主注入的全局对象。

### 6.1 顶层全局（`installGlobals`，22 个）

| 全局                        | 类型              | 作用                       |
| ------------------------- | --------------- | ------------------------ |
| `trace`                   | function        | 日志输出（对应 Flash `trace`）   |
| `clear`                   | function        | 清日志                      |
| `getTimer`                | function        | 毫秒计时器（`performance.now`） |
| `clearTimeout`            | function        | 清除定时器                    |
| `parseInt` / `parseFloat` | function        | 解析                       |
| `Math` / `String`         | 对象              | 标准内建                     |
| `interval(f, t, n)`       | function        | 重复调用 n 次，间隔 t            |
| `timer(f, t)`             | function        | 延时调用                     |
| `clone(o)`                | function        | 深拷贝（带循环引用处理）             |
| `foreach(o, f)`           | function        | 遍历                       |
| `Utils`                   | ScriptUtils     | 工具库                      |
| `Player`                  | ScriptPlayer    | **播放器控制**                |
| `Display`                 | ScriptDisplay   | 显示容器                     |
| `$`                       | ScriptDisplay   | `Display` 的别名            |
| `Global`                  | GlobalVariables | 全局变量存取                   |
| `$G`                      | GlobalVariables | `Global` 的别名             |
| `ScriptManager`           | ScriptManager   | 脚本生命周期管理                 |
| `Tween`                   | BetweenAS3      | 补间                       |
| `TweenEasing`             | TweenEasingLib  | 缓动函数库                    |
| `Bitmap`                  | ScriptBitmap    | BitmapData / 位图          |
| `load(lib, cb)`           | function        | 加载内置库                    |

> `load` 支持 `libBitmap`（内置）和 `libStorage`（Chrome storage 封装）。

### 6.2 Player：交互入口

| 方法                                           | 作用                            |
| -------------------------------------------- | ----------------------------- |
| `Player.play()`                              | 播放视频                          |
| `Player.pause()`                             | 暂停                            |
| `Player.seek(offset)`                        | 跳转                            |
| `Player.jump(av, page, newWindow)`           | 跳转到另一视频                       |
| **`Player.keyTrigger(func, timeout, isUp)`** | **键盘钩子**（`isUp=true` 是 keyup） |
| `Player.commentTrigger(func, timeout)`       | 互动弹幕触发                        |
| `Player.setMask(obj)`                        | 设置遮罩                          |
| `Player.createSound(name, onLoad)`           | 音频                            |
| `Player.state`                               | 播放状态                          |
| `Player.width` / `Player.height`             | 播放器尺寸                         |
| `Player.widthPercent` / `heightPercent`      | 百分比尺寸                         |
| `Player.commentList`                         | **当前弹幕列表**（老游戏常在 exec 里遍历它）   |

`keyTrigger` 实现（`11_hostapi.js:756`）：

```js
keyTrigger(func, timeout, isUp) {
    this.scriptEventManager.addKeyboardHook(func, isUp);
    ...
    self.scriptEventManager.removeKeyboardHook(func, isUp);
}
```

事件最终打到 `window` 的 `keydown` / `keyup`，被识别的键码包括 `87(W) 83(S) 65(A) 68(D)`。

### 6.3 $（Display）：元素与绘图

创建元素：

| 方法                              | 产物                         |
| ------------------------------- | -------------------------- |
| `$.createComment(text, config)` | 文本（对应弹幕）                   |
| `$.createShape(config)`         | 矢量图形                       |
| `$.createCanvas(config)`        | 画布                         |
| `$.createButton(config)`        | 按钮                         |
| `$.createTextField()`           | 文本框（配合 `createTextFormat`） |

Graphics（`08_graphics.js`，**canvas 2D 语义**）：

| 方法                                        | 作用      |
| ----------------------------------------- | ------- |
| `beginFill(color, alpha)`                 | 开始填充    |
| `endFill()`                               | 结束填充    |
| `lineStyle(thickness, color, alpha, ...)` | 设置描边    |
| `drawRect(x, y, w, h)`                    | 矩形      |
| `drawRoundRect(x, y, w, h, ew, eh)`       | 圆角矩形    |
| `drawCircle(x, y, r)`                     | 圆       |
| `drawPath(commands, data, winding)`       | 路径（多边形） |
| `clear()`                                 | 清空      |

**多边形怎么画**：`drawPath` 收SVG path 风格的命令串 + 数据数组。Phigros 那种六边形音符就走这里。

滤镜：

`createGlowFilter` / `createBlurFilter` / `createDropShadowFilter` / `createBevelFilter` / `createColorMatrixFilter` / `createConvolutionFilter` / `createDisplacementMapFilter` / `createGradientGlowFilter` / `createGradientBevelFilter`

其他工具：

`createMatrix` / `createMatrix3D` / `createColorTransform` / `createGradientBox` / `createPoint` / `createRectangle` / `createVector3D`

### 6.4 事件系统

`addEventListener(type, fn)` 支持的事件：

| 事件                  | 时机                         |
| ------------------- | -------------------------- |
| **`enterFrame`**    | 每帧（受 `frameRate` 节流），主循环入口 |
| `added` / `removed` | 元素挂载/卸载（**冒泡**）            |
| `complete`          | 动画/影片剪辑结束                  |
| `timer`             | 计时器触发                      |

`enterFrame` 由全局 Ticker 在 `14_main.js:631` 派发：

```js
self.root.dispatchEvent('enterFrame', { type: 'enterFrame', target: self.root });
```

### 6.5 ScriptManager

| 方法                                 | 作用      |
| ---------------------------------- | ------- |
| `clearEl()`                        | 清空元素层   |
| `clearTimer()`                     | 清掉所有定时器 |
| `clearTrigger()`                   | 清掉所有钩子  |
| `setFrameRate(n)`                  | 设置帧率    |
| `attachMovieClip` / `attachBitmap` | 附加剪辑/位图 |

### 6.6 GlobalVariables

```js
Global._set("key", value);
Global._get("key");          // 也有简写 Global._("key")
```

用于**跨脚本共享状态**——多弹幕分段执行的 M8 游戏靠这个传递数据。

### 6.7 AS3 兼容层

`00_ns.js` 补了几个 Flash 特有的东西：

| 补充                                      | 说明                                                           |
| --------------------------------------- | ------------------------------------------------------------ |
| `int()` / `uint()`                      | AS3 整数语义                                                     |
| `Array.prototype.sortOn(fields, flags)` | AS3 排序（`NUMERIC=16` / `DESCENDING=2` / `CASEINSENSITIVE=1`…） |
| `clone(obj)`                            | 深拷贝，**保留循环引用**，显示元素走 `__clone` 重建                            |
| `M8.colorToCss(c)`                      | uint RGB → CSS hex                                           |

`sortOn` 的 flags 常量：

```js
CASEINSENSITIVE=1  DESCENDING=2  UNIQUESORT=4
RETURNINDEXEDARRAY=8  NUMERIC=16
```

---

---

## 七、脚本执行流程

`CommentScriptFactory.exec()`（`11_hostapi.js:1067`）：

```js
script = String(script);
// 2012 老脚本的换行在现代存储里变成了字面量 "/n"，仅在全文无真实换行时恢复
if (script.indexOf('\n') < 0 && script.indexOf('\r') < 0 && script.indexOf('/n') >= 0) {
    script = script.replace(/\/n/g, '\n');
}
script = script.replace(/\r\n?/g, '\n');

const vm = new M8.VirtualMachine();
this.installGlobals(vm);          // 注入 22 个全局
const s = new M8.Scanner(script);
const p = new M8.Parser(s);
vm.rewind();
vm.setByteCode(p.parse(vm));// 编译成字节码
const ret = vm.execute();             // 执行
if (M8.Graphics && M8.Graphics.flushAll) M8.Graphics.flushAll();
```

注释里两个值得注意的点：

1. **mode 8 文本不做任何规范化**（对比 mode < 7 才走 `text_string`）——源码注释、换行、`split("\n")` 全部按原样生效
2. **exec 结束时同步 flush Graphics** ——因为 Graphics 正常是下一个 Ticker tick 才绘制，那个一帧间隔在「分阶段脚本重建背景」时会表现成黑闪

### 调度时机

`14_main.js` 按 `progress / 1000`（毫秒转秒）排序后顺序触发：

```js
while (this._m8Ptr < arr.length && arr[this._m8Ptr].progress / 1000 <= t) {
    // fire M8 script
}
log('fire M8 script id=' + item.id + ' @' + (item.progress / 1000).toFixed(1) + 's (' + item.content.length + ' chars)');
```

源码注释专门处理了 `stime=0` 的边界（否则二分查找会永远跳过游戏脚本）：

```js
// and bsearch would skip stime=0 game scripts forever.
```

---

## 八、兼容性现状

README 自己写得很直接：

> **This emulator is early-stage and its compatibility is currently NOT good.**  
> Treat it as a working prototype, not a finished preservation tool.

已知缺口：

| 问题                                | 状态                   |
| --------------------------------- | -------------------- |
| mode 7 高级弹幕 3D 渲染                 | 能跑，非像素级精确（源码标`TODO`） |
| Flash 设备字体度量（GDI grid-fitting）    | 近似                   |
| 部分 Flash 滤镜（blur / advanced glow） | 近似或缺失                |
| 依赖播放器「黑科技」或外部加载器的作品               | 已死                   |

调试开关：

| localStorage       | 效果                 |
| ------------------ | ------------------ |
| `m8re_debug = '0'` | 静默引擎日志（默认 verbose） |
| `m8re_badge = '1'` | 显示页面状态徽章           |

---

## 九、排查对照表

写 biliscript 遇到「不动了 / 不生效」时，按症状反查负责的 opcode：

| 症状         | 看这几条opcode                                                       |
| ---------- | ---------------------------------------------------------------- |
| 死循环        | `OutOfTime` + `JMP` 构成的回跳                                        |
| 函数不执行      | `FUNC`（定义）、`CALL`（沿作用域链）/ `CALLL`（局部）/ `CALLM`（方法）/ `CALLF`（表达式） |
| 变量读不到      | `GETL` / `GET` / `GETM` / `GETMV`（作用域查找失败）                       |
| 属性赋值不生效    | `SET`（变量，沿链找）/ `SETM`（属性，直接写）                                    |
| `this` 是错的 | `CALLM` 之外的所有调用都把 `this` 绑到 `global`                             |
| 协程不推进      | `COR`（创建）、`ARG`（传参）、`SPD`（`yield;` / `suspend;` 编译成的停机指令）        |
| 变量名拼错不报错   | `SET` 找不到就落 `global`——**静默全局污染**，不是 `ReferenceError`             |
| 数字运算出现小数   | 无对应 opcode，是语言层语义：数字是 float64，要整数得自己套 `int()`                    |