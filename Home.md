Welcome to the nsqJavaSDK wiki!

## Overview

NSQ client Java SDK offers NSQ message producer and consumer to communicate with nsq servers, including nsq.io and its HA-version by youzan. Besides supporting a subset\(DPUB exclude\) of commands described in [NSQ tcp SPEC](nsq.io/clients/tcp_protocol_spec.html), commands including PUBTRACE, SUBORDER, PUB\_EXT originated from youzan nsq are implemented.

\[_This wiki is under construction\]_

### New in 2.4.2-SNAPSHOT

Note worthy:
* Java 1.8 needed for NSQ-Client 2.4.2 runtime;
* MPUB implemented in 2.4.2;
* async publish support;
* Consumer filter support(youzan nsq needed);

Use cases:   
some use case for message producer\(publish\) & consumer\(subscribe\) scenarios.

* [Basic message publish](https://github.com/youzan/nsqJavaSDK/tree/master/src/test/java/it/youzan/nsq/client/ITProducer.java)
* [Basic message consumption](https://github.com/youzan/nsqJavaSDK/tree/master/src/test/java/it/youzan/nsq/client/ITConsumer.java) 
* [Multi message publish](https://github.com/youzan/nsqJavaSDK/tree/master/src/test/java/it/youzan/nsq/client/ITProducer.java#L151)
* [Ordered message publish, youzan nsq needed](https://github.com/youzan/nsqJavaSDK/tree/master/src/test/java/it/youzan/nsq/client/ITProducerOrdered.java)
* [Ordered message consumption, youzan nsq needed](https://github.com/youzan/nsqJavaSDK/tree/master/src/test/java/it/youzan/nsq/client/ITConsumerOrdered.java)
* [Extension message publish, youzan nsq need](https://github.com/youzan/nsqJavaSDK/tree/master/src/test/java/it/youzan/nsq/client/ITProducerExt.java)

## UserGuide
### Get started
使用方法的快速介绍。[Get started](https://github.com/youzan/nsqJavaSDK/wiki/Get-started)
### Configuration
SDK的配置项介绍。[SDK configuration](https://github.com/youzan/nsqJavaSDK/wiki/SDK-Configuration)
### Usage
SDK Producer & Consumer使用中的注意事项和最佳实践。[Usage](https://github.com/youzan/nsqJavaSDK/wiki/Usage)