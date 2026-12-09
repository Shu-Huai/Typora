# pip 总览

pip 是 Python 的包安装工具。它从索引查找候选版本、解析依赖，再把文件安装到目标环境。环境隔离和跨语言依赖管理需要其他工具配合。

![pip install 的四个阶段](Z:/Public/images/pip-install-pipeline.svg)

## 它的位置

### 一个安装器的三件事

取候选、定版本、落盘。每一步都有明确的失败方式：索引不通是网络问题，版本无解是约束问题，落盘失败是权限或磁盘问题。排错时先判断停在哪一步，比读完整段输出快。

### 名字与出身

pip 最初叫 pyinstall，2008 年由 Ian Bicking 写出，改名时取了个递归缩写：

> Pip Installs Packages

后来由 PyPA 接手维护，成为 Python 包装卸的事实标准。它的命令行风格（`install`、`uninstall`、`freeze`、`download`）被后来的工具大量沿用。

### 随 Python 一起到来

从 Python 3.4 起，CPython 自带 `ensurepip`，装完解释器就能用 `python -m pip`。Windows 官方安装器默认勾选 pip；Linux 发行版把它拆成单独的包，`apt install python3-pip` 才有。

这带来一个常见困惑：机器上可能有四五个 pip。`python -m pip --version` 打印的那一行会告诉你正在用的是哪个解释器下的哪一份。

### 不归它管的部分

不建虚拟环境，那是 `venv` 的事。不做锁文件，`pip freeze` 输出的是当前环境的快照，不是求解结果。不管系统级依赖，需要编译器和 `.so` 的包得自己准备。不管多语言，conda 管的那些非 Python 包它一概不碰。

## 一次安装的四步

### 取候选

默认从 PyPI 的 simple 索引取。索引页遵循 PEP 503，列出某个包的全部文件名；较新的实现还会返回 PEP 691 定义的 JSON 格式。每个文件旁边可能带一段元数据（PEP 658），有它就不必下载整个 wheel 才知道依赖。

```powershell
pip install requests --index-url https://pypi.tuna.tsinghua.edu.cn/simple
pip install requests --extra-index-url https://pypi.org/simple
```

`--extra-index-url` 会让两个源同时参与候选，同名包可能来自任意一个，这是依赖混淆的入口。企业环境里要求把所有索引都显式列出，别指望「主源没有就自动去备源」。

### 定版本

拿到候选之后，pip 要在所有约束下挑一组版本。这件事在形式上是一个约束满足问题：

$$
\text{Solution} = \left\{\, v_p \;\middle|\; \forall\,(p, \text{spec}) \in \text{Requires},\ v_p \models \text{spec} \,\right\}
$$

$v_p$ 是包 $p$ 选中的版本，$\text{spec}$ 是依赖方给出的版本区间，要求是选出的每个版本都满足所有指向它的区间。真实场景里还有 marker（平台、Python 版本）参与筛选，把不适用当前环境的依赖整条剔除。

### 拿产物

有 wheel 就直接解压，这是最快路径。只有 sdist 时，pip 会调 PEP 517 定义的构建后端，在一个临时隔离环境里装好构建依赖，现场编出 wheel。构建失败的原因几乎总是缺编译器或系统库，跟包本身无关。

```powershell
pip install numpy --only-binary=:all:     # 只要 wheel，编不出来就报错
pip install numpy --no-binary=:all:       # 强制从源码构建
```

### 落盘

解压出来的文件写进 `site-packages`，每个包留一个 `.dist-info` 目录，里面最关键的是 `RECORD`：一行一个文件路径加哈希。卸载时 pip 就照着这份清单删文件，删完再删目录。

这也解释了一个现象：手工往 `site-packages` 里拷的文件，pip 不认识，`pip uninstall` 也删不掉。

## 版本怎么定

### 指定符

PEP 440 定义的指定符，逗号表示交集。

| 写法 | 含义 | 典型用法 |
| --- | --- | --- |
| `==1.2.3` | 精确等于 | 生产环境钉版本 |
| `~=1.4.2` | 大于等于 1.4.2 且小于 1.5 | 允许补丁级更新 |
| `>=1.2,<2` | 区间 | 库的兼容范围 |
| `!=1.2.3` | 排除某个版本 | 绕开有问题的发版 |
| `*` | 任意 | 几乎不该出现 |

`==1.2.3` 与 `==1.2.3.*` 不同，后者是前缀匹配，写错会放进一堆不该放的小版本。

### 约束文件

`-c` 引入的约束文件只限制版本，不安装包。这在「我只想装 A，但要让 A 用 B 的某个版本」时有用。

```text
# constraints.txt
urllib3<2
```

```powershell
pip install -r requirements.txt -c constraints.txt
```

约束与依赖声明冲突时，pip 报错而不是二选一，这个行为是刻意的：约束代表团队的硬要求，不该被悄悄放宽。

### 回溯式求解

pip 的解析器从 20.3 起默认用回溯算法：先按偏好选一个版本，推导下去，遇到冲突就退回上一个决策点换一个版本。

#### 代价从哪来

回溯的代价随依赖深度组合爆炸。装一个包时可能没事，装三十个就慢到不可接受。常见诱因是某个包给了一个过窄的上限，把整棵子树逼进死胡同。

`--no-deps` 能绕开解析，但它也绕开了正确性：依赖不装，运行时才报 `ModuleNotFoundError`。

#### 冲突信息怎么读

报 `ResolutionImpossible` 时，错误里会列出互相矛盾的依赖链，形如「A 需要 B>=2，但 C 需要 B<2」。读懂这两条链就够了，通常把其中一条放宽即可，不必逐条试。

```powershell
pip install "package==1.0" -v     # 详细日志会打印每一步的取舍
```

### 预发布与二进制偏好

默认跳过预发布版（`1.0.0b1` 这类）。要装就显式写版本号或加 `--pre`。

`--prefer-binary` 是个折中：优先选有 wheel 的较旧版本，而不是非要最新的源码版。在需要编译的包上，这个选项常常能把十分钟变成十秒。

### 锁的缺位

`pip freeze` 输出的是「已经装上的东西」，格式像 requirements，语义是快照。它不记录哪些是直接依赖，也不记录为什么选这个版本，换一台机器重装时只是照抄一份当时的结论。

较新的 pip 提供了实验性的 `pip lock`，产出 `pylock.toml`：

```powershell
pip lock -r requirements.txt -o pylock.toml
```

它的说明里写得很直白：生成结果只对当前的 Python 版本和平台有效。跨平台的确定性仍然要另想办法。

## 环境边界

### venv 与 --user

默认装进「当前解释器的 site-packages」。要么先激活虚拟环境，要么加 `--user` 装进用户目录。后者在共享机器上常见，代价是所有项目共用一份。

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

用 `python -m pip` 而不是裸 `pip`，是为了保证 pip 和解释器是同一套。PATH 里排前面的 `pip` 可能属于另一个 Python。

### --target 与 --prefix

`--target` 把包装到指定目录，不碰 `site-packages`。打包成 Lambda 层、做离线分发包时常用。它的坑是依赖不会自动隔离，多个 `--target` 装到同一目录会互相覆盖。

```powershell
pip install -r requirements.txt --target ./vendor
```

### PEP 668

Debian 12、Ubuntu 23.04 之后的系统 Python 被标记为「外部管理」，直接 `pip install` 会被拒绝：

```text
error: externally-managed-environment
```

这是发行版在保护系统包管理器。正确做法是建虚拟环境；`--break-system-packages` 能强行通过，但系统升级时可能把 Python 弄坏，只适合一次性容器。

### 哪个 pip 在干活

```powershell
pip --version
pip debug --verbose      # 打印兼容标签、配置来源、环境信息
```

`pip debug --verbose` 的输出里有一段是它支持的 wheel 标签（`cp313-cp313-win_amd64` 之类）。装不上某个 wheel 时，先看这里有没有对应的标签，比反复重试有效。

## 日常命令

### 看

| 目的 | 命令 |
| --- | --- |
| 列出已装包 | `pip list` |
| 只看可升级 | `pip list --outdated` |
| 只看没被依赖的 | `pip list --not-required` |
| 查某包详情 | `pip show requests` |
| 列出某包的文件 | `pip show -f requests` |
| 查可用版本 | `pip index versions requests` |
| 检查依赖是否自洽 | `pip check` |
| 环境快照 JSON | `pip inspect` |

### 取

```powershell
pip download -r requirements.txt -d ./wheels      # 只下载
pip wheel -r requirements.txt -w ./wheels         # 只构建 wheel
pip install --no-index --find-links ./wheels -r requirements.txt
pip cache dir
pip cache info
pip cache list
pip cache purge
```

`download` 加 `wheel` 组合，是内网离线安装的标准做法：联网机器上把产物备齐，内网机器上 `--no-index --find-links` 只从本地目录找。

缓存分两部分：HTTP 响应缓存和本地构建出的 wheel。`pip cache list` 只看得到后者，前者在 `pip cache info` 的总量里。

### requirements 的两种用法

生成与还原。

```powershell
pip freeze > requirements.txt
pip freeze --exclude-editable > requirements.txt
pip install -r requirements.txt
pip install -e .                      # 可编辑安装本地项目
pip install -r requirements.txt --require-hashes
```

`--require-hashes` 会要求每一项都带哈希且版本精确，任何一处缺哈希就整体拒绝。这是唯一能让 pip 防住索引被替换的模式，代价是维护成本高，通常由工具自动生成。

### 配置三层

| 层级 | Windows | Linux / macOS |
| --- | --- | --- |
| 全局 | `%PROGRAMDATA%\pip\pip.ini` | `/etc/pip.conf` |
| 用户 | `%APPDATA%\pip\pip.ini` | `~/.config/pip/pip.conf` |
| 环境 | `%VIRTUAL_ENV%\pip.ini` | `$VIRTUAL_ENV/pip.conf` |

```ini
[global]
index-url = https://pypi.tuna.tsinghua.edu.cn/simple
timeout = 60
```

改完用 `pip config debug` 确认哪个文件生效。环境变量（`PIP_INDEX_URL`、`PIP_TIMEOUT`）优先级高于配置文件，CI 里改这个最省事；`PIP_CONFIG_FILE` 可以整体换掉配置文件的位置，适合把配置随镜像一起分发。

## 排错

### 报错对照

| 报错 | 含义 | 处理 |
| --- | --- | --- |
| `externally-managed-environment` | PEP 668 保护 | 建虚拟环境，别用 `--break-system-packages` |
| `ResolutionImpossible` | 约束冲突 | 读错误里的两条链，放宽其中一条 |
| `No matching distribution found` | 当前平台无可用产物 | 查 `pip debug --verbose` 的标签，或换 Python 版本 |
| `Failed building wheel for X` | 缺编译器或系统库 | 装构建工具，或改 `--prefer-binary` |
| `SSLError` / `CERTIFICATE_VERIFY_FAILED` | 证书链不完整 | 配企业根证书，或 `--cert` 指定 PEM |
| `Read timed out` | 网络慢或源不稳 | `--timeout 60 --retries 5`，或换镜像 |
| `ERROR: Cannot uninstall ...` | 文件被占用或权限不足 | 关掉占用进程，或用管理员终端 |
| 装完导入仍报错 | 装到了另一个解释器 | 用 `python -m pip` 重装 |

### 缓存与网络

```powershell
pip install -r req.txt --no-cache-dir          # 绕过缓存，排查「缓存里的是旧包」
pip install -r req.txt --index-url https://mirror/simple --trusted-host mirror
pip config set global.timeout 60
```

`--trusted-host` 是对 http 源或自签证书站点的最小让步，它的语义是「这个主机的证书不校验」，比全局关校验安全得多。

### 冲突与残留

pip 装包时不检查整个环境是否自洽，它只管这次要装的东西。时间一长会出现两类残留：被替换下来的旧版本文件（正常卸载会清）、以及没人依赖但也没人删的孤儿包。

```powershell
pip check                      # 只报告，不修复
pip install --upgrade --force-reinstall requests
pip uninstall -y requests
pip list --not-required        # 找出当前没被任何包依赖的
```

`pip check` 的非零退出码可以直接用作 CI 的一道门，前提是环境本身是干净的。在混装过的老环境里，它通常会一口气报出十几条，这时候重装环境比逐条修更快。

![PyPI：pip 的默认索引](Z:/Public/images/logo-pypi.svg)

## 文档地图

八篇分开写，各有各的落点。想弄清一个包从需求变成磁盘文件的全过程，先看 [[pip 核心概念]] 里的四层划分，再看 [[pip 原理与数据结构]] 把流水线、wheel 格式与缓存串起来。

命令用不熟的时候查 [[pip 命令速查]]，那里面按场景分了安装、查看、缓存、导出几组表格。依赖装不上或者版本被意外压低，[[pip 依赖解析与版本]] 解释了条件怎么表达、回溯怎么做、冲突链怎么读。

要维护一份能给 CI 用的依赖清单，[[pip requirements 规范]] 讲清了 `-r` 与 `-c` 的分工、哈希怎么加、分层文件怎么组织。索引、代理、自签证书与企业内网这类事放在 [[pip 配置与网络]]。

环境本身出问题——pip 没了、版本越升越乱、系统 Python 被发行版保护——从 [[pip 安装与升级]] 的修复流程走。跨平台的编译失败、Windows 长路径、容器构建缓存这些实战细节，集中在 [[pip 实战与排错]]。
