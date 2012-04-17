![performance](http://img.haokanbu.com/img/blog/bb75785cfe974933bd65fffaa68db843.png)

#硬件

* CPU 16核 intel
* 内存 24G
* 磁盘 SAS 15000转，RAID 10

#软件

* JDK6
* RedHat 5.x
* Metaq java client

#场景

单个消息生产者客户端，并发100个线程，使用同一个producer发送消息，并启动订阅者消费。

* 同组和不同组：是指10个consumer是否同一个分组，如果是同一个分组则共同分担消费同一个topic;否则，每个consumer完整消费该topic。通俗地说，同组就是一条消息只会被分组内一个consumer消费，不同组，则一条消息会被每个consumer消费。