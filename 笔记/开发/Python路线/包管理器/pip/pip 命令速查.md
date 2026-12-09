# pip 命令速查

命令按场景分组，表中列出用途、主要参数和使用细节。参数记号：`<必填>`，`[可选]`，`...` 可重复，`|` 择一。

## 安装与卸载

### install

| 用法 | 说明 |
| --- | --- |
| `pip install <pkg>` | 装最新兼容版本 |
| `pip install "<pkg>>=1.2,<2"` | 带版本条件，注意加引号 |
| `pip install "<pkg>[extra1,extra2]"` | 装可选依赖组 |
| `pip install -r requirements.txt` | 按文件安装 |
| `pip install -c constraints.txt -r req.txt` | 套约束上限 |
| `pip install -e .` | 可编辑安装当前项目 |
| `pip install <url-或-whl>` | 直接装产物 |
| `pip install -U <pkg>` | 升级 |
| `pip install --force-reinstall <pkg>` | 不管是否已装，强制重装 |
| `pip install -I <pkg>` | 忽略已装版本，当作全新安装 |
| `pip install --no-deps <pkg>` | 不装依赖 |
| `pip install --pre <pkg>` | 允许预发布版 |
| `pip install --dry-run --report r.json -r req.txt` | 只看会装什么，不改环境 |

`--force-reinstall` 与 `-I` 的区别：前者会先卸载再重装，后者直接覆盖文件、不动已装的其他依赖。

### 落点控制

| 参数 | 装到哪 |
| --- | --- |
| `--user` | 用户目录下的 `site-packages` |
| `--target ./lib` | 指定目录，不写入环境 |
| `--prefix ./env` | 以前缀为根铺开，脚本进 `env/Scripts` |
| `--root ./stage` | 保留绝对路径、整体重定根，用于打包 |
| `--platlib` / `--purelib` | 分别指定 C 扩展与纯 Python 的落点 |

### uninstall

```powershell
pip uninstall requests
pip uninstall -y requests flask
pip uninstall -r to-remove.txt -y
```

不带 `-y` 时会逐个确认。卸载只删 `RECORD` 里列出的文件，手工放进包目录的东西会留下。

### 产物与构建

| 参数 | 作用 |
| --- | --- |
| `--only-binary=:all:` | 只接受 wheel，缺了直接失败 |
| `--no-binary=:all:` | 只接受 sdist，强制走构建 |
| `--prefer-binary` | 同等版本优先 wheel，但不拒绝 sdist |
| `--no-build-isolation` | 复用当前环境构建，省一次依赖安装 |
| `-C key=value` | 传参给构建后端 |
| `--no-compile` | 跳过字节码编译 |

`--no-build-isolation` 在反复构建同一个包时能省时间，代价是构建依赖得自己准备好。

## 查看与检查

### list 与 show

| 用法 | 说明 |
| --- | --- |
| `pip list` | 已装包与版本 |
| `pip list --outdated` | 有更新可用的包 |
| `pip list --not-required` | 没被任何包依赖的包 |
| `pip list --exclude-editable` | 排除可编辑安装 |
| `pip list --format=json\|freeze\|columns` | 机器可读格式 |
| `pip show <pkg>` | 单个包的元数据 |
| `pip show -f <pkg>` | 附带它装了哪些文件 |

`--not-required` 之后配合 `pip uninstall` 清理环境里漂进来的残留，比逐个核对省事。

### freeze 与 inspect

```powershell
pip freeze > requirements.txt
pip freeze --all > requirements-all.txt
pip inspect > env.json
```

`freeze` 输出 `name==version`；`inspect` 输出完整元数据，含依赖关系与安装来源，适合程序化分析。

`pip inspect` 的 JSON 结构稳定，字段与 core metadata 对应，写脚本时比解析 `freeze` 可靠。

### check 与 index

```powershell
pip check
pip check requests
pip index versions requests
```

`pip check` 只报告依赖冲突，不修复。`pip index versions` 列出某个包在索引上的全部可用版本，判断「为什么没升上去」时先看它。

## 缓存与配置

### cache

| 用法 | 说明 |
| --- | --- |
| `pip cache dir` | 缓存根目录 |
| `pip cache info` | 各类缓存的体积 |
| `pip cache list` | 已缓存的 wheel |
| `pip cache remove "<pattern>"` | 按通配删部分 |
| `pip cache purge` | 全清 |

```powershell
pip cache remove "requests*"
pip cache purge
```

缓存清空只影响下次安装的速度，不影响已装环境。

### config

| 用法 | 说明 |
| --- | --- |
| `pip config list` | 列出生效的配置项 |
| `pip config debug` | 列出各层配置文件路径与是否存在 |
| `pip config get global.index-url` | 读单项 |
| `pip config set global.index-url <url>` | 写用户级配置 |
| `pip config unset global.index-url` | 删 |
| `pip config edit` | 打开配置文件 |

`pip config debug` 是排查「配置为什么不生效」的第一条命令，它把全局、用户、站点三层路径都列出来，并标记哪层实际存在。

## 环境与自检

### 版本与能力

```powershell
pip --version
pip debug --verbose
```

`pip debug --verbose` 会打印当前解释器兼容的全部 wheel tag，判断某个包为什么装不上时，拿它的 tag 与这份列表对照。

### 解释器定位

```powershell
python -m pip --version
pip --python 3.12 install requests
```

第一条给出 pip 所属的解释器与路径。第二条让 pip 切换目标解释器，适合在脚本里统一调用。

## 导出与锁定

### download

```powershell
pip download requests -d ./wheels
pip download -r requirements.txt -d ./wheels --only-binary=:all:
pip download numpy -d ./wheels --only-binary=:all: --platform win_amd64 --python-version 3.13
```

第三条用于给别的平台准备产物。跨平台下载必须配 `--only-binary=:all:` 与 `--no-deps`，因为源包无法在异平台上构建。

### lock 与 hash

```powershell
pip lock -o pylock.toml
pip hash ./wheels/requests-2.32.3-py3-none-any.whl
pip install --require-hashes -r requirements.txt
```

`pip lock` 仍是实验性接口，锁只对当前解释器与平台有效。`pip hash` 生成 sha256，供 `--hash` 行使用。

## 通用选项

### 输出与环境

| 参数 | 作用 |
| --- | --- |
| `-q` / `-v` | 减少 / 增加输出，`-vvv` 给完整调试日志 |
| `--no-color` | 关闭颜色，日志里更好读 |
| `--no-input` | 禁止交互提问，CI 必加 |
| `--exists-action` | 文件已存在时 `s` 跳过、`i` 忽略、`w` 覆盖、`b` 备份 |
| `--break-system-packages` | 允许写外部管理的系统环境 |

### 网络

| 参数 | 作用 |
| --- | --- |
| `--proxy <url>` | 走代理 |
| `--timeout <秒>` | 单次请求超时，内网慢时调大 |
| `--retries <次>` | 重试次数 |
| `--trusted-host <host>` | 允许该主机用 HTTP 或自签证书 |
| `--cert <pem>` | 指定 CA 证书 |
| `--no-cache-dir` | 本次不使用缓存 |

`--trusted-host` 只在确实无法配证书时用，它关掉的是对中间人的防护。

### 一条组合示例

```powershell
python -m pip install --no-input --no-color --exists-action=w `
  --timeout 60 --retries 5 `
  -c constraints.txt -r requirements.txt `
  --report install-report.json
```

这套参数适合放进 CI 脚本：不交互、日志干净、超时可控、结果可追溯。
