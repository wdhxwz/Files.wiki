# 介绍

本文档是Spring Data Redis（SDR）的参考指南。 解释了Key-Value模块的概念和语义以及各种语法。

有关键值存储、Spring、Spring Data示例的介绍，请参阅相关的入门指引。

本文档仅涉及Spring Data Redis支持的相关内容，并假定用户熟悉键值存储和Spring概念。

## 2. 为什么使用Spring Data Redis

Spring框架是领先的全栈Java/JEE应用框架。通过使用依赖注入、AOP和便携式服务抽象提供了一个轻量级的容器和一个非侵入性的编程模型。

NoSQL存储为经典RDBMS提供了一种水平可伸缩性、提高速度的替代方案。在实现方面，键值对存储是NoSQL领域中最大（也是最老）的成员之一。

通过Spring的优秀基础设施支持，Spring Data Redis框架可以轻松编写使用Redis键值存储的Spring应用程序(通过消除冗余、模板式的交互代码)。

## 3 要求

Spring Data Redis 1.x 需要JDK 6及其以上版本，Redis 2.6.x及其以上版本.

Spring Data Redis目前正在针对最新的Redis 3.2版本进行测试.

## 4. 入门

学习新的框架并不总是直截了当的。 在这一节中，我们（Spring Data团队）试图提供一个简单易懂的Spring Data Redis模块开始指南。 当然，你可以随意创建自己的学习“路径”，如果可以的话，请报告任何可以帮助他人的文档改进。

### 4.1 第一步

如“为什么使用Spring Data Redis”中所述，Spring Data Redis（SDR）提供了Spring框架与Redis键值存储之间的集成。 因此，熟悉Spring框架和Redis存储是非常重要的。 在整个SDR文档中，每个部分提供了相关资源的链接，但是最好事先熟悉这些主题。

#### 4.1.1 认识Spring

Spring Data大量使用Spring框架的核心功能，如IoC容器、资源抽象、AOP。虽然了解Spring API并不重要，但理解它们背后的概念确很重要。最少需要熟悉IOC的思想。话虽如此，但对Spring连接得越多，将越快的学会Spring Data Redis。除了详细解释Spring Framework的文档之外，还有很多相关的文章、博客和书籍 - 请参阅Spring Guides主页以获取更多信息。 一般来说，这应该是开发者想要试用Spring DR的起点

#### 4.1.2 认识NoSQL和键值存储

在下面的地址中 http://github.com/spring-projects/spring-data-keyvalue-examples 可以找到很多关于键值存储的例子

### 4.2 寻求帮助

当你遇到问题，或者只是想寻求建议，请随时使用以下链接：

#### 4.2.1 社区支持

Stackoverflow上的Spring Data标签是所有Spring Data（不仅仅是Redis）用户共享信息和互相帮助的信息板。 请注意，只有注册登录之后才能进行发布。

#### 4.2.2 专业支持

Pivotal Software，Inc.是Spring Data和Spring旗下公司，提供专业的，源代码的支持。

### 4.3 加入开发

有关Spring Data源代码库的信息，请参阅Spring Data主页。

你可以在Stackoverflow上的Spring-data或spring-data-redis与开发人员交互来帮助Spring Data最好地满足Spring社区的需求。

如果遇到错误或想要改进，请在Spring Data 问题跟踪上创建一张票。

想了解Spring生态系统的最新消息，请订阅Spring社区门户。

最后，可以在Twitter上关注Spring博客或项目团队
