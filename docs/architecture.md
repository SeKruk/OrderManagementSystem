# Order Management System — Architecture

## 1. Project Overview

Order Management System is a backend application designed to manage
products, customer orders, inventory and payments.

The project follows a microservices architecture.
Each microservice is responsible for a specific business capability
and can be developed and deployed independently.

## 2. System Architecture

The planned system consists of the following microservices.

| Service | Responsibility | Port |
|---------|----------------|------|
| Product Service | Product catalog and pricing | 8081 |
| Order Service | Order creation and management | 8082 |
| Inventory Service | Stock management and reservations | 8083 |
| Payment Service | Payment simulation | 8084 |
| Notification Service | Sending notifications | 8085 |

## 3. Architecture Diagram

```mermaid
flowchart TD
    Client[Client] --> Product[Product Service]
    Client --> Order[Order Service]

    Order -->|REST| Product
    Order --> RabbitMQ[RabbitMQ]

    RabbitMQ --> Inventory[Inventory Service]
    RabbitMQ --> Payment[Payment Service]
    RabbitMQ --> Notification[Notification Service]

    Inventory --> RabbitMQ
    Payment --> RabbitMQ
    RabbitMQ --> Order

    Product --> ProductDB[(Product DB)]
    Order --> OrderDB[(Order DB)]
    Inventory --> InventoryDB[(Inventory DB)]
    Payment --> PaymentDB[(Payment DB)]
    Notification --> NotificationDB[(Notification DB)]
```

## 4. Hexagonal Architecture

Each microservice will follow Hexagonal Architecture
(Ports and Adapters).

The application will be divided into three main parts.

- Domain — business models and business rules.
- Application — use cases and ports.
- Infrastructure — REST controllers, database adapters
  and external integrations.

Business logic should remain independent of Spring,
databases and external services.

## 5. Database Management

Each microservice will own its own PostgreSQL database.

Microservices will not access databases owned by other services.

Database schema changes will be managed using Flyway.

For local development, multiple databases may run
on a single PostgreSQL instance.

## 6. Communication

### Synchronous communication

REST API will be used when an immediate response is required.

For example, Order Service will request product information
from Product Service before creating an order.

### Asynchronous communication

RabbitMQ will be used for asynchronous communication
between microservices.

For example, after an order is created, Inventory Service
will receive a message requesting stock reservation.

## 7. Example Order Flow

1. A customer submits an order.
2. Order Service retrieves product information.
3. Order Service creates an order with PENDING status.
4. Inventory Service attempts to reserve products.
5. Payment Service processes a simulated payment.
6. Order Service confirms the order after successful payment.
7. Notification Service sends an order confirmation.

If stock reservation fails, the order is rejected.

If payment fails, the reserved stock is released
and the order is cancelled.

## 8. Technology Stack

| Technology | Purpose |
|------------|---------|
| Java 21 | Programming language |
| Spring Boot | Application framework |
| Spring Data JPA | Data persistence |
| PostgreSQL | Relational database |
| Flyway | Database migrations |
| RabbitMQ | Asynchronous messaging |
| Docker | Containerization |
| Docker Compose | Local environment |
| Maven | Build and dependency management |
| JUnit 5 | Unit testing |
| Mockito | Mocking dependencies |
| Testcontainers | Integration testing |
| GitHub Actions | Continuous integration |

## 9. Development Status

This document describes the planned architecture.

The architecture will evolve as new features are implemented
and technical decisions are made.