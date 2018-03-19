RabbitMQ version: 3.7.4

Erlang: 20.2.4

Date Written: 3/18/2018

There are many ways to implement RabbitMQ in Java. Hydra opts for a relatively simplified approach using RabbitTemplate’s **convertSendAndReceive()** method to convert, send, and wait for replies and **@RabbitListener()** to receive, process, and reply to messages. There are some variations, but the general messaging structure remains similar. 

[The bare-bones example of a simple messaging scheme can be seen here.](https://github.com/sungkwonkudo/RabbitMQSendReceive)
* **spring-boot-amqp-messaging**
  * has both the sender and receiver of the messages. 
* **spring-boot-amqp-receiver**
  * contains only the receiver
* **spring-boot-amqp-sender**
  * contains only the sender

## Setup
This setup is based on the premise that there is a working RabbitMQ server. If the RabbitMQ server does not exist yet, go [here](./RabbitMQ-Setup).

This setup assumes that the user is using Spring Boot and Maven.

In essence, two files must be modified/created:
 - pom.xml
 - application.yml

See the [project’s pom.xml](https://github.com/sungkwonkudo/RabbitMQSendReceive/blob/master/spring-boot-amqp-messaging/pom.xml) for the maven dependencies. 

In the [application.yml](https://github.com/sungkwonkudo/RabbitMQSendReceive/blob/master/spring-boot-amqp-messaging/src/main/resources/application.yml), the host, port, and credentials should be specified. Note that Hydra does not use a hard-coded application.yml file within each service. It instead uses [hydra-config-service](https://github.com/revaturelabs/hydra-config-service) to link to a private repository containing the configurations.

## Sending a Message
Rabbit 
