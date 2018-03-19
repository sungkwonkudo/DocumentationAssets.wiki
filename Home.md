Hydra is the microservice architecture backend for [Caliber](https://github.com/revaturelabs/caliber/wiki) and is responsible for providing endpoints for the front end, [Janus](https://github.com/revaturelabs/janus-webapp/wiki). 

Hydra uses Spring Boot to create individual microservices, each with their own database, data models, and load balancers. Netflix OSS Zuul is used as the Gateway, and the discovery is done by Netflix OSS Eureka. The services communicate each other through RabbitMQ, an open-source messaging software using AMQP that queues and sends messages to other services.

 In order to centralize files and ensure security, the configurations per service are kept in a separate private repository. To access these, every microservice points to a config service (hydra-config-service). The config service accesses a private repository full of configuration files for each service. This is made possible by using Spring Cloud. 
