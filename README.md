# InfraPulse

**An infrastructure monitoring platform built as a solo engineering project to explore full-stack development, backend engineering, and DevOps.**

<p align="left">
  <img src="https://img.shields.io/badge/status-in%20development-blue" alt="Project status: in development" />
  <img src="https://img.shields.io/badge/project-solo%20engineering-7c3aed" alt="Solo engineering project" />
  <img src="https://img.shields.io/badge/architecture-modular%20monolith-0f766e" alt="Modular monolith architecture" />
</p>

InfraPulse is being designed as a centralized platform for monitoring servers from one dashboard. A lightweight agent will collect system metrics from monitored machines and send them to a backend API, where the data can be validated, stored, analyzed, and presented.

> **Development status:** Early development. The project scope and high-level architecture are defined. Backend implementation is the current focus. The features described below are planned capabilities, not claims of a completed product.

---

## The problem

When infrastructure is spread across multiple servers, checking each machine separately makes it harder to understand overall health and identify issues early.

InfraPulse aims to provide one place to answer questions such as:

- Which servers are online, delayed, or offline?
- How much CPU, memory, and disk capacity is each server using?
- What network activity is being observed?
- When did a server last report metrics?
- Which resource thresholds have been exceeded?
- What alerts or availability incidents occurred?

## Planned capabilities

The initial release will focus on a manageable MVP:

| Area | Planned capability |
| --- | --- |
| Authentication | User registration and login |
| Server management | Register and manage monitored servers |
| Monitoring agent | Collect CPU, memory, disk, and network metrics |
| Agent security | Identify and authenticate monitoring agents |
| Metric ingestion | Receive and validate agent data through an API |
| Metric storage | Store and query historical metrics |
| Dashboard | View server health and resource usage |
| Availability | Detect delayed reports and offline servers |
| Alerts | Evaluate thresholds and manage alerts |

## Architecture

The backend is planned as a **modular monolith**: one deployable API with clearly separated internal modules. The monitoring agent will be a separate Node.js program because it runs on the machines being monitored.

```mermaid
flowchart LR
    U[User] --> UI[React Dashboard]
    UI <--> API[Node.js / Express API]
    API <--> DB[(MongoDB)]

    HOST[Monitored Server] --> AGENT[Node.js Monitoring Agent]
    AGENT -->|Authenticated metrics over HTTPS| API

    API --> ALERT[Alert Evaluation]
    ALERT --> DB
    API -->|Server status and metric history| UI
```

This diagram represents the intended system design, not a currently deployed implementation.

## Planned technology stack

| Layer | Technology | Responsibility |
| --- | --- | --- |
| Frontend | React | Monitoring dashboard and user interface |
| Backend | Node.js, Express.js | REST API, request handling, and application logic |
| Database | MongoDB, Mongoose | Users, servers, agents, metrics, and alerts |
| Monitoring agent | Node.js | Collect system metrics and report them to the API |
| Version control | Git, GitHub | Source control and project history |
| Containers | Docker, Docker Compose | Reproducible development and deployment |
| CI/CD | GitHub Actions | Automated checks and delivery |
| Infrastructure | Linux, Nginx, AWS | Runtime environment and deployment |
| Orchestration | Kubernetes | Container orchestration (later stage) |
| Observability | Prometheus, Grafana | Observing the InfraPulse platform itself |

Technologies will be introduced when the project reaches the stage where they solve a real problem. The initial architecture intentionally avoids premature microservices, message brokers, and unnecessary infrastructure.

## Engineering focus

InfraPulse is also a structured, hands-on learning project. Development will focus on understanding the engineering behind each component:

- JavaScript fundamentals, asynchronous programming, and Node.js internals
- HTTP, REST API design, Express middleware, and request lifecycles
- Authentication, authorization, validation, and application security
- MongoDB data modeling, indexes, queries, and aggregation
- React components, state, hooks, routing, and API integration
- Linux system information, metric collection, scheduling, and heartbeats
- Testing, debugging, logging, and failure handling
- Docker, CI/CD, deployment, and infrastructure operations
- System architecture, data flow, control flow, and engineering trade-offs

## Development progress

Progress is tracked conservatively. A feature will be marked complete only after it has been implemented and verified.

- [x] Repository initialized
- [x] Initial project scope and MVP defined
- [x] High-level architecture and technology direction defined
- [ ] Backend foundation
- [ ] Database connection and data models
- [ ] Authentication and authorization
- [ ] Server and agent registration
- [ ] Monitoring agent and metric collection
- [ ] Metric ingestion and storage
- [ ] React dashboard
- [ ] Availability detection and alerts
- [ ] Automated tests and CI pipeline
- [ ] Containerized deployment
- [ ] Cloud deployment and platform observability

**Current focus:** Building the backend foundation and understanding the Node.js and Express application lifecycle.

## Planned repository layout

The repository will grow as each component is implemented. This is the intended direction, not a claim that every directory already exists.

```text
Infra_Plus/
├── server/       # Node.js + Express backend
├── client/       # React monitoring dashboard
├── agent/        # Node.js monitoring agent
├── deploy/       # Docker and deployment configuration
├── docs/         # Architecture and engineering notes
└── README.md
```

## Engineering principles

- Build a working foundation before adding complexity.
- Keep responsibilities separated and the architecture understandable.
- Validate incoming data and protect user and agent credentials.
- Keep secrets and production connection strings out of version control.
- Design for failure: network interruptions, delayed heartbeats, and unavailable dependencies.
- Test changes and verify behavior before marking work complete.
- Add tools and infrastructure only when they solve a demonstrated need.

## Project approach

InfraPulse is developed and maintained as a solo project. The workflow follows:

**Understand → Design → Implement → Test → Deploy → Monitor → Improve**

The goal is not just to produce an application, but to understand how its frontend, backend, database, monitoring agent, and deployment environment work together.

---

**InfraPulse is being built to understand and engineer the complete system—not merely to make an application run.**
