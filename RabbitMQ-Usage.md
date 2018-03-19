RabbitMQ version: 3.7.4

Erlang: 20.2.4

Date Written: 3/18/2018

There are many ways to implement RabbitMQ in Java. Hydra opts for a relatively simplified approach using RabbitTemplate’s **convertSendAndReceive()** method to convert, send, and wait for replies and **@RabbitListener()** to receive, process, and reply to messages. There are some variations, but the general messaging structure remains similar.

[The bare-bones example of a simple messaging scheme can be seen here.](https://github.com/sungkwonkudo/RabbitMQSendReceive)
* **spring-boot-amqp-messaging**
  * has both the sender and receiver of the messages in the same project
* **spring-boot-amqp-receiver**
  * contains only the receiver
* **spring-boot-amqp-sender**
  * contains only the sender

**spring-boot-amqp-messaging** can be run on its own for the example to work.

If running the receiver and sender separately, **spring-boot-amqp-receiver** should be run first, followed by **spring-boot-amqp-sender**. 

Please note that the example sends a message every 3 seconds to the exchange. This is achieved using the @Scheduled annotation in CustomMessageSender.java, which is never used in Hydra.

## Setup
This setup is based on the premise that there is a working RabbitMQ server. If the RabbitMQ server does not exist yet, go [here](./RabbitMQ-Setup).

This setup assumes that the user is using Spring Boot and Maven.

In essence, two files must be modified/created:
 - pom.xml
 - application.yml

See the [project’s pom.xml](https://github.com/sungkwonkudo/RabbitMQSendReceive/blob/master/spring-boot-amqp-messaging/pom.xml) for the maven dependencies.

In the [application.yml](https://github.com/sungkwonkudo/RabbitMQSendReceive/blob/master/spring-boot-amqp-messaging/src/main/resources/application.yml), the host, port, and credentials should be specified. Note that Hydra does not use a hard-coded application.yml file within each service. It instead uses [hydra-config-service](https://github.com/revaturelabs/hydra-config-service) to link to a private repository containing the configurations.

## Explanation

### Sender - CustomMessageSender.java
The **Sender** uses AmqpTemplate to send the message. The class has two basic patterns for sending messages:
 - Send a message.
 - Send a message and wait for a reply.

These are done using the methods:
 - convertAndSend(String exchange, String routingKey, Object message)
 - convertSendAndReceive(String exchange, String routingKey, Object message)

```java

    public void sendMessage() {
        final CustomMessage message = new CustomMessage("Hello there!", new Random().nextInt(50), false);
        String test = (String)amqpTemplate.convertSendAndReceive(“myexchange”, “myroutingkey”, message);
        log.info(test);
    }

```

 - The object being sent is converted to an AMQP byte[] payload type and sent to the specified exchange. The routing key specifies the queue. If using convertSendAndReceive, the Sender can get a reply back from the Receiver. 

 - In this case, **converSendAndReceive** is used. The object that comes back can be processed and used accordingly. 

 - The Sender can send other objects such as String (or a string of JSON).

 - Please note that CustomMessage is a user defined class.

### Receiver - CustomMessageListener.java
The **Receiver** uses an annotation above a method:
 - @RabbitListener(queue=”my.queue.name”)

Other parameters are specifiable.

```java 

@RabbitListener(queues = “my.queue.name”)
public String receiveMessage(final CustomMessage message) {
        log.info("Received message as generic: {}", message.toString());
        return "tested 1";
}

```

 - **@RabbitListener** works similarly to @RequestMapping in Spring MVC. This is also a case of the publisher-subscriber pattern. When an object is sent to an exchange and reaches the queue, it is “published” to any subscriber of the queue “my.queue.name”. The message is taken in as a parameter of the method, which can then be processed and used. In this example, the input expects an Animal class, but this could also be a String containing JSON text.

 - Optionally, **@RabbitListener** also allows the method to reply back to the sender. This is done in its return statement. In the example code, “tested 1” is sent as a reply back to the sender. Hydra leverages this by having services request for information and having subsequent services reply back with relevant data.

Many of Hydra’s services use the message to specify CRUD operations. Messages can be sent as JSON. Within the JSON, there is a field called “method”, which specifies the CRUD operation. Using if-statements and switch-cases, along with other fields of the JSON file, the respective methods can be run and thus complete a CRUD operation.




