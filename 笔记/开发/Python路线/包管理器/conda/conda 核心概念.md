# conda 核心概念

conda 的包是归档文件，channel 提供包索引，环境是安装目录，前缀则是环境的根路径。下面分别说明它们的结构和关系。

## 包与构建串

### 一个包是什么

conda 包是一个归档文件，后缀 `.conda` 或更老的 `.tar.bz2`。解压后是两棵目录树：`info/` 放元数据，其余是待安装的文件。

```text
numpy-2.1.3-py312h5f3ddbf_0.conda
├── info/
│   ├── index.json      # 名字、版本、构建串、依赖
│   ├── paths.json      # 每个文件的路径与哈希
│   └── files           # 文件清单
├── lib/
└── Scripts/
```

### 构建串与 ABI

同一版本可以有多个构建，靠构建串区分：

```text
numpy-2.1.3-py312h5f3ddbf_0
        │     │     │      └── 构建序号
        │     │     └───────── 哈希，标识依赖组合
        │     └─────────────── Python 版本标记
        └───────────────────── 包的版本
```

构建串编码了 ABI 信息：用哪个 C 运行时、哪个 BLAS、是否链接 CUDA。同一个 `numpy=2.1.3`，在有 MKL 和无 MKL 的机器上会解析到不同的构建串。

这也是 conda 不做源码编译的原因之一：构建串一旦确定，产物就是确定的二进制。

### 包的命名规则

安装时能精确到构建串：

```powershell
conda install numpy=2.1.3=py312h5f3ddbf_0
```

三段用等号分隔：名字、版本、构建。只写名字时，版本与构建都由求解器决定。

## channel 与索引

### channel 的结构

一个 channel 是一棵静态文件树，按平台分子目录：

```text
https://conda.anaconda.org/conda-forge/
├── noarch/
│   └── repodata.json
├── win-64/
│   └── repodata.json
└── linux-64/
    └── repodata.json
```

每个子目录下有一份 `repodata.json`，列出该平台全部包的元数据。conda 拉这份文件，就有了候选全集。

### 子目录与平台

`noarch` 是与平台无关的包：纯 Python 库、文档、数据。`win-64`、`linux-64`、`osx-arm64` 是平台相关的产物。conda 按当前平台自动选子目录，用户不需要指定。

### channel 的写法

```powershell
conda install -c conda-forge numpy
conda install conda-forge::numpy
```

两种写法等价。临时指定用 `-c`，只影响这一次；写进配置用 `conda config --add channels`，长期生效。

### defaults 的组成

`defaults` 不是单个 channel，而是一组：`repo.anaconda.com/pkgs/main`、`pkgs/r`、以及 `pkgs/msys2`（Windows）。它们有内部优先级，`main` 排在前面。

## 环境与前缀

![环境就是磁盘上的一个前缀目录](Z:/Public/images/conda-prefix-layout.svg)

### 名字与前缀

环境有两个标识：名字与前缀路径。名字用于命令行，前缀用于一切实际文件操作。

```powershell
conda create -n myproj python=3.12    # 按名字，落在 envs_dirs/myproj
conda create -p .\env python=3.12     # 按路径，落在当前目录下的 env
```

`-p` 创建的环境没有名字，`conda env list` 里显示为完整路径。它适合把环境放在项目目录里，跟着仓库走。

### 前缀是固定的

安装时，包里的路径会被重写成实际前缀。所以：

环境不能改名。`conda rename` 会新建一个环境再迁移，本质是重建。

环境不能随便搬。跨盘符或跨机器搬过去，脚本里的绝对路径会指向旧位置。

Windows 上前缀重写尤其明显：`.bat` 与 `.exe` 里的路径都以安装目录开头。

### 环境里有什么

```text
<prefix>/
├── python.exe
├── Scripts/            # Windows 的脚本与命令
├── Lib/site-packages/  # pip 装的包
├── Library/            # conda 包的非 Python 内容
└── conda-meta/         # 账本
```

`Library/` 在 Windows 上承载 DLL 与头文件，这是 conda 与纯 pip 环境在结构上最明显的差异。

## 激活与环境变量

### 激活改了什么

```powershell
conda activate myproj
```

这一步做三件事：把前缀与 `Scripts` 前置到 PATH；设置 `CONDA_PREFIX`、`CONDA_DEFAULT_ENV`、`CONDA_SHLVL`；把旧的 PATH 压栈。

```text
CONDA_PREFIX        C:\Users\lvzhi\miniconda3\envs\myproj
CONDA_DEFAULT_ENV   myproj
CONDA_SHLVL         1
```

退出时按栈弹回，所以嵌套激活是安全的，`conda deactivate` 一次退一层。

### 为什么脚本里要判断

`CONDA_PREFIX` 是判断「当前是否在 conda 环境里」的标准依据：

```powershell
if ($env:CONDA_PREFIX) { Write-Host "in $env:CONDA_PREFIX" }
```

不要靠 `which python` 判断，PATH 里可能有多个 Python，第一个不一定是激活的那个。

### 不激活也能用

很多命令支持 `-n` 或 `-p` 指定目标环境，不需要激活：

```powershell
conda install -n myproj numpy
conda list -n myproj
conda run -n myproj python script.py
```

`conda run` 适合脚本与 CI：它临时激活环境执行一条命令，不改当前 shell 的状态。

## 元数据与账本

### conda-meta

环境里的 `conda-meta/` 是唯一权威：

```text
conda-meta/
├── history
├── numpy-2.1.3-py312h5f3ddbf_0.json
└── python-3.12.7-h..._0.json
```

每个 JSON 记录一个包安装了哪些文件、来自哪个 channel、依赖是什么。`history` 按时间顺序记录每一步操作的关键字与结果。

### 为什么不能手工改

conda 卸载时按这些 JSON 删文件。手工往环境里塞一个包，账本上没有记录，卸载时不会被清，升级时可能被覆盖。

### 账本损坏的表现

`conda list` 少了一个明明能 import 的包，或者 `conda install` 报某个包已存在但文件缺失。这两种情况都说明账本与磁盘不一致，`conda doctor` 能查出具体是哪些文件。

### 与 pip 的账本互不相通

pip 装进 `site-packages` 的包只登记在 `dist-info/RECORD` 里，conda 不知道它们存在。所以 `conda list` 看不到 pip 装的包，`conda remove` 也删不掉它们。

混合使用的规则在 [[conda 实战与排错]] 里写得更细，核心是：先 conda，后 pip，不要反过来。
