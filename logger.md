#### 方案：
- Log4J的JDBCAppender+MySQL，简单，性能差，不推荐；
- kafka appender+MongoDB+kafka，spring接收消息，并操作数据库；
- Fluentd agent+Elasticsearch；

---
>>1
搭建ELK日志分析平台（上）—— ELK介绍及搭建 Elasticsearch 分布式集群
http://blog.51cto.com/zero01/2079879
https://blog.csdn.net/Ahri_J/article/details/79609444
https://blog.csdn.net/phachon/article/details/52621420