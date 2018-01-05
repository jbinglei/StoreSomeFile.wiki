## 1、安装
```
wget https://fastdl.mongodb.org/linux/mongodb-linux-x86_64-amazon-3.6.1.tgz
tar xvf mongodb-linux-x86_64-amazon-3.6.1.tgz
mv mongodb-linux-x86_64-amazon-3.6.1 mongodb
mkdir data
touch logs
sudo apt-get install mongodb-server（可能需要）
mongod --dbpath=/usr1/file/mongodb/data/ --fork --logpath=/usr1/file/mongodb/logs（运行）
mongo（进入）
```
## 2、使用
