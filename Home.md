与Spring集成
配置文件中增加命名空间:
xmlns:rabbit="http://www.springframework.org/schema/rabbit"
http://www.springframework.org/schema/rabbit http://www.springframework.org/schema/rabbit/spring-rabbit-2.0.xsd

配置文件中的配置
1、	连接工厂配置
2、	<rabbit:admin>
3、	声明队列
4、	声明交换器
5、	队列和交换器进行绑定
6、	生产者端要声明RabbitmqTemplate

异步处理
场景：
用户注册，写入数据库成功以后，发送邮件和短信。
串行模式  ************spend time : 251ms
并行模式  ************spend time : 153ms
消息队列模式：************spend time : 66ms
应用解耦
场景：
	
三个问题要解决：
1，	订单发给MQ的消息必须要被mq服务器收到（事务，发送者确认）
2，	Mq服务器拿到消息后，消息被正常处理以前必须保存住：（持久化）
3，	某个库存服务出了异常，消息要轮训被其他的库存服务处理，（消费者确认，消息监听类要实现ChannelAwareMessagelistener.
订单系统一定要知道库存系统是否成功怎么办？库存系统和订单系统之间建一个消息通道，库存系统去通知订单系统。

SpringBoot整合RabbitMQ





