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

在阅读本节之前，建议您先阅读前面的章节，系统了解客户端API的使用。从1.4.5开始，MetaQ提供了一套API用来支持Spring框架，基本形式类似spring对JMS的支持。下面的例子只在spring 3.0框架下测试通过，没有测试spring 2.x版本。

## 配置消息会话工厂

在Sring容器内配置一个`MessageSessionFactory`：

```xml
    <!--  message session factory -->
    <bean id="sessionFactory" class="com.taobao.metamorphosis.client.extension.spring.MetaqMessageSessionFactoryBean">
        <property name="zkConnect" value="127.0.0.1:2181"/>
        <property name="zkSessionTimeoutMs" value="30000"/>
        <property name="zkConnectionTimeoutMs" value="30000"/>
        <property name="zkSyncTimeMs" value="5000"/>
    </bean>
```
主要是zookeeper参数配置，需要跟服务端的zk配置保持一致。更多参数参见`AbstractMetaqMessageSessionFactory`的javadoc。

### 配置XA事务消息会话工厂

简单地将`MetaqMessageSessionFactoryBean`替换为`XAMetaqMessageSessionFactoryBean`即可，创建的对象将是`XAMessageSessionFactory`。

## 消息体转换器

MetaQ的消息载荷是一个byte数组，你需要将具体的消息内容序列化成byte数组才能发送。`MessageBodyConverter`接口用于做这个转换：

```java
/**
 * Messge body object converter.
 * 
 * @author dennis<killme2008@gmail.com>
 * @since 1.4.5
 * @param <T>
 */
public interface MessageBodyConverter<T> {
    /**
     * Convert a message object to byte array.
     * 
     * @param body
     * @return
     * @throws MetaClientException
     */
    public byte[] toByteArray(T body) throws MetaClientException;


    /**
     * Convert a byte array to message object.
     * 
     * @param bs
     * @return
     * @throws MetaClientException
     */
    public T fromByteArray(byte[] bs) throws MetaClientException;
}
```

MetaQ客户端提供了Java序列化实现的`JavaSerializationMessageBodyConverter`给你使用，你也可以自定义自己的消息body转换器，比如采用其他序列化协议，如protobufs,hessian等。

配置一个消息body转换器，比如我们就使用Java序列化：

```xml
 <!--  message body converter using java serialization. -->
    <bean id="messageBodyConverter"  
     class="com.taobao.metamorphosis.client.extension.spring.JavaSerializationMessageBodyConverter"/>
```

## 使用MetaqTemplate发送消息

### 配置MetaqTemplate:

`MetaqTemplate`用于发送MetaQ消息，基本配置：

```xml
    <!--  template to send messages. -->
    <bean id ="metaqTemplate" class="com.taobao.metamorphosis.client.extension.spring.MetaqTemplate">    
        <property name="messageSessionFactory" ref="sessionFactory"/>
        <property name="messageBodyConverter" ref="messageBodyConverter"/>
    </bean>
```

`metaqTemplate`用到了上面配置的`messageSessionFactory`和`messageBodyConverter`，用来创建producer和转换消息体。

配置了`metaqTemplate`之后，你将可以在你要发送消息的JavaBean里引用这个对象，并使用它发送消息。

### MessageBuilder创建消息并发送
`MetaqTemplate`的send方法不直接接收`Message`对象，而是`MessageBuilder`构建器，用来构建消息：

```java
 final String topic = "date";
 final SendResult sendResult =
                    template.send(MessageBuilder.withTopic(topic).withBody(new Date());
```
上面的例子发送topic为`date`的消息，消息体为`java.util.Date`对象，`MetaqTemplate`将调用`messageBodyConverter`将消息体的date对象转换为byte数组，构建message对象再发送。

因为我们使用了`JavaSerializationMessageBodyConverter`做消息体转换，因此任何可序列化的JavaBean其实都可以作为消息体发送，使用`MessageBuilder.withBody`方法设置即可。如果还是想发送自定义的byte数组，可以使用`MessageBuilder.withPayload(byte [])`设置。但是两者不能同时设置。

`send(MessageBuilder)`方法同样有重载方法用于异步发送和设置请求超时，具体见javadoc。

### 共享MessageProducer

`MetaqTemplate`会为每个发送的topic创建一个`MessageProducer`并发布topic，你也可以共享一个`MessageProducer`来发送多个topic的消息，只要在配置`metqTempalte`的设置属性`shareProducer`为true即可：
```xml
    <!--  template to send messages. -->
    <bean id ="metaqTemplate" class="com.taobao.metamorphosis.client.extension.spring.MetaqTemplate">    
        <property name="messageSessionFactory" ref="sessionFactory"/>
        <property name="messageBodyConverter" ref="messageBodyConverter"/>
        <property name="shareProducer" value="true"/>
    </bean>
```

### 设置默认topic
同样，`MetaqTemplate`可设置默认topic，当使用共享MessageProducer的时候，可设置这个MessageProducer的默认topic，关于默认topic的作用参见[发送消息MessageProducer](Java-MessageProducer)一节。

```xml
   <!--  template to send messages. -->
    <bean id ="metaqTemplate" class="com.taobao.metamorphosis.client.extension.spring.MetaqTemplate">    
        <property name="messageSessionFactory" ref="sessionFactory"/>
        <property name="messageBodyConverter" ref="messageBodyConverter"/>
        <property name="shareProducer" value="true"/>
        <property name="defaultTopic" value="*"/>
    </bean>
```

## 订阅消息
MetaQ同样提供了一套API来支持使用Spring框架订阅消息，你除了需要编写消息处理器之外，几乎不用再写代码。
### 配置订阅Topic

例如你想订阅topic为`date`的消息，首先需要配置该topic:

```xml
    <!--  topics to be subscribed. -->
    <bean id = "dateTopic" class="com.taobao.metamorphosis.client.extension.spring.MetaqTopic">
        <!-- consumer group -->
        <property name="group" value="testGroup"/>
        <!--  topic -->
        <property name="topic" value="date"/>
        <!--  max buffer size to fetch messages -->
        <property name="maxBufferSize" value="16384"/>
    </bean>
```

配置了订阅者的分组，想要订阅的topic以及maxBufferSize大小，更多参数见`MetaqTopic`的javadoc。

### 继承DefaultMessageListener

接下来创建消息处理器，继承`DefaultMessageListener`类并实现onReceiveMessages(MetaqMessage<T> msg)方法即可：
```java
package com.taobao.metamorphosis.example.spring;

import com.taobao.metamorphosis.client.extension.spring.DefaultMessageListener;
import com.taobao.metamorphosis.client.extension.spring.MetaqMessage;
import java.util.Date;


/**
 * Process date messages listener.
 * 
 * @author dennis
 * 
 */
public class DateMessageListener extends DefaultMessageListener<Date> {

    @Override
    public void onReceiveMessages(MetaqMessage<Date> msg) {
        Date date = msg.getBody();
        System.out.println("receive date message:" + date);
    }

}
```

`onReceiveMessages`收到的是封装`Message`后的`MetaqMessage`对象，它会使用你配置的消息体转换器将byte数组转换成`java.util.Date`对象，你可以直接通过`getBody`获取上文`metaqTemplate`例子中发送的日期对象。当然，如果你还需要原始的`Message`对象，可以通过`getRawMessage()`方法获取:
```java
Message rawMsg = msg.getRawMessage();
```

编写好消息处理器之后，需要配置消息处理器：

```xml
 <!--  message listener -->
    <bean id= "messageListener" class="com.taobao.metamorphosis.example.spring.DateMessageListener">
        <!--  threads to process these messages. -->
        <property name="processThreads" value="10"/>
    </bean>
```
`processThreads`设置用于处理消息的线程数，如果为0或者负数表示在抓取线程中处理消息。

### 配置MessageListenerContainer

有了`MetaqTopic`和消息处理器之后，我们就可以使用`MessageListenerContainer`来真正地订阅消息了：

```xml
    <!--  listener container to subscribe topics -->
    <bean id ="listenerContainer" class="com.taobao.metamorphosis.client.extension.spring.MessageListenerContainer"> 
         <property name="messageSessionFactory" ref="sessionFactory"/>
         <property name="messageBodyConverter" ref="messageBodyConverter"/>
         <property name="subscribers">
             <map>
                 <entry key-ref="dateTopic" value-ref="messageListener"/>
             </map>
         </property>
    </bean>
```

在某些版本的Spring里，可能要求`subscribers`的配置是这样：

```xml
<entry key="bean:name=testTopic" value-ref="messageListener"/>
```

注意到`listenerContainer`引用到`messageSessionFactory`和`messageBodyConverter`，用于创建consumer和转换收到的消息体。`subscribes`是一个map，指定了订阅的topic以及对应的messageListener。你可以订阅多个topic。
`MessageListenerContainer`同时可以配置全局的`RejectConsumptionHandler`。

### 共享订阅者

同样，`MessageListenerContainer`会为每个topic创建一个`MessageConsumer`并自动调用`subscribe`和`complteSubscribe`方法。但是有时候你可能想共享`MessageConsumer`，这可以通过设置`shareConsumer`为true来实现，同样你也可以设置共享的`MessageConsumer`默认订阅的topic，比如前面的配置也可以修改为：

```xml
 <!--  listener container to subscribe topics -->
    <bean id ="listenerContainer" class="com.taobao.metamorphosis.client.extension.spring.MessageListenerContainer"> 
         <property name="messageSessionFactory" ref="sessionFactory"/>
         <property name="messageBodyConverter" ref="messageBodyConverter"/>
         <property name="shareConsumer" value="true"/>
         <property name="defaultTopic" ref="dateTopic"/>
         <property name="defaultMessageListener" ref="messageListener"/>
    </bean>
```

## 资源释放

`MetaqMessageSessionFactoryBean`,`MetaqTemplate`,`DefaultMessageListener`和`MessageListenerContainer`都能正确地处理资源释放，无需额外代码和配置。