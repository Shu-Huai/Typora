# Servlet

Servlet 是 Java 处理 HTTP 请求的规范接口，全名 `jakarta.servlet.Servlet`。它不含实现，只规定容器怎么用你：什么时候创建、每个请求调哪个方法、什么时候销毁。写一个 Web 应用，本质上就是写若干 Servlet 并告诉容器「哪个路径交给你」。

这篇讲规范本身，容器怎么装载它、线程怎么调度它，在 Tomcat 那篇里。

## 它规定的是什么

### 五个方法

接口只有五个方法，其中三个与生命周期有关：

```java
public interface Servlet {
    void init(ServletConfig config) throws ServletException;
    void service(ServletRequest req, ServletResponse res)
            throws ServletException, IOException;
    void destroy();
    ServletConfig getServletConfig();
    String getServletInfo();
}
```

从 Servlet 4.0 起，`init` 与 `destroy` 有了默认空实现，所以只实现 `service` 也能编译通过；`getServletConfig` 与 `getServletInfo` 仍然必须实现，所以几乎没人直接实现这个接口，而是继承现成的基类。

继承链是 `Servlet` → `GenericServlet`（与协议无关，管 `ServletConfig` 的保存与 `init` 的无参重载）→ `HttpServlet`（与 HTTP 相关，把请求分派到 `doGet`、`doPost` 等方法）。实际写业务，起点是 `HttpServlet`。

### 容器与它的分工

容器负责：扫描或读取注册信息、创建实例、按需调用 `init`、把请求对象交给 `service`、在停止时调用 `destroy`、以及并发调度。

你负责：`service` 里的业务逻辑、读参数、写响应、以及所有共享状态的处理。

这条分工解释了为什么 Servlet 里看不到 `main`，也没有单例管理。它由容器持有，生命周期不由你控制。

### 它不是框架

Servlet 规范里没有路由分发器、没有依赖注入、没有拦截器链的抽象，也没有「一个类处理多个 URL」的机制。这些要么由容器提供（URL 映射、Filter），要么由上层框架补上。明白这一点，看 Spring MVC 的 `DispatcherServlet` 就不会觉得突兀：它就是一个注册在 `/` 上的 Servlet，把后续分派做在了 `service` 里面。

## 一个 Servlet 的一生

### 四个状态

![Servlet 的生命周期](Z:/Public/images/servlet-lifecycle.svg)

实例化发生在第一次请求到达时，除非配了 `load-on-startup`（注解里是 `loadOnStartup`）。配了非负值，容器在启动阶段就创建并 `init`，好处是把「初始化失败」暴露在启动时而不是第一个用户请求上；代价是拖慢启动。

一个 Servlet 只创建一个实例。这是规范允许容器做的选择，而主流容器都这么做，所以「实例字段」在 Servlet 里是共享状态。

### 三个回调的用途

`init` 拿到的 `ServletConfig` 里有 `init-param`、`ServletContext` 和 Servlet 名。初始化连接池、读配置、预热缓存都在这里，抛异常等于这个应用部署失败。

`service` 是唯一会被并发调用的方法。所有请求线程都进这一个方法，区别只在线程私有栈上的 `request` 与 `response`。

`destroy` 用来释放资源。它不保证一定执行，进程被强杀时不会走到，所以不能把它当作唯一的清理点。

## HttpServlet 的写法

### 方法分派

`HttpServlet` 的 `service(HttpServletRequest, HttpServletResponse)` 按请求方法分派：`GET` 进 `doGet`，`POST` 进 `doPost`，`PUT`、`DELETE`、`HEAD`、`OPTIONS`、`TRACE` 各有对应的 `doXxx`。

没重写的方法有默认实现：`doGet` 回 `405`，`doOptions` 返回支持的方法列表。所以只写 `doPost` 的 Servlet 收到 `GET` 时返回的是 405，而不是 404，这个区别在排查时有用。

`HEAD` 默认复用 `doGet` 但丢弃响应体，`doTrace` 回显请求头。想在错误页里带上 `Allow` 头，得自己 `setHeader`。

### 一次完整的处理

```java
@WebServlet(urlPatterns = "/hello", loadOnStartup = 1)
public class HelloServlet extends HttpServlet {

    @Override
    public void init() throws ServletException {
        // 这里拿不到请求，只能做与请求无关的初始化
    }

    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp)
            throws IOException {
        String name = req.getParameter("name");
        resp.setContentType("text/plain;charset=UTF-8");
        try (PrintWriter out = resp.getWriter()) {
            out.println("hello, " + (name == null ? "world" : name));
        }
    }
}
```

几个细节值得记住：

`getWriter()` 与 `getOutputStream()` 互斥，调了其中一个再调另一个会抛 `IllegalStateException`。文本用 Writer，二进制用 Stream。

`setContentType` 要在拿到 Writer 之前调用，否则 `charset` 已经定了，后设无效。

参数编码方面，查询串由连接器的 `URIEncoding` 决定（Tomcat 8 起默认 UTF-8），表单体在旧规范里要先 `req.setCharacterEncoding("UTF-8")` 再 `getParameter`。Servlet 4.0 之后默认就是 UTF-8，但显式写一行不会错。

### 转发与重定向

`request.getRequestDispatcher("/other").forward(req, resp)` 是服务端跳转，URL 不变，`request` 里的属性带得过去，响应还没提交才行。

`response.sendRedirect("/other")` 是让浏览器再发一次请求，URL 会变，原来的 `request` 属性全丢，会话靠 Cookie 延续。

前者适合同一个应用内部的组织，后者适合跳转到别的应用或外部地址。转发之后不要再写响应，否则会得到「响应已提交」的异常。

## 并发与异步

### 共享状态的三种形态

![一个实例，多个线程](Z:/Public/images/servlet-thread-model.svg)

方法里的局部变量是线程私有的，安全。实例字段被所有请求线程共享，读写都要考虑可见性与原子性。静态字段范围更大，同一个类加载器下的所有实例共享。

需要跨请求保存的数据，正确的位置是 `HttpSession` 或外部存储，而不是 Servlet 的字段。字段只适合放不可变的配置。

`ThreadLocal` 要配合 `finally` 清理。线程来自容器的线程池，不清就会串到下一个请求上，这类 bug 极难复现。

给整个 `service` 加 `synchronized` 能让并发问题消失，同时把线程池退化成串行队列。真正该做的是缩小共享写入的范围。

### 异步 Servlet

同步模型下，一个请求占一个线程直到响应写完。慢 IO 时线程全被占住，`maxThreads` 用完就开始排队。

异步 Servlet 把线程还回去：调用 `req.startAsync()` 拿到 `AsyncContext`，把耗时任务交给别的线程，处理完再 `complete()` 或 `dispatch()` 回容器继续写响应。注册时 `asyncSupported = true` 必须显式打开，Filter 链上的每一环也要支持异步，否则会抛 `IllegalStateException`。

```java
@WebServlet(urlPatterns = "/slow", asyncSupported = true)
public class SlowServlet extends HttpServlet {
    protected void doGet(HttpServletRequest req, HttpServletResponse resp) {
        AsyncContext ctx = req.startAsync();
        ctx.setTimeout(10_000);
        executor.submit(() -> {
            try {
                Thread.sleep(2_000);
                ctx.getResponse().getWriter().write("done");
            } catch (Exception ignored) {
            } finally {
                ctx.complete();
            }
        });
    }
}
```

超时后容器会自己完成请求，你的任务再写响应就会失败，所以 `complete()` 与写响应的顺序要想清楚。`AsyncContext` 默认超时由容器决定，Tomcat 是 30 秒。

Servlet 3.1 还提供了非阻塞 IO（`ReadListener`、`WriteListener`），适合大文件或长连接的流式读写。它比异步更细，也更难写对，一般场景用不上。

## 注册与路由

### 两条注册路径

![注册与匹配](Z:/Public/images/servlet-mapping.svg)

注解 `@WebServlet` 简洁，适合应用内部的 Servlet。容器扫描 `WEB-INF/classes` 与 `WEB-INF/lib` 里的类，发现注解就注册。

`web.xml` 里的 `<servlet>` 加 `<servlet-mapping>` 显式，适合需要运维修改、或者要控制加载顺序的场景。`<web-app metadata-complete="true">` 会让容器跳过注解扫描，启动更快，代价是注解全部失效。

两条路都注册同一个名字时，`web.xml` 优先。

### 四种映射

`url-pattern` 只有四类写法：精确（`/login`）、路径前缀（`/api/*`）、扩展名（`*.do`）、默认（`/`）。

匹配顺序是精确 → 最长前缀 → 扩展名 → 默认。`/api/*` 比 `/*` 长，所以更具体的赢。

一个容易踩的点：`/api/*` 不匹配 `/api` 本身。前缀匹配要求斜杠之后还有内容，`/api` 会掉到默认匹配或者 404。

### 路径的拆分

请求 `/app/api/rest/users` 里，`getContextPath()` 是 `/app`，`getServletPath()` 是 `/api`，`getPathInfo()` 是 `/rest/users`。做权限判断或拼转发地址时，用哪个取决于映射方式：精确映射下 `pathInfo` 为 `null`，前缀映射下才会切开。

`getRequestURI()` 是原始路径，包含 Context 前缀，不要拿它直接跟 `url-pattern` 比。

## 版本与迁移

### javax 到 jakarta

Servlet 5.0 起包名从 `javax.servlet` 改为 `jakarta.servlet`，对应 Tomcat 10。这不是换个依赖版本能解决的：源码的 import、`web.xml` 的 schema、用到的第三方库都要一起换。混用 `javax` 与 `jakarta` 的 jar 会在部署时报 `ClassNotFoundException` 或者找不到注解。

判断一个应用能不能直接放到 Tomcat 10 上，看它依赖里有没有 `javax.servlet-api` 即可。

### 规范演进的关键节点

| 版本 | 对应的 Tomcat | 加了什么 |
| --- | --- | --- |
| 3.0 | 7.0 | 注解注册、异步 Servlet、`web-fragment.xml` |
| 3.1 | 8.0 | 非阻塞 IO（`ReadListener`） |
| 4.0 | 9.0 | HTTP/2 的 `PushBuilder`，`init`/`destroy` 默认实现 |
| 5.0 | 10.0 | 包名改为 `jakarta.*` |
| 6.0 | 10.1 | 以 Java 11 为基线，清理弃用 API |

`SingleThreadModel` 早已废弃并从规范中移除，它的语义（每个请求一个实例）与容器实现相悖，不要依赖。

### 常见坑

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 部署后 404 | 注解没被扫描，或 `metadata-complete="true"` | 检查 `web.xml` 与类所在目录 |
| 405 而不是 404 | 映射命中但没写对应 `doXxx` | 补方法或改请求方式 |
| `getParameter` 返回 `null` | 表单是 `multipart/form-data` | 用 `getPart` 或配 multipart 支持 |
| 中文乱码 | 响应没设 `charset`，或表单体编码不对 | `setContentType` 带 charset，先设编码再取参数 |
| `IllegalStateException: response committed` | 转发前已经 flush | 转发前不要写响应 |
| 并发下数据错乱 | 实例字段被共享 | 改为局部变量或 `session` |
| 异步请求 500 | `asyncSupported` 没开，或 Filter 不支持 | Servlet 与整条 Filter 链都打开 |
| `NoClassDefFoundError: javax/servlet/...` | 在 Tomcat 10 上用了旧包 | 换 `jakarta` 版本依赖 |

Servlet 本身很薄，难点几乎都落在边界上：线程共享、编码、提交时机、映射优先级。这四处弄明白，剩下的就是写业务。
