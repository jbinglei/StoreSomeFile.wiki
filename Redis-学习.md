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