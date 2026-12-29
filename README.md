# Vartalaap Banking Portal

A Spring Boot web application and business intelligence system for digitizing, processing, and auditing central government social security scheme applications (APY, PMJJBY, PMSBY, KVP, and PMMY) across bank branches.

[![Java](https://img.shields.io/badge/Java-17%20%7C%2021-blue.svg)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2.3-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![Build & Test](https://img.shields.io/badge/Tests-4%20Passing-success.svg)](#testing-and-quality)
[![License](https://img.shields.io/badge/License-MIT-lightgrey.svg)](#license)

---

## Overview

Public-sector and commercial bank branches process heavy volumes of statutory social security applications using fragmented paper forms and manual registers. This introduces data entry errors, document loss, lack of audit trails, and reporting delays for regional management.

Vartalaap digitizes this lifecycle through an auditable Maker-Checker workflow. Branch staff (Makers) ingest applications and upload KYC documents; authorized approvers (Checkers) inspect documents in-browser, validate details, and record approval or rejection decisions with mandatory remarks. A dedicated Manager portal provides real-time cross-branch performance rankings, scheme volume analytics, and consolidated report exports (Excel and CSV).

An accompanying offline analytics engine (Python, SQL window functions, Tableau Public) processes synthetic application datasets to extract branch quality indicators, identify turnaround bottlenecks, and detect operational anomalies.

> **Data Notice:** All analytics records are synthetic, generated with deliberate data-quality defects and operational patterns (such as missing-document spikes and approver backlogs) to benchmark the data pipeline. See [`analytics/docs/planted_patterns.md`](analytics/docs/planted_patterns.md).

---

## Interactive Analytics Dashboards

The application dataset is cleaned and visualized across three Tableau Public dashboards:

| Dashboard | Focus Area |
| :--- | :--- |
| [Executive Overview](https://public.tableau.com/views/Vartalaap_Banking_Application_Analytics/ExecutiveOverview?:language=en-US&publish=yes&:display_count=n&:origin=viz_share_link) | Network application volume, approval rates, monthly trends, and scheme distribution |
| [Branch Drill-down](https://public.tableau.com/views/Vartalaap_Banking_Application_Analytics/BranchDrill-down?:language=en-US&publish=yes&:display_count=n&:origin=viz_share_link) | Individual branch performance, ranking scorecards, rejection reasons, and missing-document impact |
| [Operations](https://public.tableau.com/views/Vartalaap_Banking_Application_Analytics/Operations?:language=en-US&publish=yes&:display_count=n&:origin=viz_share_link) | Checker turnaround times, pending application aging buckets, and stale-pending workload |

### Visual Previews

[![Executive Overview](Executive%20Overview-2.png)](https://public.tableau.com/views/Vartalaap_Banking_Application_Analytics/ExecutiveOverview?:language=en-US&publish=yes&:display_count=n&:origin=viz_share_link)
*Executive Overview — network-wide application volume, approval trends, and branch performance.*

[![Branch Drill-down](Branch%20Drill-down-2.png)](https://public.tableau.com/views/Vartalaap_Banking_Application_Analytics/BranchDrill-down?:language=en-US&publish=yes&:display_count=n&:origin=viz_share_link)
*Branch Drill-down — branch rankings, rejection root causes, and KYC document defect analysis.*

[![Operations](Operations-2.png)](https://public.tableau.com/views/Vartalaap_Banking_Application_Analytics/Operations?:language=en-US&publish=yes&:display_count=n&:origin=viz_share_link)
*Operations — approver decision velocity and stale-pending backlog tracking.*

---

## Features

### At-a-Glance

| Feature | Description | Status | Key Components |
| :--- | :--- | :--- | :--- |
| **Maker-Checker Workflow** | Two-tier approval process (Pending to Approved/Rejected) with mandatory remarks | Implemented | [`AuthController.java`](src/main/java/com/example/demo/controller/AuthController.java) |
| **Dynamic Form Engine** | Runtime custom field configuration per branch without database schema migration | Implemented | [`FormConfig.java`](src/main/java/com/example/demo/model/FormConfig.java), [`AdminController.java`](src/main/java/com/example/demo/controller/AdminController.java) |
| **Document Upload Pipeline** | KYC document storage with UUID prefixing and browser-based preview | Implemented | [`AuthController.java`](src/main/java/com/example/demo/controller/AuthController.java) |
| **Role-Based Access Control** | Dedicated dashboards and endpoints for `ADMIN`, `USER` (Maker), `APPROVER` (Checker), and `MANAGER` | Implemented | [`SecurityConfig.java`](src/main/java/com/example/demo/config/SecurityConfig.java) |
| **Manager Analytics** | Real-time branch ranking and scheme metrics powered by a single native SQL `GROUP BY` query | Implemented | [`AnalyticsService.java`](src/main/java/com/example/demo/service/AnalyticsService.java), [`ManagerController.java`](src/main/java/com/example/demo/controller/ManagerController.java) |
| **Data Export** | Multi-scheme consolidated report generation in both Excel (`.xlsx`) and CSV formats | Implemented | [`ExportService.java`](src/main/java/com/example/demo/service/ExportService.java) |
| **Email & System Outbox** | Asynchronous email dispatching with database outbox logging (`SystemNotification`) | Implemented | [`EmailService.java`](src/main/java/com/example/demo/service/EmailService.java) |
| **Password Reset via OTP** | 6-digit OTP generation with 5-minute memory expiry delivered via email | Implemented | [`PasswordResetController.java`](src/main/java/com/example/demo/controller/PasswordResetController.java), [`OtpService.java`](src/main/java/com/example/demo/service/OtpService.java) |
| **Self-Service Registration** | Dedicated signup portal for onboarding new bank branch administrative accounts | Implemented | [`AuthController.java`](src/main/java/com/example/demo/controller/AuthController.java#L114) |
| **Cloud Keep-Alive Service** | Scheduled background HTTP health self-ping to prevent cloud free-tier dyno sleep | Implemented | [`KeepAliveService.java`](src/main/java/com/example/demo/service/KeepAliveService.java) |
| **Offline Analytics Pipeline** | Python and SQL data cleaning, audit logging, anomaly detection, and Tableau export | Implemented | [`analytics/`](analytics/) |
| **SMS / UIDAI Verification** | Direct SMS gateway dispatching and UIDAI Aadhaar biometric verification | Planned | Backlog |

---

### Detailed Capabilities

#### 1. Maker-Checker Application Lifecycle
Applications for APY, PMJJBY, PMSBY, KVP, and PMMY enter the system with a default `Pending` status. Makers submit core applicant data along with mandatory KYC attachments (Aadhaar cards, PAN cards, passbook copies). Checkers access a dedicated queue, inspect the uploaded documents in-browser, and submit either an approval or rejection alongside auditable remarks.

#### 2. Dynamic Form Engine (Zero-Downtime Form Customization)
Statutory government schemes frequently update documentation requirements. Rather than running database migrations (`ALTER TABLE`) and redeploying the application, Vartalaap uses a hybrid approach:
- Static core fields (name, age, Aadhaar number, bank account) map to fixed entity columns.
- Custom branch-level or scheme-specific fields are defined in the `FormConfig` table by Administrators.
- A client-side interceptor serializes dynamic inputs into a structured JSON string stored in the entity's `additional_data` column.
- The Checker interface deserializes `additional_data` back into key-value pairs during review.

#### 3. Manager Performance & Export Engine
Branch performance metrics are aggregated directly in the database using native SQL `GROUP BY` operations, returning counts for all five schemes in a single database round-trip without materializing entities into memory. Managers can filter applications by scheme and branch, exporting filtered datasets to Excel (`.xlsx` via Apache POI) or CSV.

#### 4. Outbox-Audited Communications
When users are created or passwords are reset, credentials and OTPs are dispatched asynchronously via `EmailService`. Regardless of whether external SMTP is reachable, all outgoing communications are recorded in the `SystemNotification` table, providing an auditable outbox visible in the Admin Dashboard.

---

## Architecture and Diagrams

### Maker-Checker Approval Workflow (Lucidchart)

![Vartalaap Banking Maker-Checker Approval Workflow](docs/diagrams/vartalaap_approval_workflow_lucidchart.jpg)

### System Architecture

The application is built on a layered architecture utilizing Spring Boot, Spring Security, Spring Data JPA, and Thymeleaf.

```mermaid
graph TD
    subgraph ClientTier["Client Tier"]
        UI["Browser Client (Thymeleaf / HTML5 / CSS / Vanilla JS)"]
    end

    subgraph SecurityLayer["Security Layer"]
        SF["Spring Security Filter Chain"]
        Auth["BCrypt Password Encoder & Role-Based Access Control"]
    end

    subgraph WebControllerLayer["Web Controller Layer"]
        AC["AuthController (Forms, Dashboards & Auth)"]
        ADC["AdminController (Field Config & User Management)"]
        MC["ManagerController (Branch KPIs & Report Exports)"]
        PRC["PasswordResetController (OTP Verification)"]
        HC["HealthController (Liveness Check)"]
    end

    subgraph BusinessServiceLayer["Business Service Layer"]
        UserService["UserService"]
        SchemeServices["Scheme Services (APY, PMJJBY, PMSBY, KVP, PMMY)"]
        AnalyticsService["AnalyticsService (Native SQL Aggregation)"]
        ExportService["ExportService (Apache POI Excel & CSV)"]
        EmailService["EmailService (Async SMTP & Outbox Logger)"]
        OtpService["OtpService (In-Memory 5-Min TTL)"]
        KeepAliveService["KeepAliveService (Scheduled Ping)"]
    end

    subgraph PersistenceLayer["Data & Persistence Layer"]
        JPA["Spring Data JPA Repositories"]
        DB[("Database (H2 Local / PostgreSQL Production)")]
        FS[("Local Filesystem (uploads/)")]
        Outbox[("SystemNotification Table")]
    end

    UI -->|HTTP Requests| SF
    SF --> Auth
    Auth --> WebControllerLayer

    AC --> UserService & SchemeServices
    ADC --> UserService & EmailService
    MC --> AnalyticsService & ExportService
    PRC --> OtpService & EmailService
    KeepAliveService -.->|Scheduled Ping| HC

    SchemeServices & UserService & AnalyticsService --> JPA
    EmailService --> JPA
    JPA --> DB
    JPA --> Outbox
    AC -->|Write KYC Documents| FS
```

*Figure 1: High-level architectural tiers, request filtering, controller responsibilities, and storage layer.*

---

### Application Status Flow

Applications follow a strict, unidirectional status flow:

```mermaid
stateDiagram-v2
    [*] --> PENDING: Maker submits scheme form with KYC uploads
    PENDING --> APPROVED: Checker validates documents and enters approval remarks
    PENDING --> REJECTED: Checker rejects application with mandatory justification remarks
    APPROVED --> [*]
    REJECTED --> [*]
```

*Figure 2: State transition lifecycle for statutory banking scheme applications.*

---

### Maker-Checker Interaction Flow

The interaction between the Maker, Checker, web controllers, filesystem, and database:

```mermaid
sequenceDiagram
    autonumber
    actor Maker as Branch Maker
    actor Checker as Branch Checker
    participant Browser as Browser Client
    participant AuthCtrl as AuthController
    participant FileSys as Local Storage (uploads/)
    participant SchemeRepo as JPA Repository
    participant DB as Database

    Note over Maker,DB: Application Submission Phase
    Maker->>Browser: Fill scheme form & attach KYC files (Aadhaar / PAN)
    Browser->>AuthCtrl: POST /submit[Scheme] (Multipart form data)
    AuthCtrl->>FileSys: Persist binary files with UUID-prefixed filenames
    AuthCtrl->>SchemeRepo: save(entity) with status "Pending" and document paths
    SchemeRepo->>DB: INSERT INTO [scheme_table]
    AuthCtrl-->>Browser: Redirect to /dashboard with submission confirmation

    Note over Checker,DB: Application Review Phase
    Checker->>Browser: Open /approver_dashboard
    Browser->>AuthCtrl: GET /approver_dashboard
    AuthCtrl->>SchemeRepo: Query pending applications
    SchemeRepo->>DB: SELECT * FROM [scheme_table] WHERE status = 'Pending'
    AuthCtrl-->>Browser: Render pending queue with in-browser document previews
    Checker->>Browser: Verify attached files and enter decision remark
    Browser->>AuthCtrl: POST /updateStatus (id, status="Approved"|"Rejected", remark)
    AuthCtrl->>SchemeRepo: updateStatusAndRemark(id, status, remark)
    SchemeRepo->>DB: UPDATE [scheme_table] SET status = ?, remark = ?
    AuthCtrl-->>Browser: Return updated review dashboard
```

*Figure 3: Sequence of steps from form ingest and file storage to approver validation.*

---

### Password Reset Flow with Outbox Logging

The sequence for secure self-service password recovery using in-memory OTP verification:

```mermaid
sequenceDiagram
    autonumber
    actor User as Portal User
    participant Browser as Browser Client
    participant ResetCtrl as PasswordResetController
    participant OtpSvc as OtpService
    participant MailSvc as EmailService
    participant OutboxRepo as SystemNotificationRepository
    participant MailServer as SMTP Server (Gmail)

    User->>Browser: Submit registered email at /forgot-password
    Browser->>ResetCtrl: POST /forgot-password
    ResetCtrl->>OtpSvc: generateOtp(email)
    OtpSvc-->>ResetCtrl: Return 6-digit OTP (stored with 5-min timestamp)
    ResetCtrl->>MailSvc: sendOtp(email, otp)
    MailSvc->>OutboxRepo: INSERT notification (status = "PENDING")
    MailSvc->>MailServer: Asynchronously dispatch email
    MailServer-->>MailSvc: SMTP acknowledgement
    MailSvc->>OutboxRepo: UPDATE notification (status = "SENT")
    ResetCtrl-->>Browser: Redirect to /verify-otp
    User->>Browser: Enter 6-digit OTP
    Browser->>ResetCtrl: POST /verify-otp (email, otp)
    ResetCtrl->>OtpSvc: validateOtp(email, otp)
    OtpSvc-->>ResetCtrl: Token valid and within TTL
    ResetCtrl-->>Browser: Redirect to /reset-password
    User->>Browser: Enter new password
    Browser->>ResetCtrl: POST /reset-password (new password)
    ResetCtrl-->>Browser: Redirect to /login with success notice
```

*Figure 4: Sequence diagram for OTP generation, delivery, outbox recording, and password updates.*

---

## Tech Stack

| Layer | Choice | Rationale |
| :--- | :--- | :--- |
| **Language** | Java 17 / 21 LTS | Strong typing, enterprise concurrency, and long-term ecosystem stability |
| **Framework** | Spring Boot 3.2.3 | Production-ready conventions, embedded Tomcat container, and unified dependency management |
| **Security** | Spring Security 6 | BCrypt password hashing, session management, and granular URL/role authorization |
| **Persistence** | Spring Data JPA / Hibernate 6.4.4 | Object-relational mapping, transactional integrity, and custom DTO native queries |
| **Primary Database** | H2 Database Engine | Zero-dependency file-based storage (`data/demo`) for rapid local development and in-memory test isolation |
| **Production Database** | PostgreSQL 16 | ACID compliance, concurrent connection pooling, and multi-node cloud hosting support |
| **Template Engine** | Thymeleaf | Server-side HTML rendering without client-side hydration lag or Node.js runtime overhead |
| **Reporting** | Apache POI 5.2.5 | Native generation of styled Excel (`.xlsx`) spreadsheets from memory buffers |
| **Mailing** | Spring Boot Mail (`JavaMailSender`) | Standardized JavaMail API with asynchronous background execution (`@Async`) |
| **Analytics Engine** | Python 3, Pandas, SQL | Tabular data profiling, multi-step cleaning, z-score anomaly detection, and summary exports |
| **Visualization** | Tableau Public | Rich interactive business intelligence dashboards published for stakeholder review |
| **Containerization** | Docker | Multi-stage container builds producing a slim Eclipse Temurin 17 JRE image (~250MB) |

---

## Getting Started

### Prerequisites

- **Java Development Kit (JDK):** Version 17 or higher (tested on OpenJDK 21 LTS)
- **Apache Maven:** Version 3.8+ (or use the embedded Maven wrapper)
- **Python:** Version 3.9+ (required only for running the standalone analytics pipeline)
- **Git:** Version 2.20+

---

### Configuration (Environment Variables)

All core application settings can be configured via environment variables. If omitted, default values suitable for local development will be used:

| Variable | Required? | Nature | Purpose | Default Value |
| :--- | :---: | :---: | :--- | :--- |
| `DB_URL` | No | Public | JDBC connection URL | `jdbc:h2:file:./data/demo` |
| `DB_USERNAME` | No | Public | Database user | `sa` |
| `DB_PASSWORD` | No | Secret | Database password | *(empty)* |
| `DB_DRIVER` | No | Public | Database driver class | `org.h2.Driver` |
| `DB_DIALECT` | No | Public | Hibernate SQL dialect | `org.hibernate.dialect.H2Dialect` |
| `PORT` | No | Public | HTTP port for the web server | `8080` |
| `H2_CONSOLE_ENABLED` | No | Public | Enables `/h2-console` web interface | `false` |
| `THYMELEAF_LOG_LEVEL` | No | Public | Log level for template parsing | `INFO` |
| `SPRING_MAIL_PASSWORD` | No | Secret | SMTP App Password for outgoing email | *(empty)* |
| `APP_URL` | No | Public | Fully qualified URL for self-ping keep-alive | *(empty, self-ping disabled)* |

> **Security Note:** Never commit production passwords or API tokens into `application.properties`. Always pass secrets into the runtime container via environment variables or secret managers.

---

### Local Installation and Run

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Kansal26/Vartalaap_Banking.git
   cd "Vartalaap Banking"
   ```

2. **Build and compile the application:**
   ```bash
   mvn clean install
   ```

3. **Start the application:**
   ```bash
   mvn spring-boot:run
   ```

4. **Verify running status:**
   - Access the landing page: [http://localhost:8080](http://localhost:8080)
   - Verify server health: [http://localhost:8080/api/health](http://localhost:8080/api/health) (returns `OK`)

---

### Pre-Seeded Local Accounts

The application automatically seeds test users on initialization (via [`DemoApplication.java`](src/main/java/com/example/demo/DemoApplication.java) and [`UserDataSeeder.java`](src/main/java/com/example/demo/dataseed/UserDataSeeder.java)):

| Login ID | Password | Role | Assigned Branch | Primary Access Portal |
| :--- | :--- | :--- | :--- | :--- |
| `admin` | `admin123` | `ADMIN` | Corporate Center | `/admin` (System Administration) |
| `0000` | `admin123` | `ADMIN` | Corporate Center | `/admin` (System Administration) |
| `maker01` | `maker123` | `USER` (Maker) | Meerut City | `/dashboard` (Application Ingestion) |
| `1001` | `branch123` | `USER` (Maker) | Meerut City | `/dashboard` (Application Ingestion) |
| `1002` | `branch123` | `USER` (Maker) | Meerut Cantt | `/dashboard` (Application Ingestion) |
| `1003` | `branch123` | `USER` (Maker) | Manzol | `/dashboard` (Application Ingestion) |
| `approver01` | `approver123` | `APPROVER` (Checker) | Head Office | `/approver_dashboard` (Document Verification) |
| `2001` | `admin123` | `APPROVER` (Checker) | Head Office | `/approver_dashboard` (Document Verification) |
| `3001` | `manager123` | `MANAGER` | Mumbai Region | `/manager_dashboard` (Regional Performance KPIs) |

---

### Running with PostgreSQL (Docker Compose)

To spin up a local PostgreSQL instance instead of the default H2 file database:

1. **Start the database container:**
   ```bash
   docker compose up -d postgres
   ```

2. **Run the application pointing to PostgreSQL:**
   ```bash
   export DB_URL=jdbc:postgresql://localhost:5432/bankdb
   export DB_USERNAME=root
   export DB_PASSWORD=password
   export DB_DRIVER=org.postgresql.Driver
   export DB_DIALECT=org.hibernate.dialect.PostgreSQLDialect

   mvn spring-boot:run
   ```

---

### Executing the Analytics Pipeline

To reproduce the data profiling, cleaning audit, SQL window functions, and Tableau export tables:

```bash
cd analytics

# Set up virtual environment and dependencies
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# 1. Generate seeded synthetic dataset (seed 42)
python generate_data.py

# 2. (Optional) Rebuild the Jupyter notebook from modular cell sources
python build_notebook.py

# 3. Execute the full analysis pipeline in-place
jupyter nbconvert --to notebook --execute --inplace notebooks/01_cleaning_and_analysis.ipynb
```

Cleaned data outputs will be saved to `analytics/data/clean/` for direct consumption by Tableau Public or BI tools.

---

## Project Structure

```
Vartalaap Banking/
├── analytics/                      # Standalone data analytics and BI pipeline
│   ├── generate_data.py            # Seeded synthetic dataset generator (seed 42)
│   ├── build_notebook.py           # Compiles modular notebook from Python cells
│   ├── requirements.txt            # Python dependencies (pandas, numpy, jupyter)
│   ├── data/
│   │   ├── raw/                    # Generated uncleaned application records
│   │   ├── ground_truth/           # Planted pattern answers used for audit recall
│   │   └── clean/                  # Cleaned fact tables and summary exports
│   ├── notebooks/
│   │   └── 01_cleaning_and_analysis.ipynb
│   ├── sql/
│   │   └── analysis_queries.sql    # Analytical SQL queries (window functions, scorecards)
│   ├── charts/                     # Rendered analytical charts
│   └── docs/
│       ├── data_dictionary.md      # Field definitions and proposed schema revisions
│       └── planted_patterns.md     # Documented ground-truth pattern registry
├── docs/
│   └── BENCHMARKS.md               # Detailed query optimization benchmark report
├── src/
│   ├── main/
│   │   ├── java/com/example/demo/
│   │   │   ├── config/             # Spring Security, MVC, and async configuration
│   │   │   ├── controller/         # Auth, Admin, Manager, Reset, and Health controllers
│   │   │   ├── dataseed/           # Initial user seeding and benchmark data generators
│   │   │   ├── dto/                # Data Transfer Objects (BranchPerformance, ExportDTO)
│   │   │   ├── model/              # JPA Entities (User, FormConfig, Scheme forms, Outbox)
│   │   │   ├── repository/         # Spring Data JPA repositories with native queries
│   │   │   └── service/            # Business logic (Schemes, Analytics, Export, Email)
│   │   └── resources/
│   │       ├── application.properties # Core runtime application configuration
│   │       ├── static/             # Client-side CSS and JavaScript assets
│   │       └── templates/          # Thymeleaf views (Maker, Checker, Admin, Manager)
│   └── test/
│       └── java/com/example/demo/
│           ├── AnalyticsParityTest.java    # Regression test asserting SQL == Java parity
│           └── AnalyticsBenchmarkTest.java # Performance benchmark harness
├── Dockerfile                      # Multi-stage container definition
├── docker-compose.yml              # Local PostgreSQL 16 container definition
├── render.yaml                     # Render cloud infrastructure-as-code specification
└── pom.xml                         # Maven build manifest and dependencies
```

---

## Testing and Quality

### Test Suite Execution

The application includes an automated test harness designed to safeguard query optimizations and business logic:

```bash
mvn test
```

#### Real Verified Execution Output
```
[INFO] Running com.example.demo.AnalyticsParityTest
...
2026-10-16T20:14:06.972+05:30  INFO 92221 --- [main] c.e.d.AnalyticsParityTest: Started AnalyticsParityTest in 2.35 seconds
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 3.727 s -- in com.example.demo.AnalyticsParityTest
[INFO] 
[INFO] Results:
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0
[INFO] 
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
```

- **Functional Parity Guarantee:** `AnalyticsParityTest` runs against an in-memory database (`jdbc:h2:mem:testdb`) and asserts that the single SQL `GROUP BY` query returns identical counts, approval figures, and scheme volumes compared to the legacy in-memory Java aggregation algorithm.

---

### Query Performance Benchmarking

The branch ranking query (`AnalyticsService.getBranchRankings()`) was refactored to eliminate a severe entity hydration bottleneck.

- **Legacy Algorithm:** Executed 6 separate JPA queries, materializing 50,050 full entity objects into the JVM heap and performing loop-based grouping in Java.
- **Optimized Algorithm:** Executes a single native SQL `UNION ALL` + `GROUP BY` query, projecting aggregates directly into a `BranchPerformanceDTO` interface.

```bash
# Run benchmarks explicitly under the benchmark profile
mvn test -Dgroups=benchmark -Dsurefire.excludedGroups="" -Dspring.profiles.active=benchmark
```

| Metric | Legacy (Java Aggregation) | Optimized (SQL `GROUP BY`) | Improvement |
| :--- | :--- | :--- | :--- |
| **Median Execution Time** | 54.01 ms | 0.92 ms | **~59x faster** |
| **Hibernate Queries / Req** | 6 queries | 1 query | **83% query reduction** |
| **JPA Entities Materialized** | 50,050 entities | 0 entities | **100% heap allocation eliminated** |

*Hardware context: Apple M2, macOS, H2 in-memory mode, 50,000 synthetic rows across 5 scheme tables. Complete methodology and 3-run variance logs: [`docs/BENCHMARKS.md`](docs/BENCHMARKS.md).*

---

## Key Analytics Insights

Analytical evaluation of the synthetic network dataset (excluding records with Branch = "Unknown"):

- **Total Ingested Volume:** 12,019 applications evaluated across five schemes.
- **Network Approval Rate:** 87.4% average across all active branches.
- **Pending Backlog:** 371 applications currently awaiting decision.
- **Stale Backlog:** 290 applications classified as stale pending (unreviewed beyond SLA thresholds).
- **Turnaround Velocity:** Median review turnaround time across the network is 2 days.
- **Approver Outlier:** Approver `2003` exhibits a median turnaround of 5 days and holds the largest unaddressed stale backlog (214 applications).
- **Branch Outliers:**
  - **Manzol Branch** exhibits the highest rejection rate at **29.6%**, directly attributed to a high proportion of missing or incomplete KYC documents.
  - **Gurugram Sector 14** achieved the highest approval rate at **92.1%** with near-zero document defects.

---

## Design Decisions and Trade-offs

### 1. Dynamic Form JSON Column vs. Database Schema Migrations
- **Decision:** Store administrator-configured dynamic form fields inside a serialized JSON string in an `additional_data` column rather than dynamically executing `ALTER TABLE` DDL.
- **Trade-off:**
  - *Pros:* Zero downtime, eliminates risk of failed database locks on live tables, allows instant branch-level custom fields.
  - *Cons:* Cannot create simple SQL B-tree indexes directly on dynamic fields without database-specific JSON operators.

### 2. Filesystem Document Storage vs. Database BLOBs
- **Decision:** Upload KYC documents directly to the local filesystem (`uploads/`) with UUID prefixes and persist only the relative path in the database.
- **Trade-off:**
  - *Pros:* Keeps the database lightweight, speeds up backup/restore cycles, allows web servers to stream files efficiently.
  - *Cons:* Requires shared volume mounts or cloud object storage (e.g. AWS S3) in distributed multi-container deployments.

### 3. Native SQL Grouping vs. In-Memory ORM Aggregation
- **Decision:** Replace entity-level collections in Java with a single native SQL `UNION ALL` query using constructor projections.
- **Trade-off:**
  - *Pros:* 59x speedup, zero JVM heap allocations for 50,000 records, reduced garbage collection pauses.
  - *Cons:* Ties the query syntax to SQL standard semantics rather than abstract HQL/JPQL.

### 4. Database-Backed Outbox vs. Synchronous External Emailing
- **Decision:** Record all outgoing communications in a `SystemNotification` entity table before and after sending via `@Async` mailer.
- **Trade-off:**
  - *Pros:* Complete audit trail of system-generated credentials and OTPs; failures do not block HTTP request threads.
  - *Cons:* Outbox table grows continuously and requires periodic cleanup or archival jobs.

---

## Security and Operational Notes

- **Password Hashing:** Passwords are never stored in plaintext. They are encrypted using BCrypt (`BCryptPasswordEncoder`) with work factor 10.
- **Role-Based Redirection:** Successful authentication routes users via `/role-redirect` based on their Spring Security granted authorities (`ROLE_ADMIN`, `ROLE_USER`, `ROLE_APPROVER`, `ROLE_MANAGER`).
- **CSRF Protection:** Enabled across all form submission endpoints. Temporarily bypassed only for `/h2-console/**` to allow local database debugging frames.
- **OTP Expiration:** One-Time Passwords are kept in an in-memory thread-safe map (`ConcurrentHashMap`) with an enforced 5-minute time-to-live (TTL). Once validated or expired, tokens are purged immediately.
- **Credential Storage:** Production deployments must supply `SPRING_MAIL_PASSWORD`, `DB_PASSWORD`, and database connection strings through environment variables.

---

## Roadmap and Known Limitations

### Next
- [ ] Migrate in-memory OTP storage to Redis to support distributed multi-instance horizontal scaling.
- [ ] Integrate a verified production SMS gateway service (e.g., Twilio or Fast2SMS) for mobile OTP delivery.
- [ ] Implement database-level migrations using Liquibase or Flyway to automate schema versioning across releases.
- [ ] Transition file uploads from local filesystem storage to S3-compatible cloud object storage.

### Later
- [ ] Direct UIDAI Aadhaar XML / Biometric API integration for real-time customer KYC verification.
- [ ] Automated SLA breach notification emails to approvers holding stale-pending applications.
- [ ] Comprehensive end-to-end integration test suite using Testcontainers.

---

## Contributing

1. Fork the repository.
2. Create your feature branch: `git checkout -b feature/new-capability`.
3. Commit your changes: `git commit -m 'Add new capability'`.
4. Ensure all tests pass: `mvn test`.
5. Push to the branch: `git push origin feature/new-capability`.
6. Open a Pull Request detailing the changes and verification steps.

---

## License

This project is licensed under the **MIT License**. See the `LICENSE` file for full terms. *(If your organization uses a different license, please update this section accordingly.)*

---

## Author

**Aditya Kansal**
- GitHub: [@Kansal26](https://github.com/Kansal26)
- Project Repository: [Vartalaap_Banking](https://github.com/Kansal26/Vartalaap_Banking)
