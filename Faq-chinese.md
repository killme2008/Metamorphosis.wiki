##发送任意topic？

消息生产者在发送消息前必须publish要发送的topic,这是为了从zookeeper查找到提供该topic服务的broker。如果你想发送任意的topic类型到broker，你可以这样做：

* 定义一个topic为`*`
* 保证`*`的`numPartitions`跟[system]模块配置的一致，生产者发送的任意topic都将默认使用[system]配置的分区数，而发送端在发送前选择分区依赖的是`*`的分区数，因此需要保证两者**相等**。
* 消息生产者设置默认topic为`*`，设置的方法是`MessageProducer`的`setDefaultTopic`方法,但是Message的topic即可为任意topic。

##如何配置异步复制？

参考[HA复制配置](https://github.com/killme2008/Metamorphosis/wiki/HA)

##为什么重写kafka，meta相比于kafka有什么异同？

参考[meta介绍](https://github.com/killme2008/Metamorphosis/wiki/%E4%BB%8B%E7%BB%8D)

##如何优化metamorphosis性能？

TODO