# Tele-Ticketing System

A full-stack telecom support ticketing platform built as a capstone project. It manages the complete lifecycle of customer support tickets — from creation through triage, assignment, resolution, and feedback — across 11 distinct user roles. The system integrates Google Gemini AI for automated ticket triage and a customer-facing chat assistant.

---

## Project Structure

```
Project-Tele-Ticketing/
├── Backend/
│   └── tele-ticketing-backend/     # Spring Boot REST API
└── Frontend/
    └── tele-ticketing-frontend/    # React + Vite SPA
```

---

## Tech Stack

### Backend
| Layer | Technology |
|---|---|
| Framework | Spring Boot 3.5.7 (Java 17) |
| ORM | Spring Data JPA + Hibernate |
| Database | MySQL |
| Security | Spring Security + JWT (jjwt 0.11.5) |
| AI | LangChain4j 0.36.1 + Google Gemini (`gemini-flash-latest`) |
| API Docs | SpringDoc OpenAPI / Swagger UI 2.8.8 |
| Build | Maven (multi-stage Docker build) |
| Utilities | Lombok, dotenv-java |

### Frontend
| Layer | Technology |
|---|---|
| Framework | React 18 + Vite 5 |
| Routing | React Router DOM v6 |
| State | React Context + TanStack Query v5 |
| UI | shadcn/ui (Radix UI) + Tailwind CSS v3 |
| Charts | Recharts |
| Forms | React Hook Form + Zod |
| HTTP | Axios |
| Auth | JWT (localStorage) decoded with jwt-decode |
| Theme | next-themes (dark/light mode) |

---

## Getting Started

### Backend

**Prerequisites:** Java 17+, Maven 3.8+, MySQL 8+, Google Gemini API key

```bash
cd Backend/tele-ticketing-backend

# Copy and configure application properties
cp src/main/resources/application.properties.example src/main/resources/application.properties
# Edit application.properties with your DB credentials, JWT secret, and Gemini API key

# Run
./mvnw spring-boot:run
```

The API starts on `http://localhost:3000`.  
Swagger UI: `http://localhost:3000/swagger-ui/index.html`

See [`Backend/tele-ticketing-backend/README.md`](Backend/tele-ticketing-backend/README.md) for full backend documentation.

### Frontend

**Prerequisites:** Node.js 18+

```bash
cd Frontend/tele-ticketing-frontend
npm install
npm run dev
```

The app starts on `http://localhost:5173` by default.

The frontend connects to the deployed backend at `https://tele-ticketing-backend.onrender.com/api/v1`. To point it at a local backend, update `src/services/api.js`:

```js
baseURL: 'http://localhost:3000/api/v1'
```

---

## User Roles

The system has 11 roles, each with a dedicated UI view and set of API permissions:

| Role | Key Capabilities |
|---|---|
| **Customer** | Raise tickets, track status, submit feedback, use AI chat |
| **Agent** | Create tickets on behalf of customers |
| **Triage Officer** | Review AI suggestions, classify and assign pending tickets |
| **L1 Engineer** | Resolve basic connectivity and account issues |
| **NOC Engineer** | Handle backend network and server issues |
| **Field Engineer** | Handle issues requiring physical site visits |
| **Team Lead** | Monitor active tickets, SLA risks, manage team members |
| **Manager** | View all tickets with advanced filtering |
| **CXO** | Access executive reports (volume, resolution time, satisfaction) |
| **NOC Admin** | View geographic heat map of reported issues |
| **Admin** | Approve user registrations, assign roles, manage users |

---

## Ticket Lifecycle

```
CREATED → AI_TRIAGED → NEEDS_TRIAGING → ASSIGNED → IN_PROGRESS → FIXED → RESOLVED
                                                                        ↘ REOPENED
```

1. **CREATED** — Customer or agent raises a ticket
2. **AI_TRIAGED** — Gemini AI suggests priority, severity, and engineer type
3. **NEEDS_TRIAGING** — Awaiting human triage officer review
4. **ASSIGNED** — Triage officer assigns to an engineer
5. **IN_PROGRESS** — Engineer is actively working on it
6. **FIXED** — Engineer marks the issue as fixed
7. **RESOLVED** — Customer confirms the fix
8. **REOPENED** — Customer indicates the issue persists

---

## Key Features

### AI Integration
- **Automated Triage** — When a ticket is created, Gemini AI analyzes the title, description, and category to suggest a priority (HIGH/MEDIUM/LOW), severity (CRITICAL → TRIVIAL), and the appropriate engineer role
- **AI Chat Assistant** — A floating chat widget available to customers; the assistant has per-session memory and can query live ticket data (active tickets, ticket details) using tool calls

### Multi-Role Workflow
- Role-gated REST endpoints on the backend
- Dynamic sidebar navigation on the frontend — each role sees only the pages relevant to them
- Admin approval workflow for internal staff: staff submit a signup request, admin reviews and assigns the final role

### SLA Tracking
- Tickets carry SLA deadlines calculated at assignment time
- Team leads have a dedicated SLA Risks view for at-risk tickets
- Managers can filter all tickets by `slaAtRisk` or `slaBreached`

### Geocoding & Heat Map
- Customer addresses are geocoded to lat/lng coordinates on signup
- NOC Admin has a heat map view to visualize geographic distribution of reported issues

### Reporting (CXO)
- Ticket volume over time
- Average resolution time
- Customer satisfaction scores

### Audit & Feedback
- Every ticket state change is recorded in an activity log
- Customers and agents can submit satisfaction feedback on resolved tickets

---

## Deployment

The backend is deployed on **Render** (`https://tele-ticketing-backend.onrender.com`).

**Docker (backend):**

```bash
cd Backend/tele-ticketing-backend
docker build -t tele-ticketing-backend .
docker run -p 8080:8080 \
  -e SPRING_DATASOURCE_URL=jdbc:mysql://<host>/<db> \
  -e SPRING_DATASOURCE_USERNAME=<user> \
  -e SPRING_DATASOURCE_PASSWORD=<pass> \
  -e JWTSECRET=<secret> \
  -e GOOGLE_API_KEY=<key> \
  tele-ticketing-backend
```

**Frontend build:**

```bash
cd Frontend/tele-ticketing-frontend
npm run build
# Output in dist/ — deploy to any static host (Vercel, Netlify, etc.)
```

---

## Environment Variables

### Backend (`application.properties`)

| Key | Description |
|---|---|
| `spring.datasource.url` | MySQL JDBC connection URL |
| `spring.datasource.username` | Database username |
| `spring.datasource.password` | Database password |
| `jwtSecret` | Secret key for signing JWTs |
| `jwtExpirationMs` | JWT expiry in milliseconds |
| `google.api.key` | Google Gemini API key |

### Frontend

Update `src/services/api.js` to change the backend base URL.

---

## API Documentation

Full interactive API docs are available via Swagger UI when the backend is running:

```
http://localhost:3000/swagger-ui/index.html
```

For a detailed breakdown of all endpoints, see the [Backend README](Backend/tele-ticketing-backend/README.md).
