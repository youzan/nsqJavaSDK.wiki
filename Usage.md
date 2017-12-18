## Overview

总结NSQ Java SDK过程中遇到的问题，介绍SDK使用的"也许是"最佳实现。

> 首先请确保初始化使用了正确的lookup-http-address，并且topic以及相应的channel已经存在，运维过程中的大多数生产/消费问题来自于错误的lookup-
http-address或者topic/channel未创建。

## Producer

Producer在往nsqd发送消息是，基本流程为，
1. 根据lookup结果获取nsqd地址；
2. 根据nsqd地址，获取或创建nsqd连接；
3. 发送消息；

Producer保证线程安全，生产方应用可以维护一个Producer对象。由于Producer维护一个拥有最大上限的连接池，单个nsqd分区对应的连接数默认值为30
，请评估并确保调用的并发量小于Producer的分区最大连接数。通过`NSQConfig.setConnectionPoolSize(int)`调整。当线程获取连接不到连接时，
默认配置会等待一段时间，直至获得连接或超时。当错误日志中出现`pool exhausted`报错的时候，请调整最大上线连接池。

Producer的消息发送是同步发送，publish正常退出后表示发送成功。

### message trace & extension message

消息追踪和拓展消息不能同时发送，Producer如果同时调用了`Message.traced()`，并且设置了desiredTag和jsonExtensionHeader的情况下，消息
追踪请求将被忽略。

## Consumer

Consumer的消费基于异步，消息被提交给Consumer内部的线程池，由线程池调用MessageHandler的消息处理逻辑。在初始化消费者时，请结合应用的消费能力
确定以下配置

1. Rdy
    
    通过`NSQConfig.setRdy(int)`改变rdy，默认的rdy值为(consumer pool size)/(topic partition 总数)。rdy值保证SDK正在处理来自一个分区
    的消息数不小于rdy。默认的rdy值根据consumer pool size动态调整。

2. 消费线程数大小

    消费线程的值可以和rdy值相对应。举例，rdy为3的情况下，topic为2分区，消费2个topic。此时的consumer pool size可设置为3（rdy#）* 2（partition#）
    * 2（topic#） = 12。
    
3. 消费能力
    
    消费速度较慢的情况下，较大的rdy值可能会造成下发的消息在SDK端超时。结合消费速度，设置消费线程数以及rdy。
