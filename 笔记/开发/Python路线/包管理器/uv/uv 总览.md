# uv 总览

uv 是用 Rust 实现的 Python 工具，集成包安装、环境管理、依赖锁定、脚本运行和发布等功能。原本需要多个工具配合的工作，可以通过同一个可执行文件完成。

![Python 与 Rust：两种语言的分工](Z:/Public/images/logo-python.svg)

![Rust：实现语言](Z:/Public/images/logo-rust.svg)

## 碎片是怎么来的

### 一个包管理器，二十年

pip 从 2008 年长到现在，职责始终收得很窄：从索引下载、装进环境。版本解析的确定性、环境的创建、工具的分发、解释器的获取，全都由另外的项目补上。于是形成了一个惯例：装 Python 用 pyenv，建环境用 virtualenv，装依赖用 pip，锁版本用 pip-tools，装命令行工具用 pipx，发布用 twine。

每个工具都合理，组合起来就麻烦了。工具之间靠文件格式与约定协商，衔接时容易遗漏步骤：pip 不读 `uv.lock`，pip-tools 的输出要手工喂回 pip，pipx 的环境和项目的环境互不相干。

### 责任被切开

这种切分带来了三个长期后果。

版本确定性变成了可选。pip 装什么取决于装的那一刻索引上有什么，`requirements.txt` 里不写死版本，两台机器就可能装出不同环境。

环境创建需要额外步骤，且各工具对「环境」的理解不完全一致。`conda` 甚至有自己的一整套包格式与索引。

工具链的边界不在你的控制下。CI 上要复现一次安装，得先想清楚这台机器上哪些工具装了、哪些没装、版本分别是多少。

### 日常变成一串操作步骤

一个典型的工作流是这样的：`pyenv install 3.12`、`pyenv local 3.12`、`python -m venv .venv`、激活、`pip install -r requirements.txt`、`pip-compile` 更新锁、`pip-sync` 对齐环境。每一步都正确，每一步之间都可能有状态漂移。

uv 把这些步骤合成命令，不是发明了新概念，而是把已有的概念做进同一个进程里。

![uv 的能力边界与它替换掉的东西](Z:/Public/images/uv-tool-map.svg)

## uv 的主要用途

### 命令入口

同一个二进制，按目录结构和参数切换行为。

| 角色 | 入口 | 替代 |
| --- | --- | --- |
| 项目管理 | `uv init`、`uv add`、`uv sync`、`uv run` | poetry、pdm |
| 环境管理 | `uv venv` | virtualenv、venv |
| pip 兼容层 | `uv pip install` | pip |
| 脚本运行 | `uv run script.py`（PEP 723） | 手工建临时环境 |
| 工具运行 | `uv tool`、`uvx` | pipx |
| 解释器管理 | `uv python` | pyenv |
| 发布 | `uv build`、`uv publish` | build、twine |

这些命令共享底层实现。解析器、缓存、安装器是共享的，区别只在于「读哪份声明、装到哪个环境」。

### 单个二进制的意义

发布一个静态链接的可执行文件，看起来是打包细节，实际上是使用体验的差别。在容器里，`COPY --from=ghcr.io/astral-sh/uv:latest /uv /bin/` 一行就装完了，不需要 Python、不需要编译、不需要处理依赖。在 CI 里，行动作一次，后面的 `uv sync` 都在同一个进程族里跑。

![Astral：维护方](Z:/Public/images/logo-astral.svg)

![uv 的字标](Z:/Public/images/logo-uv.svg)

### 「Python 的 Cargo」这个说法

这个类比大体成立，但有两处差别值得知道。

Cargo 管的是 Rust 的编译，编译产物在本地重建；uv 管的是 Python 的安装，包通常已是构建好的 wheel，装的过程主要是解压与链接。所以 uv 的安装能比解析还快，这在 Cargo 那边不成立。

Cargo 的 lock 只针对当前目标平台；uv 的 lock 要覆盖所有平台，因为 Python 的部署环境远比 Rust 杂。这让 uv 的通用解析比 Cargo 复杂，也让它可以直接在 Windows 开发、Linux 部署。

## 为什么快

官方基准里，冷安装 uv 约 0.8 秒，Poetry 约 2.2 秒，PDM 约 2.5 秒，pip-sync 约 7 秒。冷解析 uv 约 0.5 秒，对比 Poetry 的 4.4 秒与 pip-compile 的 4.6 秒。

![冷安装：从零开始装完](Z:/Public/images/uv-install-cold.png)

### 并发与下载策略

pip 装依赖基本是串行的：解析一个、下载一个、装一个。uv 把元数据请求、下载、解压并行化，并且解析阶段只取 `METADATA`，不下载整个 wheel。依赖越多，差距越大。

### 缓存与硬链接

uv 有一份全局缓存，安装时用硬链接把它链接进 `.venv`。十个项目用同一个 numpy，磁盘上只有一份物理文件。热环境重建能低到零点几秒，因为大部分操作只是建链接。

### 通用锁

一次求解覆盖所有平台，换机器不需要重新解析。这在 CI 上省掉的是整段解析时间，通常比安装本身更贵。

![冷解析：只有声明、没有锁](Z:/Public/images/uv-resolve-cold.png)
![官方基准总览](Z:/Public/images/uv-benchmark-light.svg)

## 边界

### 它不碰的东西

不做 conda 那种跨语言的包管理，CUDA、MKL 这类非 Python 的原生依赖仍要自己处理。不替代 Docker，环境隔离的粒度还是虚拟环境。不做 Python 代码的静态检查或构建编排。

### 不值得迁的项目

依赖极少、环境稳定、团队已经习惯现有工具，迁移的收益不足以覆盖学习成本。还有一类：项目依赖里有一堆 `conda` 专属的包，直接迁移到 uv 会缺东西。

### 什么时候值得换

CI 慢到影响迭代；「我这能跑」成为日常争论；需要同时维护多个 Python 版本；要发一个命令行工具给非 Python 用户。这几条里占了一条，迁移的收益就开始明显了。

## 文档地图

### 各篇的定位

[[uv 安装与升级]]讲怎么把它装上、放在哪、怎么升。[[uv 核心概念]]是三层结构与依赖来源，介绍后续命令涉及的概念。[[uv 项目模式]]是日常用的命令与参数。[[uv 非项目用法]]处理脚本、工具、遗留项目。[[uv 原理与数据结构]]讲解析算法、锁格式、缓存布局。[[uv 配置与索引]]是五层配置与镜像。[[uv 命令速查]]按场景查参数。[[uv 实战与排错]]是 Windows、CI、GPU 与迁移。

### 怎么读

第一次接触，按「核心概念 → 项目模式 → 非项目用法」的顺序走，这三篇涵盖日常使用。遇到具体问题再查速查与排错。原理篇不必先读，但它解释了很多「为什么要这样设计」的疑问，卡住时回来翻通常有收获。

![Python 生态的包分发枢纽](Z:/Public/images/logo-pypi.svg)
