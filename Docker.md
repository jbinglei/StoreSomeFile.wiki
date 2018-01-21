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
|命令|作用|
|---|---|
|docker version|检查docker的版本|
|使用命令行的工具来检索镜像|docker search tutorial|
|下载镜像|docker pull learn/tutorial|
|启动镜像并运行命令||

http://www.docker.org.cn/book/docker/docker-run-8.html