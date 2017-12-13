使用SDK进行消息生产消费的基本用法,按照角色分为生产者和消费者
### Producer
SDK通过Producer.publish()接口向NSQ同步发送消息。使用生产者发送消息分为以下步骤：

1. 初始化

SDK统一使用NSQConfig初始化生产者和消费者，在NSQConfig中，通过指定nsq集群的lookupd http address，告知生产者目标集群的地址.
    <pre>NSQConfig config = new NSQConfig();
    config.setLookupAddresses("127.0.0.1:4161");</pre>
对于生产者,以能够正常发送消息为目标所需要指定的配置只有lookupd http address.
通过NSQConfig初始化Producer,并启动
<pre>
Producer producer = new ProducerImplV2(config);
producer.start();
</pre>
至此，消息生产者已经就绪。接下来我们组装并尝试发送消息。

2. 组装消息

通过构造Message对象我们可以得到一条发往nsq的消息。

>    Message.create(Topic, byte[])

构造方法提醒我们，在发消息前，需要保证topic已经在nsq集群上创建。我们在nsq上创建一个名为“JavaTesting-Producer-Base”的topic,Message的构造方法还有一个字节数组，接收我们要发的消息的内容
<pre>
Topic aTopic = new Topic("JavaTesting-Producer-Base");
String msgStr = "The quick brown fox jumps over the lazy dog, 那只迅捷的灰狐狸跳过了那条懒狗";
Message aMsg = Message.create(aTopic, msgStr.getBytes(Charset.defaultCharset()));
</pre>

3. 发送

<pre>producer.publish(aMsg);</pre>

4. 关闭

Producer是closable的，通过close()方法销毁当前producer。已经销毁的producer不可复用.


### Consumer
nsq消息处理使用异步处理的方式。消费者订阅目标topic，和nsq建立连接后，nsq根据rdy值大小向消费者投递消息，单个nsq分区同一时间内投递中（未被消费者ack）的消息数量不超过rdy值。SDK consumer通过预设的消费回调函数对消息进行处理，并根据配置或否ack。

> 目前nsq支持的消息投递模式为服务端投递并管理消费位点（服务端“推”的模式）

1. 初始化

consumer采取异步消费的方式，在配置阶段指定的参数相对producer较多。consumer的初始化同样通过NSQConfig。
<pre>
NSQConfig config = new NSQConfig("BaseConsumer");
config.setLookupAddresses("127.0.0.1:4161");
</pre>
和初始化producer的NSQConfig对象有所不同，初始化consumer的config的构造函数包含了channel名称。nsq的消息发送与组播模式类似，同一个topic下，消息在不同channel的之间为广播，在channel内的不同consumer之间随机投递。consumer在和nsq建立连接时，会根据channel名称进行选择，如果是一个不存在的channel，服务端会新建一个。

2. 订阅和消费逻辑
首先，我们初始化一个Consumer对象
<pre>
Consumer consumer = new ConsumerImplV2(config);
consumer.setAutoFinish(Boolean.TRUE);
</pre>
对于消息消费后的ack，SDK默认使用自动ack的配置。当用户的消费逻辑正常退出后，SDK会自动ack当前消息。SDK捕获到任何消费逻辑抛出的异常的情况下，当前消息被SDK requeue。需要自己管理消息ack的场景下，通过`Consumer.setAutoFinish(false)`关闭自动ack。
有了consumer，我们需要告知它：

* 需要订阅什么topic;
* 收到的消息要如何处理;

我们还是订阅“JavaTesting-Producer-Base”这个topic，至于做些什么，就把消息打出来好了……
<pre>
MessageHandler handler = new MessageHandler() {
            @Override
            public void process(NSQMessage message) {
                System.out.println(message.getReadableContent());
            }
        });
//订阅
consumer.subscribe("JavaTesting-Producer-Base");
//消费逻辑
consumer.setMessageHandler(handler);
//启动
consumer.start();
</pre>