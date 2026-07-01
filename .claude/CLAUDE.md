# CLAUDE.md
This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview
This is a Spring Boot 3.5.6 Java application implementing an e-learning job portal. The application follows a standard MVC architecture with Spring Boot fundamentals and JPA for persistence.

## Technology Stack
- **Framework**: Spring Boot 3.5.6
- **Language**: Java 17
- **Build Tool**: Maven
- **Database**: PostgreSQL (runtime dependency)
- **Key Features**: RESTful APIs, JWT authentication, Spring Security, Spring Data JPA, Actuator, SpringDoc OpenAPI

## Key Components
- **Controllers** (`src/main/java/com/htc/jobportal/controller`): REST endpoints for job management, interviews, applications, and users
- **Services** (`src/main/java/com/htc/jobportal/service`): Business logic layer
- **Repositories** (`src/main/java/com/htc/jobportal/repository`): Data access layer extending JPA repositories
- **DTOs** (`src/main/java/com/htc/jobportal/DTO`): Data Transfer Objects for API requests/responses
- **Entities** (`src/main/java/com/htc/jobportal/entity`): JPA entities mapping to database tables
- **Configuration** (`src/main/resources`): Application properties and security configurations

## Common Development Commands
To build, lint, and run tests in this codebase:
1. **Build the project**: 
   ```mvn clean package```
2. **Run the application locally**:
   ```mvn spring-boot:run```
3. **Run unit tests**:
   ```mvn test```
4. **Run integration tests**:
   ```mvn verify```
5. **Format code** (if spotless plugin is configured):
   ```mvn spotless:apply```
6. **Generate API documentation**:
   ```mvn springdoc:openapi:generate```

## Authentication & Security
The application uses JWT tokens for authentication. Key security configurations are in:
- `src/main/java/com/htc/jobportal/config/AppSecurityConfig.java`
- `src/main/java/com/htc/jobportal/service/JwtService.java`

## Testing Strategy
- **Unit Tests**: Located in `src/test/java/com/htc/jobportal/`
- **Integration Tests**: Run with Maven's `verify` phase
- **Test Security**: Uses `spring-boot-starter-test` and `spring-security-test`

## Project Structure
```
src/
├── main/
│   ├── java/com/htc/jobportal/              # Main source code
│   │   ├── controller/                      # REST controllers
│   │   ├── dto/                             # Data Transfer Objects
│   │   ├── entity/                          # JPA entities
│   │   ├── repository/                      # Repository interfaces
│   │   ├── service/                         # Service layer
│   │   └── config/                          # Spring configuration
│   └── resources/                           # Configuration files
│       ├── application.properties           # Application properties
│       └── static/                          # Static resources
└── test/
    └── java/com/htc/jobportal/              # Test source code
```

## Development Tools
- **Spring Boot DevTools**: Enables hot reloading during development
- **SpringDoc OpenAPI**: Generates interactive API documentation
- **Spring Actuator**: Provides production-ready monitoring endpoints

## Notes for Future Development
- Follow the existing layering pattern (Controller → Service → Repository → Entity)
- Maintain consistent naming conventions for DTOs and entities
- Ensure proper exception handling with `@ControllerAdvice`
- Follow the existing JWT security implementation pattern
- Always write unit tests for new functionality