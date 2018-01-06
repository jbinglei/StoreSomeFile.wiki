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
![MongoDB结构](https://github.com/jbinglei/StoreSomeFile/blob/master/MongoDB%E7%BB%93%E6%9E%84.jpg)
## 2、使用
- db 查看当前所在数据库的名字
- use+数据库名 表示切换或是创建数据库
- show dbs，只会显示有数据的库，没有数据的库，是不会显示的
- db.dropDatabase() 删除当前数据
- db.stats() 查看当前数据的状态
- db.createCollection(name，options) 用于创建集合
- show collections，查看当前数据库中包含的集合，system.indexes代表MongoDB的索引
- db.student.insert({"id":1,"name":"Bob"}); 向student集合中，插入一个文档
- db.student.find();查找集合中的数据
- db.collectionName.remove(where,[justOne]);用于删除文档
- db.collectionName.update(query,update,upset,multi)；用于修改数据（文档）
