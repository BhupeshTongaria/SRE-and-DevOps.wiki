# Microservices Architecture Skill Assessment Notes
Index
[Overview](https://github.com/BhupeshTongaria/SRE/wiki/_new#1-overview)
[Architect Microservices](https://github.com/BhupeshTongaria/SRE/wiki/_new#2-architect-microservices)
[Decomposition](https://github.com/BhupeshTongaria/SRE/wiki/_new#decomposition)
[Service Boundaries](https://github.com/BhupeshTongaria/SRE/wiki/_new#service-boundaries)
[Technology Stack](https://github.com/BhupeshTongaria/SRE/wiki/_new#technology-stack)
[Implement Frontends](https://github.com/BhupeshTongaria/SRE/wiki/_new#3-implement-frontends)
[API Gateway](https://github.com/BhupeshTongaria/SRE/wiki/_new#api-gateway)
[Single Page Applications (SPA)](https://github.com/BhupeshTongaria/SRE/wiki/_new#single-page-applications-spa)
[Test Microservices](https://github.com/BhupeshTongaria/SRE/wiki/_new#4-test-microservices)
[Unit Testing](https://github.com/BhupeshTongaria/SRE/wiki/_new#unit-testing)
[Integration Testing](https://github.com/BhupeshTongaria/SRE/wiki/_new#integration-testing)
[Contract Testing](https://github.com/BhupeshTongaria/SRE/wiki/_new#contract-testing)
[Secure Microservices](https://github.com/BhupeshTongaria/SRE/wiki/_new#5-secure-microservices)
[Authentication](https://github.com/BhupeshTongaria/SRE/wiki/_new#authentication)
[Authorization](https://github.com/BhupeshTongaria/SRE/wiki/_new#authorization)
[Deploying Microservices](https://github.com/BhupeshTongaria/SRE/wiki/_new#6-deploying-microservices)
[Containers](https://github.com/BhupeshTongaria/SRE/wiki/_new#containers)
[Orchestration](https://github.com/BhupeshTongaria/SRE/wiki/_new#orchestration)
[Designing Resilient Distributed Microservices Systems](https://github.com/BhupeshTongaria/SRE/wiki/_new#7-designing-resilient-distributed-microservices-systems)
[Circuit Breaker Pattern](https://github.com/BhupeshTongaria/SRE/wiki/_new#circuit-breaker-pattern)
[Retries and Timeouts](https://github.com/BhupeshTongaria/SRE/wiki/_new#retries-and-timeouts)
[Comparing and Contrasting Microservices-based Applications to Monolith Applications](https://github.com/BhupeshTongaria/SRE/wiki/_new#8-comparing-and-contrasting-microservices-based-applications-to-monolith-applications)
[Converting a Monolith Application to a Microservices-based Application](https://github.com/BhupeshTongaria/SRE/wiki/_new#9-converting-a-monolith-application-to-a-microservices-based-application)
[Identify Business Capabilities](https://github.com/BhupeshTongaria/SRE/wiki/_new#identify-business-capabilities)
[Refactor](https://github.com/BhupeshTongaria/SRE/wiki/_new#refactor)
[Strangle Pattern](https://github.com/BhupeshTongaria/SRE/wiki/_new#strangle-pattern)
[Decide on Microservice-oriented Architecture](https://github.com/BhupeshTongaria/SRE/wiki/_new#10-decide-on-microservice-oriented-architecture)
[Implement Microservices Communication](https://github.com/BhupeshTongaria/SRE/wiki/_new#11-implement-microservices-communication)
[Synchronous Communication](https://github.com/BhupeshTongaria/SRE/wiki/_new#synchronous-communication)
[Asynchronous Communication](https://github.com/BhupeshTongaria/SRE/wiki/_new#asynchronous-communication)
[Monitor Microservices](https://github.com/BhupeshTongaria/SRE/wiki/_new#12-monitor-microservices)
[Logging](https://github.com/BhupeshTongaria/SRE/wiki/_new#logging)
[Metrics](https://github.com/BhupeshTongaria/SRE/wiki/_new#metrics)
[Distributed Tracing](https://github.com/BhupeshTongaria/SRE/wiki/_new#distributed-tracing)
[Conclusion](https://github.com/BhupeshTongaria/SRE/wiki/_new#13-conclusion)
## Overview
Microservices architecture is a design approach where applications are structured as a collection of loosely coupled services. Each service is independent, focusing on a specific business capability, which allows for better scalability, maintainability, and flexibility compared to monolithic architectures.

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

## Conclusion

Mastering microservices architecture requires understanding design principles, implementing secure and resilient systems, and effectively monitoring and deploying services. Follow these notes to guide your exam preparation and enhance your understanding of microservices.