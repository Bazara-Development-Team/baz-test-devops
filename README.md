# baz-test-devops

Spring Boot application with **Flyway** migrations and **Swagger (OpenAPI 3)** documentation.

## Requirements

- Java 17+
- Maven 3.6+

## Run locally

### Option 1: With H2 (no database setup)

Uses an in-memory H2 database. Flyway runs automatically and creates the schema.

```bash
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
```

Or with Maven wrapper:

```bash
mvn spring-boot:run -Dspring-boot.run.profiles=dev
```

### Option 2: With PostgreSQL

1. Create a database, e.g. `baztestdevops`.
2. Set (or create) `src/main/resources/application-local.yml`:

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/baztestdevops
    username: your_user
    password: your_password
```

3. Run:

```bash
./mvnw spring-boot:run -Dspring-boot.run.profiles=local
```

## Swagger UI

With the app running:

- **Swagger UI:** http://localhost:8080/swagger-ui.html  
- **OpenAPI JSON:** http://localhost:8080/v3/api-docs  

## Flyway

- Migrations live in `src/main/resources/db/migration/`.
- Naming: `V{n}__description.sql` (e.g. `V1__init_schema.sql`).
- Flyway runs on startup and applies pending migrations.
- With **dev** profile, H2 console: http://localhost:8080/h2-console (JDBC URL: `jdbc:h2:mem:baztestdevops`, user: `sa`, password: empty).

## Sample API

The app exposes a sample REST API under `/api/samples` (CRUD). Use Swagger UI to try it.

## Build

```bash
./mvnw clean package
```

Run the JAR:

```bash
java -jar target/baz-test-devops-0.0.1-SNAPSHOT.jar
```
