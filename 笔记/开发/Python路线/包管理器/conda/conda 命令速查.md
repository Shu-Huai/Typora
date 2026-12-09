# conda 命令速查

命令按场景分组。参数记号：`<必填>`，`[可选]`，`...` 可重复。不写 `-n` 时，环境操作通常针对当前激活的环境。

## 环境

### 创建与删除

| 用法 | 说明 |
| --- | --- |
| `conda create -n <名> python=3.12` | 按名字创建 |
| `conda create -p .\env python=3.12` | 按路径创建 |
| `conda create -n <名> -c conda-forge numpy pandas` | 指定 channel 与包 |
| `conda create -n <名> --clone <旧名>` | 克隆 |
| `conda create -n <名> --no-default-packages` | 不装默认包 |
| `conda remove -n <名> --all` | 删除环境 |
| `conda env remove -n <名>` | 同上的等价写法 |
| `conda rename -n <旧名> <新名>` | 重命名（本质是重建） |

### 激活与运行

| 用法 | 说明 |
| --- | --- |
| `conda activate <名>` | 激活 |
| `conda deactivate` | 退出一层 |
| `conda run -n <名> python x.py` | 临时激活执行一条命令 |
| `conda run -n <名> --no-capture-output ...` | 输出实时透传 |
| `conda env list` | 列出全部环境 |

### 声明式

| 用法 | 说明 |
| --- | --- |
| `conda env create -f env.yml` | 按声明创建 |
| `conda env update -f env.yml` | 增量同步 |
| `conda env update -f env.yml --prune` | 同步并删除多余包 |
| `conda env export > env.yml` | 导出精确版本 |
| `conda env export --from-history > env.yml` | 只导出显式要求的包 |
| `conda pack -n <名> -o a.tar.gz` | 打包成可迁移归档 |

## 包

### 安装与移除

| 用法 | 说明 |
| --- | --- |
| `conda install numpy` | 装到当前环境 |
| `conda install -n <名> numpy` | 装到指定环境 |
| `conda install -c conda-forge numpy` | 临时用某个 channel |
| `conda install "numpy=2.1.3"` | 版本前缀匹配 |
| `conda install "numpy>=2,<3"` | 区间 |
| `conda install numpy=2.1.3=py312h5f3ddbf_0` | 精确到构建串 |
| `conda install --dry-run pandas` | 只看变更 |
| `conda install --freeze-installed pandas` | 尽量不动已装包 |
| `conda remove numpy` | 移除 |
| `conda remove -n <名> numpy` | 移除指定环境里的 |

### 更新

| 用法 | 说明 |
| --- | --- |
| `conda update numpy` | 更新单个包 |
| `conda update --all` | 全量更新，风险高 |
| `conda update -n <名> numpy` | 更新指定环境 |

### 搜索与查询

| 用法 | 说明 |
| --- | --- |
| `conda search numpy` | 搜索可用版本 |
| `conda search "numpy>=2"` | 带条件搜索 |
| `conda search --info numpy` | 看元数据 |
| `conda search -c conda-forge numpy` | 在指定 channel 搜 |

## 查看与回退

| 用法 | 说明 |
| --- | --- |
| `conda list` | 当前环境的包 |
| `conda list -n <名>` | 指定环境的包 |
| `conda list -n <名> --explicit` | 输出精确的 URL 清单 |
| `conda list -n <名> --revisions` | 变更历史 |
| `conda info` | 路径、缓存、channel 等总览 |
| `conda info --envs` | 环境列表 |
| `conda doctor` | 环境完整性检查 |
| `conda list --revisions` | 历史版本号 |

### 回退与修复
| 用法 | 说明 |
| --- | --- |
| `conda install --revision 3` | 回到某个历史状态 |
| `conda install --force-reinstall <pkg>` | 强制重装 |
| `conda install --offline <pkg>` | 只用本地缓存 |
| `conda clean --all` | 清索引、包、归档 |

## 配置与缓存
| 用法 | 说明 |
| --- | --- |
| `conda config --show` | 当前全部配置 |
| `conda config --show-sources` | 读取了哪些文件 |
| `conda config --set key value` | 写用户级配置 |
| `conda config --add channels conda-forge` | 加到最前 |
| `conda config --append channels defaults` | 加到末尾 |
| `conda config --remove-key channels` | 删掉该键 |
| `conda config --describe channel_priority` | 看某键的含义与默认值 |

常用键：`channel_priority`、`solver`、`auto_activate_base`、`show_channel_urls`、`envs_dirs`、`pkgs_dirs`、`ssl_verify`、`remote_read_timeout_secs`。

### 缓存命令
| 用法 | 说明 |
| --- | --- |
| `conda clean --index-cache` | 清索引缓存 |
| `conda clean --packages` | 清未被使用的包 |
| `conda clean --tarballs` | 清归档文件 |
| `conda clean --all -y` | 全清，不询问 |

`--all` 不动任何环境，但下次安装要重新下载。清理前确认没有正在进行的安装。

## 打包与发布
| 用法 | 说明 |
| --- | --- |
| `conda build <recipe>` | 构建包（需装 conda-build） |
| `conda index <目录>` | 为本地目录生成索引 |
| `conda render <recipe>` | 只渲染元数据，不构建 |
| `conda package` | 查看当前环境的构建产物 |

`conda build` 与日常使用的 `conda` 是两个包，前者要单独 `conda install conda-build`。

## 通用选项

| 参数 | 作用 |
| --- | --- |
| `-n <名>` | 指定环境名 |
| `-p <路径>` | 指定环境前缀 |
| `-c <channel>` | 临时指定 channel |
| `-y` | 跳过确认 |
| `-q` / `-v` | 减少 / 增加输出 |
| `--dry-run` | 只显示将要做的变更 |
| `--offline` | 不联网 |
| `--solver classic\|libmamba` | 换求解器 |
| `--json` | 机器可读输出 |

`--json` 值得在脚本里用。它的结构比解析人类可读输出稳定得多，字段名也不随版本改。

### 几条组合
```powershell
# 看清一次安装会做什么
conda install -n myproj pandas --dry-run

# 复现一个环境
conda env export -n myproj --from-history > env.yml
conda env create -f env.yml

# 排查「装了却 import 不到」
conda list -n myproj | Select-String numpy
python -c "import sys; print(sys.executable)"
```
