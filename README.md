# **Software Engineer**

---

## Projects

### [ledger-core](https://github.com/erkutoguz/ledger-core)
`Java 21` `Spring Boot` `PostgreSQL` `Flyway` `Testcontainers` `Docker Compose` `GitHub Actions`

Double-entry ledger service built with Java, Spring Boot, and PostgreSQL guaranteeing atomicity, deadlock-free concurrency, and balance integrity.

- Append-only accounting model with immutable `JournalEntry` and `Posting` records enforcing `SUM(DEBIT) == SUM(CREDIT)`.
- Atomic `deposit`, `withdraw`, `transfer`, and admin-only `reverse` operations with deterministic pessimistic locking (`ORDER BY id ASC FOR UPDATE`) to prevent deadlocks.
- Scalar repository queries for ownership and clearing account lookups to prevent Hibernate L1 cache stale reads under concurrent transactions.
- Database-level double-reversal protection, keyset (cursor-based) pagination for account statements, and balance reconciliation queries.
- Integration and concurrency tests with Testcontainers, Flyway migrations, Docker Compose setup, and GitHub Actions CI.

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
- **Testing & Tools:** JUnit, Testcontainers, GitHub Actions, Git, Linux
- **Logging:** SLF4J (MDC)
