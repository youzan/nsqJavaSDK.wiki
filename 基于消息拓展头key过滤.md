## Overview
通过在NSQConfig中指定消息拓展头的key，用于过滤消息的拓展头中包含指定key的消息。默认为不指定任何key，既不过滤任何消息。对于不支持拓展消息的topic,该过滤配置不生效，

## Usage
通过NSQConfig.setMessageSkipExtensionKey(String)指定需要过滤的消息拓展key。

    NSQConfig config = new NSQConfig("BaseConsumer");
    config.setMessageSkipExtensionKey("header_key1");
    Consumer consumer = new ConsumerImplV2(config, new MessageHandler(){
        @Override
        public void process(NSQMessage message) {
           //消费逻辑
        }    
    });

拓展消息发送publish请参[usecase](https://github.com/youzan/nsqJavaSDK/tree/master/src/test/java/it/youzan/nsq/client/ITProducerExt.java),用例中包含拓展消息的发送方法.
