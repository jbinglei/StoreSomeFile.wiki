## Ubuntu安装
- sudo apt-get update  
- sudo apt-get install curl 
## 命令使用
### 1、参数
- -o 保存
- -L 自动跳转
- -i 显示http response的头信息
- -v 显示一次http通信的整个过程，包括端口连接和http request头信息
### 2、GET和POST
- GET方法相对简单，只要把数据附在网址后面就行：
```
curl example.com/form.cgi?data=xxx
```


http://www.ruanyifeng.com/blog/2011/09/curl.html