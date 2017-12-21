## 前言

Spring Data Redis项目将核心Spring概念应用于键值对数据存储的解决方案开发中。 提供了一个“模板”作为发送和接收消息的高级抽象。 与Spring框架中的JDBC支持有很多相似之处。

## 1. 新特性

### 1.1 Spring Data Redis 2.0

- 升级到Java 8 
- 升级到Lettuce 5.0
- 移除对SRP和JRedis驱动的支持
- 使用Lettuce支持反应式连接(Reactive connection support using Lettuce)
- Introduce Redis feature-specific interfaces for RedisConnection.
- 通过JedisClientConfiguration和LettuceClientConfiguration改进RedisConnectionFactory配置
- 修改RedisCache实现
- 为Redis 3.2的Count命令添加SPOP

### 1.2 Spring Data Redis 1.8

- 升级Jedis到2.9
- 升级Lettuce到4.2 (Lettuce 4.2需要Java 8支持)
- 支持Redis的GEO命令
- 通过Spring Data Repository抽象支持地理空间索引
- 基于HashMapper的MappingRedisConverter实现
- 支持repository的部分更新
- 支持SSL连接到Redis集群
- 使用Jedis时，可以通过ConnectionFactory支持客户端名称(client name)

### 1.3 Spring Data Redis 1.7

- 支持Redis集群
- 支持 Spring Data Repository抽象

### 1.4 Spring Data Redis 1.6

- 将Lettuce驱动从wg/lettuce 更改为 mp911de/lettuce.
- 支持ZRANGEBYLEX.
- 增强了ZSET的范围操作，包括+ inf / -inf.
- 改进RedisCache性能，使连接能尽早释放.
- Generic Jackson2 RedisSerializer利用Jackson的多态反序列化

### 1.5 Spring Data Redis 1.5

- 添加对Redis HyperLogLog命令PFADD，PFCOUNT和PFMERGE的支持.
- 基于Jackson的RedisSerializers的可配置JavaType查找.
- 基于PropertySource的配置，用于连接到Redis哨兵.