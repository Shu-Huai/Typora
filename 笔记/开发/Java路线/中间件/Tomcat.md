# Tomcat

<img src="Z:/Public/images/logo-tomcat.svg" alt="Apache Tomcat" style="zoom:33%;" />

Tomcat 是 Apache 基金会维护的 Servlet 容器，也是 Servlet、JSP、WebSocket 这几份规范的参考实现。把 `war` 或一个目录扔进 `webapps`，它就能监听端口、解析 HTTP、把请求交给你的 `HttpServlet` 并写回响应。

本机 `C:\Tomcat` 装的是 10.0.21，JVM 是 JDK 23，HTTP 连接器在 `8090`（默认值是 `8080`，这里被改过），关闭端口 `8005`。下面凡是给具体数值的地方，都以这套实例为准。

## 它站在哪一层

### 三种身份

对代码，它是运行时：`web.xml` 里声明的 Servlet 由它实例化，`init()`、`service()`、`destroy()` 的调用时序由它保证，`ServletContext`、`HttpSession` 这些对象也由它提供。

对网络，它是 HTTP 服务端：接受 TCP 连接、解析请求行与头、管理 keep-alive、决定什么时候回 `400` 或 `404`。这部分逻辑不经过任何业务代码。

对框架，它是可被嵌入的组件：Spring Boot 把 `TomcatServletWebServerFactory` 塞进 `SpringApplication.run()`，打出的 jar 里带着 Tomcat 的类，`java -jar` 一跑就是一个完整容器。

这三种身份对应三套配置入口：`server.xml`、`web.xml`、以及 Spring Boot 的 `server.*` 属性。搞清楚当前是哪一种，能省掉大量「配置了却没生效」的排查。

### 规范与版本的对应

Tomcat 的大版本基本是跟着 Servlet 规范走的，而 10 是一次断代。

| Tomcat | Servlet | JSP | 最低 Java | 包名 |
| --- | --- | --- | --- | --- |
| 9.0 | 4.0 | 2.3 | 8 | `javax.servlet` |
| 10.0 | 5.0 | 3.0 | 8 | `jakarta.servlet` |
| 10.1 | 6.0 | 3.1 | 11 | `jakarta.servlet` |
| 11.0 | 6.1 | 4.0 | 17 | `jakarta.servlet` |

从 9 升到 10 时，`javax.servlet.*` 全部改成 `jakarta.servlet.*`，这不是换个依赖版本能解决的事，编译期的 import、第三方库、`web.xml` 的 schema 都要跟着改。10.0 系列已经停止更新，新项目建议直接用 10.1。

### 边界

Tomcat 只实现 Web 相关的规范。EJB、JMS、JTA 这些属于完整应用服务器的内容它没有，分布式事务、连接池的容器级管理也不在它的职责里。Eclipse 的 Jetty 在嵌入式场景更轻，Undertow 在高并发下的内存占用更小，这些差异来自线程模型与实现取舍，不改变 Tomcat 在「标准实现 + 生态成熟」上的位置。

它也不是构建工具：依赖从哪来、编译成什么、打不打包，都是 Maven、Gradle 的事。Tomcat 拿到的是已经成型的产物。

## 目录与配置

### HOME 与 BASE 的区别

`CATALINA_HOME` 是程序本体：`bin`、`lib`、默认的 `conf`。`CATALINA_BASE` 是运行实例：`conf`、`logs`、`webapps`、`work`、`temp`。两者相同时就是本机这种单实例安装；一台机器跑多个实例时，共享同一个 HOME，各自给一个 BASE，日志、应用、配置互不干扰。

启动脚本的判断顺序是先看 `CATALINA_BASE`，没有就用 `CATALINA_HOME`。这也是为什么只改环境变量里的 HOME，第二个实例的日志还是会写进第一个实例的目录。

### 目录职责

| 目录 | 放什么 | 能不能删 |
| --- | --- | --- |
| `bin` | 启动脚本、`bootstrap.jar`、`tomcat-juli.jar` | 不能，`startup.bat` 依赖它 |
| `conf` | `server.xml`、`web.xml`、`context.xml`、`tomcat-users.xml`、`catalina.properties`、`logging.properties` | 不能，删了起不来 |
| `lib` | 容器与所有应用共享的 jar | 谨慎，这里的东西应用也能看到 |
| `webapps` | 应用目录，也是 `Host` 的 `appBase` | 可以，但里面的应用会一起没 |
| `logs` | `catalina`、`localhost`、`localhost_access_log` 等 | 可以，运行中删会被占用 |
| `work` | JSP 编译产物、会话持久化文件 | 可以，停了再删，下次重新编译 |
| `temp` | 上传临时文件、`java.io.tmpdir` 的默认值 | 可以 |

`logs` 与 `work` 是排查时最先看的两个目录：前者告诉你容器认为发生了什么，后者告诉你 JSP 被编译成了什么。

### 容器树的形状

`server.xml` 不是一份普通配置，而是一棵对象树，元素嵌套就是生命周期包含关系，结构见下图。

![server.xml 的容器树](Z:/Public/images/tomcat-container-tree.svg)

对应到本机的片段是这样：

```xml
<Server port="8005" shutdown="SHUTDOWN">
  <Service name="Catalina">
    <Connector port="8090" protocol="HTTP/1.1"
               connectionTimeout="20000"
               redirectPort="8443" />
    <Engine name="Catalina" defaultHost="localhost">
      <Host name="localhost" appBase="webapps"
            unpackWARs="true" autoDeploy="true">
        <Context path="/books" docBase="books" />
      </Host>
    </Engine>
  </Service>
</Server>
```

`Connector` 和 `Engine` 是 `Service` 下的兄弟节点，这个结构解释了为什么线程池属于连接器而不是引擎：连接器管「怎么收」，引擎管「给谁」。

`Context` 一般不用手写，由 `Host` 根据 `webapps` 自动生成。手写它的场景是需要指定 `docBase` 在别处、或者要关掉某个应用的自动部署。

### 其余配置文件

`conf/web.xml` 是全局默认描述文件，定义了 DefaultServlet、JSP Servlet 的映射，所有应用在没有覆盖时都继承它。想改静态资源的缓存头、想让 `*.jsp` 走别的 Servlet，改这里会影响全部应用。

`conf/context.xml` 里的内容会被塞进每个 `Context`，适合放全局的 `Resource` 或 `JarScanner` 配置。`conf/tomcat-users.xml` 只服务于 `manager` 与 `host-manager` 两个自带应用，业务代码的登录不在这里。

`conf/catalina.properties` 管类加载器扫描哪些 jar、`common.loader` 指向哪里，默认配置里那句 `tomcat.util.scan.StandardJarScanFilter.jarsToSkip` 很长，作用是跳过一批不会含注解的 jar，加快启动。

## 一个请求的行进路线

### 接入层的三个角色

连接器内部不是「一个连接一个线程」，而是 Acceptor 接连接、Poller 等数据、Worker 跑业务。

![请求穿过 Tomcat 的路径](Z:/Public/images/tomcat-request-path.svg)

Acceptor 只有一个，阻塞在 `accept()` 上，拿到连接就注册给 Poller 并立刻返回。Poller 用 NIO selector 等可读事件，真正有数据时才把连接交给 Worker 线程池。这套结构让「连上来但不发请求」的连接几乎不占线程，代价是实现比阻塞 IO 复杂。

在 `server.xml` 里写 `protocol="HTTP/1.1"` 时，Tomcat 10 会自动选到 `Http11NioProtocol`。想要更明确的控制可以写全类名，但多数情况下没必要。

### 从字节到 Servlet

请求进入 Worker 后依次经过：Coyote 的 Processor 解析 HTTP 报文、Mapper 按域名与路径找到 `Context` 和 `Wrapper`、四段 Valve 管道（Engine、Host、Context、Wrapper）、应用的 Filter 链、最后进 `Servlet.service()`。响应沿原路返回，写回 Socket。

Mapper 的结果会缓存在内部结构里，同一个路径第二次进来不必重新匹配。这也是为什么改 `context.xml` 之后通常要重启，而不是等它自己发现。

### 路径怎么匹配

`Context` 的 `path` 决定前缀，`ROOT` 目录对应空路径，所以 `http://localhost:8090/` 落在 `webapps/ROOT`，`http://localhost:8090/books/` 落在 `webapps/books`。

再往里由 `web.xml` 的 `url-pattern` 决定：`/api/*` 是前缀匹配，`/login` 是精确匹配，`/` 是默认匹配，会兜住所有没被前面命中的请求。静态文件能直接被访问，靠的就是 DefaultServlet 挂在 `/` 上。

匹配顺序是精确 → 最长前缀 → 扩展名 → 默认。写成 `/api/*` 又期待 `/api` 本身能命中，是常见的误解：前缀匹配要求斜杠之后还有内容，`/api` 这个请求会掉到默认匹配。

### 连接复用

响应写完不立刻关连接，`keep-alive` 让它等下一个请求。`maxKeepAliveRequests`（默认 100）限制一条连接上最多复用几次，`keepAliveTimeout` 控制空闲多久断开，不配时跟随 `connectionTimeout`。

本机 `connectionTimeout="20000"` 意味着 20 秒没有新数据就断。把它调大能让长轮询稳定一些，但同时会占用更多连接数。

## 部署与类加载

### 应用怎么被放进去

三种方式：把 `xxx.war` 放进 `webapps`（`unpackWARs="true"` 时会解压成同名目录）、直接放解压后的目录、或者写一个 `Context` 指向任意 `docBase`。

`Context` 的路径默认取目录名，想换路径要么改名，要么用 `META-INF/context.xml` 里的 `path` 属性（仅在该文件位于应用内时生效）。`ROOT` 是特殊名，映射到空路径。

`autoDeploy="true"` 时，容器后台线程周期性扫描 `appBase`，发现新的 war 或目录就部署，发现被删就卸载。扫描间隔由 `Host` 的 `backgroundProcessorDelay` 控制，默认 10 秒。

### 类加载器层级

每个应用一个类加载器，向上委派，结构如下。

![Tomcat 的类加载器结构](Z:/Public/images/tomcat-classloader.svg)

这条链带来两个直接结果。一是应用之间互相不可见，两个应用各带一份不同版本的 `spring-core` 也能共存；二是同名类只加载一次，容器层有了，应用层就不会再加载，于是依赖版本冲突表现为运行时的 `NoSuchMethodError` 而不是编译报错。

`WEB-INF/classes` 优先于 `WEB-INF/lib`，同一目录下 jar 的加载顺序不保证，所以不要靠文件名排序去决定谁的类生效。

### 热部署的代价

`reloadable="true"` 打开后，`WEB-INF/classes` 或 `WEB-INF/lib` 有变化就重新加载整个 Context。实现方式是丢弃旧类加载器、建一个新的，旧加载器连同它加载的类一起等待回收。

问题在于只要还有活跃引用，回收就不会发生。应用自己起的线程、未注销的 JDBC 驱动、被 `ThreadLocal` 持有的对象，都会把旧加载器钉住。反复热部署几十次之后 `Metaspace` 涨上去，就是这个原因。生产环境一般关掉 `reloadable`，用重启代替热部署。

## 会话与参数

### 会话的生命周期

第一次调用 `request.getSession()` 时创建 `HttpSession`，同时下发 `JSESSIONID`（默认是 Cookie，也支持 URL 重写）。会话默认存在内存里，由 `StandardManager` 管理，超时时间来自 `web.xml` 的 `session-timeout`，未配置时是 30 分钟。

正常停止时，`StandardManager` 会把会话序列化到 `work/Catalina/localhost/<应用>/SESSIONS.ser`，下次启动再读回来。所以「重启后登录态还在」是它的默认行为，想关掉就设 `pathname=""`。

`SESSIONS.ser` 序列化的是 Java 对象，放进去的自定义属性必须可序列化，否则停止时会打一条 `NotSerializableException` 然后丢掉整个会话。

多实例之间共享会话有三条路：`DeltaManager` 全量复制（节点少时够用）、`BackupManager` 只备份到一台（规模稍大）、`PersistentManager` 配 JDBC 或 Redis 存储（跨机房时唯一实用的）。前两种依赖组播或静态成员列表，配置成本不低。

### 线程与连接参数

| 参数 | 默认值 | 含义 | 调大的代价 |
| --- | --- | --- | --- |
| `maxThreads` | 200 | 同时处理请求的线程数 | 上下文切换与内存 |
| `minSpareThreads` | 10 | 常驻空闲线程 | 空闲时也占内存 |
| `acceptCount` | 100 | 等待队列长度，满了就拒绝 | 排队时间变长，客户端先超时 |
| `maxConnections` | 8192 | 同时保持的连接数 | 文件描述符 |
| `connectionTimeout` | 20000 | 建连与读数据的超时（毫秒） | 慢连接占资源更久 |
| `maxKeepAliveRequests` | 100 | 单连接最多复用次数 | 长连接收益与公平性 |

容量估算可以先用一个粗公式打底。设平均响应时间为 $R$（秒），线程数为 $N$，则单实例的吞吐上限约为

$$
\lambda_{\max} \approx \frac{N}{R}
$$

这个式子假设线程几乎不空闲，实际值会更低。它的用处是倒推：要求 500 QPS、平均响应 50 ms，需要约 25 个线程同时在工作，`maxThreads=200` 留了足够余量；如果平均响应变成 500 ms，同样的线程数只能撑 400 QPS，此时加线程不如先查慢在哪。

## 运行与排查

### 启停与日志

```bat
bin\startup.bat
bin\shutdown.bat
bin\catalina.bat run
bin\configtest.bat
```

`startup` 会新开一个窗口跑 `catalina start`，关掉那个窗口不等于停服务；要停就用 `shutdown.bat`，它连的是 `8005` 端口的关闭指令。`catalina.bat run` 在前台跑，异常直接打在控制台，调试启动问题时比 `startup` 好用。`configtest.bat` 只解析配置不启动，改完 `server.xml` 先跑它。

日志分工：

| 文件 | 记录什么 |
| --- | --- |
| `logs/catalina.YYYY-MM-DD.log` | 容器生命周期、部署、启动异常 |
| `logs/localhost.YYYY-MM-DD.log` | 应用抛出的未捕获异常、`System.err` |
| `logs/localhost_access_log.*.txt` | 访问日志，默认不开 |
| `logs/manager.*.log`、`host-manager.*.log` | 两个自带管理应用 |
| 控制台 | 启动过程的全部输出 |

启动成功会打印一行 `Server startup in [xxx] milliseconds`，没看到这行就是没起来，往上翻第一处 `SEVERE`。

### 常见故障对照

| 现象 | 大概率原因 | 处理 |
| --- | --- | --- |
| 启动即退出，日志有 `Address already in use` | 端口被占，`8005` 或 `8090` | `netstat -ano \| findstr :8090` 找进程 |
| 访问 404，文件明明在 | 路径没对上 `Context`，或 war 没解压 | 看 `webapps` 下是否生成同名目录 |
| 访问 404，日志无记录 | 请求没到应用，被 Host 或 Mapper 挡了 | 核对 `server.xml` 端口与访问地址 |
| 502/503 来自前置代理 | 连接器没监听，或线程被打满 | 先直连 `8090` 排除代理 |
| `ClassNotFoundException` | jar 不在 `WEB-INF/lib`，或被打进容器层 | 查 `lib` 与 `WEB-INF/lib` 的实际内容 |
| `NoSuchMethodError` | 类加载器命中旧版本 | 找同名 jar，清 `work` 后重启 |
| JSP 报编译错误 | 源码语法错，或缺依赖 | 看 `work/Catalina/localhost/.../org/apache/jsp` 生成的 java |
| 中文乱码 | `URIEncoding` 未设或数据库连接串缺字符集 | Tomcat 8 起默认 UTF-8，先查连接串 |
| `OutOfMemoryError: Metaspace` | 热部署次数过多，旧加载器未回收 | 关 `reloadable`，查线程与驱动泄漏 |
| 启动卡住不动 | 应用 `init()` 里做阻塞操作 | 用 `jstack` 看主线程栈 |

### 内嵌模式下的差别

Spring Boot 打出的 jar 没有 `CATALINA_HOME`，也没有 `server.xml`。容器由代码构建，参数从 `server.*` 与 `server.tomcat.*` 读：

```properties
server.port=8080
server.tomcat.threads.max=200
server.tomcat.accept-count=100
server.tomcat.max-connections=8192
server.tomcat.basedir=./tomcat
```

`basedir` 决定 `work` 目录落在哪，不配时用系统临时目录，这就是「内嵌模式下找不到 JSP 编译产物」的原因。要自定义 `Connector` 或加 Valve，得注册 `TomcatConnectorCustomizer` 或 `TomcatContextCustomizer`，配置文件那条路在这里不通。

外置容器部署仍然有意义：多个应用共享一个 JVM、需要 `manager` 页面做运维、或者运维规范要求应用与容器分离。两种模式对应用代码的要求不同，`war` 部署时 `provided` 的依赖由容器提供，打成可执行 jar 时这些依赖必须打进去。
