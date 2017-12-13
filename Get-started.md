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
