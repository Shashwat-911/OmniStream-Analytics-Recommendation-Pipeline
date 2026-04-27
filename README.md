# OmniStream-Analytics-Recommendation-Pipeline
# OmniStream 🌊

A high-throughput, microservices-based backend system simulating a scalable e-commerce analytics and recommendation engine. OmniStream is designed to ingest massive volumes of user clickstream data asynchronously, process it in real-time, and serve personalized ML predictions on demand.

This project showcases decoupled architectures, event-driven processing, and the seamless integration of machine learning into production-grade distributed environments.

## 📐 System Architecture

* **Data Ingestion Tier:** A high-concurrency REST API that acts as the entry point, receiving simulated user interaction payloads and instantly pushing them to an event broker to ensure zero data loss under load.
* **Event Broker:** Apache Kafka / RabbitMQ decouples ingestion from processing, handling traffic spikes via asynchronous message queuing.
* **Processing Tier:** Consumer microservices that pull events from the queue, apply business logic, structure the data, and persist it to a relational database.
* **Prediction Tier:** A decoupled AI service that queries the database state and utilizes a pre-trained ML model to serve real-time product recommendations.

## 🛠️ Tech Stack

* **Ingestion/Processing:** Java (Spring Boot) or Python (FastAPI)
* **Message Broker:** Apache Kafka / RabbitMQ
* **Database:** PostgreSQL
* **Machine Learning:** Python, TensorFlow / PyTorch
* **Orchestration:** Docker, Kubernetes (Minikube)

## 🚀 Key Features

- [ ] Asynchronous data ingestion handling thousands of simulated requests per second.
- [ ] Decoupled consumer services for fault-tolerant data processing.
- [ ] Relational data modeling for scalable e-commerce schemas.
- [ ] Real-time inference API serving personalized ML recommendations.

## 🛣️ Scope & Roadmap

1.  **Phase 1 (Infrastructure):** Set up the Dockerized environment including PostgreSQL and the Kafka/RabbitMQ broker.
2.  **Phase 2 (Ingestion & Processing):** Develop the REST API producer and the database consumer services.
3.  **Phase 3 (ML Integration):** Train a lightweight recommendation model and wrap it in a dedicated inference microservice.
4.  **Phase 4 (Load Testing):** Implement simulated traffic scripts and optimize system bottlenecks.

## ⚙️ Getting Started

*(Docker Compose instructions for spinning up the broker, database, and microservices will be provided shortly.)*
