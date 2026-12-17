# Student Management Microservices

A Spring Cloud microservices system for managing students, subjects, registrations and exam results, with service discovery, an API gateway, a circuit-breaking report service and Docker Compose deployment.

![Java](https://img.shields.io/badge/Java-8-orange?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.2%20%7C%202.6-6DB33F?logo=springboot&logoColor=white)
![Spring Cloud](https://img.shields.io/badge/Spring%20Cloud-Eureka%20%7C%20Gateway%20%7C%20Hystrix-6DB33F?logo=spring&logoColor=white)
![H2](https://img.shields.io/badge/H2-Database-1F5C99)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

## Overview

This repository breaks a small student-records domain into independently deployable Spring Boot services. Each service registers with a **Eureka** discovery server. Clients reach them through a **Spring Cloud Gateway** that routes by service ID. A **report service** combines data from the other services. It uses a `@LoadBalanced` `RestTemplate` and **Hystrix** circuit breakers, so it still returns a partial report when a downstream service is slow or down.

It started as a learning project (2020) and was later finished with Dockerfiles, a Compose file and published images (2022). The Angular front end lives in a separate repository: **[MicrosericeSPA](https://github.com/accessallow/MicrosericeSPA)**.

The repo also keeps `eureka-client-monolithic-app`, the original single-app version with all controllers in one service. It is useful for comparing the monolith with the decomposed design.

## Features

- **Service discovery** with Netflix Eureka (`eureka-server`, port 8761)
- **API gateway** using Spring Cloud Gateway with discovery-locator routing (`/STUDENT-SERVICE/**`, `/EXAM-SERVICE/**` ...) and global CORS config
- **CRUD services** for students, subjects, subject registrations and exam marks (Spring Data JPA + H2)
- **Service-to-service calls** through a client-side load-balanced `RestTemplate` using logical service names (`http://STUDENT-SERVICE/...`)
- **Data aggregation**: the registration and exam services enrich their records with student and subject details from the other services
- **Resilience**: `/report_cb` endpoints wrap every downstream call in `@HystrixCommand` (1 s timeout, circuit opens at 50% errors over 3 requests, 5 s sleep window) with empty-result fallbacks. A plain `/report` version is kept for comparison.
- **Hystrix dashboard** and the `hystrix.stream` actuator endpoint
- **Containerised**: a Dockerfile per service, a build script, and a `docker-compose.yml` that also runs the Angular SPA

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Java 8 |
| Framework | Spring Boot 2.2.6 (services), 2.6.3 (gateway) |
| Cloud | Spring Cloud Netflix Eureka, Spring Cloud Gateway, Netflix Hystrix + Dashboard, Ribbon load balancing |
| Persistence | Spring Data JPA, Hibernate, H2 (TCP server mode, shared) |
| Build | Maven (wrapper included per service) |
| Packaging | Docker (`openjdk:8-jdk-alpine`), Docker Compose |
| Front end | Angular 12 SPA served by nginx ([MicrosericeSPA](https://github.com/accessallow/MicrosericeSPA)) |

## Architecture

```mermaid
flowchart LR
    SPA[Angular SPA<br/>nginx :80] --> GW[Gateway Service<br/>:8767]
    GW --> ST[Student Service]
    GW --> SU[Subject Service]
    GW --> RG[Registration Service]
    GW --> EX[Exam Service]
    GW --> RP[Report Service<br/>Hystrix]
    RG --> ST & SU
    EX --> ST & SU & RG
    RP --> ST & SU & RG & EX
    ST & SU & RG & EX --> DB[(H2 TCP<br/>:9092)]
    ST & SU & RG & EX & RP & GW -. register .-> EU[Eureka Server<br/>:8761]
```

### Project structure

```
MicroServices/
├── eureka-server/                       # Service registry (port 8761)
├── eureka-client-gateway-service/       # Spring Cloud Gateway (WebFlux)
├── eureka-client-student-service/       # Students CRUD
├── eureka-client-subject-service/       # Subjects CRUD
├── eureka-client-registration-service/  # Student-subject registrations
├── eureka-client-exam-service/          # Exam marks per registration
├── eureka-client-report-service/        # Aggregated report card + Hystrix
├── eureka-client-monolithic-app/        # Original monolithic version
├── docker-build-all-images.sh           # Builds every service image
├── docker-compose.yml                   # Runs the full stack + SPA
└── image-commands                       # Image tag/push notes
```

## Getting Started

### Prerequisites

- JDK 8 and Maven (or use the bundled `mvnw` in each service)
- An H2 database running in TCP server mode on port 9092
- Docker and Docker Compose (optional, for the containerised setup)

### 1. Configure hosts

Each service's `src/main/resources/application.properties` points at a fixed LAN address for Eureka and H2 (`192.168.29.51`). Change these to `localhost` or to your own host before running:

```properties
eureka.client.serviceUrl.defaultZone=http://localhost:8761/eureka
spring.datasource.url=jdbc:h2:tcp://localhost:9092/~/test
```

Start an H2 TCP server, for example:

```bash
java -cp h2-*.jar org.h2.tools.Server -tcp -tcpAllowOthers -tcpPort 9092
```

### 2. Run locally with Maven

Start Eureka first, then the other services in any order:

```bash
cd eureka-server && ./mvnw spring-boot:run
cd eureka-client-student-service && ./mvnw spring-boot:run
# ...repeat for subject, registration, exam, report and gateway services
```

Every client service uses `server.port=8080` by default. To run them side by side on one machine, override the port, e.g. `./mvnw spring-boot:run -Dspring-boot.run.arguments=--server.port=8762`.

### 3. Run with Docker Compose

```bash
# build the jars
for d in eureka-server eureka-client-*-service; do (cd "$d" && ./mvnw package -DskipTests); done

# build the images (microservices/eureka, microservices/student, ...)
sh docker-build-all-images.sh

# the SPA image (microservices/spa) is built from the MicrosericeSPA repo
docker compose up
```

| Service | Host port |
|---|---|
| Eureka dashboard | 8761 |
| Student | 8762 |
| Subject | 8763 |
| Registration | 8764 |
| Exam | 8765 |
| Report | 8766 |
| Gateway | 8767 |
| Angular SPA | 80 |

## API Endpoints

All services expose the same CRUD shape. Write operations take a JSON body.

| Service | Method | Path | Description |
|---|---|---|---|
| Student | GET | `/data` | List all students |
| Student | GET | `/find_by_roll_number?roll_number={n}` | Find a student by roll number |
| Student / Subject / Registration / Exam | POST | `/create`, `/update`, `/delete` | Create, update or delete a record |
| Subject | GET | `/data` | List all subjects |
| Registration | GET | `/data` | Registrations enriched with student and subject details |
| Registration | GET | `/find_by_roll_number?roll_number={n}` | Registrations for a student |
| Exam | GET | `/data` | Raw exam records |
| Exam | GET | `/detailed_data` | Exams joined with registration, student and subject |
| Exam | GET | `/find_by_roll_number?roll_number={n}` | Exams for a student |
| Report | GET | `/report/find_by_roll_number?roll_number={n}` | Aggregated report (no circuit breaker) |
| Report | GET | `/report_cb/find_by_roll_number?roll_number={n}` | Aggregated report with Hystrix fallbacks |

Through the gateway, prefix a path with the service ID:

```
http://localhost:8767/STUDENT-SERVICE/data
http://localhost:8767/REPORT-SERVICE/report_cb/find_by_roll_number?roll_number=1
```

## Related

- **[MicrosericeSPA](https://github.com/accessallow/MicrosericeSPA)**: the Angular 12 dashboard that uses these services through the gateway.

---

Built by [Pankaj Tiwari](https://github.com/accessallow) · [Portfolio](https://accessallow.github.io)
