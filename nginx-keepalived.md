# [Nginx+Tomcat实现负载均衡](https://www.jianshu.com/p/3bac2861bd09)

## 内容概括

### 1个ngninx节点，二个tomcat节点
### nginx.conf配置

```
user-api upstream user-api { server tomcat1-ip:8080 weight=3; server tomcat2-ip:8080 weight=3; } 
server { listen 80; server_name nginx-ip; location / { proxy_pass http://user-api/; }
```

upstream按照轮询（默认）方式进行负载，每个请求按时间顺序逐一分配到不同的后端服务器，如果后端服务器down掉，能自动剔除。虽然这种方式简便、成本低廉。
但缺点是：可靠性低和负载分配不均衡。适用于图片服务器集群和纯静态页面服务器集群。

### 负载策略
除此之外，upstream还有其它的分配策略，分别如下：

1、weight（权重）
指定轮询几率，weight和访问比率成正比，用于后端服务器性能不均的情况。如下所示，10.0.0.88的访问比率要比10.0.0.77的访问比率高一倍。
upstream linuxidc{ server 10.0.0.77 weight=5; server 10.0.0.88 weight=10; }

2、ip_hash（访问ip）
每个请求按访问ip的hash结果分配，这样每个访客固定访问一个后端服务器，可以解决session的问题。
upstream favresin{ ip_hash; server 10.0.0.10:8080; server 10.0.0.11:8080; }

3、fair（第三方）
按后端服务器的响应时间来分配请求，响应时间短的优先分配。与weight分配策略类似。
upstream favresin{ server 10.0.0.10:8080; server 10.0.0.11:8080; fair; }

4、url_hash（第三方）
按访问url的hash结果来分配请求，使每个url定向到同一个后端服务器，后端服务器为缓存时比较有效。
注意：在upstream中加入hash语句，server语句中不能写入weight等其他的参数，hash_method是使用的hash算法。
upstream resinserver{ server 10.0.0.10:7777; server 10.0.0.11:8888; hash $request_uri; hash_method crc32; }

upstream还可以为每个设备设置状态值，这些状态值的含义分别如下：
down 表示单前的server暂时不参与负载.
weight 默认为1.weight越大，负载的权重就越大。
max_fails ：允许请求失败的次数默认为1.当超过最大次数时，返回proxy_next_upstream 模块定义的错误.
fail_timeout : max_fails次失败后，暂停的时间。
backup： 其它所有的非backup机器down或者忙的时候，请求backup机器。所以这台机器压力会最轻。
upstream bakend{ #定义负载均衡设备的Ip及设备状态 ip_hash; server 10.0.0.11:9090 down; server 10.0.0.11:8080 weight=2; server 10.0.0.11:6060; server 10.0.0.11:7070 backup; }

## 疑问1：nginx是如何感知后端某个tomcat挂掉的
## 疑问2：存在单点问题，nginx挂掉后，服务将不可用

# [Keepalived+Nginx实现高可用Web负载均衡](https://www.jianshu.com/p/da26df4f7d60)

## 内容概括

### 使用keepalived解决nginx单点问题
### 部署两个nginx，两个keepalived，keepalived与nginx部署在同样的节点
### keepalived采用主从配置，使用一个VIP,即其中一台为主负责全部请求，一台为备，只用在主出现故障时，才会替代主处理请求，平常处于闲置状态
### keepalived的健康检查逻辑：检查nginx进程是否启动，如果没有，那么就启动nginx，启动后睡眠2秒，再检查是否有nginx的进程，如果没有的话，那么就杀掉keepalived的全部进程（杀掉进程后keepalived才能进行重新选举）

## 疑问1：keepalived的vip是怎么生成的？可以配置为固定的吗？
## 疑问2：vip是怎么提供对外访问的？
## 疑问3：keepalived监听端口吗？
## 疑问4：keepalived支持哪些健康检查策略

[Keepalived+Nginx实现双主高可用负载均衡](http://blog.51cto.com/zhangpenglinux/1782759)






