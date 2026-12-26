# Tess.Json 示例项目

基于 Tess.Json L2 插件（`plugin::tess_json`）的独立示例项目，拥有独立的 `tess.toml` 清单与单入口源码 `src/main.tess`（子命令切换案例）：

| 子命令 | 说明 |
| --- | --- |
| `info` | 打印包元数据（包名 / 版本 / 平台）与深度、缩进上限 |
| `validate <json>` | 校验 JSON 文档并打印结果（错误时输出带定位的 `syntax error:` 信息） |
| `minify <json>` | 紧凑输出 |
| `pretty <json> [indent]` | 美化输出（`indent` 允许 0..8，默认 2） |
| `canonical <json>` | 规范化输出（对象键递归排序） |
| `get <json> <pointer>` | 按 JSON Pointer 输出紧凑值 |
| `get-int <json> <pointer>` | 按 JSON Pointer 取整数 |
| `get-string <json> <pointer>` | 按 JSON Pointer 取字符串 |
| `get-bool <json> <pointer>` | 按 JSON Pointer 取布尔值 |
| `keys <json> <pointer>` | 输出指定对象处的键列表（JSON 字符串数组） |
| `set <json> <pointer> <value>` | 按 JSON Pointer 设置值（`value` 必须是合法 JSON；`-` 追加数组） |
| `remove <json> <pointer>` | 按 JSON Pointer 删除值（不允许删除根） |
| `escape <text>` | 转义为 JSON 字符串内容（不加引号） |
| `unescape <text>` | 反转义 JSON 字符串内容 |
| `demo` | 依次运行全部自检 |

## 项目结构

```text
examples/
  tess.toml                 独立项目清单（[package]/[build]/[plugins.tess_json]）
  build.ps1                 构建脚本：校验清单引用的 .tlb 后编译为独立可执行文件
  src/main.tess             单入口示例宿主（子命令切换）
  README.md                 本说明
  libs/tess.json.0.1.1.tlb  插件专用库（按宿主平台构建；不纳入 Git，需先生成）
  dist/                     构建产物目录（不纳入 Git）
```

## 准备 `.tlb`

`tess.toml` 中 `[plugins.tess_json]` 引用 `libs/tess.json.0.1.1.tlb`（tessc 要求 `tlb` 路径相对清单目录且不得含 `..`）。
在仓库根目录执行打包脚本，将产物直接输出到 `examples/libs`：

```powershell
# Windows 宿主（win-x64 目标）
powershell -File build.ps1 -OutputDir examples/libs

# POSIX 目标（需在 Linux x86-64 宿主上执行与运行）
pwsh -File build.ps1 -Platform posix -OutputDir examples/libs
```

> 也可以直接把仓库根目录 `dist/tess.json.0.1.1.tlb` 复制到 `examples/libs/`（须与宿主平台一致）。

## 构建可执行文件

```powershell
# 默认输出到 examples/dist/tess_json_examples.exe（非 Windows 宿主无 .exe 后缀）
powershell -File examples/build.ps1

# 自定义输出目录（相对 examples/ 或绝对路径）
powershell -File examples/build.ps1 -OutputDir dist
```

失败即报错：`tessc` 缺失、清单/源码/`.tlb` 缺失、构建非零退出或未产出可执行文件均直接退出。

## 运行示例

在 `examples` 目录下执行（`tessc` 自动读取同目录 `tess.toml`）：

```bash
tessc run src/main.tess -- info
tessc run src/main.tess -- validate '{"a":1}'
tessc run src/main.tess -- minify '{ "b": 1, "a": [true, null] }'
tessc run src/main.tess -- pretty '{ "b": 1, "a": [true, null] }' 2
tessc run src/main.tess -- canonical '{ "b": 1, "a": [true, null] }'
tessc run src/main.tess -- get '{"a":{"b":[10,20]}}' /a/b/1
tessc run src/main.tess -- get-int '{"count":42}' /count
tessc run src/main.tess -- get-string '{"name":"tess"}' /name
tessc run src/main.tess -- get-bool '{"flag":true}' /flag
tessc run src/main.tess -- keys '{"a":1,"b":2}' ''
tessc run src/main.tess -- set '{"a":1}' /b 'true'
tessc run src/main.tess -- set '{"tags":["a"]}' /tags/- '"b"'
tessc run src/main.tess -- remove '{"a":1,"b":2}' /a
tessc run src/main.tess -- escape 'line\nquote "'
tessc run src/main.tess -- unescape 'line\nquote \"'
tessc run src/main.tess -- demo
```

`demo` 预期输出（固定输出，除包元数据外与机器无关）：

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

## 静态检查与格式化

```bash
# 在 examples 目录下
tessc fmt --check src/main.tess
tessc check src/main.tess
```
