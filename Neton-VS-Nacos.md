
### 主流服务注册中心框架
1. [Nacos](https://nacos.io/zh-cn/docs/what-is-nacos.html)
2. [zookeeper](http://zookeeper.apache.org/)
3. [consul](https://www.consul.io/)
4. [eureka](https://github.com/Netflix/eureka)(2.0 闭源)


|   | Nacos | zookeeper | consul | neton |
| --- | --- | --- | --- | --- |
| cap  | ap | cp  | ap |  cp |
| 语言 |  java |  java |  go |  D |   

  >  *CAP原则又称CAP定理，指的是在一个分布式系统中，Consistency（一致性）、 Availability（可用性）、Partition tolerance（分区容错性），三者不可兼得.*

### Nacos 逻辑架构
[Nacos 架构](https://nacos.io/zh-cn/docs/architecture.html)

### Neton 与 Nacos 功能点对比
 |   | Nacos  | Neton |
| --- | --- | --- |
| 配置管理  | Y | Y(需完善) |
| 服务发现  | Y | Y |
| 健康监测  | Y | Y |
| 动态 DNS 服务  | Y | N |
| 服务及其元数据管理  | Y | N |
> [Nacos 功能点](https://nacos.io/zh-cn/docs/what-is-nacos.html)


 ### Neton SDK 与 Nacos SDK 对比
 
 |   | Nacos  | Neton |
| --- | --- | --- |
| 初始化配置  | Properties properties = new Properties(); | struct NetonOption { string ip; short port; string projectId; } |
| 初始化服务  | ConfigService configService = NacosFactory.createConfigService(properties); | ConfigService configService = NetonFactory.createConfigService(NetonOption option); |
| 获取配置  | String getConfig(String dataId, String group, long timeoutMs) | string getConfig(string config, long timeoutMs) |
| 监听配置  | void addListener(String dataId, String group, Listener listener) | void addListener(string config, Listener listener) |
| 删除监听  | void removeListener(String dataId, String group, Listener listener) | void removeListener(string config, Listener ) |
| 发布配置  | boolean publishConfig(String dataId, String group, String content) | bool publishConfig( string config, string content) |
| 删除配置  | boolean removeConfig(String dataId, String group) | - |
| 注册实例  | registerInstance(String serviceName, String ip, int port) | bool registerInstance(string serviceName , string addr , string data = string.init ) |
| 注销实例  | void deregisterInstance(String serviceName, String ip, int port) | bool deregisterInstance(string serviceName , string addr)|
| 获取全部实例  | List<Instance> getAllInstances(String serviceName) | Instance[] getAllInstances(string serviceName) |
| 监听服务  | void subscribe(String serviceName, EventListener listener) | void subscribe(string serviceName, EventListener listener)|
| 取消监听服务  | void unsubscribe(String serviceName, EventListener listener) | void unsubscribe(string serviceName, EventListener listener)|

> [Nacos SDK](https://nacos.io/zh-cn/docs/sdk.html)


### Neton需完善点

1. RPC 异常回调处理
2. 配置管理
    *    配置的存储方式
    *    如何与服务注册区分

3. Neton 服务配置管理
    *   服务启动配置
    *   增加节点
    *   删除节点
4. 权限验证
5. gossip 协议实现