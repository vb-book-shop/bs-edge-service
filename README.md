# bs-edge-service

BookStore Edge Service – a Spring Cloud Gateway API Gateway service for routing, resilience, and rate limiting across the BookStore microservices ecosystem.

[![Commit Stage](https://github.com/vb-book-shop/bs-edge-service/actions/workflows/commit-stage.yml/badge.svg)](https://github.com/vb-book-shop/bs-edge-service/actions/workflows/commit-stage.yml)

## 🛠 Tech Stack

- **Java 25**
- **Spring Boot 4.2.0**
- **Spring Cloud 2026.0.0**
- **Spring Cloud Gateway (WebFlux)** (Reactive API Gateway)
- **Resilience4j** (Circuit Breaker, Retry, TimeLimiter)
- **Spring Data Redis Reactive** (Session management & Rate Limiting)
- **Maven**

## 🚀 Getting Started

### Prerequisites

- Java 25
- Maven
- Redis (running locally on port `6379` or accessible via network)
- Running instances:
  - `bs-catalog-service` (port `9001`)
  - `bs-order-service` (port `9002`)

### Redis Setup

Ensure Redis is running locally. You can start it via Docker:

```bash
docker run -d --name redis -p 6379:6379 redis:latest
```
