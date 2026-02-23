# Java Spring Microservices Codespaces Handoff Guide

## Project context
- Course: Chris Blakely Java Spring Microservices (`https://youtu.be/tseqdcFfTUY`)
- Upstream repository: `https://github.com/chrisblakely01/java-spring-microservices`
- Working environment: GitHub Codespaces

## Established setup

### `.devcontainer/devcontainer.json`
```json
{
  "name": "Java Spring Microservices",
  "image": "mcr.microsoft.com/devcontainers/java:21-bookworm",
  "features": {
    "ghcr.io/devcontainers/features/java:1": {
      "version": "21",
      "installMaven": true,
      "installGradle": false
    },
    "ghcr.io/devcontainers/features/docker-in-docker:2": {
      "moby": false
    }
  },
  "postCreateCommand": "cd patient-service && mvn clean install -DskipTests",
  "forwardPorts": [4000, 5432, 9092, 9094],
  "portsAttributes": {
    "4000": {"label": "Patient Service"},
    "5432": {"label": "PostgreSQL"},
    "9092": {"label": "Kafka Internal"},
    "9094": {"label": "Kafka External"}
  }
}
```

### `docker-compose.yml`
```yaml
version: '3.8'
services:
  patient-service-db:
    image: postgres:latest
    container_name: patient-service-db
    environment:
      POSTGRES_DB: db
      POSTGRES_USER: admin_user
      POSTGRES_PASSWORD: password
    ports:
      - "5432:5432"
    restart: unless-stopped

  kafka:
    image: apache/kafka:3.7.0
    container_name: kafka
    ports:
      - "9092:9092"
      - "9094:9094"
    environment:
      KAFKA_NODE_ID: 0
      KAFKA_PROCESS_ROLES: controller,broker
      KAFKA_CONTROLLER_QUORUM_VOTERS: 0@kafka:9093
      KAFKA_LISTENERS: PLAINTEXT://:9092,CONTROLLER://:9093,EXTERNAL://:9094
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka:9092,EXTERNAL://localhost:9094
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: CONTROLLER:PLAINTEXT,EXTERNAL:PLAINTEXT,PLAINTEXT:PLAINTEXT
      KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
      CLUSTER_ID: MkU3OEVBNTcwNTJENDM2Qk
    restart: unless-stopped
```

### Verified tools in Codespaces
- `java -version` (OpenJDK 21.0.10)
- `mvn -version` (Apache Maven 3.9.12)
- `docker ps` works

### Patient service properties
`patient-service/src/main/resources/application.properties`
```properties
spring.application.name=patient-service
server.port=4000
spring.datasource.url=jdbc:postgresql://localhost:5432/db
spring.datasource.username=admin_user
spring.datasource.password=password
spring.jpa.hibernate.ddl-auto=update
spring.sql.init.mode=always
spring.kafka.bootstrap-servers=localhost:9094
billing.service.address=localhost
billing.service.grpc.port=9001
```

## Continuation steps

1. Start dependencies:
   ```bash
   cd /workspaces/java-spring-microservices
   docker compose up -d
   docker ps
   ```

2. Generate gRPC/Protobuf sources:
   ```bash
   cd /workspaces/java-spring-microservices/patient-service
   mvn generate-sources
   ```

3. Run patient service:
   ```bash
   mvn spring-boot:run
   ```

4. Open Swagger UI from forwarded port 4000:
   - `/swagger-ui/index.html`

5. Test `POST /patients` with sample payload:
   ```json
   {
     "name": "John Doe",
     "email": "john.doe@example.com",
     "address": "123 Main Street",
     "dateOfBirth": "1990-01-15"
   }
   ```

6. Commit and push:
   ```bash
   cd /workspaces/java-spring-microservices
   git add .
   git commit -m "Add devcontainer, docker-compose and verify patient service running"
   git push
   ```

7. On future Codespaces sessions:
   ```bash
   docker compose up -d
   cd patient-service && mvn spring-boot:run
   ```

## Important notes
- Use `apache/kafka:3.7.0` (not `bitnami/kafka`).
- Keep docker-in-docker with `"moby": false`.
- Use `java:21-bookworm` base image for compatibility.
- Intended environment is GitHub Codespaces.

## Next course milestones
1. Billing Service (gRPC server)
2. Notification Service (Kafka consumer)
3. Auth Service (JWT)
4. API Gateway (routing + token validation)
5. Infrastructure (LocalStack + Docker deployment)
