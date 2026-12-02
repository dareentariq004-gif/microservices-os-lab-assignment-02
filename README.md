# Food Ordering System – Microservices Architecture

## 1. Project Description

The Food Ordering System is a web-based application designed to simplify the process of ordering food online.

The system is developed using a Microservices Architecture, where each service is responsible for a specific business function. These services work together to provide a complete food ordering experience, starting from browsing the menu and placing an order to processing payments and managing deliveries.

The main goal of this project is to build a scalable, modular, and maintainable food ordering system using modern software technologies.

## 2. Microservices

The system consists of the following independent microservices:

- **Customer Service:** Manages customer information and profiles.
- **Menu Service:** Manages food menu items.
- **Order Service:** Handles customer orders.
- **Payment Service:** Manages payment operations.
- **Delivery Service:** Handles delivery operations.
- **API Gateway:** Provides a single entry point for accessing the microservices.
- **Eureka Server:** Handles service registration and discovery.

## 3. Technologies Used
- Java 17
- Spring Boot
- Spring Cloud Netflix Eureka
- Spring Cloud Gateway
- Gradle
- MySQL
- Docker
- Git and GitHub
- Postman

## 4. Service Ports

| Service | Port |
|---|---:|
| API Gateway | 8080 |
| Eureka Server | 8761 |
| Customer | 7777 |
| Order | 7776 |
| Menu | 7775 |
| Payment | 7774 |
| Delivery | 7773 |

## 5. Requirements
To run the project locally, you need:

- Java JDK 17
- MySQL Server
- IntelliJ IDEA or another Java IDE
- Docker Desktop (for Docker execution)

## 6. Running the Project Locally
1. Start the MySQL database server.
2. Configure the database connection in each microservice's application configuration.
3. Start the Eureka Server.
4. Start the microservices.
5. Start the API Gateway.

## 7. Docker Instructions

The Customer Service has been containerized and tested using Docker.

### Build the Docker Image

Open PowerShell inside the Customer directory:

```bash
.\gradlew.bat clean bootJar -x test
docker build -t customer-service:1.0 .
```

### Run the Docker Container

```bash
docker run -d --name customer-container -p 7778:7777 -e "SPRING_DATASOURCE_URL=jdbc:mysql://host.docker.internal:4306/customardb?serverTimezone=UTC" -e "EUREKA_CLIENT_ENABLED=false" customer-service:1.0
```

### Test the API

Send a GET request using Postman:

```text
http://localhost:7778/customers
```

## 8. Testing
The Customer Service Docker container was tested successfully. The API returned a successful HTTP 200 OK response through Postman.

## 9. Repository
GitHub Repository:

https://github.com/dareentariq004-gif/microservices-os-lab-assignment-02

## 10. Author
Developed as part of the Operating Systems Lab Assignment 02.

## Assignment 3 – VPS Deployment

### 1. VPS Environment

The Customer Microservice was deployed using iximiuz Labs Docker Playground.

- VPS Provider: iximiuz Labs
- Operating System: Ubuntu 24.04 LTS
- Java Version: OpenJDK 17
- Containerization: Docker
- Database: MySQL 8.0

### 2. Clone the Repository

```bash
git clone https://github.com/dareentariq004-gif/microservices-os-lab-assignment-02.git

cd microservices-os-lab-assignment-02/Customer
```

### 3. Download the Customer JAR

The pre-built JAR file was downloaded from GitHub Releases:

```bash
mkdir -p build/libs

wget -O "build/libs/Customer -0.0.1-SNAPSHOT.jar" "https://github.com/dareentariq004-gif/microservices-os-lab-assignment-02/releases/download/v1.0-assignment3/Customer.-0.0.1-SNAPSHOT.jar"
```

### 4. Build the Docker Image

```bash
docker build -t customer-service:1.2 .
```

### 5. Create a Docker Network

```bash
docker network create customer-net
```

### 6. Run the MySQL Database

```bash
docker run -d --name customer-db --network customer-net -e MYSQL_ROOT_PASSWORD=root123 -e MYSQL_DATABASE=customardb -p 3306:3306 mysql:8.0
```

### 7. Run the Customer Microservice

```bash
docker run -d --name customer-container --network customer-net -p 7777:7777 -e SPRING_DATASOURCE_URL="jdbc:mysql://customer-db:3306/customardb?serverTimezone=UTC" -e SPRING_DATASOURCE_USERNAME=root -e SPRING_DATASOURCE_PASSWORD=root123 -e EUREKA_CLIENT_ENABLED=false customer-service:1.2
```

### 8. Verify the Deployment

Check the running containers:

```bash
docker ps
```

Test the Customer API from the VPS:

```bash
curl http://localhost:7777/customers
```

The API returned a successful response. The database was initially empty, so the response was:

```json
[]
```

### 9. VPS Deployment URL

The Customer API was exposed using iximiuz port forwarding.

**Temporary Public API URL:**

https://6b0fe3cecf0b28df1fd15ba1-688a89.node-eu-11b2.iximiuz.com/customers

**Note:** iximiuz Labs Playground is a temporary environment. The public URL is not a permanent production endpoint and may stop working when the Playground session expires.