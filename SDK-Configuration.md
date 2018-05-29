## Overview

本文基于nsq java SDK 2.4.2（简称SDK2.4\)主要介绍SDK客户端配置，以及使用SDK进行生产/消费的流程以及最佳实践。文章分为3部分，第一部分主要介绍SDK配置项；第二部分介绍消息生产；最后一部分关注消息消费。

## Configuration

NSQ SDK 配置相关的参数基本都放在NSQConfig。此处列出在使用时较常用到的配置项，最新的配置项可以参考源代码或Java doc。SDK2.4的配置项按照消费，生产，通用，分为3类，配置项如有默认值，在括号中给出。加\*的配置项为使用SDK中的必须配置，否则无法正常生产/消费。

### 通用

* lookup addresses\*:
  SDK连接NSQ集群的URL，使用SDK的必选项。通过NSQConfig.setLookupAddresses\(String\) 指定。和2.3兼容，传入的String参数支持
1. nsq lookupd address；
2. 内部版本提供基于DCC的lookupd address 发现地址。
  local trace switches:
  SDK的topic trace开关，通过lookup addresses的连接DCC的场景，将会使用DCC的topic trace开关配置。没使用DCC的SDK可以通过NSQConfig.turnOnLocalTrace\(String...\)开启传入topic参数的trace开关。
* compression:
  对消息发送/接收进行压缩，nsq支持的压缩格式为snappy，deflate。通过NSQConfig.setCompression\(NSQConfig.Compression\) 选择压缩格式。压缩格式为deflate时，通过NSQConfig.setDeflateLevel\(int\) 选择压缩等级（0 ~ 6）。

### Consumer

* consumer name\*
  Consumer消费topic的channel名称，使用consumer消费时的必选项。通过NSQConfig.setConsumerName\(String\)，或者NSQConfig\(String\)构造函数指定。channel在nsq中的概念相当于kafka中的consumerGroup，消息在消费相同channel的客户端连接中随机或者按照过滤条件（如标签）投递。
* message timeout in milli sec（60*1000）
  Consumer消息消费超时，消息消费时间超过该值时，nsq服务端将重新下发该消息。消息超时的最大值为15min(15*60*1000 milli sec)。
* ordered（false）
  Consumer进行顺序消费的开关，默认值为false。使用顺序消费的场景下通过NSConfig.setOrdered\(boolean\) 开启。
  message timeout in millisecond（60 x 1000）
  消息的消费超时，客户端在收到消息后，如果在该时间范围内未作出相应响应（FIN，REQUEUE，TOUCH），nsqd将会重新推送该消息。默认值为60 x 1000。通过NSQConfig.setMsgTimeoutInMillisecond\(int\)设置，目前线上nsqd允许的最大消费超时时间为15min，设置时请不要超过该数值。
* heart beat interval \(30 x 1000ms\)
  nsqd连接的心跳时间间隔，nsqd会参考该值下发心跳，SDK收到后作出响应。默认值为30 x 1000，设置的上限为60 x 1000。该值设置过小会导致SDK频繁回复心跳，占用消息消费的带宽和线程。
* thread pool size for IO \(cpu x 2\) _**deprecated**_
  SDK使用netty进行TCP通信，该值原为netty工作线程数，SDK2.4的默认值为cpu x 2。2.4版本开始Conusmer消费线程数由consumer worker pool size 决定。
* consumer worker pool size \(cpu\# x 4\)
  消费者的工作线池大小设置，消息被提交到消费者工作线程池后，由该线程池执行用户的消费逻辑（MessageHandler），默认值为cpu x 4。通过NSQConfig.setConsumerWorkerPoolSize\(int\)设置。
* desired tag
  消费者消息消费过滤的标签，nsq将会只下发带有对应desired tag的消息，过滤标签通过NSQConfig.setConsumeDesiredTag\(DesiredTag\)设置。该功能需要nsq支持标签过滤（0.3.7-HA.1.5.7\)，低版本nsq无法识别过滤标签，将降级为正常消费。
* next consuming timeout（60s）
  client级别的requeue消息的下发时间预期，通过NSQConfig.setNextConsumingInSecond\(int\) 设置。消费逻辑中，业务方通过抛出异常触发SDK requeue。默认值为60s，nsq允许的最大值为3600s\(1小时\)。
  注意，next consuming timeout为期望值，业务方不应依赖该数值进行精准延时消费，详情请参考[http://nsq.io/clients/tcp\_protocol\_spec.html\#req。](http://nsq.io/clients/tcp_protocol_spec.html#req。)
* rdy
  nsqd连接最大的in-flight消息数的期望值，nsqd依据该值，保证在于sdk的消费连接中有rdy条消息处于in-flight（待消费）状态。SDK消费启动时rdy为1，向目标rdy值增长。通过NSQConfig.setRdy\(int\)设置。默认的rdy值由consumerPoolSize/（topic分区总数）决定。
* sample rate（0）
  消息消费时的采样率，有效区间为\[0,99\]。默认值为0（不采样）。
* netty pool size\(cpu\# \* 2\)  
  consumer消费者的netty工作线程数。SDK使用netty实现通信，netty工作线程主要任务是将解码后的消息提交给consumer。
* expected rdy update policy（DEFAULT\_EXP\_RDY\_POLICY\)  
  expectedRdy的增长/衰减策略。一般情况下无需修改。
* consume message filter, consume message filter mode  
  消息消费过滤配置，参考[基于消息拓展头key过滤](https://github.com/youzan/nsqJavaSDK/wiki/%E5%9F%BA%E4%BA%8E%E6%B6%88%E6%81%AF%E6%8B%93%E5%B1%95%E5%A4%B4key%E8%BF%87%E6%BB%A4)

### Producer

* producer connection pool size（30）
  Producer单个topic/partition的连接池大小。Producer维持一个基于topic/partition的连接池，默认值为30。可以理解为producer中，往某topic下的某partition的TCP连接数，最大为30个。高并发场景的业务方请更具并发量调整该数值。通过NSQConfig.setConnectionPoolSize(int)设置
* min idle connection size for producer (2)
  Producer通过Producer.start(String...topics)初始化时，初始化相应topic连接池的连接数目，同时该值决定连接池空闲时所能够保留的连接数。默认值为2，通过NSQConfig.MinIdleConnectionForProducer(int)设置。
* publish retry (3)
  发送的重试次数，默认值为3次。通过NSQConfig.setPublishRetry(int)指定，最大值为6。
* blockWhenBorrowConnection (true)
  当producer当前连接池已空时，后续publish请求是否阻塞。默认为阻塞,阻塞的超时时间由maxConnWaitTimeout决定。
* maxConnWaitTimeout(200ms)
  publish请求等待producer可用连接的超时时间，默认值为200ms。



