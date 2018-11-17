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
#### 验证
    ps -ef|grep rabbit
    rabbitmqctl status

## 3、命令

#### 应用管理

    rabbitmqctl status //显示RabbitMQ中间件的所有信息
    rabbitmqctl stop //停止RabbitMQ应用，关闭节点
    rabbitmqctl stop_app //停止RabbitMQ应用
    rabbitmqctl start_app //启动RabbitMQ应用
    rabbitmqctl restart //重置RabbitMQ节点
    rabbitmqctl force_restart //强制重置RabbitMQ节点

#### 用户管理

    rabbitmqctl add_user username password //添加用户
    rabbitmqctl delete_user username //删除用户
    rabbitmqctl change_password username newpassword //修改密码
    rabbitmqctl list_users //列出所有用户

#### 权限控制管理

    rabbitmqctl add_vhost vhostpath //创建虚拟主机
    rabbitmqctl delete_vhost vhostpath //删除虚拟主机
    rabbitmqctl list_vhosts //列出所有虚拟主机
    rabbitmqctl set_permissions [-p vhostpath] username <conf> <write> <read> //设置用户权限
    rabbitmqctl clear_permissions [-p vhostpath] username //删除用户权限
    rabbitmqctl list_permissions [-p vhostpath] //列出虚拟机上的所有权限
    rabbitmqctl list_user_permissions username //列出用户权限

##### 上述参考链接：
`http://blog.csdn.net/tianjiewang/article/details/58383062`

#### Web界面管理RabbitMQ

    rabbitmq-plugins enable rabbitmq_management  
    service rabbitmq-server restart
    打开浏览器登录：http://127.0.0.1:15672
    登录、账号密码默认都是 guest
    
##### `注意`：由于账号guest具有所有的操作权限，并且又是默认账号，出于安全因素的考虑，guest用户只能通过localhost登陆使用，并建议修改guest用户的密码以及新建其他账号管理使用rabbitmq
    https://www.cnblogs.com/mingaixin/p/4134920.html

## 4、SpringBoot集成RabbitMQ
#### 简单使用可以参考链接：
`https://www.cnblogs.com/boshen-hzb/p/6841982.html`
#### 如果springboot消费端启动失败，可能是由于消息队列不存在，可参考链接：
`http://blog.csdn.net/a286352250/article/details/53158667`


- 消费者：消息发送
- 生产者：消息接收
- 消息、标签
- 代理
- AMPQ消息路由
  - 交换器：生产者消息发布到交换器
    - direct：路由键匹配，则投递消息到队列
    - fanout：消息投递给所有附加在此交换器上的队列
    - topic：不同源头的消息到达同一个队列
  - 队列：消息最终到达队列
  - 绑定：决定消息如何从路由器路由到特性队列
- vhost：虚拟主机（有些类似命名空间）

