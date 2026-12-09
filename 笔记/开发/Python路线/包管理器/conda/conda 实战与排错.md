# conda 实战与排错

conda 常见故障包括 shell 未初始化、环境路径不符、channel 混用，以及 Windows 的路径和文件占用问题。先确认命令和环境位置，再检查求解与安装过程。

![排错从「命令能不能被找到」开始，逐层往内收](Z:/Public/images/conda-troubleshoot.svg)

## 排错的分层

### 四层

**命令层**：`conda` 这个命令解析到哪个可执行文件，对应哪个前缀。

**配置层**：`.condarc` 的 channel 与优先级，环境变量有没有残留。

**环境层**：当前激活的是哪个环境，`CONDA_PREFIX` 指向哪。

**包层**：账本与磁盘是否一致，求解为何无解。

```powershell
conda --version
where.exe conda
conda info
conda env list
```

这四条足以定位大多数问题。第一条不通，说明命令层；第二条指向意外路径，说明装了多套；第三条的 `active env location` 与预期不符，说明环境层；都正常还出错，才进包层。

### 一条容易忽略的前提

`conda activate` 只在初始化过的 shell 里有效。Git Bash、WSL、某些 IDE 的内置终端都不会自动加载 profile，表现为「在 PowerShell 里能用，在这里不能用」。这不是 conda 坏了。

## Windows 要点

### 路径

不要放在带空格或中文的路径下。部分包的构建脚本对空格处理不当，`C:\Program Files\...` 是最容易出问题的一种。

路径长度也要留意。conda 的包层级很深，安装路径过长时可能触发 260 字符上限。

### 文件占用

```text
ERROR: Could not remove ... conda-meta\... (另一个程序正在使用此文件)
```

典型原因是某个 Python 进程还开着，或者 IDE 在索引环境目录。关掉相关进程再试。杀毒软件实时扫描也会造成同类问题。

### PowerShell 与 cmd 的差异

两者需要分别初始化。`conda init` 不带参数时会尝试识别当前 shell，显式写出更保险：

```powershell
conda init powershell
conda init cmd.exe
```

PowerShell 下还有执行策略的门槛，见 [[conda 安装与初始化]]。

### 长路径与符号链接

Windows 上创建符号链接需要开发者模式或管理员权限。conda 默认用硬链接，一般不受影响；显式要求 `--copy` 时走复制，也不会用到符号链接。真正会遇到权限问题的是 `conda pack` 之类的工具。

## 与 pip 混用

### 规则

先用 conda 装，剩下的用 pip。顺序反了，conda 会在不了解 pip 已装内容的情况下覆盖文件。

在 conda 环境里装 pip 包时，用该环境的解释器：

```powershell
python -m pip install somepkg
```

裸 `pip` 可能指向另一个 Python，装完 import 不到，这是最常见的「装了却没用」的原因。

### pip 装的东西 conda 看不见

`conda list` 不显示 pip 包，`conda remove` 删不掉它们。清理时要两条命令配合：

```powershell
python -m pip list
python -m pip uninstall somepkg
```

### 版本打架

pip 装的包可能依赖某个版本，conda 求解时不知道，于是装了一个冲突的版本。表现是 import 时报符号缺失或版本不兼容。

处理办法是把这类包也交给 conda 管，或者干脆在环境里只保留一种安装方式。

## 容器与 CI

### 容器里的最小安装

```dockerfile
FROM debian:bookworm-slim
RUN apt-get update && apt-get install -y wget bzip2 ca-certificates
RUN wget -q https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O /tmp/m.sh \
 && bash /tmp/m.sh -b -p /opt/conda \
 && rm /tmp/m.sh
ENV PATH=/opt/conda/bin:$PATH
```

`-b` 批处理，`-p` 前缀，`PATH` 显式设置。容器里不需要 `conda init`，因为不会有人手工激活。

### 用 micromamba 更轻

```dockerfile
COPY --from=mambaorg/micromamba:1.5.10 /bin/micromamba /usr/local/bin/
RUN micromamba install -y -n base -f env.yml && micromamba clean --all --yes
```

它不需要 Python 就能跑，镜像体积小很多。命令与 conda 基本一一对应。

### CI 里的写法

```yaml
- uses: conda-incubator/setup-miniconda@v3
  with:
    environment-file: environment.yml
    auto-activate-base: false
```

或者更直接：

```bash
conda env create -f environment.yml
conda run -n myproj --no-capture-output python -m pytest
```

`conda run` 比 `conda activate` 可靠，它不依赖 shell 初始化，也能拿到正确的退出码。

### 缓存

CI 里最值钱的缓存是 `pkgs_dirs`。把它挂到缓存目录，能省掉大量重复下载与解压。注意缓存键要包含 `environment.yml` 的哈希，否则会用到过期的候选集。

## 迁移与离线

### 迁到新机器

```powershell
conda env export -n myproj --from-history > myproj.yml
```

在新机器上 `conda env create -f myproj.yml`。导出的文件里若有 `prefix:` 行，先删掉。

### 无网络重建

有网机器上准备好包缓存，或者用 `conda pack` 打包整个环境。前者轻，后者精确。

```powershell
conda pack -n myproj -o myproj.tar.gz
```

解包后跑一次 `conda-unpack`，它会把写死的旧前缀改回来。

### 不要直接复制环境目录

前缀写死在文件内容里，复制到别的绝对路径会出现「命令能跑、import 失败」。详见 [[conda 原理与数据结构]] 里的前缀重写部分。

## 故障对照表

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `conda 不是内部或外部命令` | 未初始化或无 PATH | `conda init`，重开终端 |
| `conda activate` 无效 | 该 shell 未初始化 | 对应 shell 单独 init |
| 装了包但 import 不到 | 装到了另一个环境 | 核对 `sys.executable` |
| `UnsatisfiableError` | 约束冲突 | 去掉最严的 pin，换 channel |
| 安装极慢 | 索引大 + 网络差 | 换镜像，开 libmamba |
| `Could not remove ... 正在使用` | 文件被占用 | 关进程，重试 |
| 环境里少文件 | 账本与磁盘不一致 | `conda doctor`，强制重装 |
| `Permission denied` | 目标目录无写权限 | 换到用户目录 |
| 空间暴涨 | 缓存与硬链接退化 | 检查 `pkgs_dirs` 是否跨盘 |
| 环境搬走后失效 | 前缀写死 | 用 `conda pack` 重建 |

### 环境已经乱了

三步：

```powershell
conda list --revisions
conda install --revision <N>
```

回到出问题之前的那一步。没有可用的 revision 时，导出声明重建：

```powershell
conda env export -n broken --from-history > broken.yml
conda env remove -n broken
conda env create -f broken.yml
```

最后一步不行，说明问题在 channel 或包本身，而不在环境。这时候换 channel 或固定到更老的版本，比继续修补有效。
