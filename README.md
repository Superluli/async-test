# Async Servlet Load Test: Jersey vs Spring MVC

A benchmark project comparing synchronous and asynchronous request handling between **Jersey (JAX-RS)** and **Spring MVC**, using JMeter for load testing.

## Overview

Both frameworks expose REST endpoints that simulate a slow operation (1 second sleep) to measure how each handles concurrent requests under load. The project includes a JMeter test plan (`async_test.jmx`) that benchmarks all five endpoint variants.

## Endpoints Compared

| # | Framework | Style | Endpoint | Port |
|---|-----------|-------|----------|------|
| 1 | Jersey | Sync | `GET /test/sync` | 8080 |
| 2 | Jersey | Async (`@Suspended AsyncResponse`) | `GET /test/async` | 8080 |
| 3 | Spring MVC | Sync | `GET /test/sync` | 8081 |
| 4 | Spring MVC | Async (`Callable`) | `GET /test/async` | 8081 |
| 5 | Spring MVC | Async (`DeferredResult`) | `GET /test/async2` | 8081 |

## Project Structure

```
src/main/java/com/superluli/async/
  jersey/
    Application.java      # Embedded Jetty server on port 8080
    RestService.java      # Jersey sync + async endpoints
  springmvc/
    Application.java      # Spring Boot app on port 8081
    RestService.java      # Spring sync, Callable async, DeferredResult async endpoints
src/main/resources/
  application.properties  # Spring server port (8081)
  async_test.jmx          # JMeter test plan
```

## Tech Stack

- **Java** with Maven
- **Spring Boot 1.2.1** (Spring MVC, embedded Jetty)
- **Jersey 2.14** (JAX-RS, embedded Jetty)
- **JMeter** for load testing

## Running

### Jersey (port 8080)

```bash
mvn compile exec:java -Dexec.mainClass="com.superluli.async.jersey.Application"
```

### Spring MVC (port 8081)

```bash
mvn spring-boot:run -Dstart-class="com.superluli.async.springmvc.Application"
```

### Load Test

Open `src/main/resources/async_test.jmx` in JMeter and run against both servers.

## Key Concepts

- **Sync**: The request thread blocks for the full duration of the long-running operation.
- **Jersey Async** (`@Suspended`): The request is suspended and a worker thread handles processing; the container thread is freed immediately.
- **Spring Async via `Callable`**: Spring MVC offloads the work to a task executor thread pool.
- **Spring Async via `DeferredResult`**: Similar to Jersey's async style — the controller returns a future-like result that is resolved by any thread.
