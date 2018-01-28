## 1、安装
#### 参考官网链接：
```http
https://docs.docker.com/engine/installation/linux/docker-ce/ubuntu/#install-docker-ce
```
#### 或者参考：
```http
http://blog.csdn.net/change_on/article/details/76690934
```

#### Docker官网专有页面存储所有可用的镜像
`https://hub.docker.com/`
##### 在docker的镜像索引网站上面，镜像都是按照用户名/镜像名的方式来存储的。有一组比较特殊的镜像，比如ubuntu这类基础镜像，经过官方的验证，值得信任，可以直接用镜像名来检索到。

## 2、使用
|命令|作用|备注|
|---|---|---|
|docker version|检查docker的版本||
|使用命令行的工具来检索镜像|docker search tutorial||
|下载镜像|docker pull learn/tutorial||
|启动镜像并运行命令|docker run learn/tutorial echo "hello word"||
|在容器中安装新的程序|docker run learn/tutorial apt-get install -y ping|容器会停止，但对容器的改动不会丢失|
|保存对容器的修改|docker ps -l获得id，docker commit id号 learn/ping|执行完docker commit后，返回新镜像的id号|
|在新的镜像中运行ping www.google.com命令|docker run lean/ping ping www.google.com||
|检查运行中的镜像|docker ps+参数，如-l；或者docker inspect+id||
|把learn/ping镜像发布到docker的index网站|docker push learn/ping||
|删除容器/镜像|docker rm/rmi 容器或镜像id||
|进入到docker容器|docker exec -it name /bin/sh <br> docker exec -it id /bin/sh||
|查看指定容器的某个确定端口映射到宿主机的端口号| docker port id||
|查看容器内部运行的进程|docker top id||
|启动、停止容器|docker start\stop id||


## 3、发布自己的镜像
#### 想要保存自己的docker镜像，又不想自己搭建docker registry，那么就可以了借用DockerHub来用。首先`docker login`登陆dockerhub，运行`docker tag 本地镜像 docker用户名/新的镜像名：版本号`，即可发布成功。

## 4、将服务部署到容器中
- 使用springboot进行服务开发，并写好jar包；
- 将jar包放到linux机器目录下，并在同目录创建Dockerfile文件，文件内容见下文；
- `docker build -t jbinglei/dockerdemo5 .`，创建新的镜像，基于当前目录的dockerfile文件；
- `docker run -d --name demo5 -p 8082:8081 jbinglei/dockerdemo5`，启动镜像，指定映射端口；
- `docker logs 镜像id`，可查看镜像中输出的日志。

```file
FROM codecentric/springboot-maven3-centos
MAINTAINER jbl
ADD demo.jar /usr/tmp
WORKDIR /usr/tmp
EXPOSE 8081
ENTRYPOINT ["java","-jar","/usr/tmp/demo.jar"]
```

## 5、数据管理
#### 1、`数据卷`是一个可供容器使用的特殊目录，类似于Linux下对目录或文件进行mount操作。在容器内创建一个数据卷：`-v标记`
```bash
创建一个数据卷,加载主机的/src/webapp目录到容器的/opt/webapp目录
docker run -d -P --name web -v /src/webapp:/opt/webapp training/webapp python app.py
```
#### 2、数据卷容器专门用于提供数据卷供其他容器挂载，如：
```bash
使用--volumes-from挂载dbdata容器中的数据卷
docker run -it --volumes-from dbdata --name db1 ubuntu
```

## 6、知识
- docker rmi 需要使用-f参数，参考：`http://blog.csdn.net/hubanbei2010/article/details/58135234`

