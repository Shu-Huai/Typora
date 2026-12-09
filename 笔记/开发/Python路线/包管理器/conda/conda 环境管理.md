# conda 环境管理

conda 环境可以新建、修改、删除，也可以根据声明文件重建。日常装卸包直接修改环境；需要共享或复现时，应把环境声明放进版本控制。

![声明式重建、增量修改、按历史回退](Z:/Public/images/conda-env-workflow.svg)

## 创建

### 最常用的形式

```powershell
conda create -n myproj python=3.12
```

`-n` 给名字，`python=3.12` 顺带把解释器装上。不写 Python 版本时，conda 会装一个与依赖兼容的版本，结果往往不是你想要的。

一次指定多个包：

```powershell
conda create -n myproj python=3.12 numpy pandas -c conda-forge
```

### 只建空环境

```powershell
conda create -n scratch --no-default-packages
```

`--no-default-packages` 跳过默认包（如 `pip`），得到一个几乎空的目录。做实验、排查环境问题时有用。

### 建在指定路径

```powershell
conda create -p .\env python=3.12
```

环境落在当前目录的 `env` 下，随项目走。代价是它没有名字，所有命令都得用 `-p` 指定路径。

### 克隆

```powershell
conda create -n copy --clone myproj
```

克隆会复制整个目录，包括 pip 装的包与手工放进去的文件。代价是慢且占空间，好处是「一模一样」。

## 激活与切换

### 激活

```powershell
conda activate myproj
conda deactivate
```

`activate` 后提示符前出现环境名，PATH 被改。注意 PowerShell 与 cmd 的初始化方式不同，`conda init` 没做的话这两条命令会报「不是内部或外部命令」。

### 列出与切换

```powershell
conda env list
conda activate other
```

`env list` 里的 `*` 标出当前环境。列表包含 base 与所有在 `envs_dirs` 里的目录。

### 临时执行

```powershell
conda run -n myproj python script.py
conda run -n myproj --no-capture-output python -m pytest
```

`conda run` 临时激活环境跑一条命令，不改变当前 shell。CI 里比 `conda activate` 更可靠，因为它不受 shell 初始化影响。

`--no-capture-output` 让子进程的输出实时透传，否则 conda 会缓冲到最后才打印，跑长任务时看起来像卡住。

## 增删包

### 安装

```powershell
conda install numpy
conda install -n myproj numpy pandas
conda install -c conda-forge numpy
```

不指定环境时作用于当前激活的环境。指定 channel 会临时把该 channel 提到前面。

### 移除

```powershell
conda remove numpy
conda remove -n myproj numpy pandas
```

移除会连带移除「只被它依赖」的包，被其他包需要的部分保留。这一步也是求解，可能改动多个包。

### 更新

```powershell
conda update numpy
conda update --all
```

`--all` 会把整个环境推到最新，风险很高：一次可能改动几十个包，包括 Python 本身。生产环境不要这么干。

### 固定与恢复

```powershell
conda list --revisions
conda install --revision 3
```

每次变更都会生成一个 revision 号。`--revision` 可以回到某一步的状态，比手工降级可靠。这对「刚升级完就坏了」的场合最有用。

## 声明式重建

### environment.yml

```yaml
name: myproj
channels:
  - conda-forge
  - defaults
dependencies:
  - python=3.12
  - numpy>=2.0
  - pip
  - pip:
      - requests>=2.31
```

`name` 决定环境名，`channels` 决定来源顺序，`dependencies` 分两段：conda 包与 pip 包。pip 段里的内容在 conda 装完之后交给 pip 处理。

### 创建与更新

```powershell
conda env create -f environment.yml
conda env update -f environment.yml
conda env update -f environment.yml --prune
```

`--prune` 会移除不在文件里的包，让环境与声明完全一致。不加它时 update 只增不减，环境会慢慢漂移。

### 导出

```powershell
conda env export > environment.yml
conda env export --from-history > environment.yml
```

默认导出精确版本与构建串，可复现性最强，但绑死平台：Windows 上的导出拿到 Linux 上必然失败。

`--from-history` 只导出你显式要求过的包，不带传递依赖，可移植性更好，但重建结果会随 channel 变化。

### 导出时的两个坑

导出的文件里有 `prefix:` 一行，指向本机路径。换机器前要删掉，否则创建时报路径不存在。

`pip:` 段里的包通常只写名字与版本，不带哈希。要更强的可复现性，得另外维护 requirements 文件。

## 迁移

### 跨机器

导出 `--from-history` 的版本，在目标机器上重建。这是最稳的路径，代价是重建时版本可能与原来不同。

### 跨路径

`conda-pack` 能把环境打包成归档，在另一台机器上解包并修好路径前缀：

```powershell
conda pack -n myproj -o myproj.tar.gz
```

它适合没有网络、又要精确复现的环境。解包后需要跑一次 `conda-unpack` 修正脚本里的路径。

### 不要做的事

直接复制环境目录。路径前缀写死在脚本与二进制里，复制到别处会出现「命令能跑但 import 失败」这类问题。

手工改目录名。同理会破坏前缀记录。

## 查看与清理

### 查看

```powershell
conda list
conda list -n myproj
conda info
conda env list
```

`conda info --envs` 与 `conda env list` 等价。`conda info` 里的 `active env location` 是判断「我现在在哪个环境」最直接的依据。

### 删除环境

```powershell
conda env remove -n myproj
conda env remove -p .\env
```

删环境会删掉目录里的一切，包括 pip 装的包与手工放的文件。删之前先导出声明。

### 清理

```powershell
conda clean --all
conda clean --packages --tarballs
conda clean --index-cache
```

`--all` 清掉索引缓存、未使用的包、以及归档文件。它不会删任何环境，但会让下次安装重新下载。

常见清理策略：定期跑 `conda clean --index-cache`，空间紧张时再清包缓存；不要动 `envs` 目录里正在用的环境。
