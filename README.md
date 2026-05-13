# Spring Boot MySQL Docker Project

This project demonstrates containerization of a Maven-based Spring Boot web application using Docker and Docker Compose.

The application runs on port `8080` and is integrated with a MySQL database container using a custom Docker network and persistent Docker volumes.

---

# Features

- Maven-based Spring Boot web application
- Dockerized application using Dockerfile
- Multi-container setup using Docker Compose
- MySQL database integration
- Persistent storage using Docker Volumes
- Custom Docker Network for container communication
- Environment variable configuration
- Docker Hub image publishing
- GitHub project version control with documentation

---

# Technologies Used

- Java
- Spring Boot
- Maven
- Docker
- Docker Compose
- MySQL
- Git & GitHub

---

# Project Structure

```bash
.
├── Dockerfile
├── docker-compose.yml
├── pom.xml
├── src/
├── target/
└── README.md
```

---

# Dockerfile

The Dockerfile is used to build the Docker image for the Spring Boot application.

Build image:

```bash
docker build -t spring-boot-mysql-app .
```

---

# Docker Compose

Docker Compose is used to run both the Spring Boot application and MySQL database containers together.

Run containers:

```bash
docker compose up -d
```

Stop containers:

```bash
docker compose down
```

---

# Docker Volume

A Docker Volume is configured for MySQL persistent storage.

Example:

```yaml
volumes:
  mysql-data:
```

This ensures database data remains available even after containers are stopped or removed.

---

# Custom Docker Network

A custom Docker network is used for communication between application and database containers.

Example:

```yaml
networks:
  springboot-mysql-network:
```

---

# Environment Variables

Environment variables are used for database configuration.

Example:

```yaml
environment:
  MYSQL_ROOT_PASSWORD: root
  MYSQL_DATABASE: springbootdb
```

---

# Access Application

Application URL:

```text
http://localhost:8080
```

---

# Push Docker Image to Docker Hub

Login to Docker Hub:

```bash
docker login
```

Tag image:

```bash
docker tag spring-boot-mysql-app USERNAME/spring-boot-mysql-app
```

Push image:

```bash
docker push USERNAME/spring-boot-mysql-app
```

---

# Push Project to GitHub

Initialize Git:

```bash
git init
```

Add files:

```bash
git add .
```

Commit changes:

```bash
git commit -m "Initial commit"
```

Push to GitHub:

```bash
git push origin main
```

---

# Learning Outcomes

Through this project, the following concepts were practiced:

- Docker image creation
- Container orchestration with Docker Compose
- Persistent storage with Docker Volumes
- Container networking
- Environment variable management
- Docker Hub integration
- GitHub project management

---

# Author

Ashin Antony
