![performance](http://img.haokanbu.com/img/blog/bb75785cfe974933bd65fffaa68db843.png)

#硬件

* CPU 8核 intel
* 内存 16G
* 磁盘 SAS 15000转，RAID 10

#软件

* JDK6
* RedHat 5.x

#场景

单个消息生产者客户端，并发100个线程，使用同一个producer发送消息，并启动订阅者消费。