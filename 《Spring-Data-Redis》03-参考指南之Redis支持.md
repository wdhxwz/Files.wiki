# 参考指南

这一部分介绍了Spring Data Redis提供的核心功能。

## 5. Redis支持

Spring Data支持的一个键值存储是Redis，引用Redis项目主页的话：
> Redis是一个高级的键值存储。它与memcached类似，但数据集不易变，值可以是字符串，就像在memcached中一样，也可以是列表，集合和有序集合。所有这些数据类型都可以使用原子操作来push/pop元素，添加/删除元素，在服务器端可以执行集合的并集，交集，差集等操作。 Redis支持不同类型的排序功能。

Spring Data Redis使Spring应用程序可以轻松配置和访问Redis。它提供了与存储交互的低级别和高级别抽象，使用户免受基础设施问题的困扰。

### 5.1 Redis环境要求

Spring Data Redis需要Redis 2.6或更高版本以及Java SE 8.0或更高版本。 

在驱动方面，Spring Redis集成了两个受欢迎的Redis开源Java库：Jedis和Lettuce。

### 5.2 高级视图

Redis Support提供了几个组件：

对于大多数任务来说，高层次的抽象和支持服务是最好的选择。 请注意，在任何时候，都可以死使用低层连接（甚至是本地库）与Redis直接通信。

### 5.3 连接Redis

使用Redis和Spring的首要任务之一是通过IoC容器连接到服务器。 为此，需要Java连接器（驱动）。 无论选择哪个库，都只有一组Spring Data Redis API需要使用，它们在所有连接器之间运行一致。

Spring Data Redis API包括org.springframework.data.redis.connection、RedisConnection和RedisConnectionFactory接口

#### 5.3.1 RedisConnection和RedisConnectionFactory

RedisConnection与Redis后端进行通信。还自动将底层连接库异常转换为Spring一致的DAO异常结构，以便在不改变代码的情况下切换连接器。

> Note :在需要本地库API的场景下，RedisConnection提供了一个专用方法getNativeConnection，它返回用于通信的原始底层对象。

RedisConnection是通过RedisConnectionFactory创建的。并且工厂作为持久化异常转化器（Persistence Exception Translator），意味着一旦声明，他们允许做透明的异常转化。 例如，通过使用@Repository注解和AOP进行异常转换。 有关更多信息，请参阅Spring Framework文档中的专用章节。

> Note:根据配置，工厂可以返回一个新的连接或一个现有的连接（使用连接池或共享本地连接）

使用RedisConnectionFactory最简单的方法是通过IoC容器配置适当的连接器，并将其注入到使用的类中。

> important:不幸的是，目前并非所有的连接器都支持所有的Redis功能。调用基础库不支持的Connection API上的方法时，会引发UnsupportedOperationException。 随着各种连接器的成熟，这种情况将来可能会得到解决。

#### 5.3.2 配置Jedis连接器

Jedis是Spring Data Redis模块支持的连接器之一，相关的类在org.springframework.data.redis.connection.jedis包下。 最简单的Jedis配置如下所示：

> <?xml version="1.0" encoding="UTF-8"?>
> <beans xmlns="http://www.springframework.org/schema/beans"
> xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
> xsi:schemaLocation="http://www.springframework.org/schema/beans
> http://www.springframework.org/schema/beans/spring-beans.xsd">
>   <!-- Jedis ConnectionFactory -->
>   <bean id="jedisConnectionFactory" class="org.springframework.data.redis.connection.jedis.JedisConnectionFactory"/>
> </beans>

