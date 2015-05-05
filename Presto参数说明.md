* discovery.http-client.\*：worker节点的discoverymodule向discovery server发送节点通知（put /v1/announcement/{node_id}），discovery.http-client.*参数为相关的http client参数设置

* failure-detector.http-client.\*：HeartbeatFailureDetector通过http ping worker节点，failure-detector.http-client.*相关参数为对应的http client设置				

* exchange.http-client.\*：worker节点执行任务过程中，不同stage阶段要通过http请求向其他worker节点拉取中间数据，exchange.http-client.\*：相关参数为exchange阶段拉取数据对应的http client参数				

* scheduler.http-client.\*：调度器通过http向节点发送任务调度信息,scheduler.http-client.*相关的参数为调度器发送调度请求时的http client参数			

* execute.http-client.\*：presto client通过http提交查询请求时的http client参数设置（StatementClient）					

* event.http-client.\*：节点执行任务过程中向query monitor发送查询过程事件信息，monitor记录到server.log中，如：
com.facebook.presto.event.query.QueryMonitor TIMELINE: Query 20150423_080442_00017_ykixu :: elapsed 27.00ms :: planning 12.06ms :: scheduling 15.00ms :: running 0.00ms :: finishing 15.00ms :: begin 2015-04-23T16:04:42.935+08:00 :: end 2015-04-23T16:04:42.962+08:00
event.http-client.\*相关参数均为相关的jetty http client参数				

* http-server-\*参数：presto节点使用内建的jetty server和rest接口对外提供服务，http-server-\*相关参数均为jetty server相关的配置项				



参数名 | 所属配置文件 | 参数含义 | 默认值
-------- | ----------- | ----------- | -------
discovery-server.enabled | etc/config.properties | coordinator节点是否同时开启discovery server | FALSE
node-scheduler.include-coordinator | etc/config.properties | 是否运行在coordinator节点分配任务 | TRUE
node-scheduler.location-aware-scheduling-enabled | etc/config.properties | 是否启用数据位置本地化调度，优先选择split所在worker节点 | TRUE
node-scheduler.max-pending-splits-per-node-per-task | etc/config.properties | 当节点所分配的split个数达到node-scheduler.max-splits-per-node所设定的参数值时，还可分配额外的最大split个数,判断逻辑为，当节点已分配split个数达到node-scheduler.max-splits-per-node最大值时，判断需要分配的的split个数和节点正在等待队列里的split个数之和是否<此参数值，如是，则仍可选择该节点进行分配 | 10 
node-scheduler.max-splits-per-node | etc/config.properties | 节点允许分配最大split个数 | 100 
node-scheduler.multiple-tasks-per-node-enabled | etc/config.properties | 调度器选择备选节点（candidateNodes）时，允许在同一个stage过程中多次选择同一个节点备选 | FALSE 
node-scheduler.min-candidates | etc/config.properties | Source Stage最小备选节点个数（candidateNodes） | 10 
node.binary-spec | etc/node.properties | 节点JavaVM二进制规范 | null
node.config-spec | etc/node.properties | 节点JavaVM配置 | null 
node.environment | etc/node.properties | node节点环境名称，presto集群每个节点该名称必须一致 | null
node.location | etc/node.properties | 节点JavaVM路径 | null
node.bind-ip | etc/node.properties | node绑定server socket时的使用的ip地址，如未设定，绑定时使用任意IPv4地址 | null
node.external-address | etc/node.properties | node外网地址 | null
node.id | etc/node.properties | 节点id，要求每个节点id都是唯一 | null
node.ip | etc/node.properties | 节点内网地址 | null 
node.pool | etc/node.properties | 节点所在pool名称 | general 
query.client.timeout | etc/config.properties | 客户端查询超时时间，超过该时间客户端无heartbeat，则丢弃该查询，并抛出AbandonedException异常 | 5.00m
query.initial-hash-partitions | etc/config.properties | 初始hash partition个数，fix stage使用这个参数分配节点个数 | 8
experimental.big-query-initial-hash-partitions | etc/config.properties | 启用big-query时，初始hash parition个数，默认活跃节点个数 | 节点数 | 
query.max-age | etc/config.properties | SqlQueryManager缓存了历史查询信息，若内存中保留的query个数超过了query.max-history所配置的值，则会把超过了query.max-age的query从内存中移除。 | 15.00m 
query.max-history | etc/config.properties | SqlQueryManager查询历史缓存最大保留个数 | 100 
query.manager-executor-pool-size | etc/config.properties | SqlQueryManager查询管理器线程个数 | 5 
query.remote-task.max-consecutive-error-count | etc/config.properties | task允许连续出错的次数 | 10 
query.remote-task.min-error-duration | etc/config.properties | task出错距离上次请求成功的最小时间阈值，超过这个阈值并且出错次数超过query.remote-task.max-consecutive-error-count则认为task失败 | 2.00m 
query.schedule-split-batch-size | etc/config.properties | 批量调度split的个数 | 1000 
task.client.timeout | etc/config.properties | task heartbeat超时时间，超过则丢弃该task，并抛出AbandonedException异常 | 5.00m 
task.info.max-age | etc/config.properties | SqlTaskManager缓存tasks的过期时间，task结束时间距离现在时间间隔若超过了此参数的值，则从SqlTaskManager内存中移除 | 15.00m 
"task.shard.max-threads->task.max-worker-threads" | etc/config.properties | 其默认值为节点cores*4,单个Worker处理split的最大并发度 | 128 
task.max-memory | etc/config.properties | 单个task最大可用内存数 | 256MB 
experimental.big-query-max-task-memory | etc/config.properties | big query支持的最大task可用内存 | 2*task.max-memory 
task.operator-pre-allocated-memory | etc/config.properties | 每个operator（目前TopNRowNumberOperator/AggregationOperator/HashAggregationOperator）预分配的内存 | 16MB 
sink.max-buffer-size | etc/config.properties | SqlTask outputbuffer最大值 | 32MB
task.cpu-timer-enabled | etc/config.properties | 是否统计线程cpu时间,通过ThreadMXBean实行 | TRUE 
maven.repo.local | etc/config.properties | plugin maven 本地repository | System.getProperty("user.home") + "/.m2/repository" 
maven.repo.remote | etc/config.properties | plugin maven 远程repository | [http://repo1.maven.org/maven2/] 
plugin.config-dir | etc/config.properties | plugin配置目录 | etc
plugin.dir | etc/config.properties | 已安装的plugin目录 | plugin
plugin.bundles | etc/config.properties | plugin列表，“,”分隔 | null
coordinator | etc/config.properties | 是否为coordinator节点 | TRUE
presto.version | etc/config.properties | 版本 | null 
"analyzer.experimental-syntax-enabled->experimental-syntax-enabled" | etc/config.properties | 是否支持正在试验的语法（approximate、Rescaling） | FALSE 
compiler.interpreter-enabled | etc/config.properties | Presto会将执行计划中的ScanFilterAndProjectOperator和FilterAndProjectOperator动态编译为Byte Code，并交给JIT去编译为native代码，该参数控制如果动态编译失败是否执行，（compilation failed, use interpreter），设为true如果动态编译失败，查询不会失败，但会执行较慢 | TRUE
compiler.new-bytecode-generator-enabled | etc/config.properties | 是否启用新的字节码编译（release 0.74 This version includes new infrastructure for bytecode compilation, and lays the groundwork for future improvements.） | TRUE 
service-inventory.uri | etc/config.properties | Discovery client通过service inventory API发现可用的discovery servers地址，此参数为service inventory的URI，此功能为实验性，目前仍支持discovery.uri方式设置discovery server地址，此参数为airlift参数，经测试，目前presto还不支持此功能。 | null
service-inventory.update-interval | etc/config.properties | Service inventory 服务的更新时间 | 10.00s 
discovery.uri | etc/config.properties | discovery server的地址，discovery-server.enabled=true时和coordinator节点的uri相同 | null 
discovery.http-client.key-store-path | etc/config.properties | discovery announcement client 数字证书路径 | null
discovery.http-client.max-connections | etc/config.properties | 未用到 | 200
discovery.http-client.max-connections-per-server | etc/config.properties | discovery announcement client到每个destination的最大连接数 | 20
discovery.http-client.max-content-length | etc/config.properties | discovery announcement client读取数据时input stream队列最大buffer值 | 16MB
discovery.http-client.read-timeout | etc/config.properties | discovery announcement client 读取数据超时时间 | 1.00m
discovery.http-client.socks-proxy | etc/config.properties | discovery announcement client proxy设置 | null
dynamic.store.gc-interval | etc/config.properties |  | 1.00h
dynamic.store.remote.max-batch-size | etc/config.properties |  | 1000
dynamic.store.remote.queue-size | etc/config.properties |  | 1000
dynamic.store.remote.update-interval | etc/config.properties |  | 5.00s
dynamic.store.remote.replication-interval | etc/config.properties |  | 1.00m
dynamic.store.tombstone-max-age | etc/config.properties |  | 1.00d
failure-detector.enabled | etc/config.properties | 是否启用节点健康度检测 | TRUE
failure-detector.expiration-grace-interval | etc/config.properties | 当discovery server获取不到某个节点service时，节点状态变为disabled，该参数为从节点disabled到确认节点下线的超时时间，确认节点下线状态顺序为active->disabled->expired，超过这个时间则将该节点从节点列表删除 | 10.00m
failure-detector.threshold | etc/config.properties | 确认节点连接成功（successTransition）的阈值，当一定时间范围内心跳检测失败次数和请求次数的比率超过该值时，则将successTransition置为null，表示连接失败，节点为失败节点 | 0.01
failure-detector.heartbeat-interval | etc/config.properties | 心跳周期 | 500.00ms
failure-detector.warmup-interval | etc/config.properties | 从认为节点连接成功（successTransition）到确认节点存活的时间间隔 | 5.00s
failure-detector.http-client.connect-timeout | etc/config.properties | FailureDetectorModule client Discovery server和worker http连接超时时间 | 1.00s
failure-detector.http-client.keep-alive-interval | etc/config.properties | 未用到 | null
failure-detector.http-client.key-store-password | etc/config.properties | FailureDetectorModule client 数字证书密码 | null
failure-detector.http-client.key-store-path | etc/config.properties | FailureDetectorModule client 数字证书路径 | null
failure-detector.http-client.max-connections-per-server | etc/config.properties | FailureDetectorModule client到每个destination的最大连接数 | 20
failure-detector.http-client.max-content-length | etc/config.properties | FailureDetectorModule client http input stream队列最大buffer值 | 16MB
failure-detector.http-client.read-timeout | etc/config.properties | FailureDetectorModule client 读取数据超时时间 | 1.00m
failure-detector.http-client.socks-proxy | etc/config.properties | FailureDetectorModule client proxy设置 | null
failure-detector.http-client.max-threads | etc/config.properties | FailureDetectorModule client线程池最大线程数 | 200
failure-detector.http-client.min-threads | etc/config.properties | FailureDetectorModule client线程池最小线程数 | 8
exchange.client-threads | etc/config.properties | 每个worker节点都有一个ExchangeClient守护进程，用于从其他worker节点获取中间数据，此参数控制ExchangeClient中并发线程池的个数 | 25
exchange.concurrent-request-multiplier | etc/config.properties | "控制ExchangeClient中的HttpPageBufferClient个数，Exchange client需要根据所需数据的location创建HttpPageBufferClient从其他stage outputbuffer请求数据，并维护着一个client队列，此参数协助控制一次从队列中提取client并发送请求的次数 clientCount = (int) ((1.0 * neededBytes / averageBytesPerRequest)*concurrentRequestMultiplier);clientCount=Math.max(clientCount, 1);" | 3
exchange.max-buffer-size | etc/config.properties | ExchangeClient buffer最大值 | 32MB
exchange.max-response-size | etc/config.properties | http page buffer client设置的presto header“X-Presto-Max-Size”值 | 16MB
exchange.min-error-duration | etc/config.properties | Exchange节点间请求数据时超时时间 | 1.00m
exchange.http-client.connect-timeout | etc/config.properties | exchange client http client 连接超时时间 | 1.00s
exchange.http-client.keep-alive-interval | etc/config.properties | 未用到 | null
exchange.http-client.key-store-password | etc/config.properties | exchange client http client 数字证书密码 | null
exchange.http-client.key-store-path | etc/config.properties | exchange client http client 数字证书路径 | null
exchange.http-client.max-connections | etc/config.properties | 未用到 | 200
exchange.http-client.max-connections-per-server | etc/config.properties | exchange client http client到每个destination的最大连接数 | 20
exchange.http-client.max-content-length | etc/config.properties | exchange client http client input stream队列最大buffer值 | 16MB
exchange.http-client.read-timeout | etc/config.properties | exchange client http client 读取数据超时时间 | 1.00m
exchange.http-client.socks-proxy | etc/config.properties | exchange client http client proxy设置 | null
scheduler.http-client.connect-timeout | etc/config.properties | execution scheduler module http client 连接超时时间 | 1.00s
scheduler.http-client.keep-alive-interval | etc/config.properties | 未用到 | null
scheduler.http-client.key-store-password | etc/config.properties | execution scheduler module http client 数字证书密码 | null
scheduler.http-client.key-store-path | etc/config.properties | execution scheduler module http client 数字证书路径 | null
scheduler.http-client.max-connections | etc/config.properties | 未用到 | 200
scheduler.http-client.max-connections-per-server | etc/config.properties | execution scheduler module http client到每个destination的最大连接数 | 20
scheduler.http-client.max-content-length | etc/config.properties | execution scheduler module http client input stream队列最大buffer值 | 16MB
scheduler.http-client.read-timeout | etc/config.properties | execution scheduler module http client 读取数据超时时间 | 1.00m
scheduler.http-client.socks-proxy | etc/config.properties | execution scheduler module http client proxy设置 | null
execute.http-client.connect-timeout | etc/config.properties | execute resource module http client 连接超时时间 | 1.00s
execute.http-client.keep-alive-interval | etc/config.properties | 未用到 | null
execute.http-client.key-store-password | etc/config.properties | execute resource module http client 数字证书密码 | null
execute.http-client.key-store-path | etc/config.properties | execute resource module http client 数字证书路径 | null
execute.http-client.max-connections | etc/config.properties | 未用到 | 200
execute.http-client.max-connections-per-server | etc/config.properties | execute resource module http client到每个destination的最大连接数 | 20
execute.http-client.max-content-length | etc/config.properties | execute resource module http client input stream队列最大buffer值 | 16MB
execute.http-client.read-timeout | etc/config.properties | execute resource module http client 读取数据超时时间 | 1.00m
execute.http-client.socks-proxy | etc/config.properties | execute resource module http client proxy设置 | 
event.http-client.connect-timeout | etc/config.properties | event module http client 连接超时时间 | 1.00s
event.http-client.key-store-password | etc/config.properties | event module http client 数字证书密码 | null
event.http-client.key-store-path | etc/config.properties | event module http client 数字证书路径 | null
event.http-client.max-connections | etc/config.properties | 未用到 | 200
event.http-client.max-connections-per-server | etc/config.properties | event module http client到每个destination的最大连接数 | 20
event.http-client.max-content-length | etc/config.properties | event module http client input stream队列最大buffer值 | 16MB
event.http-client.read-timeout | etc/config.properties | event module http client 读取数据超时时间 | 1.00m
event.http-client.socks-proxy | etc/config.properties | event module（query monitor）proxy设置 | null
http-client.max-threads | etc/config.properties | http client线程池最大线程个数 | 200
http-client.min-threads | etc/config.properties | http client线程池最小线程个数 | 8
http-server.admin.enabled | etc/config.properties | jetty server是否启用基于NIO的admin connector并绑定制定端口用于JMX管理，如不设置则随机绑定端口 | TRUE
http-server.admin.threads.max | etc/config.properties | jetty server admin connector线程池最大线程数 | 200
http-server.admin.threads.min | etc/config.properties | jetty server admin connector线程池最小线程数 | 2
http-server.admin.port | etc/config.properties | jetty server admin connector端口号 | 0
http-server.http.enabled | etc/config.properties | work节点jetty server是否启用http connector | TRUE
http-server.http.port | etc/config.properties | http server端口号 | 8080
http-server.https.enabled | etc/config.properties | work节点jetty serve是否启用https connector | FALSE
http-server.https.port | etc/config.properties | https端口 | 8443
http-server.https.keystore.key | etc/config.properties | jetty server启用https时数字证书密码 | null
http-server.https.keystore.path | etc/config.properties | jetty server启用https时数字证书路径 | null
http-server.log.path | etc/config.properties | server log路径 | var/log/http-request.log
http-server.log.retention-time | etc/config.properties | server log最大保留时间 | 15.00d
http-server.max-request-header-size | etc/config.properties | Set the maximum size of a request header | null
http-server.threads.max | etc/config.properties | server线程池最大线程个数 | 200
http-server.threads.min | etc/config.properties | server线程池最小线程个数 | 2
http-server.net.max-idle-time | etc/config.properties | server 连接最大空闲（超时）时间 | 200.00s
http-server.threads.max-idle-time | etc/config.properties | jetty server线程池最大空闲时间 | 1.00m
http-server.auth.users-file | etc/config.properties | jetty HashLoginService 配置文件 | null
jmx.rmiregistry.port | etc/config.properties | jmx注册端口 | null
jmx.rmiserver.port | etc/config.properties | jmx 端口 | null
hive.metastore-cache-ttl | etc/catalog/hive.properties | hive元数据缓存的过期时间 | 1h
hive.metastore-refresh-interval | etc/catalog/hive.properties | hive元数据缓存的刷新时间 | 2m
optimizer.optimize-hash-generation | 只需在Coordinator上etc/config.properties进行配置 | 表示是否启用对哈希聚合的优化，如果启用该选项，将会提升CPU使用率 | FALSE
query.max-queued-queries | etc/config.properties | 普通查询队列的最大容量 | 1000
query.max-concurrent-queries | etc/config.properties | 普通查询最大并发度 | 1000
