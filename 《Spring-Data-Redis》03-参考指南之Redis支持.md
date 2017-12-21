# 参考指南

这一部分介绍了Spring Data Redis提供的核心功能。

## 5. Redis支持

Spring Data支持的一个键值存储是Redis，引用Redis项目主页的话：
> Redis是一个高级的键值存储。它与memcached类似，但数据集不易变，值可以是字符串，就像在memcached中一样，也可以是列表，集合和有序集合。所有这些数据类型都可以使用原子操作来push/pop元素，添加/删除元素，在服务器端可以执行集合的并集，交集，差集等操作。 Redis支持不同类型的排序功能。

Spring Data Redis使Spring应用程序可以轻松配置和访问Redis。它提供了与存储交互的低级别和高级别抽象，使用户免受基础设施问题的困扰。

### 5.1 Redis环境要求

Spring Data Redis需要Redis 2.6或更高版本以及Java SE 8.0或更高版本。 在驱动方面，Spring Redis集成了两个受欢迎的Redis开源Java库：Jedis和Lettuce。

### 5.2 高级视图



