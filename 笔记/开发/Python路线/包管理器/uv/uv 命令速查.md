# uv 命令速查

命令按用途排列，均以 `uv` 开头。示例可在 Windows 终端中使用。

![uv 的字标：uv 的可执行文件](Z:/Public/images/logo-uv.svg)

## 项目与依赖

### 骨架

| 目的 | 命令 |
| --- | --- |
| 新建应用 | `uv init myapp` |
| 新建库 | `uv init --lib mylib` |
| 新建包（可发布） | `uv init --package mypkg` |
| 只生成声明 | `uv init --bare` |

### 依赖

| 目的 | 命令 |
| --- | --- |
| 加运行依赖 | `uv add requests` |
| 加带约束的依赖 | `uv add "httpx>=0.27,<1"` |
| 加开发依赖 | `uv add --dev pytest ruff` |
| 加自定义组 | `uv add --group docs mkdocs` |
| 加可选依赖 | `uv add --optional gpu torch` |
| 加可编辑本地包 | `uv add --editable ../locallib` |
| 加 Git 依赖 | `uv add git+https://github.com/org/repo` |
| 删除依赖 | `uv remove requests` |
| 只改声明不动环境 | `uv add --no-sync flask` |

### 批量与来源

| 目的 | 命令 |
| --- | --- |
| 从文件批量导入 | `uv add -r requirements.txt` |
| 给脚本加依赖 | `uv add --script script.py httpx` |
| 改依赖来源 | 编辑 `[tool.uv.sources]` 后 `uv lock` |
| workspace 内加到成员 | `uv add --package core httpx` |

## 同步与运行

### 锁定与同步

| 目的 | 命令 |
| --- | --- |
| 让环境与锁一致 | `uv sync` |
| 断言锁与声明一致 | `uv sync --locked` |
| 照锁安装不校验 | `uv sync --frozen` |
| 只检查锁是否最新 | `uv lock --check` |
| 重新求解并写锁 | `uv lock` |
| 升级单个包 | `uv lock --upgrade-package requests` |
| 升级全部 | `uv lock --upgrade` |
| 限制版本时间窗 | `uv lock --exclude-newer 2026-06-01` |
| 不装开发依赖 | `uv sync --no-dev` |
| 只装指定组 | `uv sync --only-group docs` |
| 全装含可选特性 | `uv sync --all-groups --all-extras` |
| 只装依赖不装项目 | `uv sync --no-install-project` |
| 强制重装 | `uv sync --reinstall` |
| 只重装一个包 | `uv sync --reinstall-package httpx` |

### 执行

| 目的 | 命令 |
| --- | --- |
| 跑脚本或命令 | `uv run main.py` |
| 临时借依赖 | `uv run --with httpx python x.py` |
| 干净环境验证 | `uv run --isolated main.py` |
| 换解释器 | `uv run --python 3.11 main.py` |
| 注入环境变量 | `uv run --env-file .env main.py` |
| 跳过同步检查 | `uv run --no-sync main.py` |

### 检查

| 目的 | 命令 |
| --- | --- |
| 查看依赖树 | `uv tree --depth 2` |
| 只看可升级 | `uv tree --outdated` |
| 反查谁依赖某包 | `uv tree --invert requests` |
| 看某脚本依赖 | `uv tree --script script.py` |
| 查看项目版本 | `uv version`、`uv version --bump patch` |

## 脚本与工具

### 脚本

| 目的 | 命令 |
| --- | --- |
| 运行带内联元数据的脚本 | `uv run script.py` |
| 为脚本生成锁 | `uv lock --script script.py` |
| 从标准输入执行 | `uv run -` |

### 工具

| 目的 | 命令 |
| --- | --- |
| 临时运行工具 | `uvx ruff check .` |
| 指定包与命令名不同 | `uvx --from httpie http GET url` |
| 用特定版本临时运行 | `uvx ruff@0.6.0 check .` |
| 持久安装工具 | `uv tool install ruff` |
| 锁工具版本 | `uv tool install "black==24.3.0"` |
| 覆盖同名命令 | `uv tool install --force pkg` |
| 升级工具 | `uv tool upgrade ruff` |
| 列出工具 | `uv tool list` |
| 工具环境目录 | `uv tool dir` |
| 卸载全部工具 | `uv tool uninstall --all` |

### 解释器与缓存

| 目的 | 命令 |
| --- | --- |
| 列出可用版本 | `uv python list` |
| 安装版本 | `uv python install 3.12` |
| 设为默认 | `uv python install 3.12 --default` |
| 固定当前目录版本 | `uv python pin 3.12` |
| 查找某版本路径 | `uv python find 3.11` |
| 卸载版本 | `uv python uninstall 3.10` |
| 解释器目录 | `uv python dir` |
| 建虚拟环境 | `uv venv`、`uv venv --python 3.11` |
| 建带 pip 的环境 | `uv venv --seed` |
| 查看缓存位置 | `uv cache dir` |
| 查看缓存占用 | `uv cache size` |
| 清空缓存 | `uv cache clean` |
| 只清未使用项 | `uv cache prune` |
| CI 专用清理 | `uv cache prune --ci` |
| 查看版本 | `uv --version`、`uv self version` |
| 自更新 | `uv self update` |
| 卸载自身 | `uv self uninstall` |

## 发布与导出

### 打包发布

| 目的 | 命令 |
| --- | --- |
| 构建 wheel 与 sdist | `uv build` |
| 只构建 wheel | `uv build --wheel` |
| 指定输出目录 | `uv build --out-dir dist` |
| 发布到 PyPI | `uv publish` |
| 发布到测试源 | `uv publish --publish-url https://test.pypi.org/legacy/` |
| 用 Trusted Publisher | CI 里直接 `uv publish`，无需 token |

### 导出

| 目的 | 命令 |
| --- | --- |
| 导出 requirements | `uv export --format requirements.txt --no-hashes -o req.txt` |
| 导出标准锁格式 | `uv export --format pylock.toml -o pylock.toml` |
| 生成跨平台 requirements | `uv pip compile req.in --universal -o req.txt` |
| 带哈希编译 | `uv pip compile req.in --generate-hashes` |
| 严格还原环境 | `uv pip sync req.txt` |

## 参数与开关

### 通用参数

高频参数在不同子命令下含义一致，记一次就够。

| 参数 | 含义 |
| --- | --- |
| `--python <ver>` | 指定解释器，缺失则自动下载 |
| `--no-sync` | 跳过环境同步检查 |
| `--frozen` | 不检查、不更新锁 |
| `--locked` | 锁与声明不一致时报错 |
| `--refresh` | 重新校验缓存元数据 |
| `--reinstall` | 强制重装已安装的包 |
| `--offline` | 只用缓存，不联网 |
| `--no-cache` | 使用临时缓存（极少需要） |
| `--native-tls` | 用系统证书存储 |
| `--no-build` | 禁止从源码构建 |
| `-v`、`-vv` | 提高日志详细度，排错先加一个 |

### 环境变量

环境变量是进程级覆盖，CI 里最常用，因为不用改文件。

| 变量 | 作用 |
| --- | --- |
| `UV_CACHE_DIR` | 缓存位置，跨卷时应改 |
| `UV_LINK_MODE` | `hardlink`、`symlink`、`copy`、`clone` |
| `UV_PYTHON_INSTALL_DIR` | 解释器安装位置 |
| `UV_PYTHON_INSTALL_MIRROR` | 解释器下载镜像 |
| `UV_TOOL_DIR` | 工具环境位置 |
| `UV_INDEX_USERNAME` / `UV_INDEX_PASSWORD` | 索引认证 |
| `UV_PUBLISH_TOKEN` | 发布凭据 |
| `UV_NO_SYNC` | 全局关闭同步检查，谨慎使用 |
| `UV_OFFLINE` | 全局离线模式 |
| `UV_LOCK_TIMEOUT` | 等待文件锁的秒数 |
| `RUST_LOG` | 更细粒度的日志（调试用） |

### 日志与退出码

`-v` 会把解析过程、请求 URL、缓存命中情况都打出来。判断这次连的是哪个源，只看日志里的第一个请求 URL，比翻配置文件快。错误本身在靠前的 `error:` 行，后面的内容多是连带失败。

命令串起来，日常只有三条链路。

```powershell
# 新项目：建骨架、装依赖、跑起来
uv init myapp; cd myapp; uv add httpx; uv run main.py

# 日常改依赖：加开发工具后立刻验证
uv add --dev "pytest>=8"; uv run pytest -q

# CI 校验：先断言锁，再严格安装，最后测试
uv lock --check; uv sync --locked --no-dev; uv run pytest -q
```

退出码 0 表示成功，非 0 表示失败。解析失败、锁过期、网络错误各有文案，但没有稳定的数字约定。脚本里判断成败看退出码，别去匹配输出文本。
