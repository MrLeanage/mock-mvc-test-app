# Spring Boot Mock MVC Test App

A Spring Boot example for exploring web-layer testing with Mock MVC.

## Stack
- Java 17
- Spring Boot 3.0.4 and Spring Web
- Gradle wrapper and Spring dependency management 1.1.0
- Spring Boot Starter Test, JUnit Platform and Lombok

## Setup
Install JDK 17 and Git. Set JAVA_HOME to your JDK installation.

```sh
git clone https://github.com/MrLeanage/mock-mvc-test-app.git
cd mock-mvc-test-app
./gradlew test
./gradlew bootRun
```

On Windows use `gradlew.bat test` and `gradlew.bat bootRun`. Build with `./gradlew build`. The wrapper downloads Gradle and dependencies as needed.

## Structure
- `src/`: application and test sources.
- `build.gradle`: Java version, Spring dependencies and JUnit Platform configuration.
- `gradle/`, `gradlew`, `gradlew.bat`: Gradle wrapper.

## Scope
This is a testing example, not a production service. Commands are derived from the checked-in build configuration and have not been executed in this review.
