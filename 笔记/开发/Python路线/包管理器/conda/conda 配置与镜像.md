# conda 配置与镜像

conda 通过 `.condarc` 配置 channel、网络超时等选项，也可以用环境变量覆盖对应设置。修改后要检查最终生效的值。

![channel 的顺序就是优先级，strict 与 flexible 的取舍集中在这里](Z:/Public/images/conda-channels.svg)

## 配置文件在哪

### 三层位置

```text
系统级    C:\ProgramData\conda\.condarc
用户级    C:\Users\<你>\.condarc
环境级    <prefix>\.condarc
```

Unix 上是 `/etc/conda/.condarc`、`~/.condarc`、`<prefix>/.condarc`。环境级优先级最高，系统级最低。

```powershell
conda config --show-sources
```

这条命令会列出所有被读取的文件与其中的键值，比逐个找文件快。

### 文件格式

YAML，键名扁平，没有分组。

```yaml
channels:
  - conda-forge
  - defaults
channel_priority: strict
show_channel_urls: true
auto_activate_base: false
```

`conda config --set` 会替你写这个文件，手工编辑也可以，注意 YAML 缩进。

### 环境变量

`CONDARC` 可以指定一个额外的配置文件，`CONDA_` 前缀的变量可以覆盖单个设置。

```powershell
$env:CONDA_CHANNEL_PRIORITY = "strict"
$env:CONDA_SSL_VERIFY = "false"
```

环境变量优先级高于配置文件。临时排错时很方便，也容易变成「配置改了不生效」的元凶。

## 常用设置

### 显示与行为

| 键 | 作用 |
| --- | --- |
| `show_channel_urls` | 安装时标出包来自哪个 channel |
| `always_yes` | 跳过确认提示 |
| `changeps1` | 提示符是否显示环境名 |
| `auto_activate_base` | 打开终端是否自动进 base |
| `report_errors` | 出错时上传匿名报告 |

`show_channel_urls: true` 建议常开。它让「这个包从哪来的」变成可见信息，排查 channel 混用时省很多事。

### 目录

| 键 | 作用 |
| --- | --- |
| `envs_dirs` | 新环境放哪，可写多个 |
| `pkgs_dirs` | 包缓存放哪，可写多个 |

把这两项指到空间大的盘，是 Windows 上最常见的一次性优化：

```yaml
envs_dirs:
  - D:\conda\envs
pkgs_dirs:
  - D:\conda\pkgs
```

注意缓存与环境的文件系统要一致，否则硬链接退化成复制，空间翻倍。

### 求解与网络

| 键 | 默认 | 说明 |
| --- | --- | --- |
| `channel_priority` | `flexible` | 建议改 `strict` |
| `solver` | `libmamba` | 新版本默认，无需改 |
| `remote_read_timeout_secs` | 60 | 网络慢时调大 |
| `remote_connect_timeout_secs` | 9.15 | 连接超时 |
| `remote_max_retries` | 3 | 重试次数 |
| `ssl_verify` | `true` | 自签证书场景才关 |

## 镜像

### 为什么需要

`defaults` 与 `conda-forge` 的服务器都在境外，拉 `repodata.json` 常常是主要耗时。国内镜像把这份索引与包文件同步到本地，速度差别明显。

### 配置方式

镜像站一般给出完整的 `.condarc` 片段，核心是三件事：替换 channel 地址、加 `default_channels`、开 `show_channel_urls`。

```yaml
channels:
  - conda-forge
  - defaults
default_channels:
  - https://mirrors.example.com/anaconda/pkgs/main
  - https://mirrors.example.com/anaconda/pkgs/r
custom_channels:
  conda-forge: https://mirrors.example.com/anaconda/cloud
show_channel_urls: true
```

`default_channels` 改写 `defaults` 这个名字背后的实际地址，`custom_channels` 改写具名 channel 的地址。两者都不改变你命令里的写法，`conda install -c conda-forge` 依然有效。

### 怎么确认生效

```powershell
conda config --show channels
conda install numpy --dry-run
```

第二条的输出里，每个包后面会标出来源 URL。看到镜像域名就说明生效了。

### 镜像的三个坑

同步延迟。镜像不是实时的，刚发布的包可能要等几小时到一天。

子目录不全。有的镜像只同步 `main` 与 `conda-forge`，缺 `msys2` 时 Windows 上的编译工具链装不上。

混用官方与镜像。两个来源的 `repodata.json` 内容不完全一致，混用时求解会看到两份候选，结果难以预测。

## 代理与证书

### 代理

```yaml
proxy_servers:
  http: http://proxy.example.com:8080
  https: http://proxy.example.com:8080
```

或者用环境变量 `HTTP_PROXY`、`HTTPS_PROXY`，它对 conda 与 pip 同时生效。

### 自签证书

```yaml
ssl_verify: C:\certs\internal-ca.pem
```

`ssl_verify` 可以指一个 PEM 文件，不只是布尔值。这比关掉校验安全得多：

```yaml
ssl_verify: false
```

关掉校验意味着任何中间人都能替换包内容。只在完全隔离的内网、且确认没有其他选择时使用。

### 离线

```powershell
conda install numpy --offline
```

`--offline` 只用本地缓存，不联网。前提是缓存里已有对应包，否则直接失败。适合断网环境验证「缓存够不够」。

## 一份可用的配置

```yaml
channels:
  - conda-forge
default_channels:
  - https://mirrors.example.com/anaconda/pkgs/main
  - https://mirrors.example.com/anaconda/pkgs/r
custom_channels:
  conda-forge: https://mirrors.example.com/anaconda/cloud
channel_priority: strict
show_channel_urls: true
auto_activate_base: false
remote_read_timeout_secs: 120
envs_dirs:
  - D:\conda\envs
pkgs_dirs:
  - D:\conda\pkgs
```

这份配置的前提是只用 conda-forge，并把默认来源换成镜像。`strict` 保证依赖链不会被拆到两个来源。

## 检查与重置

```powershell
conda config --show
conda config --show-sources
conda config --describe channel_priority
```

`--describe` 会给出某个键的说明与默认值，比翻文档快。

重置到默认：

```powershell
conda config --remove-key channels
```

只想删掉某一项时用 `--remove-key`，整份文件删掉会让所有自定义设置一起消失。

改完配置后，一个常见的错觉是「没生效」。先确认终端是不是旧的：环境变量与 shell 缓存都可能让旧值继续存在，重开一个窗口再试。
