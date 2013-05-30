本指南以1.4.5版本的java客户端为起点编写。
* [简单例子](简单例子)
* [消息](Java-message)
* [客户端配置](Java-MetaClientConfig)
* [会话工厂MessageSessionFactory](Java-SessionFactory)
* [发送消息MessageProducer](Java-MessageProducer)
* [订阅消息MessageConsumer](Java-MessageConsumer)
* [遍历消息TopicBrowser](Java-TopicBrowser)
* [Spring框架支持](Spring-Supports)
* [高级主题](Java-AdvanceTopics)

在消息生产者发送消息成功后，消息就存储在服务端的数据目录里(服务端`dataPath`配置的目录），按照`topic-partition`的目录格式存储。接下来，消息的消费者就需要消费这些消息，这一节就是讲述如何消费某个topic下的消息。
#配置消费者

#创建消费者

#订阅Topic

#处理消息

##并发处理

##回滚消息

##错误处理

##中断处理

##拒绝处理器

##offset管理

#关闭
