# Spring Boot & Maven Profiles Synchronization

## Project Overview
In professional software development, you never use the same settings for local development and live production. This project demonstrates how to use **Maven Profiles** to control **Spring Boot Profiles**. By using "Resource Filtering," we allow Maven to inject the active profile directly into the `application.properties` file during the build process.



---

##  Technical Concepts

### 1. Maven Profiles (`pom.xml`)
Maven profiles allow you to create specific configurations for different environments.
* **`<id>dev</id>`**: Defines the development environment.
* **`<id>prod</id>`**: Defines the production environment.
* **Resource Filtering**: The `<filtering>true</filtering>` tag tells Maven to look through files in `src/main/resources` and replace variables (like `@variable@`) with values defined in the pom.

### 2. Spring Boot Profile-Specific Properties
Spring Boot automatically loads properties based on the naming convention `application-{profile}.properties`.
* `application-dev.properties`: Loaded when the `dev` profile is active.
* `application-prod.properties`: Loaded when the `prod` profile is active.

### 3. The "Bridge" Strategy
The `application.properties` file acts as the bridge:
`spring.profiles.active=@spring.profiles.active@`
When you run a Maven build with `-Pdev`, Maven replaces `@spring.profiles.active@` with `dev`. When Spring Boot starts, it reads `dev` and loads the correct file.



---

## Component Reference

### `HelloController.java`
Uses the **`@Value("${message}")`** annotation. This is a form of **Dependency Injection** where Spring injects a value from the properties file directly into a Java variable. This keeps the Java code clean and environment-neutral.

### `pom.xml` (Build Configuration)
* **Java 25**: Leveraging the latest features and performance.
* **Lombok**: Integrated via `annotationProcessorPaths` to reduce boilerplate code (Getters/Setters).
* **Maven Compiler Plugin**: Configured to handle Java 25 and Lombok processing during the build.

---

## Execution Flow

1.  **Selection**: You choose a profile during the build (e.g., `mvn clean install -Pprod`).
2.  **Filtering**: Maven processes `application.properties` and replaces the placeholder with `prod`.
3.  **Bootstrapping**: Spring Boot starts and detects `spring.profiles.active=prod`.
4.  **Loading**: Spring Boot ignores `application-dev.properties` and loads `message` from `application-prod.properties`.
5.  **Request**: When you hit `/hello`, the controller returns "Hello from Production!".



---

##  How to Run & Test

### 1. Build for Development
```bash
mvn clean install -Pdev
java -jar target/spring-maven-profiles-0.0.1-SNAPSHOT.jar
```
#### Visit http://localhost:8080/hello -> Returns "Hello from Development!"