# Student Management — Spring Boot & DevOps

A REST API to manage students, departments, courses and enrollments, built as part of the DevOps module at ESPRIT. The goal was less the business logic than the delivery chain around it: containerising the app, deploying it on Kubernetes and checking code quality.

## Features
- CRUD endpoints for **students**, **departments**, **courses** and **enrollments**
- Interactive API documentation with **Swagger UI** (springdoc-openapi)
- Persistence with **Spring Data JPA** and **MySQL**

## Stack
| Layer | Tools |
|---|---|
| Backend | Java 17, Spring Boot 3.5, Spring Data JPA, Lombok |
| Database | MySQL |
| Container | Docker (`eclipse-temurin:17-jre`) |
| Orchestration | Kubernetes — app, MySQL and SonarQube deployments (`k8s/`) |

## Project structure
```
src/main/java/tn/esprit/studentmanagement
├── controllers/    REST endpoints
├── entities/       Student, Department, Course, Enrollment
├── repositories/   Spring Data JPA
└── services/       business logic
k8s/                Kubernetes manifests (Spring app, MySQL, SonarQube)
Dockerfile
```

## Run it locally
```bash
# 1. Start MySQL on localhost:3306 (user root, empty password by default)
# 2. Build and run
./mvnw spring-boot:run
# API:     http://localhost:8089/student
# Swagger: http://localhost:8089/student/swagger-ui.html
```

## Run with Docker / Kubernetes
```bash
./mvnw clean package -DskipTests
docker build -t student-management .
kubectl apply -f k8s/
```

## Context
Academic project — DevOps module, ESPRIT (2025), done in a team.
