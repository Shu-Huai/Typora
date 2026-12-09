# pip 安装与升级

Python 发行版通常自带 pip。遇到问题时，先区分是解释器没有附带 pip、pip 已损坏，还是调用了其他解释器下的 pip，再选择安装或修复方式。

![Python 官方发行版自带 pip](Z:/Public/images/logo-python.svg)

## 装之前

### 前置条件

Windows 上从 python.org 下载的安装器默认勾选 pip，装完就有。macOS 上 Command Line Tools 提供的 `python3` 自带 `pip3`。Linux 发行版通常把 pip 拆成单独的包，`python3 -m pip` 会提示模块不存在，需要 `apt install python3-pip` 或 `dnf install python3-pip`。

所以第一步永远是确认有没有，而不是直接开始装：

```powershell
python -m pip --version
```

### 需要管理员权限吗

取决于装到哪。写系统级 `site-packages` 需要管理员；`--user`、venv、`--target` 都不需要。这也是推荐用 venv 的一个附带好处：不需要提权，不会污染系统目录。

### 缓存与磁盘

pip 的缓存默认在用户目录下，几百 MB 起步，装过几次大包就会上 GB。

```powershell
pip cache dir
pip cache info
```

`pip cache info` 会分别给出 HTTP 缓存与 wheel 缓存的体积。磁盘吃紧时先看这里，比翻目录快。

### 系统环境的红线

Debian 12、Ubuntu 23.04 之后的系统 Python 被标记为外部管理，直接 `pip install` 会得到 `externally-managed-environment`。这不是 pip 坏了，是发行版在保护 `apt` 管理的包。正确做法是建虚拟环境，不要用 `--break-system-packages` 绕过。

## 从哪来

### 随解释器附带

从 Python 3.4 起，CPython 带 `ensurepip`，它内部打包了一份 pip 的 wheel，可以离线装。

```powershell
python -m ensurepip --version      # 看捆绑的 pip 版本
python -m ensurepip                # 装上（若缺失）
python -m ensurepip --upgrade      # 用捆绑版本覆盖现有 pip
python -m ensurepip --default-pip  # 同时装不带版本号的 pip 命令
```

`ensurepip` 装的是「发布这个 Python 时打包的版本」，通常比最新版旧。它的价值在于离线可用、版本确定，修复坏掉的 pip 时特别顺手。

### get-pip.py

解释器太旧、或者 `ensurepip` 被发行版裁掉了，就用官方脚本。

```powershell
curl -o get-pip.py https://bootstrap.pypa.io/get-pip.py
python get-pip.py
```

脚本会把 pip 及几个基础依赖一起装上。要指定版本可以带参数：

```powershell
python get-pip.py "pip<25"
```

执行前建议先下载再看内容，这个脚本会改系统目录，值得花两分钟确认来源。

### 发行版包

`apt install python3-pip` 这类方式装的是发行版维护的版本，一般落后几个大版本，但升级跟着系统走，适合服务器。代价是与系统的 Python 绑死，换解释器不会跟着换。

### 企业分发与离线

内网环境把 pip 的 wheel 下好，用 `--no-index --find-links` 装，全程不联网。

```powershell
pip download pip -d ./offline
python -m pip install --no-index --find-links ./offline pip
```

## 装在哪个解释器里

### python -m pip

这条规则值得刻进肌肉记忆：永远用 `python -m pip`，不要裸 `pip`。

裸 `pip` 解析的是 PATH 里第一个 `pip`，它可能属于另一个 Python。装完之后 import 报 `ModuleNotFoundError`，原因多半就在这里。

```powershell
python -m pip --version
# pip 26.1.2 from C:\...\Python313\Lib\site-packages\pip (python 3.13)
```

这一行同时给出了 pip 版本、安装路径、所属解释器。三件事一次确认。

### 多个解释器

Windows 上有 `py` 启动器，可以用它精确指定版本：

```powershell
py -3.12 -m pip install requests
py -0p                      # 列出所有已安装的解释器
```

Linux 上同理，写全路径或写带版本号的命令：`python3.12 -m pip`。

pip 自身也有一个通用选项可以改目标解释器，适合在脚本里统一调用：

```powershell
pip --python 3.12 install requests
```

它等价于先用那个解释器启动 pip，效果一样，但少写一层路径。

### 装错了怎么发现

```powershell
python -c "import sys; print(sys.executable)"
python -m pip show requests
```

`pip show` 里的 `Location` 如果不在当前解释器的 `site-packages` 下，就是装到别处去了。两条命令的输出放在一起看，问题一目了然。

## 升级与降级

### 常规升级

```powershell
python -m pip install --upgrade pip
```

升级 pip 是少数值得经常做的事，因为它的解析器和缓存逻辑一直在改。但不要盲目追最新，生产环境里锁定一个验证过的版本更稳。

### 降级

pip 偶尔会把某个包的解析破坏，或者与某个构建工具不兼容。这时可以退回指定版本：

```powershell
python -m pip install "pip==25.3"
```

版本号加引号，避免 shell 把 `==` 解释成别的东西。

### 升级失败的四种原因

权限不足。装系统目录时没提权，报 `Permission denied`。改用 `--user` 或进 venv。

文件被占用。Windows 上另一个进程持有 `pip.exe`，替换时会失败。关掉相关进程再试。

网络中断。下到一半断了会留下半成品，重跑一次通常就好。

pip 自身损坏。`pip` 目录残缺、`RECORD` 与文件对不上。这种情况升级会继续失败，走下一节的修复流程。

### 自检

pip 每周会检查一次有没有新版本，这个行为可以关掉：

```powershell
$env:PIP_DISABLE_PIP_VERSION_CHECK = "1"
```

在 CI 里建议关掉，避免多一次网络请求，也让日志更干净。

## 坏掉的 pip 怎么救

### ensurepip 修复

最省事的一条路，直接用解释器自带的副本覆盖：

```powershell
python -m ensurepip --upgrade
```

它不联网，不依赖现有 pip 是否可用，适合「pip 完全跑不起来」的场合。

### get-pip.py 强制重装

`ensurepip` 的版本太旧、或者它本身也被裁掉了，就用脚本。

```powershell
python get-pip.py --force-reinstall
```

`--force-reinstall` 会覆盖已有文件，把残缺状态拉回来。

### 手工清残骸

pip 的基本组成是 `site-packages` 下的 `pip` 目录，加上 `pip-<版本>.dist-info` 目录。两个都删掉，再跑 `ensurepip`，能解决大多数「版本字段对不上」的怪问题。

```powershell
python -c "import site; print(site.getsitepackages())"
```

先打印出路径，再进去删，别凭记忆找目录。

### zipapp 兜底

pip 提供单文件的可执行包 `pip.pyz`，不需要安装就能用：

```powershell
python pip.pyz --version
python pip.pyz install requests
```

环境彻底没救时，它能完成一次干净的安装，把 pip 重新装回去：

```powershell
python pip.pyz install --upgrade pip
```

### 最后的手段

新建一个同版本的虚拟环境，把它 `site-packages` 里的 pip 相关目录整个拷贝过去。做法粗暴但确定有效，适合无法联网又急需修复的机器。
