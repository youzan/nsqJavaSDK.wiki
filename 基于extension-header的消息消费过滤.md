## Overview
SDK2.4.2开始提供基于拓展消息头键值对的消息消费过滤。SDK在收到付服务端投递的消息后，下发至用户消费逻辑前，将会根据NSQConfig中预设的消费过滤key($key)和预期值（$expectedVal），在消息的拓展头中检查ext_head[$key]是否匹配$expectedVal。对于不匹配的消息，SDK不会下发至消费逻辑。该消费过滤默认不生效。
> Note: 改配置默认不开启。开启后，目标topic中的消息不支持消息拓展头的情况下，过滤不生效。

## Usage
消息过滤通过NSQConfig开启。用户通过NSQConfig.setConsumeMessageFilter(String, String);

    NSQConfig config = new NSQConfig("BaseConsumer");
    config.setLookupAddresses(props.getProperty("lookup-addresses"));
    //目前仅支持完全匹配(equals)
    //config.setConsumeMessageFilterMode(ConsumeMessageFilterMode.EXACT_MATCH);
    //该配置将尝试匹配带有拓展消息头的消息中是否存在val["filter_key1"]=="filter_expected_val1"
    config.setConsumeMessageFilter("filter_key1", "filter_expected_val1");
    consumer = new ConsumerImplV2(config, new MessageHandler() {
                @Override
                public void process(NSQMessage message) {
                    //业务消费逻辑
                }
            });