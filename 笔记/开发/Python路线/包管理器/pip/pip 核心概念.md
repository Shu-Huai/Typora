# pip 核心概念

使用 pip 会接触需求声明、索引产物、包元数据和已安装文件。这些内容采用不同格式；排查安装或导入问题时，需要分清它们各自记录什么。

![需求、索引、元数据、磁盘：四层各自的格式规范](Z:/Public/images/pip-metadata-layers.svg)

## 包与发行版

### 名字、版本、发行版

日常说的「包」在规范里其实是**发行版**（distribution），它有一个名字、一个版本，对应多个可下载的文件。`requests` 是名字，`2.32.3` 是版本，`requests-2.32.3-py3-none-any.whl` 是某个版本的一个具体产物。

名字在比较时会做正规化：大小写不敏感，`-`、`_`、`.` 视作同一个字符。所以 `Django`、`django`、`DJANGO` 是同一个包。

### 版本号的排序规则

PEP 440 定义了版本号的解析与比较，顺序大致是：

```text
1.0.dev1 < 1.0a1 < 1.0b1 < 1.0rc1 < 1.0 < 1.0.post1 < 1.1
```

几个容易踩的点。预发布版默认不参与解析，除非显式指定或加 `--pre`。`1.0.post1` 大于 `1.0`，因为 post 表示修 bug 的后续发布。`1.0+local` 这种本地版本号只用于同版本内的区分，索引上一般不会出现。

### wheel 与 sdist

两种产物。wheel 是已经构建好的、可直接解压的 zip；sdist 是源码包（通常是 tar.gz），装之前得先构建。

```text
requests-2.32.3-py3-none-any.whl     # 纯 Python，任何平台
numpy-2.1.3-cp313-cp313-win_amd64.whl # 与解释器、平台绑定
numpy-2.1.3.tar.gz                    # sdist，需要现场编译
```

优先选 wheel 是硬规则。sdist 意味着要在这台机器上跑构建后端，缺编译器、缺系统库都会失败，而且慢。

### 构建产物由谁定义

不是 pip 决定的，是包自己的 `pyproject.toml` 里声明的 `[build-system]`。pip 只负责按 PEP 517 调用那个后端，把它产出的 wheel 装进去。这条分工解释了为什么换构建后端能改变打包结果，而 pip 的版本几乎无关。

## 索引与产物

### simple 索引

pip 默认连 PyPI 的 simple 接口，它是每个包一个页面，列出该包所有可下载文件及其哈希。

```text
https://pypi.org/simple/requests/
```

页面结构由 PEP 503 规定，本质上是一个带 `<a>` 链接的 HTML。私有源只要实现这个格式，pip 就能用，不必装任何服务端组件。

### JSON 索引与元数据

较新的实现还会返回 PEP 691 的 JSON 格式，用 `Accept` 头协商。另一个更实用的扩展是 PEP 658：索引可以直接提供 `.metadata` 文件，pip 拿到依赖信息就不必下载整个 wheel。

这直接决定了 `pip install` 的速度差异。支持 PEP 658 的镜像，解析阶段只拉几 KB；不支持的，每个候选包都要下几十 MB 才能读出依赖。

### 文件名里的 tag

wheel 的文件名由三段 tag 组成：

```text
{name}-{version}(-{build})?-{python tag}-{abi tag}-{platform tag}.whl
```

`py3-none-any` 是纯 Python，任何环境都能用。`cp313-cp313-win_amd64` 限定 CPython 3.13、Windows x64。装不上某个包时，先在 `pip debug --verbose` 的输出里找有没有对应的 tag，比反复重试有效。

### 本地目录

`--find-links` 指向一个目录或网页，pip 会把它当作候选来源。它适合离线安装，也适合装自己构建的包。

```powershell
pip install --no-index --find-links ./wheels -r requirements.txt
```

`--no-index` 是关键，不加它 pip 仍会去连索引，离线环境下会卡在超时上。

## 元数据

### METADATA 的字段

wheel 里的 `*.dist-info/METADATA` 遵循 core metadata 规范，几个字段决定安装行为：

| 字段 | 作用 |
| --- | --- |
| `Name` / `Version` | 身份 |
| `Requires-Python` | 兼容的 Python 范围 |
| `Requires-Dist` | 依赖，可带 marker 与 extra |
| `Provides-Extra` | 声明可选依赖组 |
| `Summary` / `Author` | 展示信息，不参与安装 |

### Requires-Dist 与 marker

一条依赖长这样：

```text
Requires-Dist: colorama; sys_platform == "win32"
Requires-Dist: pytest>=7; extra == "test"
```

分号后面是 marker，用环境变量或 extra 做条件。pip 在当前环境下逐个求值，为假就整条跳过。所以同一份 wheel 在 Windows 和 Linux 上装出来的依赖集合可能不同，这是设计如此。

### Requires-Python

它是硬门槛。包声明 `>=3.9`，当前解释器是 3.8 时 pip 会直接跳过这个版本，去找更旧的可用版本；都不可用就报 `No matching distribution found`。

`--ignore-requires-python` 能强行装，但它绕过的是一个真实约束，装完大概率在运行时炸掉。

### extras

`pip install "requests[socks]"` 里的方括号就是 extra。它的实现是把 `extra == "socks"` 的 `Requires-Dist` 一并纳入，并不是另一套机制。

写 extra 时注意引号，shell 会把方括号当成通配符。

### entry points

命令行工具的命令名来自 `entry_points.txt`，安装时 pip 据此在前缀的 `Scripts/` 或 `bin/` 下生成一个启动脚本。这也解释了为什么有些包装完没有命令可用：入口没声明，或者脚本目录不在 PATH 里。

## 落点与注册

### site-packages 的组成

装一个包，会往 `site-packages` 里放三类东西：包代码目录、`*.dist-info` 元数据目录、以及可能有的 `.data/` 内容（脚本、数据文件）。Debian 系把系统级目录叫 `dist-packages`，只是名字不同。

### dist-info 三件套

```text
requests/
requests-2.32.3.dist-info/
├── METADATA
├── WHEEL
├── RECORD
└── entry_points.txt
```

`METADATA` 决定「谁依赖我」，`RECORD` 决定「我装了哪些文件」，`WHEEL` 记录格式版本与 tag。三者缺一个，pip 对这个包的认知就会残缺。

### RECORD 与卸载

卸载时 pip 读 `RECORD`，逐行删文件，删完再清理空目录。所以：

手工拷进去的文件不会被卸载，因为它们不在清单里。

安装过程中被其他工具改动过的文件，哈希会对不上，卸载仍会照删，但 `pip check` 可能报异常。

### scripts 与 PATH

命令脚本装在解释器前缀下的 `Scripts`（Windows）或 `bin`（Unix）。这个目录不一定在 PATH 里，pip 会给出警告但不会自动改环境变量。venv 的设计恰好解决了这点：激活后它会把 `Scripts` 前置。

## 依赖关系

### 直接与传递

`pip install requests` 装的不止 requests，还有 urllib3、certifi、charset-normalizer、idna。这四层关系里，只有第一层是你声明的，其余是 METADATA 里带出来的。

`pip freeze` 输出的是全部已装包，它不区分哪些是直接的、哪些是传递的。这也是为什么用它当锁文件会有问题：下次装的时候，所有包都被当成直接依赖。

### 依赖图不是树

同一个包被多个上游依赖是常态，于是形成有向图。pip 的解析就是在图上找一组版本赋值，使所有边都成立。图里出现环并不罕见（A 依赖 B，B 又依赖 A 的旧版本），pip 能处理，但会让冲突信息读起来更绕。

### 冲突

pip 不阻止你装出一套矛盾的环境。它只在**本次安装**范围内保证一致：这次装的东西互相兼容，但可能与之前装的东西冲突。

```powershell
pip install "urllib3<2"
pip install requests           # requests 要 urllib3>=1.21.1,<3，兼容
pip install "botocore==1.34.0" # 若它要 urllib3<1.27，此时环境就矛盾了
pip check                      # 只报告，不修复
```

### 可选依赖

extras 与 extras 之间也可能冲突：A 的 `[all]` 把一堆包拉进来，其中两个互斥。这类问题只能在声明层面解决，安装器无从下手。
