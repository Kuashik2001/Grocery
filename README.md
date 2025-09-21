# Grocery Shop - Backend (Sprint 1 skeleton)

## Prerequisites
- Java 17+
- Maven 3.6+
- MySQL running locally (or update datasource in application.yml)

## Quick start (local MySQL)
1. Create DB:
   `CREATE DATABASE grocery_shop CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;`
2. Update `application.yml` with your DB username/password.
3. Build & run:
   - `mvn clean package`
   - `java -jar target/grocery-backend-0.0.1-SNAPSHOT.jar`
   OR
   - `mvn spring-boot:run`

## Verify
- Open `http://localhost:8080/` (homepage)
- Health endpoint: `http://localhost:8080/api/health`
- Swagger UI: `http://localhost:8080/swagger-ui.html`

