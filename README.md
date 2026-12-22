# Erkut Oğuz

**Software Engineer**

---

## Project

### [webhook-relay](https://github.com/erkutoguz/webhook-relay)
`Java 21` `Spring Boot` `PostgreSQL` `Flyway` `Docker Compose` `GitHub Actions`

Transactional inbox/outbox service for reliable webhook ingestion and delivery backed by PostgreSQL.

- Atomic persistence with Flyway migrations and concurrent worker polling via `FOR UPDATE SKIP LOCKED`.
- Generic HMAC-SHA256 / SHA-512 signature verification over raw request bodies (hex, Base64, Base64URL, prefix validation).
- Exponential backoff with jitter and dead-letter replay endpoints protected by `X-Admin-Api-Key`.
- Structured logging with SLF4J MDC, environment-driven Docker Compose setup, and GitHub Actions CI.
- 37 automated tests.

---

## Tech Stack

- **Languages:** Java, SQL
- **Backend:** Spring Boot, Spring Data JPA / Hibernate, REST, Maven
- **Data & Infrastructure:** PostgreSQL, Flyway, Docker, Docker Compose
- **Testing & Tools:** JUnit, GitHub Actions, Git, Linux
- **Logging:** SLF4J (MDC)
