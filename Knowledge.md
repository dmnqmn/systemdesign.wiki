# DNS Domain Name System，域名系统
Internet’s naming service ：maps human-friendly domain names to machine-readable IP addresses
* 域名解析方法 two ways to perform a DNS query
1. Iterative：本地 DNS 服务器requests the root, TLD, and the authoritative servers for the IP address，直到找到域名对应的 IP
2. Recursive：Client向本地 DNS 服务器发起查询请求，The local server further requests the root DNS name servers. The root name servers forward the requests to other name servers
* DNS 缓存
1. 本地 DNS 服务器会缓存查询结果，提高性能。采用TTL管理缓存。

# Load Balancer
* 定义
distributes traffic across multiple servers, preventing any single server from becoming overloaded
* 功能
1. Performance：每个请求可以根据LB的strategy合理can be allocated to服务器上，优化性能
2. Availability：管理服务器池 Manages a pool of servers to provide fault tolerance
3. Scalability：支持upscaling and downscaling，以有效处理不同的负载
4. Health Check：通过heartbeats监控服务器确保正常运行
5. TLS Termination：将 TLS/SSL encryption and decryption从后端服务器卸载Offloads，以提高性能。
6. Traffic Forecasting：对流量预测分析，为未来的请求分配提供支持
7. Security：通过流量过滤和速率限制来增强安全性，有效阻止DDoS attacks and other threats
8. Service Discovery：监测每个系统的 the operational status 
9. client, web sever, application sever , database 之间都可以放 load balancer
10. Service Registration：系统在改变状态时，lb 也会知道改变的状态
* Algorithms of load balancers
1. Round Robin：each request is forwarded to a server in sequence
2. Weighted Round Robin：每个node都is assigned a weight。权重越高，请求越多。
3. Least Connections：将请求分配到当前连接数最少的服务器
4. IP Hash：根据客户端IP地址的哈希值分配请求，确保同一客户端的请求总是被分配到同一台服务器
5. Least Response Time：将请求分配到响应时间最短的服务器，提高用户体验

# CDN Content Delivery Network
* concept
CDN是一组geographically distributed proxy servers。between client and the origin server。由于网络边缘靠近最终用户，因此放置代理服务器有助于通过reducing latency and saving bandwidth。
* 工作原理
当用户Request通过DNS或HTTP redirected to最近的CDN edge node，如果该节点没有缓存请求的内容，fetch the content from the origin server and cache it。缓存通常使用TTL（Time To Live）来决定内容的有效期validity period

# relational database
* 关系型数据库特点
1. 内在联系inner connection
2. read heavy :关系数据库
* 关系型数据库的事务特性：ACID 
1. 原子性（Atomicity）：是一个不可分割的工作单元atomic unit，要么全部执行成功，要么全部执行失败回滚，不存在部分执行的情况
2. 一致性（Consistency）：将数据库从一个一致性状态转移到另一个一致性状态。 At any given time, the database should be in a consistent state
3. 隔离性（Isolation）：多个事务并发执行时，they shouldn’t be affected by each other
4. 持久性（Durability）：指一旦事务提交成功，其所做的修改 survive permanently in the database，即使系统发生故障或重启，数据也不会丢失

*  备份复制
1. 备份（Backup）：指将数据的副本保存到一个单独的存储设备上，以防止数据丢失或损坏。
2. 复制（Replication）：指在两个或多个存储系统之间实时同步数据。以确保在一个系统出现故障时，另一个系统可以立即接管。分为synchronous replication和asynchronous replication是否等待辅助节点的返回。

* 分片技术（Sharding）或数据分区（Data Partitioning）将数据库表拆分成更小、更容易管理的部分。
1. Horizontal Sharding：将同一个表中的数据by rows across different databases。每个数据库存储表的一部分行。
2. Vertical Sharding：将表按列拆分into multiple parts, with each part storing a subset of the table's columns.

# non-relational database 或者 NoSQL database
1. Key-Value Store：Amazon DynamoDB、Redis 和 Memcached DB
2. Document Store：数据以文档的形式存储，文档可以是JSON、XML等格式。MongoDB 和 Google Cloud Firestore
3. Columnar Family Store：将数据存储在列中而不是行中.Cassandra、HBase、Hypertable 和 Amazon SimpleDB
4. Graph Database：数据以图（节点和边）的形式存储，适合处理复杂的关系数据和图结构数据。Neo4J、OrientDB 和 InfiniteGraph

# 缓存
* concept
缓存是一种temporary data storage，更快地提供数据。当请求时，it retrieves data from the cache（cache hit）并服务用户。如果数据在缓存中不可用（cache miss），则会从数据库中查询数据。
* 缓存过期策略Expiration Policy
1. TTL:Time to Live 每个缓存项都有一个fixed lifetime，超过这个时间后，该项会被automatically removed。
2. TTI:Time to Idle缓存项在a certain period未被访问accessed则会被移除。

* 驱逐策略（Eviction Policy）驱逐策略决定哪些数据应被移除以腾出空间.
1. LRU（Least Recently Used）：最久未使用的数据优先被移除
2. LFU（Least Frequently Used）：使用频率最低的数据优先被移除。
3. FIFO（First In First Out）：最早进入缓存的数据优先被移除。

* 一致性（Consistency）:(指缓存中的数据与源数据的一致性)
1. cache与database数据一致
2. cache之间数据一致

* cache usage：
1. 缓解故障Mitigating Failures：防止大量无效请求击穿缓存直接访问数据库
2. 缓存预热：在系统启动 Preloading frequently used data into the cache
3. 监控和报警Monitoring and Alerts

# 消息队列（Message Queue，MQ）
* 定义：Middleware for asynchronous message passing in distributed systems
* Message包含a header (metadata) and a body (actual data)
* 生产者（Producer）：发送消息到队列的应用程序或系统。消费者（Consumer）：从队列中读取和处理消息的应用程序或系统。中间件（Broker）：管理消息队列的系统组件，负责接收、存储和分发消息
* 常见队列：Apache Kafka、RabbitMQ

# Pub-Sub
是一种asynchronous service-to-service通信方法，使用于serverless和microservices architectures。

# Search

# CAP（在一个distributed system中无法同时满足一致性、可用性和分区容错性这三个特性）
1. 一致性（Consistency）：指系统中的所有节点在同一时间具有相同的数据。
2. 可用性（Availability）：指系统能够保证在任何时间点都能够处理客户端的请求，即系统在遇到故障或者异常情况时，仍然能够继续提供服务。
3. 分区容错性（Partition Tolerance）：指系统能够在面临网络分区（即网络发生分隔，节点之间无法通信）的情况下仍然能够保持正常运行。

# Stateful API与Stateless API
1. stateful:保存客户端的状态信息，这意味着服务器必须记住每个客户端的上一次请求的状态。如SOAP（Simple Object Access Protocol）（基于XML的通信协议）websocket
2. stateless:服务器不需要记住客户端的任何先前状态。如RESTFUL API、GraphQL API（client根据自己的需求查询，只获取所需的数据，而不是整个资源。）
* stateless优势：1.效率高（即performance性能好）2.更加灵活可以接受不同format

# WebSocket
1. WebSocket允许服务器和客户端之间的双向通信。一旦WebSocket连接建立，它将在整个会话期间保持打开状态.
2. 工作原理：
* 握手：客户端发起WebSocket连接请求。服务器返回websocket握手响应。客户端收到握手响应后，创建websocket连接。
* 数据传输：双向通信。
* 连接关闭：client或server发送关闭帧。收到的一方确认并响应。
3. 心跳机制：client和server通过心跳包（空数据帧）来保持连接状态，以防止连接因长时间没数据传输而被切断。

# GraphQL
* 客户端通过定义（Schema）查询来请求特定的数据字段，避免过多数据传输。
* 实时更新:支持订阅（Subscriptions），允许客户端订阅特定事件，当事件发生时，服务器会推送更新到客户端，实现实时数据更新

# TCP/IP 由一系列协议组成，确保数据能够从一个计算机传输到另一个计算机
1. 应用层（Application Layer）：提供应用程序之间的通信服务，包括HTTP、FTP、SMTP、DNS等
2. 传输层（Transport Layer）：包括TCP和UDP，TCP提供可靠、有序和错误检查的数据传输，而UDP提供较简单、不可靠的传输方式
3. 网络层（Internet Layer）：最主要的协议是IP，用于路由和寻址。
4. 链路层（Link Layer）：物理设备之间的数据传输

# TCP
* 三次握手：
1. client发送一个SYN（同步序列号）包给服务器，请求建立连接
2. 服务器收到SYN包后，发送一个SYN-ACK包，表示同意连接并回复确认序列号
3. 客户端收到SYN-ACK包后，发送一个ACK包，表示确认连接建立
* 四次挥手：
1. 客户端发送一个FIN（结束）包，表示请求终止连接
2. 服务器收到FIN包后，发送一个ACK包，表示确认收到终止请求
3. 服务器发送一个FIN包，表示同意终止连接
4. 客户端收到FIN包后，发送一个ACK包，表示确认连接终止

# IP 
* 版本：IPv4 和 IPv6.
1. IPv4：32 位地址，以点分十进制表示
2. IPv6：128 位地址，以冒号分隔的十六进制表示
* IP地址管理
1. 静态地址分配：手动配置设备的 IP 地址，适用于小型网络。
2. 动态地址分配（DHCP）：自动分配 IP 地址，适用于大型网络。
* 私有IP和共有IP
1. 私有 IP：用于局域网内部，无法直接在互联网使用。
2. 公有 IP：在全球范围内唯一，可用于互联网通信。
3. NAT（网络地址转换）：将私有 IP 映射为公有 IP

# gRPC(Remote Procedure Call, RPC)
* 在分布式系统中方便地进行跨语言的通信。
* 特性：
1. 基于 HTTP/2，提供多路复用、头部压缩和双向流等特性，提升了传输效率和性能。
2. 使用 Protocol Buffers 进行数据序列化，反序列化速度快，数据传输量小。
3. 支持客户端到服务器、服务器到客户端的流式数据传输，适用于需要长连接、实时通信的应用场景

# 微服务（Microservices）
* 将应用程序拆分为小的、独立部署的服务，用HTTP/REST或消息队列交互

# HTTPS：
在HTTP的基础上添加SSL（Secure Sockets Layer）或TLS（Transport Layer Security）加密来保证数据安全性。
 

#  二分查找
``` 
lower_bound (>=x) (leftmost/minimum)第一个大于等于X的位置
l, r = 0, n-1
while l < r:
    mid = l+r>>1
    if arr[mid] >= target: r = mid
    else: l = mid+1
return l

upper_bound (>x) (rightmost/maximum) 第一个大于X的位置，而不是X的位置，所以可能答案要l-1
l, r = 0, n
while l < r:
    mid = l+r>>1
    if arr[mid] <= target: l = mid+1
    else: r = mid
return l
```

# 算法技巧
```
向上除 (a+b-1)/b
求极值时：例如最大绝对值差，往往要求最小值最大值。
```

# 时间复杂度
```< 10^8 (5 * 10 ^ 7)
>= 10^8: logn, sqrt(n)
>= 10^7: n
>= 10^5: n, nlogn
>= 10^3: n^2
>= 100: n^3
>= 30: 2^n, binary 

堆技巧：
求最大值时，小顶堆。最小值，大顶堆。
小顶堆：三角形中，顶点永远是最小的。nlog(n)
大顶堆：三角形中，顶点永远是最大的。nlog(n)

setattr(ListNode, "__lt__", lambda a,b:a.val < b.val) 给元素赋值属性,__lt__代表小于的属性,lambda隐匿函数
getattr：从元素中获取某种属性 
hasattr: 判断元素中是否包含某种属性

二分思想：
先找mid, 用极值思想确定min/max值，确定条件。

栈stack：
loop，栈将不符合的值pop，push。

滑动窗口：
loop，反条件while

多路快排：
枚举的值是不变的，第二个for循环时只变化另一个

1 << n 代表 2 的 n 次方

clarify reqs
Test case
Observables
Strategy
Implement
verify

```

# 树(直接想两层就可以root left right来推)
* Search Tree（通常为Binary Search Tree）记模版
* Binary Search Tree:所有的左子树都小于root.val, 所有右子树都大于root.val
* Balanced Tree：平衡树，没有任何节点以及子节点高度差超过1
* Complete Binary Tree：完全二叉树，除了最后一层之外，每一层都完全填满
* Full Binary Tree：满二叉树，相对的是Complete Binary Tree
* 公共祖先：记模版
* Counter计数器： 属于Collections模块，在该模块中还有常见的双端队列Duque和默认字典Defaultdict、有序字典Orderdict、namedtuple具名元组

```
Bottom up(站在root left right)
def dfs(root): 明确dfs定义
    (1)if not root:
        return 0
    (2)l, r = dfs(root.left), dfs(root.right) #站在root处需要的l,r的返回信息
    (3)update 结果值
    (4)与第一步一样，要返回【需要向上面节点传递的结果值】(站在left节点处，看要给root返回什么)
```

```
树层序遍历
(1)q = deque()
(2)q.append(root)
(3)while q:
    k = len(q) (3.1)
    for _ in range(k): (3.2)
        cur = q.popleft()
        if cur.left: q.append(q.left)
        if cur.right: q.append(q.right)

```

```
【重点】中序遍历BST可以得到升序数组（升序的数组可以转为平衡BST，无序的数组转为平衡树）
preorder traversal:
def dfs(root):
    if not root:
        return
    ans.append(root.val) # 决定了前中后
    dfs(root.left)
    dfs(root.right)
ans = []
dfs(root)
return ans
```

```
NodeList

快慢指针：
（1）slow 在后面 fast在前面，fast比slow多走k步，
（2）fast到结尾时，slow的下一个就是要处理的头节点
```
```
DFS: （1）退出条件（2）当前要做什么，走到新的节点要做的事情，比如要把自己标记为0（3）向外走，新的递归
```

# 设计原则SOLID
1. 单一职责原则 (Single Responsibility Principle）要求一个类只负责一个功能
2. 开闭原则 (Open-Closed Principle)应该对扩展开放，对修改关闭
3. 里氏替换原则 (Liskov Substitution Principle)子类应该能够完全替代父类的行为
4. 接口隔离原则 (Interface Segregation Principle)一个类不应该依赖于它不需要的接口.将接口拆分成更小、更具体的部分
5. 依赖倒置原则 (Dependency Inversion Principle)抽象不应该依赖于具体实现，具体实现应该依赖于抽象(高层模块不应该依赖于低层模块)

# 继承、封装、多态（OOP3大特性）
1. 继承是指一个类（子类）可以继承另一个类（父类）的属性和方法。
2. 封装是将数据和方法封装在一个类中，并对外部隐藏数据的实现细节，只提供对外的接口进行访问。
3. 多态是同一个行为具有多个不同表现形式或形态的能力。继承+重写。
比如，打印机接口，彩色打印机和黑白打印机继承打印机接口，并重写该接口。为多态。

# 常用23 种设计模式可以分为三大类：
### 创建型模式（Creational Patterns）
### 结构型模式（Structural Patterns）
### 行为型模式（Behavioral Patterns）

### 创建型模式（Creational Patterns）
1. 单例模式 (Singleton Pattern)
2. 工厂方法模式 (Factory Method Pattern)
3. 抽象工厂模式 (Abstract Factory Pattern)
4. 生成器模式 (Builder Pattern)将一个对象的构造过程分解成多个简单的步骤，并在这些步骤中构建对象的不同部分，然后将它们组合起来以创建完整的对象。
5. 原型模式（Prototype Pattern）对象存储在缓存中，并使用其 clone() 方法来创建对象的克隆。如开发环境、生产环境、测试环境数据库配置

### 结构型模式（Structural Patterns）
1. 适配器模式（Adapter Pattern）【转换头】（对象适配器和类适配器）它能使接口不兼容的对象能够相互合作
* 类适配器：适配器类继承了被适配者类，并实现了目标接口。
* 对象适配器：适配器类包含一个被适配者类的实例（可能也需要继承被适配者类），并实现了目标接口。
2. 装饰器模式（Decorator Pattern）允许你通过将对象放入特殊封装对象中（装饰器类），来为原对象绑定新的行为。
3. 桥接模式（Bridge Pattern）
4. 代理模式（Proxy Pattern）
5. 外观模式（Facade Pattern）
6. 组合模式（Composite Pattern）
7. 享元模式（Flyweight Pattern）

### 行为型模式（Behavioral Patterns）
1. 策略模式（Strategy Pattern）
2. 模版模式（Template Pattern）
3. 观察者模式（Observer Pattern）
4. 迭代器模式（Iterator Pattern）
5. 中介者模式（Mediator Pattern）
6. 状态模式（State Pattern）
7. 职责链模式（Chain of Responsibility Pattern）
8. 命令模式（Command Pattern）
9. 备忘录模式（Memento Pattern）
10. 解释器模式（Interpreter Pattern）
11. 访问者模式（Visitor Pattern）



