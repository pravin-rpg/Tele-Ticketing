# Tele-Ticketing Backend

A Spring Boot REST API for a multi-role telecom support ticketing system, featuring JWT-based authentication, role-gated endpoints, SLA tracking, and Google Gemini AI integration for automated triage and a customer chat assistant.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Spring Boot 3.5.7 (Java 17) |
| ORM | Spring Data JPA + Hibernate |
| Database | MySQL |
| Security | Spring Security + JWT (jjwt 0.11.5) |
| AI | LangChain4j 0.36.1 + Google Gemini (`gemini-flash-latest`) |
| API Docs | SpringDoc OpenAPI / Swagger UI 2.8.8 |
| Build | Maven |
| Utilities | Lombok, dotenv-java |
| Test DB | H2 (in-memory, test scope) |

---

## Prerequisites

- Java 17+
- Maven 3.8+
- MySQL 8+
- A Google Gemini API key

---

## Getting Started

### 1. Clone the repository

```bash
git clone <repo-url>
cd tele-ticketing-backend
```

### 2. Configure application properties

Copy the example config and fill in your values:

```bash
cp src/main/resources/application.properties.example src/main/resources/application.properties
```

Edit `application.properties`:

```properties
server.port=3000

# MySQL
spring.datasource.url=jdbc:mysql://<host>:<port>/<database_name>?createDatabaseIfNotExist=true&sslMode=REQUIRED
spring.datasource.username=<username>
spring.datasource.password=<password>
spring.jpa.hibernate.ddl-auto=update
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect

# JWT
jwtSecret=<your_jwt_secret>
jwtExpirationMs=86400000

# Google Gemini AI
google.api.key=<your_gemini_api_key>

# Logging
logging.file.name=app.log
logging.level.com.capstone.tele_ticketing_backend_1=INFO
```

### 3. Build and run

```bash
./mvnw clean package -DskipTests
java -jar target/tele-ticketing-backend-1-0.0.1-SNAPSHOT.jar
```

Or run directly with Maven:

```bash
./mvnw spring-boot:run
```

The server starts on `http://localhost:3000`.

### 4. API Documentation

Swagger UI is available at:

```
http://localhost:3000/swagger-ui/index.html
```

---

## Docker

Build and run with Docker:

```bash
docker build -t tele-ticketing-backend .
docker run -p 8080:8080 \
  -e SPRING_DATASOURCE_URL=jdbc:mysql://<host>/<db> \
  -e SPRING_DATASOURCE_USERNAME=<user> \
  -e SPRING_DATASOURCE_PASSWORD=<pass> \
  -e JWTSECRET=<secret> \
  -e GOOGLE_API_KEY=<key> \
  tele-ticketing-backend
```

The Dockerfile uses a two-stage build: Maven builds the JAR in stage 1, and a slim JDK image runs it in stage 2.

---

## Project Structure

```
src/main/java/com/capstone/tele_ticketing_backend_1/
├── ai/                  # LangChain4j AI services (ChatAssistant, TriageAssistant, TicketingTools)
├── config/              # Spring configuration (AiConfig, SecurityConfig, etc.)
├── controller/          # 16 REST controllers
├── dto/                 # 32 Data Transfer Objects
├── entities/            # 14 JPA entities and enums
├── exceptions/          # Custom exception classes
├── projections/         # JPA interface projections
├── repo/                # Spring Data JPA repositories
├── security/            # JWT filter, UserDetailsService, token utilities
└── service/             # 15 service interfaces + implementations
```

---

## Roles

The system has 11 roles, each with access to specific endpoints:

| Role | Description |
|---|---|
| `ROLE_CUSTOMER` | Raises tickets, submits feedback, uses AI chat |
| `ROLE_AGENT` | Creates tickets on behalf of customers |
| `ROLE_TRIAGE_OFFICER` | Reviews and classifies pending tickets |
| `ROLE_L1_ENGINEER` | Resolves basic/connectivity issues |
| `ROLE_NOC_ENGINEER` | Handles backend network and server issues |
| `ROLE_FIELD_ENGINEER` | Handles issues requiring physical site visits |
| `ROLE_TEAM_LEAD` | Monitors active tickets, SLA risks, manages team |
| `ROLE_MANAGER` | Views all tickets with advanced filtering |
| `ROLE_CXO` | Accesses executive reports |
| `ROLE_NOC_ADMIN` | Views geographic heat map of issues |
| `ROLE_ADMIN` | Approves user registrations, manages roles |

---

## Ticket Lifecycle

```
CREATED → AI_TRIAGED → NEEDS_TRIAGING → ASSIGNED → IN_PROGRESS → FIXED → RESOLVED
                                                                        ↘ REOPENED
```

---

## API Endpoints

### Authentication — `/api/v1/auth`

| Method | Path | Description |
|---|---|---|
| POST | `/signin` | Login, returns JWT |
| POST | `/signup` | Customer self-registration |
| POST | `/internal-signup` | Internal staff signup (pending admin approval) |

### Admin — `/api/v1/admin` *(ADMIN)*

| Method | Path | Description |
|---|---|---|
| GET | `/signup-requests` | List pending signup requests |
| POST | `/signup-requests/{id}/approve` | Approve with final role |
| DELETE | `/signup-requests/{id}/reject` | Reject request |
| PATCH | `/users/{id}/role` | Change a user's role |
| GET | `/users` | List all internal users |

### Customer — `/api/v1/customer` *(CUSTOMER)*

| Method | Path | Description |
|---|---|---|
| POST | `/tickets` | Create a ticket |
| GET | `/tickets/active` | Get active tickets |
| GET | `/tickets/feedback-pending` | Tickets awaiting feedback |
| POST | `/tickets/{id}/feedback` | Submit feedback |
| GET | `/notifications` | Get notifications |
| GET | `/dashboard/stats` | Dashboard statistics |
| GET | `/dashboard/recent-activities` | Recent ticket activity |

### Agent — `/api/v1/agent` *(AGENT)*

| Method | Path | Description |
|---|---|---|
| POST | `/tickets` | Create ticket on behalf of customer |
| GET | `/tickets/created-by-me` | Tickets created by this agent |
| GET | `/tickets/active` | Agent's active tickets |
| GET | `/tickets/feedback-pending` | Tickets needing feedback |
| POST | `/tickets/{id}/feedback` | Add feedback |
| GET | `/notifications` | Agent notifications |
| GET | `/dashboard/stats` | Agent dashboard stats |
| GET | `/dashboard/recent-activities` | Recent activities |

### Triage Officer — `/api/v1/triage` *(TRIAGE_OFFICER)*

| Method | Path | Description |
|---|---|---|
| GET | `/tickets/pending` | Pending tickets to triage |
| PATCH | `/tickets/{id}` | Triage a ticket (set priority, severity, assign) |
| GET | `/tickets/ai-suggestions` | AI-generated triage suggestions |
| GET | `/notifications` | Notifications |

### Engineer — `/api/v1/engineer` *(L1_ENGINEER, NOC_ENGINEER, FIELD_ENGINEER)*

| Method | Path | Description |
|---|---|---|
| GET | `/tickets/assigned` | Assigned tickets |
| PATCH | `/tickets/{id}` | Update ticket status/progress |

### Team Lead — `/api/v1/team-lead` *(TEAM_LEAD)*

| Method | Path | Description |
|---|---|---|
| GET | `/tickets/active` | Active team tickets |
| GET | `/tickets/sla-risk` | SLA at-risk tickets |
| GET | `/team` | Team details |
| PATCH | `/team/members` | Update team members |
| PATCH | `/tickets/{id}/reassign` | Reassign ticket |
| GET | `/team/members` | List team members |

### Manager — `/api/v1/manager` *(MANAGER)*

| Method | Path | Description |
|---|---|---|
| GET | `/tickets` | All tickets (filterable by status, teamId, city, slaAtRisk, slaBreached) |
| GET | `/teams` | All teams summary |

### Reports — `/api/v1/reports` *(CXO)*

| Method | Path | Description |
|---|---|---|
| GET | `/ticket-volume` | Time-series ticket volume |
| GET | `/resolution-time` | Average resolution time |
| GET | `/satisfaction-scores` | Customer satisfaction scores |

### AI Chat — `/api/v1/ai/chat`

| Method | Path | Description |
|---|---|---|
| POST | `/message` | Send message to AI assistant |
| DELETE | `/clear/{chatId}` | Clear chat session history |

### Tickets — `/api/v1/tickets`

| Method | Path | Description |
|---|---|---|
| GET | `/{id}` | Get ticket detail by ID |

### Activity Log — `/api/v1/tickets/{ticketId}/logs`

| Method | Path | Description |
|---|---|---|
| GET | `/` | Get audit log for a ticket |

### Users — `/api/v1/users`

| Method | Path | Description |
|---|---|---|
| GET | `/engineers` | Assignable engineers *(TRIAGE_OFFICER)* |
| GET | `/customers` | All customers *(AGENT)* |
| GET | `/unassigned-engineers` | Engineers not in a team *(TEAM_LEAD)* |
| GET | `/cities` | Customer cities for filtering *(MANAGER)* |

---

## AI Integration

### Chat Assistant
- Stateful per-user chat with a 20-message memory window
- Uses `TicketingTools` to query live ticket data from the database
- Restricted to ticketing-related topics

### Triage Assistant
- Stateless, structured-output AI
- Analyzes ticket title, description, and category
- Returns a `TriageSuggestion` with `Priority`, `Severity`, and `SuggestedRole`
- Suggested roles: `ROLE_L1_ENGINEER`, `ROLE_NOC_ENGINEER`, `ROLE_FIELD_ENGINEER`

Both assistants use `gemini-flash-latest` via LangChain4j's Google AI Gemini integration.

---

## Key Features

- **JWT authentication** — Stateless token-based auth with role claims in the `authorities` field
- **AI-powered triage** — Gemini AI auto-classifies new tickets before human review
- **SLA tracking** — Tickets carry SLA deadlines; team leads can monitor at-risk tickets
- **Geocoding** — Customer addresses are geocoded on signup (lat/lng stored for heat map)
- **Admin approval workflow** — Internal staff submit signup requests; admin assigns final roles
- **Activity audit log** — Every ticket state change is logged
- **Feedback system** — Customers and agents submit satisfaction feedback on resolved tickets
- **Swagger UI** — Full interactive API documentation at `/swagger-ui/index.html`
