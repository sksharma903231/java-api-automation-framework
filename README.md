# Java API Automation Framework

[![API Regression Suite](https://github.com/sksharma903231/java-api-automation-framework/actions/workflows/api-tests.yml/badge.svg)](https://github.com/sksharma903231/java-api-automation-framework/actions/workflows/api-tests.yml)

REST API test automation suite in Java 21 using REST Assured, TestNG, Jackson, JSON Schema validation, and Allure Reports, targeting authentication, user, product, and cart workflows ([DummyJSON](https://dummyjson.com/) + local offline mock server).

## Tech Stack

- Java 21, Maven 3.9+
- REST Assured, JSON Schema Validator, Jackson
- TestNG, AssertJ, Allure Reports
- GitHub Actions

## Project Structure

```text
src/main/java/com/sksharma/api/
├── clients/      # Shared RequestSpecification, ResponseSpecification & ApiClient
├── config/       # ConfigManager (config.properties + -D / env overrides)
├── constants/    # Endpoints & HTTP header constants
├── filters/      # Request/response log redaction filter
├── models/       # Jackson POJOs for auth, users, products & carts
└── services/     # AuthService, UserService, ProductService, CartService

src/test/java/com/sksharma/api/tests/
├── clients/      # Offline local HttpServer & client tests
├── config/       # ConfigManager tests
├── filters/      # Log redaction unit tests
├── listeners/    # TestNG + Allure listener
├── schemas/      # JSON Schema contract tests
└── services/     # Auth, User, Product, and Cart API tests
```

## Run Tests

```bash
# Offline suite (local mock server, no external network needed)
mvn clean test -Poffline

# Live DummyJSON integration + schema validation suite
mvn clean test -Pintegration

# Complete suite
mvn clean test
```

## Reports

- Local Allure report: `mvn allure:serve`
- Latest CI report: [View GitHub Pages Allure Report](https://sksharma903231.github.io/java-api-automation-framework/)
