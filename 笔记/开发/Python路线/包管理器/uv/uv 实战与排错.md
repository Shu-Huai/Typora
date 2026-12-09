# uv 实战与排错

这里记录 Windows、CI、GPU 依赖和项目迁移中的使用问题，末尾附有按报错查找的故障表。

## Windows 上的反常

Windows 上 uv 的异常大多能归到三个系统事实：文件系统分卷、路径长度限制、缺编译工具链。

### 缓存与卷

最常见的是缓存和项目不在同一卷。`uv cache dir` 默认落在 `%LOCALAPPDATA%\uv\cache`，也就是 C 盘；项目多半在 D 盘的数据区。硬链接不能跨卷，uv 只能退化成复制，症状是同一个包在磁盘上出现两份，安装耗时翻倍。

```powershell
$env:UV_CACHE_DIR = "D:\uv-cache"
uv cache dir
```

### 路径与编码

Windows 的 260 字符限制在深层站点包路径下仍会被触发，包名长、嵌套深的项目尤其容易。

```powershell
git config --global core.longpaths true
```

中文路径上的构建失败与长路径是两类问题，但常一起出现。工具链对代码页的处理不一致时，最省事的办法是让项目路径避开非 ASCII 字符。

### 常见症状表

排查顺序是先确认缓存与项目同卷，再确认路径深度，最后才怀疑包本身。

| 现象 | 原因 | 对策 |
| --- | --- | --- |
| 安装慢、磁盘占用翻倍 | 缓存跨卷，硬链接失效 | `UV_CACHE_DIR` 指向项目同卷 |
| `failed to link` | 同上，或目标卷不支持 | `UV_LINK_MODE=copy` |
| 路径过长报错 | 260 字符上限 | 开启长路径，缩短项目路径 |
| 源码包构建失败 | 缺 MSVC 与 Windows SDK | 安装 Visual Studio Build Tools |
| PowerShell 补全不生效 | 执行策略限制 | `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` |
| 中文路径下构建异常 | 工具链编码问题 | 项目路径避免中文，或用 UTF-8 代码页 |
| 双击脚本闪退 | 用了 `uvw.exe` | 它是 GUI 入口，日志需自行重定向 |

`uv python install` 不需要管理员权限，解释器装在用户目录下。这一点和官方安装器不同，也是它在受管机器上更容易落地的原因。

### 进程占用

Windows 上删除正被 `.venv` 使用的文件会失败，`uv sync` 因此报「拒绝访问」。关掉正在跑的 Python 进程再试。杀毒软件偶尔也会临时持有文件句柄，这种失败重试一次通常就好了。

## 无人值守环境

容器和 CI 的共同点是没有交互、没有既有缓存、环境必须可重复。uv 为这类场景准备了几个专用开关。

### 容器

`UV_COMPILE_BYTECODE=1` 让安装时预编译 `.pyc`，容器启动的第一个请求会快一些；`UV_LINK_MODE=copy` 避开容器层间的硬链接问题；`--frozen` 跳过锁校验，保证构建只依赖仓库里的文件。

![Docker：最常见的构建载体](Z:/Public/images/logo-docker.svg)

```dockerfile
FROM python:3.12-slim

COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /bin/

ENV UV_COMPILE_BYTECODE=1 \
    UV_LINK_MODE=copy \
    UV_PYTHON_DOWNLOADS=never

WORKDIR /app

# 先只装依赖，源码变动不会击穿这一层缓存
COPY pyproject.toml uv.lock ./
RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --frozen --no-dev --no-install-project

COPY . .
RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --frozen --no-dev

ENV PATH="/app/.venv/bin:$PATH"
CMD ["uv", "run", "python", "-m", "app"]
```

分层的关键是先依赖后源码。反过来先 `COPY . .` 再 `uv sync`，任何一行代码改动都会让依赖层缓存失效，构建时间从秒级回到分钟级。

`UV_PYTHON_DOWNLOADS=never` 常被漏掉。基础镜像里已经有 Python，禁止再下载既能避免镜像里出现两份解释器，也能避免构建期依赖外网。

### CI

GitHub Actions 上有官方 action，版本固定与缓存挂载它都处理了。

```yaml
- uses: astral-sh/setup-uv@v6
  with:
    version: "0.11.21"
    enable-cache: true
    cache-dependency-glob: "uv.lock"

- run: uv sync --locked --no-dev
- run: uv run pytest -q
```

`cache-dependency-glob` 指向 `uv.lock` 是有意的：缓存键该随锁内容变，不该随提交变。CI 里一律用 `--locked` 而不是 `--frozen`，前者在锁过期时直接失败，后者会静默按旧锁安装，两者在保护主分支上效果完全不同。

要把发布凭据交给流水线，用仓库环境的审批门加 OIDC，别把 token 放进 secrets。

![在 GitHub 仓库设置里创建受保护的环境](Z:/Public/images/uv-github-environment.png)

## 科学计算栈

PyTorch 这类库的特殊之处在于：同一个版本号对应多个构建（CPU、CUDA 11.8、CUDA 12.4），wheel 放在不同索引上，文件名还不体现后端。

### 多后端索引

这正是 `explicit = true` 索引和 `[tool.uv.sources]` 的用武之地。

![PyTorch：多后端构建是索引配置的典型难题](Z:/Public/images/logo-pytorch.svg)

```toml
[project]
dependencies = ["torch>=2.5", "numpy"]

[tool.uv.sources]
torch = [{ index = "pytorch-cu124", marker = "sys_platform == 'linux'" }]
torchvision = [{ index = "pytorch-cu124" }]

[[tool.uv.index]]
name = "pytorch-cu124"
url = "https://download.pytorch.org/whl/cu124"
explicit = true
```

`explicit` 保证这个索引只服务被点名的包，不会把 `numpy` 之类也拖进来解析。marker 让同一份 `pyproject.toml` 在 Linux 训练机和 Windows 开发机上指向不同后端。

### 缓存比解析更重要

这类 wheel 体积在 GB 级，缓存和网络的意义远大于解析速度，务必配好镜像、把缓存放容量充足的盘。一次 `uv sync` 拉几个 GB 是常态，缓存没配好时它是整个流程里唯一慢的环节。

### 升级顺序

别用 `uv lock --upgrade` 整体刷新，一次只升一个框架相关包。否则 CUDA 版本、驱动要求、`torchvision` 兼容性会同时变化，出了问题没法归因。

还有一类特有故障：`numpy` 从 1.x 升到 2.x，依赖旧 ABI 的包会在导入时报 `_ARRAY_API not found`。这不是 uv 的问题，但 uv 让升级变得太容易，触发概率反而高了。锁定上层框架版本、只升底层兼容包，顺序更稳。

## 从旧工具迁移

迁移的难点不在命令对照，而在旧工具承担了哪些 uv 不管的职责。

### 对照表

| 旧工具 | 迁移动作 | 需要注意 |
| --- | --- | --- |
| pip | 项目化后改用 `uv add` / `uv sync` | 已有环境不要直接沿用，重建更干净 |
| pip + requirements.txt | `uv add -r requirements.txt` 一次性导入 | 之后以 `pyproject.toml` 为准 |
| pip-tools | `uv lock` 取代 `pip-compile`，`uv export` 取代 `pip-sync` | `.in` 文件可保留作为过渡 |
| poetry | 重新 `uv init` + 迁移依赖，重新求解 | `poetry.lock` 不兼容，不能复用 |
| conda | 纯 Python 依赖交给 uv，非 Python 依赖另处理 | MKL、CUDA runtime、GDAL 没有 PyPI 等价物 |

### conda 的边界

uv 管的是 PyPI 上的 Python 包，conda 里那些提供编译器、运行时库、系统级二进制的包不在它能力范围内。

![conda：管的是运行时而非 Python 包](Z:/Public/images/logo-conda.svg)

可行的组合是用 conda 或 pixi 提供底层运行时，用 uv 管项目自己的 Python 依赖，靠 `uv sync --python` 指向同一个解释器衔接起来。把全部东西直接迁移到 PyPI，通常在 CUDA 和编译期依赖上翻车。

### poetry 的过渡

Poetry 用户可以先导出再导入，减少一次性切换的风险。

```powershell
poetry export -f requirements.txt --without-hashes -o req.txt
uv init
uv add -r req.txt
uv lock
```

迁完删掉 `requirements.txt`，两份依赖声明放着迟早发散。同样，`poetry.lock` 和 `uv.lock` 并存时，前者会被当成旧工具遗物，但它仍可能被别人的脚本读取。

### CI 配置

把 `pip install -r requirements.txt` 换成 `uv sync --locked` 只有一行，但缓存键、Python 版本来源、矩阵测试的解释器选择都要跟着改，否则会出现本地与 CI 用不同版本。

## 排错

![排错路径](Z:/Public/images/uv-troubleshoot-flow.svg)

uv 的日志把根因放在最前面，后面的行多是连带失败。看到报错先加一个 `-v`，别急着搜整段输出。

### 故障表

| 报错或现象 | 含义 | 处理 |
| --- | --- | --- |
| `No solution found when resolving dependencies` | 约束互相矛盾 | `uv lock -v` 看推导链，放宽某个上限 |
| `The lockfile at uv.lock needs to be updated` | `--locked` 下锁已过期 | 本地 `uv lock` 后提交锁 |
| `Failed to download` / 长时间无输出 | 索引不可达 | 检查镜像配置，`uv add -v` 看真实 URL |
| `failed to link ... cross-device` | 硬链接跨卷 | `UV_LINK_MODE=copy` 或统一缓存盘 |
| `No virtual environment found` | 没有 `.venv` | `uv sync` 或 `uv venv` |
| `Requested Python version not found` | 解释器未下载 | `uv python install 3.12` |
| `Failed to build` 某某 sdist | 缺编译工具链 | 装 VS Build Tools 或换有 wheel 的版本 |
| `hash mismatch` | 产物与锁记录不符 | 源被替换或代理篡改，换源并重建锁 |
| 修改代码后行为没变 | 路径依赖缓存键未触发 | `uv sync --reinstall-package 包名` |
| `uv sync` 后 `pip list` 仍有多余包 | 混用了 `uv pip install` | 删 `.venv` 重建，项目内只用 `uv add` |
| `Permission denied` 删 `.venv` | 进程占用文件 | 结束相关进程后重试 |
| 安装卡在 `Resolving` | 索引响应慢或代理问题 | 换镜像，或用 `--offline` 走缓存 |

### 分层方法

表能覆盖已知问题，未知问题靠分层。三层依次往下，多数故障在第二层就能定位。

#### 命令层

这次调用带了什么参数。有没有残留的 `--no-sync`、`--frozen`，有没有 shell 别名覆盖了 `uv`。`uv sync -v` 的第一行会打印读到的配置来源，这是最快的确认手段。

#### 配置层

哪个文件最终生效。五层配置的合并结果可能和任何单个文件都不同，用户级 `uv.toml` 漏写 `[tool.uv]` 前缀这类错误就是典型，表现是配置完全没生效，但也不报错。

#### 运行层

解释器、缓存、网络。`uv python find`、`uv cache dir`、`uv add -v` 分别对应这三件事。运行层的故障往往有明确的报错文本，反而最好解决。

#### 一个例子

三层怎么配合，看这个。某次 CI 报 `No solution found`，本地却正常。命令层看参数一致；配置层发现 CI 的索引环境变量指向一个只同步了部分包的内部镜像，缺失的包被当成「不存在」而不是「不可达」；运行层没问题。把上游源补成额外索引后立刻恢复。「无解」不一定真是约束矛盾，也可能只是某个源里没有这个包，求解器分不清这两种情况。

### 两个经验

删掉 `.venv` 重装能解决大部分找不到原因的问题。环境是纯派生物，重建成本现在只有零点几秒，在「环境被外部改过」的场景里它是最彻底的复位手段。

删缓存要谨慎得多，只在确认缓存损坏时才做。缓存是共享的，一次误删会影响这台机器上所有项目，重建又是一整轮下载。
