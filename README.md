# Scalable URL Shortener (Java / Spring Boot)

This is a skeleton for a scalable URL shortener built with **Spring Boot**, **MySQL**, and **Redis**.

## Features
- Short code generation using Base62 (from an incrementing counter).
- Redis caching for fast resolution.
- Persistent storage in MySQL.
- Dockerfile + docker-compose for local development.

## What to add for production
- Replace in-memory counter with distributed ID generator (Snowflake / DB sequence).
- Add API rate limiting (Redis/gateway).
- Add authentication & user ownership of URLs.
- Add analytics pipeline with Kafka and Click aggregation.
- Add tests and CI/CD.

## Quick start (local)
1. Build jar:
   ```bash
   mvn clean package -DskipTests
   ```
2. Start DB & Redis:
   ```bash
   docker-compose up -d
   ```
3. Run app:
   ```bash
   java -jar target/url-shortener-0.0.1-SNAPSHOT.jar
   ```
4. Create a short URL:
   ```
   POST http://localhost:8080/api/create?url=https://example.com
   ```
   Response: `{"shortCode":"abc123"}`
5. Open:
   ```
   http://localhost:8080/abc123
   ```

## License
MIT
