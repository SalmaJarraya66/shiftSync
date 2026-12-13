# ShiftSync

Shift scheduling API for small businesses: detects scheduling conflicts, flags shifts left uncovered by an absence, and suggests qualified, available replacements.

## Context

Built as a team project (with Eya Ibdelli) exploring a scheduling tool for small businesses that currently manage shifts with spreadsheets and messaging apps. The full product plan — target market, pricing, financial projections — is in [`BUSINESS_CASE.md`](BUSINESS_CASE.md). This README covers the technical implementation.

## Architecture

The scheduling rules (conflict detection, uncovered-shift detection, replacement ranking) are implemented as a framework-free Java module (`com.shiftsync.domain`, `com.shiftsync.service.SchedulingEngine`), unit-tested independently of Spring. A thin Spring Boot layer (JPA entities, repositories, REST controllers) persists data and exposes the engine over HTTP. Separating the two means the actual business rules can be tested in milliseconds, with no application context or database required.

```
src/main/java/com/shiftsync/
├── domain/       # Employee, Shift — plain Java, no framework
├── service/      # SchedulingEngine (pure logic) + ShiftService (Spring adapter)
├── entity/       # JPA entities
├── repository/   # Spring Data repositories
├── controller/   # REST endpoints
├── dto/          # Request/response payloads
└── config/       # Exception handling
```

## Tech stack

Java 21 · Spring Boot 3.3 · Spring Data JPA · H2 (in-memory) · Maven · JUnit 4

## Running it

```bash
mvn spring-boot:run
```

The API starts on `http://localhost:8080`. An H2 console is available at `/h2-console` (JDBC URL `jdbc:h2:mem:shiftsync`) for inspecting the in-memory database while the app is running.

## Running the tests

```bash
mvn test
```

`SchedulingEngineTest` covers: overlap detection across an employee's shifts, uncovered-shift identification ordered by start time, skill-matched and availability-checked replacement suggestions ranked by current workload, and the input validation (rejecting a shift with no duration, refusing to suggest replacements for an already-covered shift).

## API

| Method | Endpoint                                   | Description                                      |
|--------|---------------------------------------------|---------------------------------------------------|
| GET    | `/api/employees`                            | List employees                                     |
| POST   | `/api/employees`                            | Create an employee (`name`, `skills`)              |
| GET    | `/api/shifts?businessId=`                   | List a business's shifts                           |
| POST   | `/api/shifts`                               | Create a shift                                     |
| POST   | `/api/shifts/{id}/report-absence`           | Mark a shift uncovered                             |
| POST   | `/api/shifts/{id}/assign/{employeeId}`      | Assign an employee to a shift                      |
| GET    | `/api/shifts/conflicts?businessId=`         | List overlapping-shift conflicts                   |
| GET    | `/api/shifts/uncovered?businessId=`         | List uncovered shifts                              |
| GET    | `/api/shifts/{id}/replacement-suggestions`  | Qualified, available employees for an uncovered shift |

## Status

Core scheduling engine complete and tested. Not yet built: authentication, the employee-facing mobile app described in the business case, and a persistent (non-H2) database for production use.
