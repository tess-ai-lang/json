# Tess.Json — Tess 语言 JSON 支持插件

以 **L2 插件包**（`tess.json` `.tlb`）形式发布的 Tess 语言 JSON 库，参考 [Tess.Http](../http) 与 [Tess.Thread](../thread) 的工程结构（清单 / 分层源码 / 构建脚本 / 测试 / 示例 / 文档），纯 Tess 自研 RFC 8259 解析器与序列化器，提供无状态文本 API 与 RFC 6901 JSON Pointer 支持：

- **校验与错误定位**：`json_is_valid` / `json_validate`，语法错误带 `line L column C (byte N)` 定位；嵌套深度上限 128
- **类型查询**：根类型与任意 Pointer 处的类型（`null` / `boolean` / `number` / `string` / `array` / `object`）
- **格式化**：紧凑（`json_minify`）、美化（`json_pretty`，缩进 0..8）、规范化（`json_canonical`，对象键递归字节序排序）
- **JSON Pointer 查询**：RFC 6901 路径（`~0` → `~`、`~1` → `/`），原始值、字符串、整数、数字源文本、布尔、null、数组长度、对象长度、对象键列表与键存在判断
- **JSON Pointer 修改**：`json_pointer_set`（对象替换/新增、数组下标替换/追加、`-` 追加、根替换）与 `json_pointer_remove`（对象成员 / 数组元素 / 根禁止删除）
- **字符串转义工具**：`json_escape` / `json_unescape` / `json_quote` / `json_unquote`（含 `\uXXXX` 代理对）
- **统一错误处理**：错误消息带类别前缀（`syntax error:` / `invalid argument:` / `not found:` / `type mismatch:` / `depth exceeded:`），提供 `is_syntax_error` 等判定函数
- **自包含**：不依赖 `std::json` 不透明节点（规避其泄漏安全保留边界），无外部 `.tlb` 依赖，无平台系统调用

## 设计边界与已知限制

1. **无状态文本 API**：所有函数以 JSON 文本为输入/输出，不维护句柄或全局状态；每次调用都会完整解析文档（大文档高频查询场景请由宿主自行缓存结果）。
2. **数字保留源文本**：AST 中数字存储原始 token 文本（`1e2`、`-0`、`1.0` 原样保留，重序列化可精确还原）；`json_pointer_get_int` 仅接受可解析为 64 位有符号整数的形式（不支持小数、指数与溢出值，返回 `type mismatch:`）；其它数字请用 `json_pointer_get_number` 取源文本自行转换。
3. **对象成员顺序与重复键**：对象按成员列表保存，保持源顺序并允许重复键；查找、`json_pointer_set` 替换与 `json_pointer_remove` 删除均作用于**首个匹配成员**（重复键的其余成员保留）；`json_pointer_object_len` 按源条目计数，`json_pointer_object_keys` 保留重复键。`json_canonical` 对键做稳定排序（重复键相对顺序不变）。
4. **数组索引**：RFC 6901 语义，十进制无前导零（`0` 或 `[1-9][0-9]*`）；非法形式（如 `01`、`abc`）返回 `invalid argument:`；越界返回 `not found:`；`-` 仅用于 `json_pointer_set` 指向数组末尾追加位置，查询/存在性/删除中视为缺失。
5. **深度限制**：解析与深度检查上限为 `max_depth()` = 128（根值深度 0，每进入一层数组/对象 +1）；超限返回 `depth exceeded:`。
6. **缩进限制**：`json_pretty` 的 `indent` 允许 `0..max_indent()`（0 表示仅换行不缩进，8 为最大每层空格数），越界返回 `invalid argument:`；空数组/空对象保持 `[]`/`{}`。
7. **转义与编码**：`json_escape` 转义 `"`、`\` 与控制字符（`\b \f \n \r \t` 或 `\u00xx`），其它 UTF-8 字节原样保留；`json_unescape` 拒绝非法转义、孤立代理与未转义控制字符（`invalid argument:`）。解析器保留字符串内原始 UTF-8 字节，并把 `\uXXXX`（含代理对）解码为 UTF-8。
8. **无平台后端**：JSON 逻辑无系统调用，不需要 `win.tess` / `posix.tess`；`package_platform()` 的差异仅体现在构建时替换的平台字面量（`win-x64` / `posix-x64`）。

## 与 Tess.Http / Tess.Thread 的关系

- 工程结构（`VERSION` / `tess.toml` / `build.ps1` / `src/json/` / `tests/` / `examples/` / `README.md`）与 **Tess.Http**、**Tess.Thread** 保持一致。
- 源码分层遵循 `doc/Tess项目规范.md`：纯逻辑层（`json.tess`）← 解析/序列化层（`parser.tess` / `serializer.tess`）← 封装层（`access.tess`）← 根导出层（`tess.json.tess`），依赖单向无环。
- 与 http / thread 不同，本库**没有外部 `.tlb` 插件依赖**，也不需要平台后端；产物 `tess.json.<version>.tlb` 直接自包含。

## 目录结构

```text
VERSION                       版本号（0.1.1）
tess.toml                     仓库根 L2 插件清单（[package]/[lib]/[lib.exports]/[build]/[plugins.tess_json]）
build.ps1                     打包脚本：win 直接构建 / posix 暂存替换平台字面量后构建（逐步打印命令）
src/json/
  tess.json.tess              插件根模块与扁平导出层（[lib] root 与 .tlb 入口，含版本/平台字面量，35 个导出）
  json.tess                   纯逻辑层（AST、常量、错误消息与判定、行列定位、UTF-8/转义工具，无 extern）
  parser.tess                 RFC 8259 解析器（字符串转义/代理对、数字语法、深度限制、尾随检测与定位错误）
  serializer.tess             序列化（紧凑 / 美化 / 规范化稳定键排序）
  access.tess                 封装 API（校验、类型、格式化、JSON Pointer 解析/查询/设置/删除、转义）
dist/
  tess.json.0.1.1.tlb         插件专用库（不纳入 Git）
tests/
  json_logic_test.tess        纯逻辑层单元测试（tessc test，直接导入源码）
  json_backend_test.tess      封装层实测（tessc test，导入 access.tess，覆盖全部公开 API 与错误类别）
  json_plugin_smoke.tess      插件导出层冒烟校验程序（tessc run，覆盖全部 35 个导出）
examples/
  tess.toml                   独立示例项目清单（[plugins.tess_json] 引用 libs/tess.json.0.1.1.tlb）
  build.ps1                   示例构建脚本
  src/main.tess               单入口示例宿主（info/validate/minify/pretty/canonical/get/get-int/get-string/get-bool/keys/set/remove/escape/unescape/demo）
  README.md                   示例运行说明
  libs/tess.json.0.1.1.tlb    插件专用库副本（build.ps1 -OutputDir examples/libs 产出，不纳入 Git）
```

## 构建 `.tlb`

Windows 宿主（win-x64）：

```powershell
powershell -File build.ps1
```

参数：

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `-SourceDir` | `src/json` | 插件源码目录 |
| `-OutputDir` | `dist` | 产物输出目录（相对仓库根） |
| `-Platform` | 宿主平台 | `win`（win-x64）或 `posix`（posix-x64）；posix 在暂存目录替换 `package_platform` 字面量后构建 |

产物：`dist/tess.json.<version>.tlb`，归档内 `tlb.json` 的 `alias = "tess_json"`、`target` 与所选平台一致。

POSIX 目标同样在暂存目录构建（无需平台后端源码）：

```powershell
pwsh -File build.ps1 -Platform posix
```

## 宿主接入

宿主项目 `tess.toml`：

```toml
[package]
name = "my_app"
version = "0.1.0"

[build]
plugin-mode = "static"

[plugins.tess_json]
tlb = "libs/tess.json.0.1.1.tlb"   # 相对清单目录，不得含 ..
```

宿主源码：

```tess
import plugin::tess_json;

fn main() -> Result<Unit, Error> {
    let doc = "{\"name\":\"tess\",\"count\":42,\"tags\":[\"a\",\"b\"]}";
    let p_name = "/name";
    let p_count = "/count";
    let p_append = "/tags/-";
    let item = "\"c\"";

    let valid = tess_json::json_validate(&doc)?;
    print(format("valid: {}\n", valid));
    let name = tess_json::json_pointer_get_string(&doc, &p_name)?;
    let count = tess_json::json_pointer_get_int(&doc, &p_count)?;
    print(format("name={} count={}\n", name, count));
    let updated = tess_json::json_pointer_set(&doc, &p_append, &item)?;
    print(format("{}\n", updated));
    return ok(());
}
```

> 宿主侧每次插件调用均返回 `Result<T, Error>`（ABI 状态码包装），可用 `?` 取值；`&T` 借用只能用于函数参数，字面量需先绑定到局部变量再取 `&`。

## 测试与示例

```bash
# 纯逻辑层单元测试（无需构建 tlb）
tessc test tests/json_logic_test.tess

# 封装层实测（无需构建 tlb）
tessc test tests/json_backend_test.tess

# 构建插件 tlb 后运行导出层冒烟校验（仓库根目录）
tessc run tests/json_plugin_smoke.tess

# 构建并运行示例
powershell -File build.ps1 -OutputDir examples/libs
powershell -File examples/build.ps1
examples\dist\tess_json_examples.exe demo
```

示例子命令：`info`、`validate <json>`、`minify <json>`、`pretty <json> [indent]`、`canonical <json>`、`get <json> <pointer>`、`get-int`、`get-string`、`get-bool`、`keys`、`set <json> <pointer> <value>`、`remove <json> <pointer>`、`escape <text>`、`unescape <text>`、`demo`。

`demo` 预期输出（节选）：

```text
package   : tess.json 0.1.1
platform  : win-x64
max depth : 128
max indent: 8
validate: true
minify: {"b":1,"a":[true,null]}
pretty:
{
  "b": 1,
  "a": [
    true,
    null
  ]
}
canonical: {"a":[true,null],"b":1}
get /name: "tess"
get_string /name: tess
get_int /count: 42
get_string /tags/1: b
keys: ["name","count","tags"]
set /count 43: {"name":"tess","count":43,"tags":["a","b"]}
append /tags/- c: {"name":"tess","count":42,"tags":["a","b","c"]}
remove /count: {"name":"tess","tags":["a","b"]}
escape: line\nquote \"
unescape matches: true
json: ok
demo: ok
```

## 插件导出 API（`plugin::tess_json`）

宿主侧所有函数调用均返回 `Result<T, Error>`（下文以插件实现签名列出返回值）。

### 元数据与错误判定

| 函数 | 返回 | 说明 |
| --- | --- | --- |
| `package_name()` / `package_version()` / `package_platform()` | `String` | 包名 `tess.json`、版本、目标平台（`win-x64`/`posix-x64`） |
| `max_depth()` / `max_indent()` | `Int` | 最大嵌套深度 128 / 最大缩进宽度 8 |
| `is_error_kind(message, kind)` | `Bool` | 错误消息是否属于指定类别前缀（`{kind}: ` 边界匹配） |
| `is_syntax_error(message)` | `Bool` | 是否为 JSON 语法错误（含行列与字节定位） |
| `is_invalid_argument(message)` | `Bool` | 是否为参数非法（Pointer 语法、数组下标、缩进范围、转义输入等） |
| `is_not_found(message)` | `Bool` | 是否为路径或键不存在 |
| `is_type_mismatch(message)` | `Bool` | 是否为 JSON 类型不匹配 |
| `is_depth_exceeded(message)` | `Bool` | 是否为嵌套深度超限 |

### 校验、类型与格式化

| 函数 | 返回 | 说明 |
| --- | --- | --- |
| `json_is_valid(text)` | `Bool` | 是否为合法 JSON 文档（不暴露错误详情） |
| `json_validate(text)` | `Result<Bool, Error>` | 校验文档：合法 `true`，非法返回带定位的 `syntax error:` / `depth exceeded:` |
| `json_type(text)` | `Result<String, Error>` | 根值类型名：`null`/`boolean`/`number`/`string`/`array`/`object` |
| `json_pointer_type(text, pointer)` | `Result<String, Error>` | 指定 Pointer 处值的类型名 |
| `json_pointer_exists(text, pointer)` | `Result<Bool, Error>` | Pointer 指向的值是否存在（缺失返回 `false`，不报 `not found:`） |
| `json_minify(text)` | `Result<String, Error>` | 紧凑输出（去空白，对象保持源顺序，数字保留源文本） |
| `json_pretty(text, indent_size)` | `Result<String, Error>` | 美化输出（`indent_size` 允许 0..8，越界 `invalid argument:`） |
| `json_canonical(text)` | `Result<String, Error>` | 规范化输出（对象键递归字节序稳定排序，紧凑） |

### JSON Pointer 取值

Pointer 约定：空串 `""` 表示整份文档；否则以 `/` 起始，`~1` 解码为 `/`，`~0` 解码为 `~`（单次扫描，`~01` → `~1`）；对象按首个匹配键；数组索引为无前导零的十进制数。

| 函数 | 返回 | 说明 |
| --- | --- | --- |
| `json_pointer_get(text, pointer)` | `Result<String, Error>` | 取 Pointer 处的值并紧凑序列化（根指针返回整份文档） |
| `json_pointer_get_string(text, pointer)` | `Result<String, Error>` | 取字符串值；类型不符 `type mismatch:` |
| `json_pointer_get_int(text, pointer)` | `Result<Int, Error>` | 取整数值（仅接受可解析为 64 位整数的形式，如 `42`、`-0`；小数/指数/溢出报 `type mismatch:`） |
| `json_pointer_get_number(text, pointer)` | `Result<String, Error>` | 取数字源文本（如 `1.5`、`1e2`、`-0`、`1.0` 原样返回） |
| `json_pointer_get_bool(text, pointer)` | `Result<Bool, Error>` | 取布尔值 |
| `json_pointer_is_null(text, pointer)` | `Result<Bool, Error>` | 该值是否为 `null`（其它类型返回 `false`，路径缺失仍报错） |
| `json_pointer_array_len(text, pointer)` | `Result<Int, Error>` | 数组长度 |
| `json_pointer_object_len(text, pointer)` | `Result<Int, Error>` | 对象成员数量（按源条目计数，含重复键） |
| `json_pointer_object_keys(text, pointer)` | `Result<String, Error>` | 对象键列表（JSON 字符串数组文本，保持源顺序，含重复键） |
| `json_pointer_object_has(text, pointer, key)` | `Result<Bool, Error>` | 对象是否包含指定键（精确匹配） |

### JSON Pointer 修改

| 函数 | 返回 | 说明 |
| --- | --- | --- |
| `json_pointer_set(text, pointer, value_text)` | `Result<String, Error>` | 设置 Value：对象成员存在则替换首个匹配、缺失且为末级则末尾新增；数组下标 `< 长度` 替换、`== 长度` 且为末级时追加、`-` 且为末级时追加；根指针 `""` 替换整份文档；`value_text` 必须是合法 JSON；返回紧凑文本 |
| `json_pointer_remove(text, pointer)` | `Result<String, Error>` | 删除 Pointer 处的值：不允许删除根（`invalid argument:`）；对象删除首个匹配成员；数组元素删除后左移；缺失/越界返回 `not found:`；返回紧凑文本 |

### 字符串转义工具

| 函数 | 返回 | 说明 |
| --- | --- | --- |
| `json_escape(text)` | `String` | 转义字符串内容（不加两侧引号；控制字符转义，UTF-8 原样保留） |
| `json_unescape(text)` | `Result<String, Error>` | 反转义 JSON 字符串内容（支持 `\uXXXX` 与代理对；非法转义/孤立代理/未转义控制字符报 `invalid argument:`） |
| `json_quote(text)` | `String` | 加双引号并转义 |
| `json_unquote(text)` | `Result<String, Error>` | 去掉两侧引号并反转义（输入必须是引号包裹的字符串） |

## 平台与语义说明

- **错误消息**：统一 `{kind}: {detail}` 前缀；语法错误细化为 `syntax error: <reason> at line L column C (byte N)`，深度错误为 `depth exceeded: nesting deeper than 128 at line L column C (byte N)`。
- **数字**：保留源 token 文本，不做浮点归一化；`-0`、`1e2`、`1.0` 经紧凑/美化/规范化输出后保持不变。
- **对象与数组**：对象保持成员顺序与重复键；数组按源顺序；空容器输出 `[]`/`{}`。
- **验证程度**：纯逻辑、封装层与插件导出层已在 Windows 11 x64（`tessc 0.6.16`）完成构建、单测、冒烟与示例端到端验证；`-Platform posix` 在本机完成编译校验（构建产物仅平台字面量不同，无平台相关源码分支），尚未在 Linux 宿主实机运行。
- **内存边界**：AST 为普通值语义枚举/数组，不依赖 `std::json` 节点；字符串构造不再逐字符/逐段 `+` 累加——转义/反转义、JSON 字符串解析、三种序列化输出与 JSON Pointer 解码均改为「分段 `byte_slice` + `[String]` 部件收集 + 均衡拼接（`join_parts`）」，无转义路径直接原样返回（零分配），有转义路径复制量为 O(n log k)，避免与字符串长度平方相关的分配放大。宿主与构建工具链建议使用 `tessc >= 0.6.16`（该版本修复了 String 的 `+`/`format` 中间结果不回收问题）；长循环高频解析仍建议避免长期持有大量解析结果。
