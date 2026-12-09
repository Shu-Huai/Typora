# uv 配置与索引

uv 配置可以来自文件、环境变量和命令行，最终值取决于优先级。参数未生效时，应先检查是否被其他来源覆盖。

![配置的优先级阶梯](Z:/Public/images/uv-config-precedence.svg)

## 五层配置

### 层级表

从高到低是命令行、环境变量、项目配置、用户配置、内置默认值。合并方式是逐字段合并，不是整体替换：高优先级没提到的字段，继续往下一层取。

| 层级 | 载体 | 生命周期 | 典型用途 |
| --- | --- | --- | --- |
| ① 命令行 | `--index-url`、`--cache-dir` | 单次调用 | 临时覆盖、调试 |
| ② 环境变量 | `UV_CACHE_DIR`、`UV_LINK_MODE` | 进程及其子进程 | CI、容器、临时会话 |
| ③ 项目配置 | `pyproject.toml` 的 `[tool.uv]` 或项目根 `uv.toml` | 跟随仓库 | 项目专属索引、构建选项 |
| ④ 用户配置 | `%APPDATA%\uv\uv.toml` | 跟随机器 | 个人镜像、缓存位置 |
| ⑤ 默认值 | 内置 | 永久 | 兜底 |

### 同一设置的四处写法

看得出这不是四套机制。

```powershell
# ① 命令行
uv sync --cache-dir D:\uv-cache
# ② 环境变量
$env:UV_CACHE_DIR = "D:\uv-cache"
```

```toml
# ③ 项目配置（pyproject.toml 或 uv.toml）
[tool.uv]
cache-dir = "D:\\uv-cache"
```

```toml
# ④ 用户配置 %APPDATA%\uv\uv.toml（注意没有 [tool.uv] 前缀）
cache-dir = "D:\\uv-cache"
```

最后一条最容易写错。用户级 `uv.toml` 是顶层表，不加 `[tool.uv]`。把 `[tool.uv]` 抄进去，整个文件会被当成无关内容忽略，而且 uv 不报错。

### 项目级 uv.toml

两个位置同时存在时，`uv.toml` 优先于 `pyproject.toml`。这个设计给「不想往 `pyproject.toml` 里塞工具配置」的项目留了个干净出口。

### 不读 pip 配置

uv 不读 pip 的 `pip.ini` 或 `pip.conf`。只配了 pip 镜像的机器上，uv 首次运行会直接连 PyPI，表现是「突然变慢」或「超时」。上手第一件事就是把 pip 的配置搬过来。

## 谁放哪一层

### 分工原则

能跟着仓库走的放项目，属于这台机器的放用户级。

索引属于项目，不同项目可能依赖不同的私有源，镜像的选择还会影响锁里的 `source` 字段。缓存目录、链接方式、解释器偏好属于机器，它们是本地资源与本地性能的权衡。

### 示例

```toml
# 写在仓库里的 [tool.uv]
[tool.uv]
managed = true
default-groups = ["dev"]

[[tool.uv.index]]
url = "https://pypi.tuna.tsinghua.edu.cn/simple"
default = true

[tool.uv.sources]
internal = { index = "private" }
```

```toml
# 写在 %APPDATA%\uv\uv.toml 的机器偏好
cache-dir = "D:\\uv-cache"
link-mode = "hardlink"
python-preference = "managed"
```

### managed = false

它在「项目结构不标准、又想借用 uv 的解析能力」时有用，代价是 `uv run` 不再自动同步环境。开关一开，环境与声明脱节的风险就归你了。

## 索引

### 三种语义

索引配错的麻烦在于它是静默的：装成功了，但来源不是你以为的那个。三种写法对应三种不同的解析行为。

```toml
# ① 主索引：取代 PyPI
[[tool.uv.index]]
url = "https://mirror.example.com/simple"
default = true

# ② 额外索引：参与解析，与主索引并列
[[tool.uv.index]]
url = "https://extra.example.com/simple"

# ③ 显式索引：只有被 sources 点名时才用
[[tool.uv.index]]
name = "pytorch-cu124"
url = "https://download.pytorch.org/whl/cu124"
explicit = true
```

第二种最危险。额外索引参与全局解析，同名包可能来自任意一个源，这既是依赖混淆攻击的入口，也让「为什么版本和我预期的不一样」变得难以解释。企业环境优先用 `default` 或 `explicit`。

### 命令行的对应物

```powershell
uv add --default-index https://mirror.example.com/simple requests
uv add --index https://extra.example.com/simple requests
uv add --find-links ./wheels requests     # 本地目录，不走索引
```

### find-links

它是扁平索引，uv 假设其内容不可变。同名文件被替换后不会重新读取，要 `uv cache clean` 之后才生效。离线发版时把整个 wheel 目录拷过去，用 `--no-index --find-links` 组合。

## 认证

### 凭据的注入方式

私有索引的凭据有几种注入方式，选哪种看威胁模型和自动化程度。

#### 环境变量与 netrc

```powershell
# 环境变量：最简单，也最容易泄漏进日志
$env:UV_INDEX_USERNAME = "user"
$env:UV_INDEX_PASSWORD = "token"
```

`~/.netrc` 更稳妥，凭据不进命令行，也不进仓库。

```text
machine pypi.example.com
  login user
  password <token>
```

#### keyring 与 uv auth

要走系统钥匙串时，uv 支持 keyring 集成，用 `--keyring-provider` 或 `UV_KEYRING_PROVIDER` 指定实现。较新版本还提供了 `uv auth` 子命令做登录、查看与登出，凭据存在用户目录，不随进程泄漏。

### 发布 token

别用命令行参数传，它会被记进 shell 历史。

```powershell
$env:UV_PUBLISH_TOKEN = "pypi-..."
uv publish
```

### 代理与证书

走 HTTP 代理不用额外配置，uv 读 `HTTP_PROXY`、`HTTPS_PROXY`、`NO_PROXY` 三个标准变量，语义和 curl 一致。问题通常出在 `NO_PROXY` 上，各平台的匹配规则差异很大。稳妥的做法是同时覆盖 `localhost`、内网域名和镜像域名，漏掉镜像域名的表现是「本地直连能通，配了代理反而不通」。

企业内网的证书另有一套开关。代理做 TLS 拦截时，要么把根证书装进系统信任库，要么显式指定：`SSL_CERT_FILE` 指向 PEM 文件，或设 `UV_NATIVE_TLS=1` 让 uv 用系统证书存储。后者在 Windows 上通常是对的，因为组策略推送的证书不会出现在 Python 的 `certifi` 里。

### 凭据的硬规则

不要写进项目配置。`pyproject.toml` 会进版本库，`uv.toml` 也可能被提交。用户名可以写，密码和 token 不行。

### 常改的键

实际会被改动的项不多，记住这些够用。

| 键 | 建议层级 | 作用 |
| --- | --- | --- |
| `cache-dir` | 用户级 | 缓存位置，跨卷时必须改 |
| `link-mode` | 用户级 | 链接方式，跨卷时设 `copy` |
| `python-preference` | 用户级 | 是否优先用 uv 管理的解释器 |
| `default-groups` | 项目级 | 默认安装哪些依赖组 |
| `managed` | 项目级 | 是否让 uv 托管环境与锁 |
| `index`、`default-index` | 项目级 | 索引与镜像 |
| `find-links` | 项目级 | 本地扁平索引 |
| `cache-keys` | 项目级 | 路径依赖的重建触发条件 |
| `no-build` | 项目级 | 禁止源码构建，强制要求 wheel |
| `extra-build-dependencies` | 项目级 | 构建期需要的额外依赖 |

## 国内环境

### 一次性配齐

下面几项配齐，体验和在国外差别不大。两条是网络问题，一条是文件系统问题。

```toml
# %APPDATA%\uv\uv.toml
[[index]]
url = "https://pypi.tuna.tsinghua.edu.cn/simple"
default = true
```

```powershell
# 解释器下载走代理镜像
setx UV_PYTHON_INSTALL_MIRROR "https://gh-proxy.com/github.com/indygreg/python-build-standalone/releases/download"

# 缓存放到数据盘，避免与项目跨卷导致复制
setx UV_CACHE_DIR "D:\uv-cache"
```

都配好之后，`uv sync` 的耗时通常从分钟级降到秒级。

### 镜像怎么选

有些经验：清华源同步及时，阿里源带宽稳定，中科大源在某些网络下更快。索引 URL 必须以 `/simple` 结尾，漏掉这个后缀的表现是 404，不太容易一眼看穿地址写错了。

```toml
[[tool.uv.index]]
name = "aliyun"
url = "https://mirrors.aliyun.com/pypi/simple"
default = true
```

![PyPI：默认索引的上游](Z:/Public/images/logo-pypi.svg)

### 公私混合

项目同时要公共源和私有源时，推荐「私有源做默认、公共源做额外」。内部包名的解析权交给可信源，外部包仍然可达。

### 排错顺序

先看这次连的是哪个索引（`uv add -v` 会打印解析细节），再看缓存落在哪个盘（`uv cache dir`），最后才怀疑版本约束。
