# uv 安装与升级

uv 以独立可执行文件分发。安装后需要确认文件位置和 PATH；升级方式则取决于最初使用的安装渠道。

## 装之前

### 平台支持

Windows 10 及以上、macOS 12 及以上、主流 Linux 发行版的 x86_64 与 aarch64 都在支持范围内。要求不高，因为它是静态链接的，不依赖系统里的 Python 或 OpenSSL。

### 磁盘与路径

程序本体只有几十 MB，但缓存会长到几十 GB。安装前值得先决定缓存放哪个盘，理由在[[uv 原理与数据结构]]里讲过：缓存与项目不同卷时，硬链接退化成复制，速度和占用都变差。默认位置分布如下。

| 内容 | Windows | macOS / Linux |
| --- | --- | --- |
| 可执行文件 | `%USERPROFILE%\.local\bin\uv.exe` | `~/.local/bin/uv` |
| 用户配置 | `%APPDATA%\uv\uv.toml` | `~/.config/uv/uv.toml` |
| 缓存与解释器 | `%LOCALAPPDATA%\uv\` | `~/.cache/uv/` |

想改位置随时可以用 `UV_CACHE_DIR` 或配置项 `cache-dir`，不必在安装时决定。

### 需要先装 Python 吗

不需要。uv 能自己下载解释器，`uv python install 3.13` 就够了。系统里已有的 Python 也不会被接管或修改。

### 与其他 uv 共存

多个 uv 同时存在是可行的，但 PATH 顺序决定谁生效。`uv self update` 只更新它自己所在的那份，所以「更新了但版本没变」通常意味着 PATH 里排在前面的不是刚更新的那个。

## 四种安装方式

### 官方脚本

最直接，产物落在 `~/.local/bin`。

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

国内网络下 `astral.sh` 和 GitHub 都可能慢。可以先把脚本下载下来看清内容再执行，脚本里安装包的地址可以换成镜像，这是审计友好的做法。

### 包管理器

系统包管理器装的好处是跟着系统一起升级，坏处是版本往往落后。

![winget：Windows 上的包管理器入口](Z:/Public/images/logo-winget.svg)

```powershell
winget install --id=astral-sh.uv -e
scoop install uv
```

```bash
brew install uv
```

企业环境里如果已经有软件分发系统，走它比走脚本更合适，因为这类系统通常自带版本审计与回滚。

### pip 安装

```powershell
pip install uv
```

它把 uv 装进某个 Python 环境，适合「只在这个项目里用」或者临时试一下。缺点是与那个环境绑定，切换环境后命令就找不到了。

### 容器与离线

官方镜像在 `ghcr.io/astral-sh/uv`，可以直接拷进镜像。

```dockerfile
FROM ghcr.io/astral-sh/uv:0.11 AS uv

FROM python:3.12-slim
COPY --from=uv /uv /uvx /bin/
```

离线环境就先在有网的机器上下载对应平台的二进制，拷过去放进 PATH。单文件、无依赖，拷贝即完成安装。

## 产物落在哪

### 二进制的实际位置

官方脚本装完是 `%USERPROFILE%\.local\bin\uv.exe`。winget 装的在 `%LOCALAPPDATA%\Microsoft\WinGet\Packages\` 下，由 shim 转到 PATH。pip 装的在对应环境的 `Scripts/` 里。

```powershell
Get-Command uv          # 当前生效的是哪个
uv --version
```

### PATH 怎么生效

脚本安装会自动把 `~/.local/bin` 加进用户 PATH。已经开着的终端不会自动继承，需要新开一个窗口。这是「装完了却说命令不存在」的第一号原因。

如果新开窗口仍不生效，检查 PATH 里到底有没有这个目录：

```powershell
$env:PATH -split ';' | Select-String '\.local\\bin'
```

没有就手工加，加完同样要新开终端。

### 配置与缓存

首次运行时会创建配置目录与缓存目录，都不大。移动缓存到别的盘：

```powershell
setx UV_CACHE_DIR "D:\uv-cache"
```

`setx` 写入用户环境变量，对已经打开的终端同样不生效。临时会话用 `$env:` 更直接。

### 多份 uv 的排查

```powershell
Get-Command uv -All | Select-Object Source
```

这条会列出 PATH 中所有叫 uv 的可执行文件，顺序就是生效顺序。要统一版本，删掉多余的那几份，或者调整 PATH 顺序。

## 升级

### self update

```powershell
uv self update
```

它只管自己。pip 装的不能这样升级，要用 `pip install --upgrade uv`；包管理器装的要用管理器的升级命令。混用会得到一份奇怪的组合：二进制是新的，但 PATH 里生效的还是旧的。

### 通道对应关系

| 安装方式 | 升级命令 |
| --- | --- |
| 官方脚本 | `uv self update` |
| winget | `winget upgrade astral-sh.uv` |
| scoop | `scoop update uv` |
| brew | `brew upgrade uv` |
| pip | `pip install --upgrade uv` |
| Docker | 换镜像 tag |

### CI 里钉版本

不要用 `latest`。uv 的 0.x 阶段仍有行为变化，`--locked` 与 `--frozen` 的边界、锁格式的 `revision` 都可能调整。CI 里钉具体版本，升级是一次显式的提交。

```yaml
- uses: astral-sh/setup-uv@v5
  with:
    version: "0.11.21"
    enable-cache: true
```

### 升级前看什么

跨 minor 版本时看 release notes 里的 Breaking 段；检查 `uv.lock` 的 `revision` 是否有变化；在 CI 的副本分支上跑一次 `uv sync --locked`。三件事做完，升级基本不会有意外。

## 卸载

### 三层清理

```powershell
uv cache clean          # 先清缓存，这是占用最大的一块
uv self uninstall       # 移除二进制与 PATH 条目
```

官方脚本装的用 `uv self uninstall`；包管理器装的用管理器卸载；pip 装的用 `pip uninstall uv`。

### 残留

`uv self uninstall` 会删掉二进制和解释器目录，但用户配置 `%APPDATA%\uv\` 通常保留。想彻底干净就手工删掉这个目录。缓存目录同理，`uv cache clean` 之后目录本身可能还在。

这三处都不大，除非确定不再用 uv，一般留着无妨，重装时还能继承配置。
