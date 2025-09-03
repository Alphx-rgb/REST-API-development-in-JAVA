# Spring Boot Demo Application

A comprehensive Spring Boot application demonstrating REST API development with proper project structure and documentation.

## 🎯 Project Motivation

This project was created for learning REST API development in Java using the Spring Boot framework. It serves as a hands-on educational resource to understand the fundamentals of building robust, scalable web services with modern Java technologies.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Running the Application](#running-the-application)
- [API Endpoints](#api-endpoints)
- [Testing](#testing)
- [Project Structure](#project-structure)
- [Configuration](#configuration)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)

## 🚀 Overview

This is a demo Spring Boot application that showcases:
- RESTful API development
- Proper project structure
- Unit testing with JUnit 5
- Database integration with H2
- Configuration management
- Maven build system

## ✨ Features

- **REST API**: Clean and well-documented REST endpoints
- **Database Integration**: H2 in-memory database for development
- **Testing**: Comprehensive unit and integration tests
- **Validation**: Request validation using Spring Boot Validation
- **Logging**: Configurable logging with different levels
- **H2 Console**: Web-based database console for development

## 📋 Prerequisites

Before running this application, make sure you have:

- **Java 17** or higher
- **Maven 3.6+** for dependency management
- **IDE** (IntelliJ IDEA, Eclipse, or VS Code recommended)

## 🛠️ Installation

1. **Clone the repository**:
   ```bash
   git clone <your-repository-url>
   cd springboot-demo
   ```

2. **Install dependencies**:
   ```bash
   mvn clean install
   ```

## 🏃‍♂️ Running the Application

### Using Maven
```bash
mvn spring-boot:run
```

### Using Java
```bash
mvn clean package
java -jar target/springboot-demo-1.0.0.jar
```

### Using IDE
Run the `SpringBootDemoApplication.java` class directly from your IDE.

The application will start on `http://localhost:8080`

## 🔗 API hEndpoints

### Base URL
http://localhost:8080/api


### Available Endpoints

| Method | Endpoint | Description | Request Body |
|--------|----------|-------------|-------------|
| GET | `/hello` | Simple hello message | None |
| GET | `/hello/{name}` | Personalized hello message | None |
| POST | `/greet` | Custom greeting with timestamp | `{"name": "string"}` |

### Example Requests

#### GET /api/hello
```bash
curl -X GET http://localhost:8080/api/hello
```

**Response:**
```json
{
  "message": "Hello, World!",
  "status": "success"
}
```

#### GET /api/hello/{name}
```bash
curl -X GET http://localhost:8080/api/hello/John
```

**Response:**
```json
{
  "message": "Hello, John!",
  "status": "success"
}
```

#### POST /api/greet
```bash
curl -X POST http://localhost:8080/api/greet \
  -H "Content-Type: application/json" \
  -d '{"name": "Alice"}'
```

**Response:**
```json
{
  "greeting": "Greetings, Alice!",
  "timestamp": "2024-01-15T10:30:45.123"
}
```

## 🧪 Testing

### Run All Tests
```bash
mvn test
```

### Run Specific Test Class
```bash
mvn test -Dtest=HelloControllerTest
```

### Test Coverage
The project includes:
- Unit tests for controllers
- Integration tests for the application context
- Mock MVC tests for API endpoints

## 📁 Project Structure

Java Project/
├── README.md
├── pom.xml
└── src/
    ├── main/
    │   ├── java/
    │   │   └── com/
    │   │       └── example/
    │   │           └── springbootdemo/
    │   │               ├── SpringBootDemoApplication.java
    │   │               └── controller/
    │   │                   └── HelloController.java
    │   └── resources/
    │       └── application.properties
    └── test/
        └── java/
            └── com/
                └── example/
                    └── springbootdemo/
                        ├── SpringBootDemoApplicationTest.java
                        └── controller/
                            └── HelloControllerTest.java

### Key Components

- **`SpringBootDemoApplication.java`**: Main entry point of the application
- **`HelloController.java`**: REST controller with sample endpoints
- **`application.properties`**: Configuration file for the application
- **Test Classes**: Unit and integration tests for the application
- **`pom.xml`**: Maven build configuration with dependencies

## ⚙️ Configuration

### Application Properties
The application can be configured through `src/main/resources/application.properties`:

- **Server Port**: `server.port=8080`
- **Database**: H2 in-memory database
- **Logging**: Configurable log levels
- **H2 Console**: Available at `/h2-console`

### Environment-Specific Configuration
Create additional property files for different environments:
- `application-dev.properties`
- `application-prod.properties`
- `application-test.properties`

## 🔧 Development

### Adding New Features
1. Create new controller classes in `src/main/java/com/example/springbootdemo/controller/`
2. Add corresponding tests in `src/test/java/com/example/springbootdemo/controller/`
3. Update this README with new API endpoints

### Database Access
- **H2 Console**: http://localhost:8080/h2-console
- **JDBC URL**: `jdbc:h2:mem:testdb`
- **Username**: `sa`
- **Password**: (empty)

### Useful Maven Commands
```bash
# Clean and compile
mvn clean compile

# Run tests
mvn test

# Package application
mvn package

# Skip tests during package
mvn package -DskipTests

# Run with specific profile
mvn spring-boot:run -Dspring-boot.run.profiles=dev
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📞 Support

If you have any questions or issues, please:
1. Check the [Issues](../../issues) page
2. Create a new issue if your problem isn't already reported
3. Provide detailed information about your environment and the issue

