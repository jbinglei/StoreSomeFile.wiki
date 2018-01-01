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
- POST方法必须把数据和网址分开，使用--data参数：
```
curl -X POST --data "data=xxx" example.com/form.cgi
```
- -X支持其他动词,如：
```
curl -X DELETE www.example.com
```
### 3、上传文件
```
curl --form upload=@localfilename --form press=OK [URL]
```
### 4、增加头信息：使用--header参数
```
curl --header "Content-Type:application/json" http://example.com
```
### 5、HTTP认证：使用--user参数
```
curl --user name:password example.com
```