# SpringBootMicroservices
A real-time microservices-based supply monitoring project using the Spring Cloud technologies framework. The services are capable of interacting with one another as well as connecting to external tools, as illustrated in the architectural layer below.

# Services and Their Functionality

- **Event-driven activities**, such as notifying customers when an order is placed, are handled using **Kafka**. The Kafka broker is configured with **Docker**, and **Spring for Apache Kafka** is used for integration.

- **Distributed tracing** is achieved using **Spring Cloud Sleuth** along with **Zipkin** for the user interface. This setup allows performance monitoring by assigning trace and span IDs to each API request across all services.

- A **circuit breaker** is implemented using **Resilience4j**, provided by the Spring Cloud Circuit Breaker framework. This helps maintain system stability by gracefully handling failures in method calls. For example, when the Order Service makes a synchronous call to the Inventory Service, the circuit breaker ensures users are redirected to an alternative page if the service is slow or fails.

- **Service discovery** is enabled using **Spring Cloud Eureka**. Eureka clients cache service information, allowing them to function even if the Eureka server is down.

- The **API Gateway** is set up using **Spring Cloud Gateway**, which routes and filters incoming requests to appropriate microservices.

---

## Microservices

- **Order Service**  
  Uses a **MySQL** database. It performs a **synchronous call** to the Inventory Service to verify product availability and sends an **asynchronous message** to the Notification Service to alert customers when an order is successfully placed.

- **Product Service**  
  Built with **MongoDB**. It exposes an endpoint that displays available products, which the frontend uses to present the catalog.

- **Inventory Service**  
  Also backed by **MySQL**, this service keeps track of available stock for products.

- **Notification Service**  
  A **serverless API** that handles customer notifications about order status.

- **API Gateway Service**  
  Implemented with **Spring Cloud Gateway**, this service routes and filters incoming client requests to the relevant microservices, acting as the single entry point to the system.

- **Service Discovery Server**  
  Built using **Spring Cloud Eureka Server**, this service registers and manages all other microservices. Eureka clients cache the service registry locally, allowing services to continue operating even if the discovery server becomes temporarily unavailable.



## Architecture Layer
![Architecture Layer](/assets/architecture-layer.png)

## Logic Layer for each service
![Logic Layer](/assets/logic-layer.png)

## Eureka Client
![Eureka Client](/assets/eureka-client.png)

## Zipkin Trace
![Zipkin Trace](/assets/zipkin-trace.png)

## Placing Order
![Placing Order](/assets/placing-order.png)

## Kafka Notification for order placed
![Kafka Notification](/assets/kafka-notification-order-placed.png)

## Orders Database
![Orders Database](/assets/orders-db.png)