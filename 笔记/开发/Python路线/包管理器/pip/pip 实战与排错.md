# pip 实战与排错

pip 安装失败时，可以先检查解释器是否正确，再看编译器、网络、证书、权限和文件占用。不同原因对应不同处理方法，单纯重试通常解决不了。

![包最终落在哪个目录，取决于用哪个解释器、以及有没有指定落点](Z:/Public/images/pip-install-targets.svg)

## 排错的分层方法

### 先分清是哪一层

一条命令从敲下到装完，经过的层是固定的：命令 → 配置 → 解释器 → 网络 → 构建 → 磁盘。报错文本基本能指向其中一层，先定位层，再找具体原因。

| 现象 | 大概率在哪一层 |
| --- | --- |
| `command not found` | 命令 |
| 配置改了不生效 | 配置 |
| 装完 import 不到 | 解释器 |
| 超时、证书错误、403 | 网络 |
| `Failed building wheel` | 构建 |
| `Permission denied`、`WinError 32` | 磁盘 |

### 日志怎么读

```powershell
pip install -vvv requests 2>&1 | Tee-Object -FilePath pip.log
```

`-vvv` 会打印每个请求的 URL、缓存命中情况、解析候选。日志里最该看的是三处：索引请求的响应状态、候选版本的筛选过程、以及构建输出里的最后一行错误。

### 四层归因

**命令层**：`pip` 指向了哪个可执行文件，`python -m pip` 是否一致。

**配置层**：`pip config debug` 的输出，环境变量有没有残留。

**解释器层**：`sys.executable` 与 `pip --version` 里的路径是否匹配。

**磁盘层**：目标目录的写权限、是否有进程持有文件句柄。

这四层里，前两层占了排查时间的大头，却最容易被跳过。

## Windows 上的老问题

### 长路径

Windows 默认路径上限 260 字符。包名长、虚拟环境又放在深层目录时，解包会失败：

```text
ERROR: Could not install packages due to an OSError: [Errno 2] No such file or directory
```

解决办法有两个层次。短期把 venv 放到较短的路径，例如 `C:\venvs\myproj`。长期在系统里开启长路径支持，注册表项 `HKLM\SYSTEM\CurrentControlSet\Control\FileSystem\LongPathsEnabled` 设为 `1`，同时确保 Python 与 pip 都是较新版本。

### 文件占用

```text
[WinError 32] 另一个程序正在使用此文件，进程无法访问。
```

典型原因是某个 Python 进程还开着，它加载了要替换的 `.pyd` 或 `.dll`。关掉所有相关进程再装。另一个来源是编辑器或杀毒软件扫描刚解包的文件，重试一次通常能过。

`--no-cache-dir` 有时能让这类失败绕过缓存目录里的占用，但不是根治。

### 编码与 BOM

requirements 文件带 BOM 时，第一行会被解析成奇怪的包名。用编辑器另存为 UTF-8 无 BOM。

包名里的中文、非 ASCII 路径也会触发各类编码告警，Windows 上把项目放在纯 ASCII 路径下最省事。

### 没有编译器

```text
error: Microsoft Visual C++ 14.0 or greater is required
```

包没有 Windows wheel、只有 sdist 时会走编译。可选方案：

装上 Visual Studio Build Tools 的 C++ 工作负载；或者更干脆，用 `--only-binary=:all:` 让它在解析阶段就失败，逼自己换一个带 wheel 的版本。

后者通常更划算：能提供 wheel 的包，维护质量一般也更好。

## 容器与 CI

### 镜像里的最小环境

官方 `python:3.13-slim` 没有编译器。装 numpy 这类有 wheel 的包没问题，碰到只有 sdist 的包就会构建失败。

```dockerfile
RUN pip install --no-cache-dir -r requirements.txt
```

如果确实需要构建，单独装 `build-essential`，或者用多阶段构建：构建阶段装工具，运行阶段只拷产物。

### 缓存挂载

BuildKit 可以把 pip 缓存挂进构建过程，跨层复用。

```dockerfile
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install --no-cache-dir -r requirements.txt
```

注意这里 `--no-cache-dir` 与缓存挂载并不矛盾：前者不让 pip 往镜像层里写缓存，后者把缓存放进构建缓存。

### 必须加的开关

```powershell
pip install --no-input --no-color --disable-pip-version-check `
  --exists-action=w --timeout 60 --retries 5 `
  -r requirements.txt
```

`--no-input` 防止 pip 在 CI 里等待交互而挂住；`--exists-action=w` 让文件冲突时直接覆盖；关掉版本检查能少一次网络请求。

### 可复现

CI 里最忌讳「昨天能过今天挂了」。手段按强度排：锁文件加哈希 > 固定全部版本 > 只固定直接依赖。至少要做到第二条，否则一次上游发版就能让流水线变色。

## 科学计算与二进制

### 只接受 wheel

```powershell
pip install --only-binary=:all: numpy scipy pandas
```

科学计算栈的 sdist 构建耗时以十分钟计，还依赖 BLAS、LAPACK 等系统库。强制 wheel 能避免绝大多数环境差异。

### CUDA 变体

PyTorch 的 CUDA 版本不在 PyPI 主索引里，要指定专用索引。

```powershell
pip install torch --index-url https://download.pytorch.org/whl/cu124
```

这里的坑是索引混用：专用索引上的包版本可能与 PyPI 上的依赖要求不一致。常见表现是装完 torch 之后 numpy 被降级，或者反过来。

稳妥做法是先按官方给出的完整命令装，再装其余依赖，最后跑一次 `pip check`。

### 系统库

Linux 上有些包需要 `libgomp`、`libssl-dev` 之类。这类失败在日志里表现为构建输出中的 `fatal error: xxx.h: No such file`，按提示装对应的 `-dev` 包即可。

## 离线与内网

### wheelhouse 流程

在联网机器上：

```powershell
pip download -r requirements.txt -d ./wheels --only-binary=:all:
```

在离线机器上：

```powershell
pip install --no-index --find-links ./wheels -r requirements.txt
```

`--no-index` 是关键。忘了它，pip 会去连公网，在无网环境里表现成「卡住十几分钟然后超时」，很容易被误判成包的问题。

### 内网源认证

私源要认证时，优先用 keyring 而不是把密码写进 URL。配置里只留地址，凭据交给系统凭据库。

自签证书的环境要同时处理两件事：把 CA 交给 pip，或者把主机加进 `trusted-host`。只做一件仍然会失败，因为 pip 会先校验证书再发请求。

### 反向依赖排查

要删或降级一个包之前，先看谁依赖它：

```powershell
pip show <pkg>
pip list --not-required
```

`pip show` 里的 `Required-by` 字段直接列出反向依赖。`--not-required` 反过来找那些没人依赖的包，清理环境时用。

## 常见故障对照表

| 报错 | 原因 | 处理 |
| --- | --- | --- |
| `No module named pip` | 解释器缺 pip | `python -m ensurepip` |
| `ModuleNotFoundError` 装完就报 | 装到了别的解释器 | `python -m pip`，核对 `sys.executable` |
| `externally-managed-environment` | 系统环境被保护 | 建 venv |
| `Permission denied` | 无写权限 | `--user` 或 venv |
| `Could not find a version that satisfies` | 版本不存在或平台不匹配 | `pip index versions`，检查 tag |
| `ResolutionImpossible` | 依赖冲突 | 读冲突链，放宽某个条件 |
| `Failed building wheel` | 缺编译器或系统库 | 装工具链，或只用 wheel |
| `SSL: CERTIFICATE_VERIFY_FAILED` | 证书链不可信 | `--cert` 或 `--trusted-host` |
| `Read timed out` | 网络或内网源慢 | 调大 `--timeout`，加 `--retries` |
| `[WinError 32]` | 文件被占用 | 关进程，重试 |
| `Killed` | 构建时内存不足 | 换 wheel，或加内存 |

### 环境已经乱了怎么办

不要在一个已经漂移的环境上继续修补。三步重建：

```powershell
pip freeze > damaged.txt
python -m venv .venv-clean
.\.venv-clean\Scripts\python -m pip install -r requirements.txt
```

`damaged.txt` 留着做对照，重建后装不上的包就是问题所在。重建通常比逐个修依赖快。
