# Spring Boot Mock MVC Test App

![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white) ![Spring_Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?logo=springboot&logoColor=white) ![Gradle](https://img.shields.io/badge/Gradle-02303A?logo=gradle&logoColor=white) ![JUnit](https://img.shields.io/badge/JUnit-25A162?logo=junit5&logoColor=white)

A Spring Boot example for exploring web-layer testing with Mock MVC.

## Project Purpose

Demonstrate how developers can verify Spring MVC HTTP controller behavior using MockMvc and automated tests without relying on a separately deployed application.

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
