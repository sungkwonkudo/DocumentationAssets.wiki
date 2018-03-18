RabbitMQ Setup
Set up a RabbitMQ server
Walkthrough on Direct style messaging
Create an exchange
Create a queue-
Generate a routing key
Set up a RabbitMQ Sender
Walkthrough on methods used
convertSendAndReceive()
convertAndSend()
Set up a RabbitMQ Receiver
Walkthrough on methods used
@RabbitListener
With return type

RabbitMQ version: 3.7.4
Erlang: 20.2.4
Date Written: 3/18/2018

RabbitMQ is the messaging broker software used in Hydra. It is a server that takes messages, puts them into “Exchanges”, and send them to a “Queue” that microservice(s) listen to and consume. Exchanges are analogous to post offices since these are where messages are sent. Queues are somewhat analogous to a mailbox which receives these messages; services can get the message at any time they want or constantly listen for the next message. RabbitMQ corresponds to the entire postal system.
<br>
Hydra was set up through the following steps. These are not specific to the Hydra ecosystem, and can be used to set up a RabbitMQ server for testing, experimental, and educational purposes. 
<br>
## Setup Overview
1. [Create a RabbitMQ server](#create-a-rabbitmq-server)
1. [Set up an exchange, queue, and routing key](#set-up-an-exchange-queue-and-routing-key)
1. [Create a message receiver]()
1. [Create a message sender]()
1. [Send message]()
<br>
## 1. Create a RabbitMQ server
RabbitMQ is run on a separate server from all the services. As long as the host and port are provided and the versioning is correct, RabbitMQ can be run both locally and remotely. 
<br>
Hydra has a RabbitMQ server on EC2 using Docker. A separate messaging server can be created with the following instructions.
<br>
RabbitMQ Setup using Docker and EC2:
https://github.com/revaturelabs/hydra-config-service/blob/dev/src/main/resources/rabbitmq/RabbitMQ%20Documentation.pdf
<br>
## 2. Set up an exchange, queue, and routing key
Exchanges, queues, and keys can be set up using the GUI that RabbitMQ provides or programmatically using RabbitListenerConfigurer. For the purpose of this setup, the GUI is used.
<br>
### 2.1 Create an Exchange
Go to the Exchange tab.
<br>
At the bottom, there is an option to add a new Exchange. Give the exchange a name, set the type to topic(topic is Hydra’s exchange type). Do not change the other fields. 
<br>
![Exchange](https://github.com/sungkwonkudo/DocumentationAssets/blob/master/AddExchange.png)
<br>
Click Add Exchange.
<br>
### 2.2 Create a Queue
Go to the Queue Tab.
<br>
At the bottom, there is an option to add a new Queue. Give the queue a name, do not change the other fields. 
![Queue](https://github.com/sungkwonkudo/DocumentationAssets/blob/master/AddQueue.png)
<br>
Click Add Queue.
<br>
### 2.3 Bind the Queue to an Exchange
Binding can be done through both the Queue and the Exchange tabs. Queues and Exchanges have a many-to-many relationship, and this can be managed through the GUI accordingly. Both the Queue and the Exchange must exist before attempting to bind them.
<br>
### 2.3.1 Bind from Queue
Under the Bindings dropdown, provide the name of the exchange to bind. For the purpose of this setup, provide a unique Routing Key. Click Bind.
![QueueBind}(https://github.com/sungkwonkudo/DocumentationAssets/blob/master/QueueBinding.png)
<br>
### 2.3.2 Bind from an Exchange

