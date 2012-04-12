##发送任意topic？

消息生产者在发送消息前必须publish要发送的topic,这是为了从zookeeper查找到提供该topic服务的broker。如果你想发送任意的topic类型到broker，你可以这样做：

* 定义一个topic为`*`
* 消息生产者设置默认topic为`*`，设置的方法是`MessageProducer`的`setDefaultTopic`方法:
    
     /**
      * 设置发送消息的默认topic，当发送的message的topic没有找到可用broker和分区的时候，选择这个默认topic指定的broker发送
      * 。调用本方法会自动publish此topic。
      * 
      * @param topic
      */
     public void setDefaultTopic(String topic);

但是Message的topic即可为任意topic。

##如何配置异步复制？

参考[HA复制配置](https://github.com/killme2008/Metamorphosis/wiki/HA)

##为什么重写kafka，meta相比于kafka有什么异同？

参考[meta介绍](https://github.com/killme2008/Metamorphosis/wiki/%E4%BB%8B%E7%BB%8D)

##如何优化metamorphosis性能？

TODO