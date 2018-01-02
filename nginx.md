## 1、安装
### 第一种：按照官网（推荐）
https://nginx.org/en/linux_packages.html#stable
### 第二种（不推荐）
```
sudo apt-get update
sudo apt-get install nginx
nginx -v
```
#### Ubuntu安装之后的文件结构大致为：
- 所有的配置文件都在/etc/nginx下，并且每个虚拟主机已经安排在了/etc/nginx/sites-available下
- 程序文件在/usr/sbin/nginx
- 日志放在了/var/log/nginx中
- 并已经在/etc/init.d/下创建了启动脚本nginx
- 默认的虚拟主机的目录设置在了/var/www/nginx-default (有的版本 默认的虚拟主机的目录设置在了/var/www, 请参考/etc/nginx/sites-available里的配置)
#### ubuntu 14.04默认安装1.4.6版本

## 2、使用
- 启动：./nginx   或   /etc/init.d/nginx start
- 停止：/etc/init.d/nginx stop
```
https://www.cnblogs.com/jingmoxukong/p/5945200.html#%E4%BD%BF%E7%94%A8
```

## 3、配置反向代理
#### 主要通过修改/usr/local/nginx/conf/nginx.conf文件完成。
```
    server {
        listen       80;
        server_name jbl.inhuawei.com;
        location /jenkins/ {
                proxy_pass       http://jbl.inhuawei.com:8080;
                proxy_set_header Host      $host;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        }
    }
```
#### 即访问jbl.inhuawei.com/jenkins，指向http://jbl.inhuawei.com:8080/jenkins