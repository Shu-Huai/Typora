# pip 配置与网络

pip 的索引、代理、证书和超时设置可以写在配置文件、环境变量或命令行参数中。配置未生效时，先检查来源和覆盖顺序。

![配置的五个来源，优先级从下往上](Z:/Public/images/pip-config-layers.svg)

## 配置文件的分层

### 三层与优先级

| 层 | 作用范围 | 典型用途 |
| --- | --- | --- |
| 全局 | 整台机器所有用户 | 企业统一索引、证书 |
| 用户 | 当前用户所有环境 | 个人镜像、镜像源 |
| 站点 | 单个虚拟环境或解释器 | 项目级覆盖 |

生效优先级从高到低是：命令行、环境变量、站点配置、用户配置、全局配置。

注意站点层排在最前。它藏在虚拟环境目录里，换环境就跟着换，排查时最容易被忽略。

### 路径在哪

Windows：

```text
全局  C:\ProgramData\pip\pip.ini
用户  C:\Users\<你>\AppData\Roaming\pip\pip.ini
站点  <venv>\pip.ini
```

Unix：

```text
全局  /etc/pip.conf
用户  ~/.config/pip/pip.conf     # 遵循 XDG
用户  ~/.pip/pip.conf            # 旧路径，仍会读
站点  <venv>/pip.conf
```

不确定时直接问 pip：

```powershell
pip config debug
```

它会把三层路径、文件是否存在、以及每一层里解析出的键值都列出来。这比凭记忆找文件可靠得多。

### 文件里写什么

INI 格式，节名对应命令分组，跨命令的配置放在 `[global]`。

```ini
[global]
index-url = https://mirrors.example.com/pypi/simple
trusted-host = mirrors.example.com
timeout = 60
retries = 5

[install]
no-warn-script-location = true
```

键名就是把命令行参数去掉前导 `--`，中间的 `-` 保留。`--index-url` 写作 `index-url`。

## 环境变量

### 映射规则

任何参数都能用环境变量给：加 `PIP_` 前缀，转大写，`-` 换成 `_`。

```powershell
$env:PIP_INDEX_URL = "https://mirrors.example.com/pypi/simple"
$env:PIP_TIMEOUT = "60"
$env:PIP_NO_CACHE_DIR = "1"
```

布尔型参数用 `1`、`true`、`yes` 都算真。列表型参数用空格分隔。

### 优先级与陷阱

环境变量高于所有配置文件，低于命令行。这个顺序意味着一件事：环境里残留的 `PIP_INDEX_URL` 会盖掉你刚在配置文件里写的东西，且不会有任何提示。

```powershell
Get-ChildItem env:PIP_*
```

排查配置不生效时，先跑这条。

### 值得记住的几个

| 变量 | 作用 |
| --- | --- |
| `PIP_INDEX_URL` | 索引地址 |
| `PIP_EXTRA_INDEX_URL` | 追加索引 |
| `PIP_CONFIG_FILE` | 指定配置文件，设为 `os.devnull` 可禁用全部配置 |
| `PIP_NO_CACHE_DIR` | 禁用缓存 |
| `PIP_DISABLE_PIP_VERSION_CHECK` | 关掉升级提示 |
| `PIP_REQUIRE_VIRTUALENV` | 非虚拟环境直接拒绝安装 |
| `PIP_CERT` | 自定义 CA 证书 |

`PIP_REQUIRE_VIRTUALENV` 值得在个人机器上常开，它能挡住误装系统环境的操作。

## 索引

### 替换与追加

```powershell
pip install -i https://mirrors.example.com/pypi/simple requests
pip install --extra-index-url https://pypi.org/simple requests
```

`-i` 替换默认索引，`--extra-index-url` 追加。国内环境通常只需要替换。

### 私有源

企业内网一般用 `devpi`、`Nexus`、`Artifactory` 之类做代理或托管。它们的 simple 接口要能被 pip 读取，同时需要处理认证。

```ini
[global]
index-url = https://user:pass@repo.example.com/simple
```

把密码写进配置文件不安全，更好的做法是用 `keyring`：

```powershell
pip config set global.index-url https://repo.example.com/simple
pip install keyring
```

装好 keyring 后，pip 在需要认证时会向它查询凭据，不再明文落盘。

### 依赖混淆

`--extra-index-url` 有一个不太显眼的风险：pip 会从所有源里挑版本最高的那个，不看来源。

内部包 `company-utils 0.9.0` 放在私源，如果公网上有人发了同名的 `company-utils 9.0.0`，pip 会优先选公网的那个。这是典型的依赖混淆攻击面。

缓解办法只有一条：单一可信源。私源做全量代理，`--extra-index-url` 不要指向公网。

## 证书与代理

### 自签证书

内网镜像常用自签证书，两条路。

把 CA 证书交给 pip：

```powershell
pip install --cert ./internal-ca.pem requests
```

或者信任该主机，跳过校验：

```powershell
pip install --trusted-host repo.example.com requests
```

第二种只建议在无法拿到证书时用。它关掉的是对中间人的防护，等同于把内网流量当明文。

系统层面还能通过环境变量让所有 TLS 库共用证书：

```powershell
$env:REQUESTS_CA_BUNDLE = "C:\certs\internal-ca.pem"
$env:SSL_CERT_FILE = "C:\certs\internal-ca.pem"
```

### 企业代理

```powershell
pip install --proxy http://proxy.example.com:8080 requests
```

或者用环境变量，它同时影响 pip 与其他工具：

```powershell
$env:HTTP_PROXY = "http://proxy.example.com:8080"
$env:HTTPS_PROXY = "http://proxy.example.com:8080"
$env:NO_PROXY = "localhost,127.0.0.1,.internal"
```

`NO_PROXY` 里的域名不走代理。内网源通常要加进去，否则流量绕一圈代理反而失败。

### 客户端证书

双向 TLS 的环境需要给 pip 指定客户端证书：

```powershell
pip install --client-cert ./client.pem requests
```

## 离线与内网分发

### wheelhouse

最朴素也最可控的方案：预先下载好全部 wheel，放在一个目录里。

```powershell
pip download -r requirements.txt -d ./wheels --only-binary=:all:
pip install --no-index --find-links ./wheels -r requirements.txt
```

第一条在有网的机器上跑，第二条在离线机器上跑。`--no-index` 必须加，否则 pip 仍会尝试连索引，在无网环境里卡到超时。

跨平台准备产物时要指定平台：

```powershell
pip download numpy -d ./wheels --only-binary=:all: `
  --platform win_amd64 --python-version 3.13 --implementation cp
```

### 内网镜像

规模大一点就用 `devpi` 做缓存代理，或者用 `bandersnatch` 镜像 PyPI 全量。它们的好处是保留索引语义：安装命令不变，只改 `index-url`。

### 缓存复用

pip 的 HTTP 缓存本身就能当半个离线源，前提是没有清过。

```powershell
pip cache dir
pip install --no-index --find-links "$(pip cache dir)\wheels" requests
```

缓存里的 wheel 是解包前的原始文件，`--find-links` 能直接读。但它只包含装过的包，覆盖不了全部依赖树，不能替代 wheelhouse。

### 一条可用的内网配置

```ini
[global]
index-url = https://repo.internal/simple
trusted-host = repo.internal
timeout = 60
retries = 5
require-virtualenv = true
disable-pip-version-check = true
```

这个配置假设私有源做了全量代理，因此不需要 `extra-index-url`，也就没有依赖混淆的风险。
