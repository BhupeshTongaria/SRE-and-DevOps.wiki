# Microservices Architecture Skill Assessment Notes


# Index

1. [Overview](#overview)
2. [Architect Microservices](#architect-microservices)
   - [Decomposition](#decomposition)
   - [Service Boundaries](#service-boundaries)
   - [Technology Stack](#technology-stack)
3. [Implement Frontends](#implement-frontends)
   - [API Gateway](#api-gateway)
   - [Single Page Applications (SPA)](#single-page-applications-spa)
4. [Test Microservices](#test-microservices)
   - [Unit Testing](#unit-testing)
   - [Integration Testing](#integration-testing)
   - [Contract Testing](#contract-testing)
5. [Secure Microservices](#secure-microservices)
   - [Authentication](#authentication)
   - [Authorization](#authorization)
6. [Deploying Microservices](#deploying-microservices)
   - [Containers](#containers)
   - [Orchestration](#orchestration)
7. [Designing Resilient Distributed Microservices Systems](#designing-resilient-distributed-microservices-systems)
   - [Circuit Breaker Pattern](#circuit-breaker-pattern)
   - [Retries and Timeouts](#retries-and-timeouts)
8. [Comparing and Contrasting Microservices-based Applications to Monolith Applications](#comparing-and-contrasting-microservices-based-applications-to-monolith-applications)
9. [Converting a Monolith Application to a Microservices-based Application](#converting-a-monolith-application-to-a-microservices-based-application)
   - [Identify Business Capabilities](#identify-business-capabilities)
   - [Refactor](#refactor)
   - [Strangle Pattern](#strangle-pattern)
10. [Decide on Microservice-oriented Architecture](#decide-on-microservice-oriented-architecture)
11. [Implement Microservices Communication](#implement-microservices-communication)
   - [Synchronous Communication](#synchronous-communication)
   - [Asynchronous Communication](#asynchronous-communication)
12. [Monitor Microservices](#monitor-microservices)
   - [Logging](#logging)
   - [Metrics](#metrics)
   - [Distributed Tracing](#distributed-tracing)
13. [Conclusion](#conclusion)


---
## Overview [[video link ](https://www.youtube.com/watch?v=lL_j7ilk7rc)]
Microservices architecture is a design approach where applications are structured as a collection of loosely coupled services. Each service is independent, focusing on a specific business capability, which allows for better scalability, maintainability, and flexibility compared to monolithic architectures.
![image](https://github.com/user-attachments/assets/236c86e6-c8d4-4c79-9be5-e98ce32d0373)
![image](https://github.com/user-attachments/assets/d63faed3-0feb-492b-96d8-6e31fe934273)

![image](https://github.com/user-attachments/assets/8ebf7a8e-1d12-4894-b3a1-6f0c8ad7a9f6)

Example of a Microservice[[Link to github project](https://github.com/dotnet/eShop)]: 
![image](https://github.com/user-attachments/assets/96251606-f993-4bea-b7f4-8ddb7ec2eb2d)
 
---

## 1. Architect Microservices

- **Decomposition**: Break down applications into smaller services based on business capabilities.
- **Service Boundaries**: Clearly define service boundaries to avoid overlapping responsibilities.
- **Technology Stack**: Choose technology stacks that best fit the needs of each service.

### Example:
```plaintext
User Service -> Handles user management
Order Service -> Manages orders
Payment Service -> Processes payments
```

---

## 2. Implement Frontends

- **API Gateway**: Use an API Gateway to route requests to appropriate microservices.
- **Single Page Applications (SPA)**: Implement SPAs using frameworks like React or Angular for a seamless user experience.

### Example (Node.js API Gateway):
```javascript
const express = require('express');
const app = express();

app.use('/users', require('./routes/userService'));
app.use('/orders', require('./routes/orderService'));

app.listen(3000, () => {
    console.log('API Gateway running on port 3000');
});
```

---

## 3. Test Microservices

- **Unit Testing**: Write unit tests for individual services.
- **Integration Testing**: Test interactions between services.
- **Contract Testing**: Ensure that services adhere to agreed contracts.

### Example (Jest for Unit Testing):
```javascript
const { getUser } = require('./userService');

test('fetches user data', async () => {
    const user = await getUser(1);
    expect(user).toHaveProperty('name');
});
```

---

## 4. Secure Microservices

- **Authentication**: Use OAuth2 or JWT for secure user authentication.
- **Authorization**: Implement role-based access control (RBAC) for service access.

### Example (JWT Middleware):
```javascript
const jwt = require('jsonwebtoken');

function authenticateToken(req, res, next) {
    const token = req.headers['authorization'];
    if (!token) return res.sendStatus(401);
    
    jwt.verify(token, process.env.ACCESS_TOKEN_SECRET, (err, user) => {
        if (err) return res.sendStatus(403);
        req.user = user;
        next();
    });
}
```

---

## 5. Deploying Microservices

- **Containers**: Use Docker to containerize microservices.
- **Orchestration**: Use Kubernetes for deploying and managing containers at scale.

### Example (Dockerfile):
```dockerfile
FROM node:14
WORKDIR /app
COPY . .
RUN npm install
CMD ["node", "server.js"]
```
![image](https://github.com/user-attachments/assets/7ae0426b-ad17-4000-94ba-b3de3a9a758b){:height="20px" width="30px"}
---

## 6. Designing Resilient Distributed Microservices Systems

- **Circuit Breaker Pattern**: Prevent cascading failures by implementing a circuit breaker to stop calls to failing services.
- **Retries and Timeouts**: Implement retries with exponential backoff and set appropriate timeouts.

### Example (Circuit Breaker Implementation):
```javascript
const CircuitBreaker = require('opossum');

const breaker = new CircuitBreaker(async () => {
    // Call to a service
});

// Usage
breaker.fire().catch(error => console.error(error));
```

---

## 7. Comparing and Contrasting Microservices-based Applications to Monolith Applications

| Feature                       | Microservices                                   | Monolithic                                 |
|-------------------------------|------------------------------------------------|-------------------------------------------|
| **Deployment**                | Independent deployment per service             | Single deployment                          |
| **Scalability**               | Scale services individually                     | Scale entire application                   |
| **Technology Stack**          | Diverse stacks for different services           | Single technology stack                    |
| **Development**               | Parallel development of services                | Tightly coupled development                |

---

## 8. Converting a Monolith Application to a Microservices-based Application

- **Identify Business Capabilities**: Break down the monolith into distinct services.
- **Refactor**: Gradually refactor the monolith by extracting features into microservices.
- **Strangle Pattern**: Implement new features as microservices while slowly phasing out the monolith.

### Example Steps:
1. Identify a feature to extract.
2. Create a new microservice for that feature.
3. Redirect traffic from the monolith to the microservice.

---

## 9. Decide on Microservice-oriented Architecture

- **Business Needs**: Assess whether microservices align with the business goals.
- **Team Structure**: Ensure teams are structured to support independent service ownership.

---

## 10. Implement Microservices Communication

- **Synchronous Communication**: Use REST or gRPC for real-time communication.
- **Asynchronous Communication**: Use message brokers like RabbitMQ or Kafka for event-driven communication.

### Example (REST Call):
```javascript
const fetch = require('node-fetch');

async function getUserData(userId) {
    const response = await fetch(`http://user-service/users/${userId}`);
    return await response.json();
}
```

---

## 11. Monitor Microservices

- **Logging**: Centralize logs using ELK Stack or similar tools.
- **Metrics**: Use Prometheus for collecting and Grafana for visualizing metrics.
- **Distributed Tracing**: Implement tools like Jaeger or Zipkin to trace requests across services.

### Example (Prometheus Metrics):
```javascript
const client = require('prom-client');

const httpRequestDurationMicroseconds = new client.Histogram({
    name: 'http_request_duration_seconds',
    help: 'Duration of HTTP requests in seconds',
    labelNames: ['method', 'route', 'code'],
});

app.get('/users', (req, res) => {
    const end = httpRequestDurationMicroseconds.startTimer();
    // Process request
    end({ method: req.method, route: req.route.path, code: res.statusCode });
});
```

---
Here's a comparison of **synchronous** and **asynchronous** microservices architecture in table form:

| **Aspect**            | **Synchronous Architecture**                                   | **Asynchronous Architecture**                                |
|-----------------------|-----------------------------------------------------------------|--------------------------------------------------------------|
| **Communication**      | Request/Response                                               | Event-based or message queue                                  |
| **Blocking**           | Caller waits for a response                                    | Caller does not wait for a response                           |
| **Coupling**           | Tight coupling between services                                | Loose coupling between services                               |
| **Latency**            | Dependent on the called service's speed                        | No immediate latency due to independent processing            |
| **Reliability**        | Failures in one service may cause blocking or failure of the entire system | Services are more resilient as failures are isolated and messages can be retried |
| **Scalability**        | Limited scalability due to blocking behavior                   | High scalability as services can process requests without waiting |
| **Consistency**        | Strong consistency (immediate responses)                       | Eventual consistency (responses may be delayed)               |
| **Complexity**         | Simpler to implement and understand                             | More complex due to decoupling and handling of message queues or events |
| **Performance**        | Can cause bottlenecks if services are slow or overloaded       | Better performance as services can handle tasks concurrently without waiting |
| **Use Cases**          | Real-time operations, user authentication, payment processing | Long-running processes, background tasks, event-driven systems |

This table summarizes the key differences between synchronous and asynchronous communication patterns in microservices architecture.

## Conclusion

Mastering microservices architecture requires understanding design principles, implementing secure and resilient systems, and effectively monitoring and deploying services. Follow these notes to guide your exam preparation and enhance your understanding of microservices.