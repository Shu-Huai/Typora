# uv 核心概念

uv 项目管理涉及依赖声明、锁文件和虚拟环境。声明记录项目需求，锁文件保存解析结果，环境存放实际安装的包。

## 三层结构

### 各自的责任

声明文件写意图，锁文件写结论，环境写结果。

| 层 | 文件 | 谁产生 | 是否提交 | 回答什么问题 |
| --- | --- | --- | --- | --- |
| 声明 | `pyproject.toml` | 人 | 是 | 我需要什么 |
| 锁 | `uv.lock` | uv | 是 | 满足这些需求的精确版本组合 |
| 环境 | `.venv/` | uv | 否 | 这台机器上实际装了什么 |

分清楚这三层，「该改哪个文件」就不再是问题。想加库改声明，想换版本改声明后重新锁，环境坏了删掉重建。

### 单向的依赖方向

```text
pyproject.toml  ──求解──▶  uv.lock  ──安装──▶  .venv
```

反过来不成立。环境里装了声明里没有的包，下次 `uv sync` 会把它删掉。锁里有而声明里没有的条目，只可能是传递依赖。

### 两个高频疑问

「为什么不提交 `.venv`」，因为它可以从锁完整重建，提交它只是把几十万个文件塞进版本库。

「为什么锁里版本和装的不一样」，因为锁是通用解，涵盖多个平台与 Python 版本，装到当前机器时只取匹配的那部分。

## 声明文件

### 四个区块

`pyproject.toml` 的 Python 生态标准，uv 只用其中几块。

![TOML：声明与锁共用的格式](Z:/Public/images/logo-toml.svg)

```toml
[project]
name = "myapp"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = ["httpx>=0.27", "rich"]

[dependency-groups]
dev = ["pytest>=8", "ruff"]

[tool.uv]
default-groups = ["dev"]

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"
```

`[project]` 是 PEP 621 的标准元数据，别的构建工具也读。`[dependency-groups]` 是 PEP 735 的依赖组，取代了以前散落在 `[tool.uv]` 里的写法。`[tool.uv]` 放 uv 专属设置。`[build-system]` 只在打包时需要。

### 约束怎么写

依赖字符串遵循 PEP 508，可以带环境条件。

```toml
dependencies = [
    "httpx>=0.27,<1",
    "colorama; sys_platform == 'win32'",
    "torch==2.5.1",
]
```

环境条件写在分号之后，用的是 marker 表达式。这种写法让一份声明同时适配多平台，不需要为 Windows 单独维护一份列表。

### requires-python

它是整份解析的硬边界，不是建议。写 `>=3.11` 意味着 uv 只会选那些支持 3.11 及以上版本的版本，遇到只在 3.10 上可用的包直接报错。

在库项目里写宽一点（`>=3.9`）能扩大用户范围；在应用项目里写窄一点能省掉兼容负担。这个决定的影响远大于想象，改它等于重新解析一次。

### 版本约束语法

| 写法 | 含义 | 建议 |
| --- | --- | --- |
| `==1.2.3` | 精确 | 只在有明确理由时用 |
| `>=1.2` | 下界 | 库项目常用 |
| `~=1.4.2` | 兼容版本，等价 `>=1.4.2,<1.5` | 需要跟随补丁时用 |
| `>=1,<2` | 区间 | 最明确 |
| `*` | 任意 | 几乎不该出现在声明里 |

## 锁文件

### 它记了什么

`uv.lock` 是 TOML，可读但不该手改。结构在[[uv 原理与数据结构]]里有完整说明，这里只记骨架。

```toml
version = 1
revision = 3
requires-python = ">=3.11"

[[package]]
name = "httpx"
version = "0.27.2"
source = { registry = "https://pypi.org/simple" }
dependencies = [...]
```

### 三个字段

`version` 是格式主版本，破坏性变更才升；`revision` 是同版本内的修订，比如新增字段；`requires-python` 与声明同步，锁过期时会被检测到。

格式升级通常由新版 uv 在 `uv lock` 时自动完成。团队里有人用旧版 uv 时，会看到「锁版本不受支持」，处理办法是统一版本或临时用 `--frozen` 跳过检查。

### 冲突怎么合

同一个包在不同平台需要不同版本时，锁里会出现多条同名条目，各自带 marker。

```toml
[[package]]
name = "numpy"
version = "1.26.4"
marker = "python_version < '3.13'"

[[package]]
name = "numpy"
version = "2.1.3"
marker = "python_version >= '3.13'"
```

这不是冗余，是通用解析的必然结果。装到具体机器上时只会用到其中一条。

### 什么时候会变

改声明、改索引、改 `requires-python`、升级 uv 本身（解析器行为变化）、`uv lock --upgrade`。除此之外不该变。如果它在你没做任何事时变脏，先查有没有别的工具在写它。

## 环境

### .venv

虚拟环境就是解释器的一份拷贝加上包目录，uv 默认建在项目根的 `.venv`。它是可以随时删除的派生物，删掉后 `uv sync` 能在缓存命中的情况下几秒内重建。

环境里有一个标记文件记录它是 uv 建的，这决定了 uv 是否会去管理它。手工建的 `.venv` 若没有这个标记，uv 会拒绝覆盖，只提示。

### .python-version

```
3.12
```

内容可以是一个版本号，也可以是 `cpython-3.12` 这种带实现前缀的形式。它被 `uv python pin` 读写，被 `uv run`、`uv sync` 用来选解释器。

它进不进版本库取决于团队。进了能保证所有人用同一版本；不进则允许每人用自己机器上合适的版本，只要满足 `requires-python`。

### 环境不是事实来源

这条最容易被违反。「我这能跑」如果指的是这个 `.venv` 能跑，那它不构成证据。证据是：从声明与锁出发，在干净目录里 `uv sync` 之后能跑。

判断当前环境是否偏离声明，用 `uv sync --locked`，它不修任何东西，只告诉你锁是否对得上。

## 依赖

### 四种来源

```toml
[tool.uv.sources]
# ① 注册表（默认，无需声明）
# ② Git
mylib = { git = "https://github.com/org/mylib", tag = "v1.2.0" }
# ③ 本地路径，可编辑
mylib = { path = "../mylib", editable = true }
# ④ 直接 URL
mylib = { url = "https://example.com/mylib-1.2.0-py3-none-any.whl" }
```

优先级高于 `dependencies` 里写的版本约束。声明里仍要写包名，`[tool.uv.sources]` 只负责改写来源。

### Git 与路径的细节

Git 依赖必须钉到不可变的东西上：`tag`、`branch` 加 `rev`，或者 commit hash。钉 `branch` 不钉 `rev` 时，锁里会记下解析当时的 hash，之后不会自动跟随分支移动，除非显式 `uv lock --upgrade-package`。

路径依赖的重建判定看元数据文件的修改时间，不看源码。可编辑安装除外，它直接链接到源码目录，改代码立即生效。

### 依赖组与 extras

两组概念容易混。依赖组是「开发时我要什么」，不随包发布；extras 是「使用者可选装什么」，随包发布。

```toml
[project.optional-dependencies]
gpu = ["torch"]

[dependency-groups]
dev = ["pytest"]
```

装组用 `--group dev`，装 extra 用 `--extra gpu`。装自己的项目时 `--all-extras` 会把所有 extra 装上，`--all-groups` 处理组。

### marker

marker 是环境条件的布尔表达式，用在依赖字符串、锁条目和 `[tool.uv]` 的配置里。

| 变量 | 示例值 |
| --- | --- |
| `sys_platform` | `win32`、`linux`、`darwin` |
| `platform_machine` | `AMD64`、`arm64` |
| `python_version` | `3.12` |
| `os_name` | `nt`、`posix` |
| `implementation_name` | `cpython` |

写错 marker 的典型表现是「在这个平台上装了个不该装的包」，或者反过来「该装的没装」。排查时 `uv tree` 会显示每条依赖的 marker。
