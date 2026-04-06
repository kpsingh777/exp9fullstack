# Fullstack Demo JWT

A Spring Boot application demonstrating JWT authentication and authorization.

## Prerequisites

- Java 21+
- Maven 3.6+
- MySQL database

## Quick Start

```bash
cd demo
mvn clean install
mvn spring-boot:run
```

The app runs on http://localhost:8080

## Technologies

- Spring Boot 4.0.5
- Spring Security & JWT
- Spring Data JPA
- MySQL

## Project Structure

```
fullstack/
├── demo/          # Spring Boot backend
└── README.md
```

## Configuration

Update `demo/src/main/resources/application.properties` for database settings.

## Screenshots

### Application Running
![Application Startup](screenshots/Screenshot%202026-04-02%20145932.png)

### API Testing
![Postman API Tests](screenshots/Screenshot%202026-04-02%20145956.png)

### Database Schema
![MySQL Database](screenshots/Screenshot%202026-04-02%20151638.png)

## API Endpoints

[Document your endpoints here]

## Testing

```bash
cd demo
mvn test
```