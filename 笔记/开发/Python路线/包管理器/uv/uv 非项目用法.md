# uv 非项目用法

一次性脚本、独立命令行工具和已有 requirements.txt 的项目，可以使用 uv 的脚本、工具或 pip 兼容命令，无须先建立完整的项目配置。

## pip 兼容层

### 为什么不直接支持 requirements.txt

维护兼容层，是为了让老工作流零成本迁移。`uv pip` 系列接受与 pip 同名同义的参数，行为也贴近 pip：结果作用于当前环境，不读 `pyproject.toml`，不生成锁文件。

代价是这个子命令有意不参与项目模式的语义。混用会看到「明明加到 requirements 里了却没装」这种事，因为 pip 兼容层压根不看依赖声明。

### 命令对照

| pip | uv |
| --- | --- |
| `pip install flask` | `uv pip install flask` |
| `pip install -r requirements.txt` | `uv pip install -r requirements.txt` |
| `pip install -e .` | `uv pip install -e .` |
| `pip uninstall flask` | `uv pip uninstall flask` |
| `pip list` | `uv pip list` |
| `pip freeze` | `uv pip freeze` |
| `pip show flask` | `uv pip show flask` |
| `pip check` | `uv pip check` |
| `pip download flask -d ./wheels` | `uv pip download flask -d ./wheels` |

功能是齐的，速度差一个量级。

### requirements.txt 的三种处理

按你的长期意图选，别按当天的方便选。

```powershell
# ① 只是要装：直接装进当前环境
uv venv
uv pip install -r requirements.txt

# ② 从此走项目模式：转成 pyproject 并生成锁
uv init --bare          # 保留现有目录结构
uv add -r requirements.txt
uv lock

# ③ 临时兼容：不生成锁，只编译出一份带哈希的清单
uv pip compile requirements.in -o requirements.txt --generate-hashes
```

第二种是推荐路径。转过去之后 `uv.lock` 接管版本固定，`requirements.txt` 可以留着给还没迁移的部署脚本用。

### 与 pip 的差异

不会被兼容的只有一处：uv 不做隐式的源码构建回退之外的猜测。缺 wheel 时构建需要 `-C` 之外的构建依赖，uv 会明确要求你声明，而不是像 pip 那样在构建失败时才暴露。

## 脚本模式

### 单文件依赖

PEP 723 允许把依赖写进脚本头部的注释块，uv 直接认。这让「一个文件就是全部」这件事成立。

```python
# /// script
# requires-python = ">=3.11"
# dependencies = ["httpx", "rich"]
# ///
import httpx
from rich import print

print(httpx.get("https://pypi.org/pypi/uv/json").json()["info"]["version"])
```

`uv run script.py` 会自动建一个临时环境装上 `httpx` 和 `rich`，跑完不污染任何东西。第一次执行下载依赖，之后命中缓存。

### 锁定与运行

```powershell
uv add --script script.py rich      # 加依赖，直接写回脚本头
uv lock --script script.py          # 生成 script.py.lock
uv run --script script.py           # 按锁运行
uv run --no-project script.py       # 无视外层项目的环境
```

锁文件与脚本同名，`.py.lock` 后缀。提交进版本库，下次任何人跑同一份脚本都是同一组版本。

### 带 GUI 的脚本

这条路径最实用的地方是让「发一个脚本给同事」变得可用。官方给过一个例子：一个 Tk 脚本，头部写着 `dependencies = ["tkinter"]`，双击或 `uv run` 即可运行，不需要对方先装 Python 包。

![脚本头部声明的依赖，由 uv 自动准备](Z:/Public/images/uv-script-gui.png)

同一份脚本换成 PyQt，只改头部一行依赖。

![换成 PyQt 也是一个文件](Z:/Public/images/uv-script-gui-pyqt.png)

### 与工具模式的区别

脚本模式复用文件本身作为载体，工具模式则从包里暴露一个全局命令。判断标准很简单：这东西要给别人当命令用，就做工具；只在当前目录跑，就留在脚本。

## 工具模式

### 安装与运行

`uv tool install` 把命令行工具装进独立环境，再把它的可执行文件链接到 `~/.local/bin`。`uvx` 是它的免安装版本，等价于 `uv tool run`。

```powershell
uv tool install ruff
uvx ruff check .
uvx --from httpie http --version    # 包名与命令名不同时显式指定
```

### 版本隔离

不同工具各有各的环境，互不干扰。这解决了 pip 时代最常见的困境：两个工具依赖同一个库的不同大版本，装在一起必然坏一个。

```powershell
uv tool list
uv tool upgrade ruff
uv tool uninstall pdm
uv tool uninstall --all
```

### 与 pipx 的差异

概念上就是 pipx，速度快、无需额外安装，且 `uvx` 可以临时指定 Python 版本：`uvx --python 3.12 ruff`。

一个细节差异值得知道：pipx 的环境在 `~/.local/pipx`，uv 的在 `~/.local/share/uv/tools`，迁移时旧环境不会被自动接管，需要重装。

## 解释器管理

### 列表与安装

uv 能自己下载、管理 Python 解释器，来源是 python-build-standalone。

```powershell
uv python list                 # 已安装 + 可下载
uv python list --only-installed
uv python install 3.13
uv python install 3.12 3.11
uv python install --default 3.13
uv python find 3.12
uv python pin 3.12             # 写进 .python-version
uv python dir                  # 解释器目录
```

### 版本钉定与镜像

`.python-version` 与 `requires-python` 分工明确：前者是「我这台机器用哪个」，后者是「这个包支持哪些」。前者的内容可以被提交，也可以被 `.gitignore`，看团队约定。

下载走 GitHub，国内需要镜像：

```powershell
$env:UV_PYTHON_INSTALL_MIRROR = "https://gh-proxy.com/github.com/indygreg/python-build-standalone/releases/download"
uv python install 3.13
```

`UV_PYTHON_PREFERENCE` 决定优先级：`managed` 只用 uv 装的，`system` 优先系统里的，`only-managed` 拒绝系统解释器。CI 里通常设 `managed`，避免 runner 上的系统 Python 版本意外影响结果。

### 与系统 Python 的关系

uv 不接管系统 Python，也不修改 PATH 中已有的解释器。它只是把下载的解释器放在自己的目录里，在需要时通过 `PATH` 前置或显式路径来使用。想彻底不碰系统环境，用 `uv venv --python 3.12` 指定解释器即可。

## 什么时候不该用轻量路径

### 判断表

轻量路径省事，但它不解决的问题会在几周后回来。

| 场景 | 建议 | 原因 |
| --- | --- | --- |
| 一次性数据脚本 | 脚本模式 | 零残留 |
| 内部 CLI 工具 | 工具模式或打包发布 | 需要稳定入口 |
| 服务端部署 | 项目模式 | 需要锁与可复现 |
| 多人协作的仓库 | 项目模式 | 需要声明与锁 |
| 临时验证一个库 | `uvx python` 或 `uv run --with` | 快 |
| 教学示例 | 脚本模式 | 单文件可分发 |

### 过渡做法

已有的 `requirements.txt` 项目不必一次改完。先把 `uv pip` 换上，享受安装速度；等有精力时再 `uv add -r` 转成项目模式。两阶段之间环境是同一份，不会出现两个平行的真相。

真正要避免的是长期停在 pip 兼容层：没有锁、没有声明，环境成了唯一的事实来源，而这恰恰是 uv 想消灭的状态。
