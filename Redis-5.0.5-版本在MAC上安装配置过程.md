## Redis 

### Redis 介绍及相关文档
[Redis introdution](https://redis.io/topics/introduction)
Redis是一个开源的内存数据仓库，可以用来做为数据库，缓存或是消息中间件等。
它支持的数据结构包括strings, hashes, lists, sets, sorted sets， 并提供范围查询。

Redis 集群 [Redis cluster tutorial](https://redis.io/topics/cluster-tutorial)

Redis 文档 [Documentation](https://redis.io/documentation)

Redis 命令 [Redis Commands](https://redis.io/commands)

Redis 源码 [Redis Github](https://github.com/antirez/redis)


### Redis 单机版本安装测试（基于MAC）

 Install the redis server
 
    mkdir ~/redis
    mv ~/Downloads/redis-5.0.5.tar.gz .
    tar -xvf redis-5.0.5
    cd redis-5.0.5
    make & make install
    
 Start the server
 
    ~/redis/redis-5.0.5/src/redis-server 
    
 Start the other terminal
 
    $ ~/redis/redis-5.0.5/src/redis-cli 
    127.0.0.1:6379> set xiao "Junhe"
    OK
    127.0.0.1:6379> get xiao
    "Junhe"
    127.0.0.1:6379> exit
 
 ### Redis cluster安装（基于MAC）
 
 According the Redis sever, create 6 redis instances to run with different ports.
 
    cd ~/redis
    mkdir redis-cluster-conf
    cd redis-cluster-conf
    mkdir 7000 7001 7002 7003 7004 7005
    cp ~/redis/redis-5.0.5/redis.conf 7000/
 
 Edit the file redis.conf 
    
    daemonize yes
    ## Redis port
    port 7000   
    ## Pid file
    pidfile /Users/junhexiao/redis/redis-cluster-conf/7000/redis_7000.pid
    ## log file
    logfile /Users/junhexiao/redis/redis-cluster-conf/7000/redis-cluster.log 
    cluster-enabled yes
    ## The default file is nodes.conf and must be changed for every instance
    cluster-config-file nodes_7000.conf
    cluster-node-timeout 15000
    
 
 Set all the config files
 
    cp 7000/redis.conf 7001/
    cp 7000/redis.conf 7002/
    cp 7000/redis.conf 7003/
    cp 7000/redis.conf 7004/
    cp 7000/redis.conf 7005/
    
 修改各instace的redis.conf
 
 Start all instances and create the cluster
 
    ~/redis/redis-5.0.5/src/redis-server ~/redis/redis-cluster-conf/7000/redis.conf
    ~/redis/redis-5.0.5/src/redis-server ~/redis/redis-cluster-conf/7001/redis.conf
    ~/redis/redis-5.0.5/src/redis-server ~/redis/redis-cluster-conf/7002/redis.conf
    ~/redis/redis-5.0.5/src/redis-server ~/redis/redis-cluster-conf/7003/redis.conf
    ~/redis/redis-5.0.5/src/redis-server ~/redis/redis-cluster-conf/7004/redis.conf
    ~/redis/redis-5.0.5/src/redis-server ~/redis/redis-cluster-conf/7005/redis.conf
 
    [Sun Sep 29 15:22:06][junhexiao@junhxiao-mac:~/redis/redis-cluster-conf][0]
    $ ps -ef | grep redis
      501 13609     1   0  3:21PM ??         0:00.29 /Users/junhexiao/redis/redis-5.0.5/src/redis-server 127.0.0.1:7000 [cluster] 
      501 13611     1   0  3:21PM ??         0:00.30 /Users/junhexiao/redis/redis-5.0.5/src/redis-server 127.0.0.1:7001 [cluster] 
      501 13613     1   0  3:21PM ??         0:00.28 /Users/junhexiao/redis/redis-5.0.5/src/redis-server 127.0.0.1:7002 [cluster] 
      501 13615     1   0  3:21PM ??         0:00.30 /Users/junhexiao/redis/redis-5.0.5/src/redis-server 127.0.0.1:7003 [cluster] 
      501 13617     1   0  3:21PM ??         0:00.28 /Users/junhexiao/redis/redis-5.0.5/src/redis-server 127.0.0.1:7004 [cluster] 
      501 13627     1   0  3:22PM ??         0:00.08 /Users/junhexiao/redis/redis-5.0.5/src/redis-server 127.0.0.1:7005 [cluster] 
    
    [Sun Sep 29 15:23:56][junhexiao@junhxiao-mac:~/redis/redis-5.0.5/src][0] 
    $ ~/redis/redis-5.0.5/src/redis-cli --cluster create 127.0.0.1:7000 127.0.0.1:7001 127.0.0.1:7002 127.0.0.1:7003 127.0.0.1:7004 127.0.0.1:7005 --cluster-replicas 1

Connect the cluster, notice that the "-c" should be added for the cluster, otherwise  you will hit：
127.0.0.1:7000> get xiao
(error) MOVED 10014 127.0.0.1:7004

    [Sun Sep 29 15:28:27][junhexiao@junhxiao-mac:~/redis/redis-5.0.5/src][0]
    $ ./redis-cli -c -p 7000
    127.0.0.1:7000> get xiao
    -> Redirected to slot [10014] located at 127.0.0.1:7004
    (nil)
    127.0.0.1:7004> get hello
    -> Redirected to slot [866] located at 127.0.0.1:7003
    "junhe"
    127.0.0.1:7003> get hello
    "junhe"
    127.0.0.1:7003> set xiao "junhe"
    -> Redirected to slot [10014] located at 127.0.0.1:7004
    OK
    127.0.0.1:7004> get xiao
    "junhe"
