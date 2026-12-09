# conda 安装与初始化

conda 安装分为安装程序和初始化终端两步。安装器把文件写入磁盘，初始化则让 shell 能调用 `conda` 并激活环境。装完后找不到命令，通常要检查第二步。

![conda 的标识](Z:/Public/images/logo-conda.svg)

## 装之前

### 选哪个安装包

要预装的数据科学工具集，用 Anaconda Distribution。要一个干净起点，用 Miniconda。只用社区 channel，用 Miniforge。三者的选择逻辑在 [[conda 发行版谱系]] 里详细写过，这里只做安装。

### 装在哪

Windows 默认装到用户目录 `C:\Users\<你>\miniconda3`，不要装到带空格或中文的路径，也不要装进 `Program Files`。理由有两个：部分包在构建时写死了路径，空格会导致脚本解析出错；系统目录需要提权，后续升级容易失败。

Linux 与 macOS 通常装到 `$HOME/miniconda3`，同理避开 `/usr/local` 这类需要 sudo 的位置。

### 同一台机器只留一个

两个发行版都会注册 `conda` 命令、都会往 PATH 写自己的目录。装两套的结果是命令指向不定，`conda info` 显示的前缀和你以为的不是一个。要换发行版就先卸旧的。

## Miniconda 的安装

### Windows

下载 `Miniconda3-latest-Windows-x86_64.exe` 后双击，安装向导里有两个选项值得注意：

「Just Me」与「All Users」决定安装目录与注册表作用域，个人机器选前者。

「Add Miniconda3 to my PATH」默认不勾，保持默认。让安装器改 PATH 会与系统里其他 Python 冲突，后面用 `conda init` 更可控。

静默安装适合批量部署：

```powershell
Start-Process -Wait .\Miniconda3-latest-Windows-x86_64.exe `
  -ArgumentList '/InstallationType=JustMe','/RegisterPython=0','/S',"/D=$env:USERPROFILE\miniconda3"
```

`/D=` 必须是最后一个参数，且路径不能加引号。

### Linux 与 macOS

```bash
bash Miniconda3-latest-Linux-x86_64.sh -b -p $HOME/miniconda3
```

`-b` 是批处理模式，不交互；`-p` 指定前缀。装完仍需初始化：

```bash
$HOME/miniconda3/bin/conda init bash
```

macOS 上把文件名换成 `Miniconda3-latest-MacOSX-arm64.sh`，shell 换成 `zsh`。

### 装完之后有什么

```text
miniconda3/
├── condabin/         # conda 的批处理入口，被加入 PATH
├── Scripts/          # Windows 下的可执行文件
├── bin/              # Unix 下的可执行文件
├── envs/             # 新建环境默认放这里
├── pkgs/             # 包缓存
├── python.exe
└── conda-meta/       # base 环境的账本
```

`base` 本身也是一个环境，只是位置特殊。它的前缀就是安装目录。

## 初始化 shell

### conda init 做了什么

它往 shell 的启动文件里写一段受控的脚本，让每次打开终端时都能找到 `conda`。

```powershell
conda init powershell
conda init cmd.exe
conda init bash
conda init --all          # 所有识别到的 shell
```

PowerShell 下它会写进 `$PROFILE`，并把执行策略相关的问题一并提示。若提示脚本被禁止运行，需要放开当前用户的策略：

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

这条命令只影响当前用户，比改机器级策略安全。

### 初始化之后的变化

新开一个终端，提示符前会出现 `(base)`：

```text
(base) PS C:\Users\lvzhi>
```

这个前缀由 `changeps1` 控制，可以关掉。`base` 自动激活由 `auto_activate_base` 控制，很多人会关掉它，避免每个终端都带着一整套环境：

```powershell
conda config --set auto_activate_base false
```

### 临时用一次

不想初始化，也可以在当前终端临时接入：

```powershell
& "$env:USERPROFILE\miniconda3\shell\condabin\conda-hook.ps1"
conda activate base
```

这种方式只影响当前会话，关掉终端即失效。CI 里常用这个模式，避免改动 runner 的 profile。

### 撤销初始化

```powershell
conda init --reverse powershell
```

它会把写进 profile 的那段删掉。卸载前应该先跑这条，否则会留下指向不存在路径的初始化代码，每次开终端都报错。

## 验证与自检

### 三条确认

```powershell
conda --version
conda info
conda env list
```

`conda info` 的输出里重点看四行：`base environment`、`active environment`、`envs directories`、`package cache`。这四项决定了后面所有操作的作用范围。

### 解释器是否真的来自 conda

```powershell
python -c "import sys; print(sys.executable)"
```

输出应该落在 conda 的目录下。如果指向 `C:\Users\<你>\AppData\Local\Programs\Python\...`，说明用的是另一个 Python，`conda install` 装的包不会出现在它的 `site-packages` 里。

### 健康检查

```powershell
conda doctor
```

它检查环境里的文件是否完整、prefix 是否被改过、以及有没有缺失的 `conda-meta` 记录。装坏了但还能跑的环境，往往能在这里查出来。

## 卸载

### 正确顺序

先撤销初始化，再删目录，最后清残留。

```powershell
conda init --reverse --all
```

然后删安装目录。Windows 上还要检查注册表里有没有残留的卸载项，以及用户目录下的 `.conda`、`.condarc`、`.conda_envs`。

### 环境怎么办

删安装目录会把 `envs/` 一起删掉。要保留环境，先导出声明，再卸载。

```powershell
conda env export -n myproj > myproj.yml
```

重装之后再 `conda env create -f myproj.yml`。注意导出的文件里有一行 `prefix:`，它在别的机器上会让创建失败，需要手工删掉。

### 残留的 PATH

安装器或旧版本可能往系统 PATH 里写过条目。卸载后 PATH 里留着一条不存在的路径不会立刻报错，但会让某些脚本的路径解析变慢或出错。在「环境变量」里检查一遍，把相关项删掉。

## 常见安装问题

### 提示 conda 不是内部或外部命令

初始化没做，或者做了但没重开终端。先试 `conda --version`，不行就重开终端；仍不行，确认 profile 里那段代码是否存在。

### PowerShell 里 conda activate 无效

PowerShell 需要单独的初始化，`conda init cmd.exe` 对它无效。跑 `conda init powershell` 并重开窗口。

### 装完 python 指向别的解释器

PATH 顺序问题。`where.exe python` 会列出所有候选，看第一个是谁。不要手工调 PATH 顺序，用 `conda activate` 让 conda 自己前置。

### 安装器卡住或极慢

Windows 安装器解压大量小文件，杀毒软件实时扫描会显著拖慢。装的时候临时关掉实时保护，或者改用静默安装并耐心等。

### 硬盘空间不够

Anaconda 装完十几 GB，加上包缓存很容易翻倍。装之前确认目标盘有至少 10 GB 余量，Miniconda 至少要 3 GB 余量用于后续装包。
