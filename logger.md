#### 方案：
- Log4J的JDBCAppender+MySQL，简单，性能差，不推荐；
- kafka appender+MongoDB+kafka，spring接收消息，并操作数据库；
- Fluentd agent+Elasticsearch；