# uv 项目模式

uv 项目模式用依赖声明和锁文件管理虚拟环境，减少不同机器安装结果的差异。日常操作主要涉及 `pyproject.toml`、`uv.lock` 和 `.venv`。

![项目模式的三层](Z:/Public/images/uv-project-layers.svg)

## 从空目录开始

### 三种模板

`uv init` 决定脚手架的形态，选错不会致命，但会带来多余的目录。

```powershell
uv init myapp              # 应用：有 main.py，可运行
uv init --lib mylib        # 库：src/ 布局，带 py.typed
uv init --package mypkg    # 包：src/ 布局，配置了构建后端
uv init --bare             # 只建 pyproject.toml
```

按用途分：要发布到 PyPI 用 `--package`，被别的项目依赖用 `--lib`，只做程序用默认。`--bare` 适合已经有一堆代码、只缺一份声明的目录。

### 生成的文件

```text
myapp/
├── .python-version      # 期望的解释器版本
├── pyproject.toml       # 声明
├── README.md
├── main.py
└── .venv/               # 首次 sync 后出现
```

`.python-version` 与 `pyproject.toml` 里的 `requires-python` 是两件事。前者是谁来跑，后者是能跑在哪。两者冲突时以 `requires-python` 为硬约束，解释器不满足就报错。

### 已有目录

`uv init` 不覆盖已有文件，它只补齐缺的部分。在已有 `setup.py` 的老项目里执行，会得到一份 `pyproject.toml`，`setup.py` 原地保留。想完全接管构建配置，再手工把元数据搬过来。

## 依赖的增删

### add 的选项

`uv add` 不只是往列表里加一行，它会立即解析、更新锁、同步环境。

```powershell
uv add requests                      # 运行时依赖
uv add --dev pytest ruff             # 开发组（PEP 735）
uv add --group docs sphinx           # 自定义组
uv add --optional gpu torch          # extra
uv add "httpx>=0.27,<1"              # 版本约束
uv add --editable ../mylib           # 可编辑路径依赖
uv add git+https://github.com/psf/requests
uv add "requests @ https://.../requests-2.32.3-py3-none-any.whl"
uv remove requests
```

`--dev` 写入 `[dependency-groups].dev`，这是 PEP 735 的标准位置，不再是以前的 `[tool.uv].dev-dependencies`。老项目迁移时注意这点。

### 来源形态

四种来源在锁文件里的写法不同，行为也不同。registry 包靠索引解析；git 依赖钉 commit；路径依赖可以编辑安装；直接 URL 依赖哈希，索引被绕过。详细语义在[[uv 核心概念]]里展开。

### remove 与组

`uv remove` 同时清理声明、锁和环境。如果只是想从当前环境移除一个包而保留声明，用 `uv pip uninstall`，那不会动 `pyproject.toml`。

删除整组依赖：`uv remove --group docs sphinx` 逐项删，组本身空了就自动消失。

### lock 的三种严格度

这三个参数决定了「声明与锁不一致时怎么办」，是 CI 里最容易踩的地方。

| 参数 | 行为 | 适用 |
| --- | --- | --- |
| 默认 | 锁过期就重新解析并更新 | 开发 |
| `--locked` | 锁过期就报错，不更新 | CI 校验锁是否最新 |
| `--frozen` | 完全不看锁是否过期，按现有锁装 | 部署、离线 |

`--locked` 的用处是把「忘了提交锁」变成红灯，而不是让 CI 悄悄用一份新解析出来的环境。

## 同步

### sync 做什么

一次 `uv sync` 做四件事：读声明与锁，算出目标状态；创建或更新 `.venv`；安装缺少的包；删除多余的包。默认还会检查 Python 版本是否满足 `requires-python`。

它是幂等的，连着跑十次，第二次之后基本是空操作。

### 三个严格度

与 lock 一样，区别在于对「锁与声明不同步」的容忍度。

```powershell
uv sync                 # 需要时自动更新锁
uv sync --locked        # 锁过期即失败
uv sync --frozen        # 不重新解析
```

CI 里推荐的组合是 `uv sync --locked --no-install-project`，先装依赖、跑测试，需要时再装项目本身。这样改了业务代码不会触发重装依赖。

### 局部重装与修剪

```powershell
uv sync --reinstall-package numpy    # 只重装一个包
uv sync --no-dev                     # 不装开发组
uv sync --all-groups                 # 装所有组
uv sync --all-extras                 # 装所有 extra
uv sync --no-build                   # 禁止源码构建
uv sync --no-install-project         # 不装项目自身
```

去掉 `--no-dev` 的那次同步会把开发依赖从环境里删掉，这是默认行为，不是 bug。

## 运行与检查

### run

`uv run` 先确保环境与锁一致，再执行命令。省掉「先 activate 再跑」这一步，也让 `python -m` 之外的入口可用。

```powershell
uv run python app.py
uv run pytest -q
uv run --with httpie http GET https://example.com
uv run --python 3.12 python script.py
uv run --isolated python -c "import sys; print(sys.prefix)"
```

`--with` 临时加一个依赖，不写进声明；`--isolated` 用临时环境，完全绕开当前项目。

### tree 与 export

```powershell
uv tree                      # 依赖树
uv tree --depth 1
uv tree --invert numpy       # 谁依赖了 numpy
uv export --format requirements-txt > requirements.txt
uv export --format pylock.toml
uv export --no-hashes --no-dev
```

`export` 是给还没用 uv 的运行环境准备的，比如某些平台的部署流程只认 requirements.txt。哈希默认带，去掉会更快但丢校验。

### 版本与 Python 检查

```powershell
uv version                   # 项目版本
uv version --bump patch
uv python find               # 当前项目用的解释器路径
```

`uv python find` 排「为什么用的是系统那个 Python」这类问题很直接。

## 打包与发布

### build

```powershell
uv build                     # 同时产出 sdist 与 wheel
uv build --wheel
uv build --sdist
uv build --out-dir dist
uv build --no-sources        # 忽略 tool.uv.sources
```

产物在 `dist/`。构建在隔离环境里跑，只装 `[build-system].requires` 声明的依赖，不会用到你 `.venv` 里碰巧装上的东西。

### 发布前置

三件事确认过再发：版本号改了；`pyproject.toml` 的元数据完整（`description`、`license`、`classifiers`）；`uv build` 的产物能在干净环境里装上。

### Trusted Publisher

PyPI 支持用 GitHub Actions 的 OIDC 直接发布，不需要在仓库里存 token。配置入口在 PyPI 的项目设置里。

![PyPI 上的 trusted publisher 配置](Z:/Public/images/uv-pypi-trusted-publisher.png)

配好之后在 GitHub 侧建一个带 `id-token: write` 权限的 environment，两边约定同名。

![GitHub 仓库的 environment 配置](Z:/Public/images/uv-github-environment.png)

### publish

```powershell
$env:UV_PUBLISH_TOKEN = "pypi-..."
uv publish
uv publish dist/*.whl
uv publish --publish-url https://test.pypi.org/legacy/
```

`uv publish` 也认 `~/.pypirc`，但环境变量更不容易泄漏进 shell 历史。

## 工作区

### 结构

一个仓库里多个包共存时用 workspace，避免每个包各建一个环境。

```toml
# 根 pyproject.toml
[tool.uv.workspace]
members = ["packages/*"]
exclude = ["packages/legacy"]
```

```toml
# packages/core/pyproject.toml
[project]
name = "core"
dependencies = ["shared"]

[tool.uv.sources]
shared = { workspace = true }
```

成员之间用 `workspace = true` 引用，装的是源码链接，改一处立即生效。

### 命令作用域

在根目录执行 `uv sync` 会处理所有成员，共享一个 `.venv`。要只处理某个成员，进它的目录执行。

`uv sync --package core` 指定单个成员，适合只想跑某个包的测试。

### 常见坑

成员的 `requires-python` 必须与根兼容，否则解析直接失败，错误信息通常指向那个不兼容的成员。版本约束冲突也常见：成员 A 要 `numpy<2`，成员 B 要 `numpy>=2`，这种在单环境里无解，只能拆 workspace 或统一约束。
