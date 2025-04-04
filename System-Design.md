## System Design考点 ：
* 数据结构
* 系统
* 设计模式
## System Design考察流程：

1. function 
1. endpoint（有些系统没有） 
1. work flow（说重点流程）跟面试官讨论
1. storage（有些系统没有）
1. 技术重点（面试官会引导）
1. deep dive（更深入的探讨，自己的理解，提出自己的见解）
# back of the envelope estimation:数据规模
*  1pb <= 1t <= 1gb <= 1mb <= 1kb = 1024bites 2的10次方
* 1mb = 1000kb 2的20次方
* 1gb = 1000mb 2的30次方
* 1t = 1000gb 2的40次方

时间：
* 1 second = 1000 millisecond
* 1 millisecond  = 1000 microsecond
* million = 1,000,000(通常以3个0为一个单位)
* billion = 1000,000,000
QPS RPS
* RPS：Request per second
* QPS: Query per second
* mysql 的qps 约为1000
* k-v 的qps 10,000
* cache qps 100,000 ~ 1M

```
HOTEL
1.网站上有多少hotel？5000
2.hotel的入住率？70%
3.入住天数？3天

5000 X 0.7 / 3 = 240,000
在数据库里产生了240,000 个entry
假设所有query中的10% 会insert entry
2,400, 000 访问量 => 24就是QPS 
daily=>秒：10的5次方
总结：算出来的是平均值，但是我们需要peak值，不能让平均值贴近数据库的极限值。如，Mysql是可以承载24的，如果是500就需要和面试官商量

```


# WhatsApp
## Function
* 用户可以一对一交流
* 用户也可以群组交流
* 系统支持消息状态：如已发送、已送达和已读
* 系统支持媒体共享，如图像、视频、音频
* 消息存储，用户可以查阅聊天记录
* 用户离线时依然可以获得消息，上线后可以收到消息。

## Endpoint
<img width="809" alt="image" src="https://github.com/user-attachments/assets/c783ed7b-18b0-4bb7-a6fc-65ef92590d5a">


* 用户 A 已连接到 WebSocket 服务器，它向message service发送一条消息Group/A。
* message service将消数据送到 Kafka。消息将保存在那里以供进一步处理。In Kafka, a group can be a topic, and the senders and receivers can be producers and consumers, respectively
* group service保存系统中每个组中用户的所有信息。包括用户 ID、组 ID、状态、组图标、用户数量等。它连接 MySQL 数据库集群，具有多个地理分布的辅助副本multiple secondary replicas distributed geographically。还存在一个 Redis 缓存服务器来缓存来自 MySQL 服务器的数据。地理分布的副本和 Redis 缓存都有助于减少延迟reducing latency.。
* The group message handler与the group service进行通信以检索 Group/A用户的数据。retrieve data of Group/A users
* 群消息处理器按照与WebSocket服务器相同的流程，将消息传递给各个用户。the group message handler follows the same process as a WebSocket server
# TinyURL
## Function
* 系统可以将长链接转为唯一的短链接
* 访问这个短链接时，可以重定向到原始URL
* 可以删除、更新这个短链接
* 用户也可以设置默认的过期时间。
## Endpoint

<img width="809" alt="image" src="https://github.com/user-attachments/assets/28a7f436-36b1-4df7-9564-b8e418f2283c">

* Cache：read-intensive，使用Memcached 
* Shortening：新短链接会由application server转发到gets forwarded to（SUG），成功生成短链接后系统会将one copy back发回给用户，并将记录存入数据库，以备日后使用for future use。
* Redirection：Application servers在收到重定向请求后，check the caching system and database是否有所需的记录。如果找到，应用服务器会将用户重定向到associated long URL。
* Deletion：用户可以通过请求Application servers来删除记录

# Google Map
## Function
* 用户可以在地图上定位当前位置
* 用户也可以找到目的地位置
* 给定出发地和目的地，系统应根据交通类型，按距离和时间推荐最佳路线
* 选择路线后，可以实时导航。用户选择其他路线后，也可以及时通知。

## Endpoint
<img width="803" alt="image" src="https://github.com/user-attachments/assets/92c43839-4afe-49b5-aa8b-e781fa98181b">

* Location finder：用于查找用户当前位置并在地图上显示的服务
* Route finder：he paths between two locations
* Navigator：keeps track of users’ journeys 并更新位置发送通知给用户
* Distributed search：converting place names to latitude/longitude values
* Area search service：它使用graph processing service找到从the source to the destination的最佳路径
* Graph processing service：runs the shortest path algorithm
* Database：使用图数据库如 DataStax Graph to store the graph for our design
* Pub-sub system：当用户deviates from 建议的路径时the pub-sub pings the area search service to find a new route
* Third-party road data：collect the road data from third-party resources

刚一开始使用的是Location finder，定位用户大致的位置：
Location finder：用于查找用户当前位置并在地图上显示的服务
Route finder：he paths between two locations。初步的计算，呈现出可能的路径。
Navigator：keeps track of users’ journeys 并更新位置发送通知给用户
Distributed search：converting place names to latitude/longitude values。数据化的处理。例如，把餐馆和用户位置转为经纬度
Area search service：它使用graph processing service找到从the source to the destination的最佳路径。【orchestration】（交响乐团）扮演指挥家（一般连线比较多的，非常重要的组件）。数据整合。
Graph processing service：runs the shortest path algorithm。前两三个最优解。一直在计算的系统。
Database：使用图数据库如 DataStax Graph to store the graph for our design。【Persistence Layer】指DB，存储层。
Pub-sub system：当用户deviates from 建议的路径时the pub-sub pings the area search service to find a new route
Third-party road data：collect the road data from third-party resources.卫星、其他机构。
Graph Building：对UI的呈现，把数据变成图

# YouTube
<img width="696" alt="image" src="https://github.com/user-attachments/assets/48d830b7-ab66-43ff-b2f5-b82be73c8253">

* Load balancers：为了在 Web 服务器之间分配大量用户请求。
* Web servers： Web 服务器接收用户请求并做出响应。这些服务器可视为处理用户请求的 API 服务器的接口。
* Application server：应用程序和业务逻辑The application and business logic在应用服务器中。它们准备 Web 服务器处理最终用户查询所需的数据。
* User and metadata storage：保存视频元数据和与用户相关的内容所需的存储必须存储在不同的存储集群中storage clusters。这是因为出于可扩展性目的，大量不太相关的数据应该解耦。 a large amount of not-so-related data should be decoupled for scalability purposes
* Bigtable： 对于每个视频，我们都需要多个缩略图thumbnails。Bigtable 具有高吞吐量和存储键值数据的可扩展性high throughput and scalability for storing key-value data。
* Upload storage：上传存储是临时存储temporary storage，可以存储用户上传的视频。
* Encoders：每个上传的视频都需要压缩和转码compression and transcoding成各种格式。
* CDN and colocation sites： CDN 和主机托管站点存储热门和中等热门内容，这些内容更靠近用户，便于访问easy access。

# Instagram：
<img width="788" alt="image" src="https://github.com/user-attachments/assets/2523897b-7602-4fb6-bc99-5d52abb34071">

* Push-based users: hundreds or thousands followers.
* Pull-based users: a hundred thousand or millions followers.
* push approach：每个用户都负责pushing the content they posted to their followers’ timelines。push the post to each follower。
* pull approach：当用户打开 Instagram 时，首先，fetch the list of people the user follows，获取他们最近发布的照片​​，将它们存储在队列中，然后显示给用户。但这种方法响应速度较慢，因为每次用户打开 Instagram 时我们都会生成时间线timeline。Instagram is a read-heavy system。



# Yelp
<img width="890" alt="image" src="https://github.com/user-attachments/assets/4acb5005-4c35-4aa0-ae03-9fd6567c164b">

* Segments producer：负责与Google 地图进行通信

# Uber
<img width="962" alt="image" src="https://github.com/user-attachments/assets/0feb84e3-c461-4a8b-9d6b-9bddf3ba97e8">

# Twitter
<img width="938" alt="image" src="https://github.com/user-attachments/assets/53011667-bd72-414e-943d-2f246558c8f7">

# Typeahead Suggestion
<img width="964" alt="image" src="https://github.com/user-attachments/assets/be699f32-f495-45ce-93dd-704efed7dbb5">

# Google Docs
<img width="977" alt="image" src="https://github.com/user-attachments/assets/e887b04b-d9c4-4e5a-8431-445d28bd2cd1">

# Newsfeed
<img width="880" alt="image" src="https://github.com/user-attachments/assets/eda9a81c-beaa-4808-b58d-aa43576fdf8e">

# Web Crawler
<img width="935" alt="image" src="https://github.com/user-attachments/assets/da4540f6-8eb0-488c-b6aa-7b4b47c1492c">

# Quora
<img width="831" alt="image" src="https://github.com/user-attachments/assets/c88cb377-db4b-48a3-ac4b-0b05b41a0527">


# Tiktok


