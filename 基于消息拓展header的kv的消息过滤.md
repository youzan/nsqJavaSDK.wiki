## Overview
2.4.2开始，NSQ Client支持通过在NSQConfig中指定消息拓展头中需要匹配的的k/v，以及指定的消息过滤类型(简称消息kv过滤)。
根据指定的消息过滤类型以及k/v用于过滤消息的拓展头中包含指定k/v的消息。此处指定的kv中的value可以是固定值或者是指定的模式（glob, regexp）。
默认的匹配k/v为空，默认的过滤模类型为精准匹配（EXACT_MATCH_FILTER）。对于不支持拓展消息的topic，该过滤配置不生效。

>nsq服务端消费时对于过滤标签的处理
>
>消费时, 根据"filter_ext_key"对应的ext信息以及客户端identify的ext_filter内容做比较判断是否需要投递:
>1. 消息内容没有标识信息或者标识信息空, 则只会投递没有ext_filter或者ext_filter为空的客户端.
>2. 消息有过滤标识信息, 投递到匹配的ext_filter的消费channel, 没指定ext_filter的channel也要投递.
>3. 对于某个channel不匹配的消息, 服务端视为已消费, 自动跳过并做确认ack处理.
>为了减少服务端CPU消耗, 匹配算法可以做优化, 比如如果长度大于一定字符, 则只匹配一部分前缀, 由客户端sdk做进一步的过滤


区别于基于消息拓展头key过滤功能，本功能支持对于拓展消息头中的key/value值，依照设置的模式进行匹配。根据实现流程，基于k/v的消息过滤优与基于消息拓展key的匹配逻辑如下：

    if (skipKeyVerify() || messageFilter())    
        skip the message
        
消息被跳过，代表:
1. Consumer 不会调用MessageHandler的消息逻辑去处理消息;
2. 被过滤的消息将会被SDK FIN;

用户在NSQConfig中使用新的函数设置消息匹配的kv值，并初始化Consumer。Consumer将根据设置的kv以及匹配模式对带有拓展消息头的消息进行过滤。

## Message Filter Mode
Client 支持的消息kv过滤模式有一下三种：
1. 精确匹配（EXACT_MATCH_FILTER）：按照指定的kv，在消息中查找相同的kv进行匹配；
2. 正则匹配（REG_EXP_MATCH_FILTER）：设置的kv中的value为正则表达式(pattern)，Consumer将对消息头中对应的value进行正则匹配检查（是否符合pattern）；
3. glob匹配(GLOB_EXP_MATCH_FILTER)：设置的kv中的value为glob表达式(pattern)，Consumer将对消息头中对应的value进行glob匹配检查（是否符合pattern）；
4. 多键值匹配（MULTI_MATCH_FILTER）：设置一个kv映射，Consumer将对消息头中对应的kv与kv映射进行精确匹配，可以指定全部匹配（all）或者
任意匹配（any）；

## API
2.4.2中新增以下接口支持消息kv过滤：
1. `NSQConfig.setConsumeMessageFilter(String key, String filterVal)`
设置消息过滤的kv匹配
2. `NSQConfig.setConsumeMessageMultiFilters(MultiFiltersRelation relation, Map<String, String> filterKVMap)`
设置消息过滤的kv匹配，仅针对MULTI_MATCH_FILTER模式有效
3. `NSQConfig.setConsumeMessageFilterMode(ConsumeMessageFilterMode filterMode)`
设置消息匹配结果反向过滤（消息匹配的匹配结果取反）
4. `NSQConfig.setConsumeMessageFilterInverse(boolean inversed)`设置消息匹配的kv列表，仅针对多键值匹配，其他匹配模式请使用
`NSQConfig.setConsumeMessageFilter(String key, String filterVal)`

## Usage
此处仅展示新函数的使用，完成的代码请参见测试用例[consumerTest](https://github.com/youzan/nsqJavaSDK/blob/785970d0b84885d67fab9fabe8c23a58fc8868d6/src/test/java/com/youzan/nsq/client/ConsumerTest.java#L139)
1. 精确匹配

    final NSQConfig config = new NSQConfig("BaseConsumer");
    //设置过滤模式为精确匹配
    config.setConsumeMessageFilterMode(ConsumeMessageFilterMode.EXACT_MATCH);
    //设置匹配键值对
    config.setConsumeMessageFilter("key1", "val1");
    Consumer consumer = new ConsumerImplV2(config, new MessageHandler(){
        @Override
        public void process(NSQMessage message) {
           //消费逻辑
        }    
    });

2. 正则匹配

    final NSQConfig config = new NSQConfig("BaseConsumer");
    //设置过滤模式为正则匹配
    config.setConsumeMessageFilterMode(ConsumeMessageFilterMode.REGEXP_MATCH);
    //设置匹配键值正则表达式
    config.setConsumeMessageFilter("key1", "val\\w+1\\d+");    
    Consumer consumer = new ConsumerImplV2(config, new MessageHandler(){
        @Override
        public void process(NSQMessage message) {
           //消费逻辑
        }    
    });
    
3. glob匹配

    final NSQConfig config = new NSQConfig("BaseConsumer");
    //设置过滤模式为glob匹配
    config.setConsumeMessageFilterMode(ConsumeMessageFilterMode.GLOB_MATCH);
    //设置匹配键值表达式
    config.setConsumeMessageFilter("key1", "val*123");
        
    Consumer consumer = new ConsumerImplV2(config, new MessageHandler(){
        @Override
        public void process(NSQMessage message) {
           //消费逻辑
        }    
    });
    
4. 多键值匹配

    final NSQConfig config = new NSQConfig("BaseConsumer");
    //设置过滤模式为多键值匹配
    config.setConsumeMessageFilterMode(ConsumeMessageFilterMode.MULTI_MATCH);
    HashMap<String, String> filters = new HashMap<>();
    filters.put("key1", "val1");
    filters.put("key2", "val2");
    filters.put("key3", "val3");

    //设置多键值匹配键值对，NSQConfig.MultiFiltersRelation.all 表示消息头中的键值对需要完全匹配filters中的键值对
    //NSQConfig.MultiFiltersRelation.any 表示消息头中的键值对只需任意匹配filters中的键值对

    config.setConsumeMessageMultiFilters(NSQConfig.MultiFiltersRelation.all, filters);

5. 反向匹配

    //反向匹配在上述匹配的基础上通过调用以下语句生效，Consumer将对匹配的结果取反。
    config.setConsumeMessageFilterInverse(true);

> ps: 拓展消息发送publish请参[usecase](https://github.com/youzan/nsqJavaSDK/tree/master/src/test/java/it/youzan/nsq/client/ITProducerExt.java),用例中包含拓展消息的发送方法.
