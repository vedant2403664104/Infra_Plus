# InfraPulse

**A MERN-based infrastructure monitoring platform — built as a solo engineering project.**

InfraPulse is planned as a centralized platform for monitoring servers, collecting system metrics, reviewing resource usage, tracking availability, and managing infrastructure alerts from one dashboard.

> **Project status: Planning / foundation stage.** The repository currently contains this README only. The product capabilities and architecture below describe the intended design; they are not claims that the application has already been implemented.

---

## Overview

When infrastructure contains multiple servers, checking each machine individually makes it harder to understand overall health and spot problems early.

InfraPulse aims to provide one place to answer questions such as:

- Which servers are reporting, delayed, or offline?
- How much CPU, memory, and disk capacity is each server using?
- What network traffic is being observed?
- When did a server last report metrics?
- Which resource thresholds have been exceeded?
- What alerts or availability incidents occurred previously?

The goal is to build a practical monitoring system while understanding the engineering behind the frontend, backend, monitoring agent, database, deployment pipeline, and runtime operations.

## Product goals

1. Register and manage monitored servers.
2. Collect CPU, memory, disk, and network metrics through a lightweight agent.
3. Authenticate agents and securely ingest metric data.
4. Store and query historical metrics.
5. Visualize server health and resource usage in a web dashboard.
6. Detect availability changes and configurable threshold violations.
7. Generate and manage alerts.
8. Progressively containerize, automate, deploy, and observe the platform.

The initial release will stay focused on a manageable MVP rather than introducing every possible monitoring feature at once.

## Planned architecture

InfraPulse is intended to have three main components:

| Component | Responsibility | Planned technology |
|---|---|---|
| Dashboard | Authentication, server management, charts, status, and alerts | React |
| Backend API | Users, servers, agents, metric ingestion, storage, and alert evaluation | Node.js, Express.js |
| Monitoring agent | Collects operating-system metrics and sends them to the API | Node.js |

MongoDB is the planned database. The central backend will begin as a **modular monolith**: one deployable application with clear internal modules. The monitoring agent will be a separate program because it runs on the machines being monitored.

### High-level data flow

```mermaid
flowchart LR
    U[User] --> UI[React Dashboard]
    UI <--> API[Express / Node.js API]
    API <--> DB[(MongoDB)]
    S[Monitored Server] --> AG[Node.js Monitoring Agent]
    AG -->|Authenticated metrics over HTTPS| API
    API --> AE[Alert Evaluation]
    AE --> DB
    API -->|Server status and metric history| UI
```

This is the intended system flow, not a diagram of a currently deployed system.

## Initial MVP scope

| ID | Feature | Planned capability |
|---|---|---|
| F01 | Authentication | User registration and login |
| F02 | Dashboard | Centralized infrastructure overview |
| F03 | Server Registration | Add and manage monitored servers |
| F04 | Agent Registration | Identify and authenticate monitoring agents |
| F05 | Metric Collection | Collect CPU, RAM, disk, and network statistics |
| F06 | Metric Ingestion | Receive and validate agent data |
| F07 | Metric Storage | Store monitoring history in MongoDB |
| F08 | Server Details | View individual server information and metrics |
| F09 | Alert Management | Detect threshold violations and manage alerts |
| F10 | Server Availability | Identify reporting, delayed, and offline servers |

## Technology direction

### Application stack

- **MongoDB** — planned document database for users, servers, metrics, agents, and alerts.
- **Express.js** — planned REST API and backend middleware.
- **React.js** — planned dashboard interface and monitoring visualizations.
- **Node.js** — planned backend and monitoring-agent runtime.

### DevOps and operations roadmap

These technologies are intended to be introduced progressively when the project reaches the relevant stage:

- Linux and shell fundamentals
- Git and GitHub
- Docker and Docker Compose
- GitHub Actions and CI/CD
- Kubernetes
- AWS
- Nginx
- Prometheus and Grafana for observing the InfraPulse platform itself
- Logging, health checks, backup, recovery, and deployment rollback

Redis, message brokers, and microservices are not part of the initial architecture. They will only be considered if a demonstrated requirement justifies the added complexity.

## Security principles

Security is part of the design from the beginning. Planned safeguards include:

- Hash user passwords securely.
- Keep authentication and authorization checks separate.
- Give each monitoring agent a server-specific credential.
- Store agent credentials securely; never return them in dashboard responses.
- Support credential revocation and replacement.
- Use HTTPS for deployed agent communication.
- Validate incoming metric payloads and apply suitable API rate limits.
- Enforce ownership checks so users can access only their own server records.
- Keep secrets and production connection strings out of Git.
- Do not expose arbitrary remote shell execution through the dashboard.

These are design requirements and must be verified as they are implemented.

## Development roadmap

The intended development sequence is:

1. **Engineering foundations** — requirements, architecture, data flow, control flow, and initial data planning.
2. **Backend engineering** — Node.js, Express, REST APIs, modular structure, authentication, validation, and error handling.
3. **Database engineering** — MongoDB data modeling, indexes, aggregation, query performance, and metric retention.
4. **Frontend engineering** — React components, routing, API integration, forms, charts, and UI states.
5. **Monitoring engine** — agent registration, Linux metrics, secure communication, ingestion, and storage.
6. **Alerts and reliability** — thresholds, offline detection, retries, idempotency, logging, and tests.
7. **Docker** — images, containers, Compose, networking, and environment configuration.
8. **CI/CD** — GitHub Actions, automated checks, image publishing, releases, and rollback.
9. **Kubernetes and cloud** — deployments, services, configuration, storage, probes, scaling, and AWS.
10. **Observability and maintenance** — Prometheus, Grafana, logs, health monitoring, backups, and troubleshooting.

## Engineering approach

InfraPulse is developed and maintained by one person. The workflow is deliberately designed for solo development:

**Understand → Design → Implement → Test → Deploy → Monitor → Improve**

Key principles:

- Keep the system understandable and maintainable.
- Prefer simple solutions over premature abstractions.
- Inspect the existing repository before making changes.
- Keep planned features separate from verified implementation.
- Test changes and avoid claiming success without evidence.
- Document important architecture decisions and their trade-offs.
- Add tools and infrastructure only when they solve a real problem.

## Repository structure

The repository is at its foundation stage. The following is a **proposed** organization, not the current directory tree. Add directories as their code or documentation is created.

```text
Infra_Plus/
├── README.md
├── frontend/       # Proposed: React dashboard
├── backend/        # Proposed: Express API
├── agent/          # Proposed: Node.js monitoring agent
└── docs/           # Proposed: architecture and engineering docs
```

## Documentation plan

The foundational engineering documentation is planned as:

- `ARCHITECTURE.md` — system boundaries, components, architecture views, and design decisions.
- `API_CONTRACTS.md` — proposed dashboard and agent API contracts.
- `DATA_FLOW.md` — metric collection, ingestion, storage, dashboard, and alert data flows.
- `CONTROL_FLOW.md` — request handling, authentication, validation, and failure flows.
- `PLANNING.md` — MVP scope, requirements, roadmap, and open decisions.
- `ENGINEERING_GUIDELINES.md` — solo-development workflow, coding standards, testing, and documentation practices.

These documents are planned; they are not present in the repository yet.

## Current status

- [x] Repository initialized
- [x] Initial project overview documented
- [ ] Requirements and architecture finalized
- [ ] Backend initialized
- [ ] Database models designed
- [ ] React dashboard initialized
- [ ] Monitoring agent implemented
- [ ] Metric ingestion and storage implemented
- [ ] Availability and alert logic implemented
- [ ] Automated tests and CI pipeline added
- [ ] Containerized deployment configured
- [ ] Kubernetes / cloud deployment evaluated

The checklist will be updated as work is completed and verified.

## Open design decisions

The following decisions remain open and should be settled with documented trade-offs:

- Single-account first release or multi-user SaaS from day one.
- Linux-only monitoring initially or Linux and Windows support.
- Metric collection interval and offline detection timeout.
- Metric retention period and MongoDB indexing strategy.
- Whether background processing needs a queue.
- Final production deployment architecture.

## Contributing and ownership

InfraPulse is currently a solo-developed project. There is no team assignment or mandatory review process. Issues and suggestions may be useful for tracking ideas, but implementation decisions and maintenance remain with the project owner.

## Learning references

Use official documentation as implementation decisions are made:

- [Node.js](https://nodejs.org/docs/latest/api/)
- [Express](https://expressjs.com/)
- [React](https://react.dev/learn)
- [MongoDB](https://www.mongodb.com/docs/)
- [Docker](https://docs.docker.com/)
- [Kubernetes](https://kubernetes.io/docs/)
- [GitHub Actions](https://docs.github.com/actions)
- [Prometheus](https://prometheus.io/docs/)
- [Grafana](https://grafana.com/docs/)

---

**InfraPulse is being built to understand and engineer the complete system — not merely to generate an application.**
