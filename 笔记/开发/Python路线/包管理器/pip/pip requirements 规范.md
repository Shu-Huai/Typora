# pip requirements 规范

requirements 文件是逐行记录安装需求的文本文件。除了包名和版本，还支持引用其他文件、选项、哈希及环境变量。下面说明这些语法的用途和限制。

![base 被包含，constraints 只约束，两者分工明确](Z:/Public/images/pip-requirements-layers.svg)

## 行的语法

### 一行一条需求

每行是一个 PEP 508 需求，或者一个以 `-` 开头的选项。

```text
requests>=2.28
flask==3.0.3
uvicorn[standard]==0.30.6
colorama; sys_platform == "win32"
```

行内空格会被忽略，但为了可读性通常保留。

### 注释与续行

`#` 之后是注释，可独占一行也可跟在需求后面。

```text
# HTTP 客户端
requests>=2.28   # 与 flask 3 兼容

# 一行太长时用反斜杠续行
some-package[extra1,extra2]>=1.0,\
<2.0
```

注释里不要写 `#egg=` 这种片段，旧语法残留会让 pip 的解析器发懵。

### 逐行选项

以 `-` 或 `--` 开头的行是选项，作用于它之后的所有需求，直到被另一条同类选项覆盖。

```text
--index-url https://pypi.org/simple
--extra-index-url https://pypi.org/simple2
--find-links ./wheels
--trusted-host mirrors.example.com
--require-hashes
```

`--index-url` 会替换默认索引，`--extra-index-url` 追加。多个私源时后者常用，但它也带来依赖混淆的风险：pip 会从所有源里挑版本最高的那个，不看来源可信度。

### 空白与编码

文件按 UTF-8 读取，BOM 会导致第一行解析异常。Windows 上用记事本编辑容易带 BOM，建议用编辑器显式保存为 UTF-8 无 BOM。

## 引用其他文件

### -r 与 -c 的区别

`-r` 是包含，被引用文件里的需求会参与安装。`-c` 是约束，只限制版本，不主动安装。

```text
# dev.txt
-r base.txt
-c constraints.txt
pytest==8.3.3
```

`base.txt` 里的包会被装，`constraints.txt` 里的包只有在其被别处引用时才受版本限制。这个分工让约束文件可以覆盖全部依赖树，而不用把所有包都列成直接依赖。

### 可编辑安装

```text
-e .
-e ./packages/mylib
-e git+https://example.com/repo.git#egg=mylib
```

可编辑安装把包目录直接挂进环境，改代码立即生效。它适合开发期的本地包，不适合生产：路径一变就失效，而且 `freeze` 出来的 `-e` 行换台机器装不上。

### 路径与 URL

```text
./vendor/localpkg
file:///opt/wheels/numpy-2.1.3-cp313-cp313-win_amd64.whl
https://example.com/pkg-1.2.3-py3-none-any.whl
```

相对路径以当前工作目录为基准，不是以 requirements 文件所在目录为基准。这点与多数构建工具不同，在 CI 里切换目录后容易踩到。

### 环境变量

路径部分可以用 `${VAR}` 展开。

```text
${WHEELHOUSE}/numpy-2.1.3-cp313-cp313-win_amd64.whl
```

只对路径与 URL 生效，不能用来拼版本号。变量不存在时 pip 直接报错，不会静默留空。

## 固定版本与哈希

### 为什么需要哈希

索引与网络都可能被替换内容，哈希校验把「装的是不是这个文件」变成可验证的事。

```text
requests==2.32.3 \
    --hash=sha256:70761cfe03c773ceb22aa2f671b4757976145175cdfca038c02654d061d6dcc6
```

同样的文件在不同平台上可能有不同哈希，所以一个版本常常要列多个哈希，pip 命中任意一个即可。

### --require-hashes 的严格性

开启后，所有需求必须同时满足：版本精确钉死（`==` 或 `===`）、带哈希、传递依赖也全部如此。

```powershell
pip install --require-hashes -r requirements.txt
```

这条规则没有例外。少一个传递依赖的哈希就会失败，所以生成文件时要把整棵依赖树都固定下来。

### 生成哈希

```powershell
pip download requests -d ./wheels
pip hash ./wheels/requests-2.32.3-py3-none-any.whl
```

`pip hash` 输出 sha256 与文件大小。批量生成时，社区的 `pip-tools`、`uv` 之类工具能自动解析整棵树并写好哈希，但理解上面这两条命令是排查哈希不匹配的基础。

## 环境的生成与还原

### freeze 的输出形状

```powershell
pip freeze
```

输出形如 `name==version`，一行一条，按名字排序。它反映的是当前环境，不是你的声明。

### freeze 会漏什么

默认不输出 pip、setuptools、wheel、distribute 这几个基础包，要 `--all` 才带上。

它也不输出来源、哈希、依赖关系、extras。所以从 freeze 还原出来的环境，可能与原环境的语义不同：所有包都成了直接依赖，解析器可以自由选择它们的依赖版本，结果未必一致。

### 分层组织

一个实用的分法：

```text
requirements/
├── base.txt        # 运行必需的直接依赖
├── dev.txt         # -r base.txt + 开发工具
├── test.txt        # -r base.txt + 测试框架
└── constraints.txt # 全树上限，被上面各文件 -c 引用
```

这样 CI 装 `test.txt`，生产装 `base.txt`，两边共享同一份约束，避免「测试通过、上线崩」这类由版本漂移引起的问题。

## 条件与模板

### 按平台分支

marker 可以在 requirements 里直接用，不用拆文件。

```text
pywin32==306; sys_platform == "win32"
uvloop==0.20.0; sys_platform != "win32"
```

这比维护 `requirements-win.txt`、`requirements-linux.txt` 两份文件更不容易出错。

### 按环境注入

需要按环境（开发、预发、生产）替换索引或路径时，用环境变量比复制文件好。

```text
--index-url ${PIP_INDEX_URL}
${WHEELHOUSE}/internal-0.1.0-py3-none-any.whl
```

CI 里只需设一个变量，文件本身不用改。

### 常见写法对照

| 目标 | 写法 |
| --- | --- |
| 钉死可复现 | `pkg==1.2.3` 加 `--hash` |
| 允许补丁升级 | `pkg~=1.2.3` |
| 收紧整棵树上限 | `-c constraints.txt` |
| 平台差异 | 行尾 marker |
| 开发期本地包 | `-e ./pkg` |
| 离线安装 | `--no-index --find-links ./wheels` |
