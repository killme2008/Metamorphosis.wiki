* [简单例子](简单例子)
* [消息](Java-message)
* [客户端配置](Java-MetaClientConfig)
* [会话工厂MessageSessionFactory](Java-SessionFactory)
* [发送消息MessageProducer](Java-MessageProducer)
* [订阅消息MessageConsumer](Java-MessageConsumer)
* [遍历消息TopicBrowser](Java-TopicBrowser)
* [Spring框架支持](Spring-Supports)
* [高级主题](Java-AdvanceTopics)

#消息生产者

MQ系统的三个角色：生产者，消费者和队列。生产者作为消息内容的提供商，是整个系统的驱动者。生产者发送消息到队列服务器，消费者从队列服务器获取消息并消费。三者分工明确，密切协作来完成异步任务。

#创建生产者

在[上一节](Java-SessionFactory)创建了消息会话工厂后，就可以通过工厂来创建消息生产者，这都是通过`createProducer`方法：

```java
    final MessageProducer producer = sessionFactory.createProducer();
```

创建的生产者是`MessageProducer`类的实例，有了生产者是不是就可以马上发送消息？很抱歉，不行。原因是这样，服务端注册它提供的topic到zookeeper，但是客户端链接到zookeeper后还不知道应该连接哪个服务器。它必须告诉zookeeper想去连接哪个topic的服务器，拿到服务器地址，然后才能建立socket连接，最后才可以发送消息。

因此创建生产者之后还需要一个发布Topic的过程：

```java
        // publish topic
        final String topic = "meta-test";
        producer.publish(topic);
```

假设我们要发送的消息的主题是`meta-test`，那么只要调用`publish(topic)`这个方法就可以告诉zookeeper我们想要查找提供topic为`meta-test`的服务器，从zookeeper获取服务器地址后，会话工厂会连接服务器，生产者就可以使用这些连接来发送消息了。

`publish(topic)`方法可以针对同一个topic调用多次，这跟调用一次的效果是一样的。

同一个生产者想要发送多个不同topic的消息，那么这些topic都需要被发布一次:

```java
    producer.publish("topic1");
    producer.publish("topic2");
```
例如，这里我们发布了两个topic：`topic1`和`topic2`，接下来就可以尝试发送这些主题的消息。

##发布的topic没有服务器提供

我们发布了`meta-test`的主题，然后希望zookeeper告诉我们哪里有提供`meta-test`主题的队列服务的服务器，但是zookeeper可能找不到提供这个主题服务的服务器，那么在发送消息的时候就会看到这样的异常：
`There is no aviable partition for topic meta-test,maybe you don't publish it at first?`，这种情况你必须检查你的服务器是否配置了`meta-test`这个topic，并且客户端和服务器的zookeeper配置也保持一致。

#发送消息

在[消息](Java-message)一节，我们已经介绍了怎么创建消息，现在我们要做的就是调用`send`方法将创建的消息发送出去：
```java
         // send message
         try{
            final SendResult sendResult = producer.sendMessage(new Message(topic, "hello,MetaQ!".getBytes()));
            // check result
            if (!sendResult.isSuccess()) {
                System.err.println("Send message failed,error message:" + sendResult.getErrorMessage());
            }
            else {
                System.out.println("Send message successfully,sent to " + sendResult.getPartition());
            }
         }catch(MetaClientException e){
             e.printStackTrace(); //TODO log
         }catch(InterruptedException e){
             Thread.currentThread().interrupt();
         }
```

发送的结果保存在返回的`SendResult`实例。同时。你可能需要处理一些异常，如中断异常和客户端异常。通过`SendResult.isSuccess()`返回的布尔值可以判断发送成功还是失败。

如果发送失败，通过`SendResult.getErrorMessage()`方法可以获取发送失败的具体错误信息，方便调试。如果发送成功，则可以通过`getPartition()`和`getOffset()`方法获取消息被发送到哪个分区，以及消息在该分区数据文件中的绝对偏移量。

`send(message)`是一个同步调用，默认使用3秒的超时时间，如果超时还没有返回则会抛出`MetaOpeartionTimeoutException`异常，这个异常是`MetaClientException`异常的子类。如果要捕捉超时异常，可以单独catch这个异常信息。

`send`同时有一个同步的重载的方法用于设定发送超时时间，比如5秒发送超时：

```java
     producer.send(message, 5000, TimeUnit.MILLISECONDS);
```

#异步发送

同步发送会阻塞当前线程，直到服务端返回发送结果或者超时才能解除阻塞。现在应用都讲究异步化，因此`MessageProducer`还提供了异步发送的方法，采用经典的回调方式：

```java
               producer.sendMessage(new Message(topic, "hello,MetaQ".getBytes()), new SendMessageCallback() {

                    @Override
                    public void onMessageSent(final SendResult result) {
                        if (result.isSuccess()) {
                            System.out.println("Send message successfully,sent to " + result.getPartition());

                        }
                        else {
                            System.err.println("Send message failed,error message:" + result.getErrorMessage());
                        }
                    }


                    @Override
                    public void onException(final Throwable e) {
                        e.printStackTrace();
                    }
                });
```

`send(msg, callback)`除了接收消息外，还接收一个实现了接口`SendMessageCallback`的回调对象。这个接口有两个必须实现的方法：

 * onMessageSent(sendResult)，当消息发送后，返回发送的结果，检查`sendResult`来判断成功还是失败。
 * onException(throwable)，当客户端异常发生的时候，此时消息已经发送失败，你可以处理这个异常或者简单地打印日志记录。

异步的`send`方法就没有返回结果了，发送结果通过`onMessageSent`返回给回调对象。同样，异步的`send`方法也有指定超时的重载版本`send(message, callback, timeout, timeUnit)`


#异步发送的流控

异步发送消息，在发送结果从服务端返回之前，你传入的callback对象会一直在内存里，由于异步的`send`方法不会阻塞，因此理论上你不断地异步发送消息，注册无穷多个callback到生产者那里等待通知。但是由于内存是有限的，很可能过多的callback对象会导致内存爆满并频繁发生Full GC，导致服务彻底不可用。因此异步发送应该做一定的流量控制限制，比如这里提供一个简单的例子，使用信号量做流控：

```java
     //最多同时存在1万个回调消息
     Semaphore permits= new Semaphore(10000);
     
     ......
        while (true) {
            // 每次发送前都请求许可
            if (permits.tryAcquire()) {
                // 获取许可成功，发送消息
                try {
                    producer.send(message, new SendMessageCallback() {

                        @Override
                        public void onMessageSent(SendResult result) {
                            try {
                                // 处理发送结果result
                            }
                            finally {
                                // 切记释放许可
                                permits.release();
                            }

                        }

                        @Override
                        public void onException(Throwable e) {
                            e.printStackTrace();
                            // 切记释放许可
                            permits.release();
                        }
                    });
                }
                catch (Exception e) {
                    e.printStackTrace();
                }
                //已发送，跳出循环。
                break;
            }
            else {
                // 让出执行权，等待再次获取许可
                Thread.yield();
            }
        }
```

我们设置信号量的最大许可为1万，然后每次发送消息前都尝试申请许可，申请成功才可以发送消息，然后在callback里释放许可（无论是发送成功失败还是产生异常都需要释放许可）；如果申请失败，则调用`yield`让出执行权，等待while循环的下次重试。

这里只是一个简单的流控示范，你也可以用有限的阻塞队列等方式来实现流控。

#发送事务消息

MetaQ支持发送事务消息，包括本地事务和支持XA协议（二阶段提交协议）的分布式事务。

#发送本地事务消息

所谓本地事务消息，通俗来说就是批量发送一批消息，要么同时发送成功，要么同时发送失败，保证事务的ACID的特性。`MessageProducer`类有`beginTransaction()`，`commit()`和`rollback()`方法用来控制一个本地事务，一个具体的例子：

```java
                // 开始事务
                producer.beginTransaction();
                try{
                    SendResult result1 = producer.send(msg1);
                    SendResult result2 = producer.send(msg2);
                     
                    if(result.isSuccess() && result2.isSuccess()){
                         producer.commit();
                     }else{
                         //任何一条发送失败都应该回滚消息
                         producer.rollback();
                     }

                }catch(Exception e){
                    //发生异常，回滚消息
                    producer.rollback();
                }

```

通过`beginTransaction`开启一个本地事务，然后在事务内发送两条消息，只有在两条消息都发送成功的时候才能通过`commit`方法提交事务，否则都使用`rollback`回滚事务，同样，在发生异常的时候也应该回滚事务。

事务还可以设置超时时间
```java
       //设置事务超时为10秒
        producer.setTransactionTimeout(10);
```

超过这个时间还没有提交或者回滚的事务，将被服务器自动回滚。事务的最大超时时间不能超过服务器设置的`maxTxTimeoutInSeconds`，超过会被设置为`maxTxTimeoutInSeconds`设定的最大值。

`beginTransaction`,`rollback`和`commit`本质上是跟服务器做通讯，告诉服务器开始，回滚或者提交某个事务，通讯必然涉及到通讯超时的问题，也可以设置这些事务请求的超时时间，默认为5秒：

```java
//设置事务请求超时为10秒。
producer.setTransactionRequestTimeout(10000,TimeUnit.MILLISECONDS);
```
通常来说这个值不应该超过事务的时间时间。

##发送XA事务消息

#发送默认topic消息

#定制PartitionSelector

#关闭



