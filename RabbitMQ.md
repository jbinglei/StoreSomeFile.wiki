## 1、介绍

#### MQ全称为Message Queue, 是一种分布式应用程序的的通信方法，它是消费-生产者模型的一个典型的代表，producer往消息队列中不断写入消息，而另一端consumer则可以读取或者订阅队列中的消息。RabbitMQ是MQ产品的典型代表，是一款基于AMQP协议可复用的企业消息系统。

**官网**：`https://www.rabbitmq.com/`

**场景**：`http://blog.csdn.net/whoamiyang/article/details/54954780`

## 2、安装

#### 使用ubuntu14.04安装
    echo 'deb http://www.rabbitmq.com/debian/ testing main' |   sudo tee /etc/apt/sources.list.d/rabbitmq.list
    wget -O- https://www.rabbitmq.com/rabbitmq-release-signing-key.asc | sudo apt-key add -
    sudo apt-get update
    sudo apt-get install rabbitmq-server
#### 其他版本，建议参考官网：
    http://www.rabbitmq.com/install-debian.html
