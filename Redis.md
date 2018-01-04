## 1、安装
#### 参考官网安装方式：https://redis.io/download，即：
```
$ wget http://download.redis.io/releases/redis-4.0.6.tar.gz
$ tar xzf redis-4.0.6.tar.gz
$ cd redis-4.0.6
$ make(make MALLOC=libc)
```
#### 需要提前安装好`make`和`gcc`工具
---
#### 启动服务端：cd src && ./redis-server
#### 启动客户端：cd src && ./redis-cli
```
测试：
redis> set foo bar
OK
redis> get foo
"bar"
```

## 2、使用
```
http://www.runoob.com/redis/redis-tutorial.html
```

## 3、数据备份与恢复
#### redis是内存型数据库，重启后数据会丢失。Redis SAVE 命令用于创建当前数据库的备份。该命令将在 redis 安装目录中创建dump.rdb文件。如果需要恢复数据，只需将备份文件 (dump.rdb) 移动到 redis 安装目录并启动服务即可。

## 4、用途
#### 如：排行榜及相关问题。排行榜（leader board）按照得分进行排序。ZADD命令可以直接实现这个功能，而ZREVRANGE命令可以用来按照得分来获取前100名的用户，ZRANK可以用来获取用户排名，非常直接而且操作容易。可参考`http://www.runoob.com/redis/redis-sorted-sets.html`。
