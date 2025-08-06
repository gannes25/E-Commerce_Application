# E-Commerce_Application

A **Microservices-based E-Commerce Application** built using **Java**, **Spring Boot**, and **Kafka**, with monitoring and observability powered by **Prometheus** and **Grafana**. This project demonstrates a real-time order tracking system and efficient service orchestration.

---

## Architecture Overview

The application is structured into independent microservices that communicate via REST and Kafka, orchestrated using a **Service Discovery (Eureka)** and routed via an **API Gateway**.

### 🔧 Services Included:

| Service            | Description                                                                 |
|--------------------|-----------------------------------------------------------------------------|
| **API Gateway**     | Central entry point for routing external requests to internal services     |
| **Discovery Service** (Eureka) | Enables service registration and discovery                           |
| **Product Service** | Manages product details and inventory linking                               |
| **Inventory Service** | Tracks product stock and availability                                     |
| **Order Service**    | Handles customer orders and interacts with product & inventory services    |
| **Notification Service** | Sends notifications via email/SMS upon order status changes         |
| **Prometheus**       | Collects and stores metrics from services                                  |
| **Grafana**          | Visualizes service health and metrics in real-time 
