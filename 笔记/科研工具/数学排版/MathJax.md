# MathJax

MathJax 是用于显示数学内容的 JavaScript 排版库。它可以读取 TeX 风格公式、MathML 等输入，再生成适合浏览器显示的结果。[官方入门文档](https://docs.mathjax.org/en/latest/web/start.html)介绍了输入组件、输出组件和网页接入方式。

## 基本定位

### 处理对象

MathJax 主要处理数学表达式，例如：

$$
p(y\mid x)=\frac{\exp(z_y)}{\sum_{j=1}^{C}\exp(z_j)}
$$

它负责把分数、上下标、求和符号和括号排成数学形式。网页正文、导航和页面布局由网页本身处理。

公式命令与 [[LaTeX]] 很相似，但 MathJax 没有运行一套完整的 LaTeX 环境。[TeX 支持说明](https://docs.mathjax.org/en/stable/input/tex/index.html)明确指出，其 TeX 输入处理器实现的是相应命令的子集。

### 与文档编译的区别

| 需求 | MathJax 的职责范围 |
| --- | --- |
| 在网页显示分数、矩阵和积分 | 主要用途 |
| 配置公式宏、编号和引用 | 依据版本、扩展和配置提供支持 |
| 读取任意 `.sty` 宏包 | 不属于完整 LaTeX 宏包加载机制 |
| 编译含文档类和参考文献的论文 | 应使用完整文档工具链 |

网页接入 MathJax 通常不需要安装 [[TeX Live]]。需要生成整篇论文 PDF 时，应使用完整的 [[LaTeX]] 工具链，例如本地发行版或 [[Overleaf]] 提供的编译环境。

## 渲染机制

### 输入与输出

```text
网页中的数学文本，或直接传入的公式字符串
                   ↓
输入处理器解析命令
                   ↓
内部数学表示
                   ↓
输出处理器布局
                   ↓
浏览器显示数学内容
```

TeX 风格输入只是其中一种入口。组件化结构允许按需要选择输入格式、输出格式和扩展，具体组合要以使用版本的文档为准。

#### CommonHTML 与 SVG

常见输出方式包括 CommonHTML 和 SVG。前者依靠 HTML、CSS 和字体组织公式，后者使用 SVG 图形表示。选择哪种输出，需要结合页面样式、字体资源、交互和导出要求。

#### 公式分隔符

本笔记用 `$...$` 表示行内公式，用 `$$...$$` 表示行间公式。但网页中的 MathJax 是否识别它们，由配置决定。

[分隔符文档](https://docs.mathjax.org/en/latest/input/tex/delimiters.html)说明，默认 TeX 处理器不将单个 `$` 作为行内分隔符，以免把价格等普通文本误识别为公式。采用这一写法时，应显式配置。

### 命令和扩展

常见的 `\frac`、`\sqrt`、`\sum` 等命令可以用于公式。某些功能依赖额外组件或扩展，不能假定所有部署都加载了全部功能。

MathJax 中的扩展加载也不等于 [[LaTeX]] 的任意宏包加载。论文里的自定义命令，需要在目标环境重新定义，或改写成受支持的表达式。

## 网页使用

### 静态页面

下面是接入方式示例。假设已经按所用版本的部署文档，将组件及其依赖放到 `vendor/mathjax/`，这里的路径是示意路径。

```html
<!doctype html>
<html lang="zh-CN">
<meta charset="utf-8">
<script>
window.MathJax = {
  tex: {
    inlineMath: [['$', '$']],
    displayMath: [['$$', '$$']]
  }
};
</script>
<script defer src="./vendor/mathjax/tex-chtml.js"></script>
<body>
  <p>平方函数为 $f(x)=x^2$。</p>
  <div>$$\int_0^1 x^2\,dx=\frac{1}{3}$$</div>
</body>
</html>
```

配置应在组件初始化前提供。实际部署不仅要加载入口脚本，还要保证所需字体和扩展可访问。也可以使用 CDN，但应固定和记录版本，避免依赖资源更新后行为改变。

### 动态内容

页面初次加载后插入的新公式，需要触发再次排版。[动态排版文档](https://docs.mathjax.org/en/latest/web/typeset.html)推荐在可能加载扩展或字体资源的情况下使用 Promise 接口；MathJax 4 尤其应考虑异步加载。

```javascript
// 在 MathJax 脚本可用后执行。
await MathJax.startup.promise;
const container = document.querySelector('#formula');

// 替换已排版内容前，清理该容器的数学记录。
MathJax.typesetClear([container]);
container.textContent = String.raw`$$f(x)=\sqrt{x+1}$$`;
await MathJax.typesetPromise([container]);
```

`String.raw` 保留 JavaScript 字符串中的反斜杠，减少 `\frac` 等命令的转义问题。它不会替代其他输入检查，动态任务还应协调调用顺序和错误处理。

### 常见问题

| 现象 | 优先检查 |
| --- | --- |
| 原样显示美元符号和公式文本 | 脚本是否加载，分隔符是否配置 |
| 某个命令无法识别 | 是否受支持，扩展是否可用 |
| 字形或间距异常 | 字体、CSS 和网络请求 |
| 新插入的公式没有变化 | 是否触发动态排版 |
| 控制台提示异步加载相关错误 | 是否使用并等待 Promise 接口 |

## 兼容性

### 与 LaTeX 的关系

在 [[LaTeX]] 论文中，宏包、字体、文档类和编译引擎共同决定公式行为。MathJax 只提供自己的解析与排版能力，不能把整篇 `.tex` 文件原样交给它执行。

迁移公式时，可以保留常见数学结构，单独检查自定义宏、编号、引用和特殊扩展。网页端能显示，也不代表 PDF 工具链中的命令和宏包配置正确。

### 与 KaTeX 的关系

[[KaTeX]] 也属于公式渲染库，两者在支持命令、组件组织、输出和动态处理方式上不同。

选型应使用实际公式测试：覆盖矩阵、多行推导、自定义宏、编号、可访问性和长公式。不能仅根据“支持 LaTeX 语法”判断它们完全兼容，也不应将性能差异写成不受版本和数据影响的固定结论。

### 显示与计算

MathJax 展示的是数学记号。它不会因为显示了积分就执行积分，也不会检查推导是否正确。

> 公式渲染成功，只表示输入可以被解析并排版。数学含义与推导正确性需要另外验证。
