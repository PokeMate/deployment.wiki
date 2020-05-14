As part of the objective of this project is to think about how the application can be scaled in the future. Thus, we came up with the following architecture.

![scalablility-plans](https://github.com/PokeMate/deployment/blob/master/documentation/images/scalablility-plans.png?raw=true)

The following technologies would be used to achieve this goal:
- Eureka (service registry/discovery)
- Zuul (load balancer/reverse proxy)
- Hystrix (latency and fault tolerance)
- Kubernetes or Swarm (orchestrator)
- mongoDB cluster/replica (database replicas)
- RabbitMQ (messaging)