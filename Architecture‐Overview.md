# Architecture Overview

## Purpose

Tenfluxa was designed using Clean Architecture principles to simulate a scalable production-grade backend system commonly used in enterprise environments.

The architecture focuses on:

- Separation of concerns
- Maintainability
- Scalability
- Testability
- Tenant isolation
- Event-driven workflows
- Real-time communication
- Background processing
- Production deployment readiness

---

# Solution Structure

The solution is divided into four primary projects:

```text
Tenfluxa.Api              → Presentation Layer
Tenfluxa.Application      → Business Logic Layer
Tenfluxa.Domain           → Core Business Rules
Tenfluxa.Infrastructure   → Persistence & External Services
```

---

# Clean Architecture Flow

```text
Presentation Layer
(Tenfluxa.Api)
        ↓
Application Layer
(Tenfluxa.Application)
        ↓
Domain Layer
(Tenfluxa.Domain)

Infrastructure Layer handles persistence,
external integrations, and framework-specific implementations.
```

The dependency direction always points inward toward the Domain layer.

This architecture keeps business logic isolated from infrastructure concerns and improves long-term maintainability.

---

# Layer Responsibilities

## Tenfluxa.Domain

The Domain layer contains the core business entities and domain rules of the system.

### Responsibilities

- Business entities
- Enums
- Domain models
- Core business rules
- Domain events

### Examples

```text
Job
Worker
Tenant
JobStatus
```

This layer is framework-independent and contains no external infrastructure dependencies.

---

## Tenfluxa.Application

The Application layer contains the primary business workflows and orchestration logic.

### Responsibilities

- DTOs
- Interfaces
- Application services
- Validation logic
- Assignment engine
- Worker scoring strategies
- Event handlers
- Business use cases

### Examples

```text
IJobService
AssignmentEngine
AvailabilityScoreStrategy
RecencyScoreStrategy
WorkloadScoreStrategy
```

This layer coordinates system behavior while remaining independent of persistence and external services.

---

## Tenfluxa.Infrastructure

The Infrastructure layer handles all persistence and external system integrations.

### Responsibilities

- EF Core DbContext
- Repository implementations
- PostgreSQL integration
- Dapper query optimization
- Database migrations
- Hangfire integration
- JWT services
- SignalR configuration
- Persistence logic

### Examples

```text
TenfluxaDbContext
Repositories
JwtService
```

This layer contains all framework-specific and external integration implementations.

---

## Tenfluxa.Api

The API layer acts as the system entry point and exposes application functionality through REST APIs.

### Responsibilities

- Controllers
- Middleware pipeline
- Authentication configuration
- Authorization handling
- Dependency Injection registration
- Swagger configuration
- HTTP request processing
- SignalR hub communication

### Controllers

```text
JobController
WorkerController
AuthController
```

---

# Dependency Flow

The dependency direction strictly follows Clean Architecture principles.

```text
Api
 ↓
Application
 ↓
Domain

Infrastructure depends on:
- Application
- Domain

Api depends on all layers
```

Inner layers never depend on outer layers.

This prevents tight coupling and improves scalability, flexibility, and maintainability.

---

# Request Lifecycle

Example request flow:

```text
Client Request
      ↓
Controller
      ↓
Application Service
      ↓
Repository / Infrastructure
      ↓
Database
```

For assignment operations:

```text
Create Job
      ↓
Assignment Engine
      ↓
Worker Scoring Strategies
      ↓
Highest Scoring Worker Selected
      ↓
Background Event Triggered
      ↓
SignalR Notification Sent
```

---

# Worker Scoring Logic

Tenfluxa implements a modular worker assignment scoring system to simulate rule-based backend decision making.

Worker suitability is calculated using multiple independent scoring strategies.

```text
Final Score =
Availability Score
+ Recency Score
+ Workload Score
```

---

## AvailabilityScoreStrategy

Available workers receive higher priority during assignment.

```text
Available Worker   → +100
Unavailable Worker → -1000
```

This prevents unavailable workers from being selected.

---

## RecencyScoreStrategy

Workers idle for longer durations receive higher scores.

```text
Minutes Since Last Assignment
(Max 50 points)
```

This improves workload fairness across workers.

---

## WorkloadScoreStrategy

Workers with fewer completed jobs are prioritized.

```text
50 - TotalJobsCompleted
(Minimum 0)
```

This helps distribute work evenly across the system.

---

This modular strategy-based design allows scoring rules to evolve independently without modifying the assignment engine implementation.

The implementation follows the Strategy Pattern, enabling scalable and maintainable business rule expansion.

---

# Multi-Tenant Architecture

Tenfluxa supports tenant-aware data isolation using TenantId relationships across entities.

Each tenant owns:

- Jobs
- Workers
- Assignment operations
- Business workflows

This architecture simulates SaaS-style enterprise backend systems where tenant isolation is critical.

---

# Event-Driven Processing

The system implements event-driven workflows to decouple background operations from synchronous API requests.

### Event Flow

```text
Job Created
      ↓
Domain Event Published
      ↓
Background Handler Triggered
      ↓
Assignment Engine Executed
      ↓
Worker Assigned
      ↓
SignalR Notification Broadcasted
```

This architecture improves responsiveness, scalability, and separation of concerns.

---

# Real-Time Communication

SignalR is used to provide real-time updates across the system.

### Real-Time Events

- Job assignment notifications
- Worker status updates
- Background processing updates
- Assignment completion events

This simulates operational real-time enterprise systems.

---

# Security Design

Authentication and authorization are implemented using JWT-based security.

### Security Features

- JWT authentication
- Authorization middleware
- Protected API endpoints
- Tenant-aware request handling
- Secure token validation

This ensures controlled and secure API access.

---

# Production-Oriented Design

The project was intentionally designed to simulate real production backend systems.

### Production Features

- Structured layered architecture
- Tenant-aware processing
- Background job execution
- Real-time notifications
- Environment-based configuration
- Docker containerization
- Health monitoring endpoints
- Swagger API documentation
- Cloud deployment support
- CI/CD automation workflows

---

# Enterprise Concepts Simulated

Tenfluxa simulates several real-world backend engineering concepts commonly used in enterprise software systems.

### Concepts Implemented

- Clean Architecture
- Multi-tenancy
- Event-driven architecture
- Background job processing
- Real-time communication
- JWT authentication
- Strategy Pattern
- Repository Pattern
- Dependency Injection
- Docker deployment
- CI/CD pipelines
- Health monitoring
- Scalable backend workflows

---

# Why Clean Architecture

Clean Architecture was chosen to:

- Keep business logic independent
- Reduce coupling between layers
- Improve scalability
- Support easier testing
- Enable long-term maintainability
- Simulate enterprise backend engineering practices
- Support future extensibility

---

# Engineering Principles Followed

The project follows several modern backend engineering principles:

- SOLID principles
- Separation of Concerns
- Dependency Inversion
- Modular service design
- Scalable architecture design
- Event-driven workflows
- Low coupling between layers
- Independent business logic

---

# Summary

Tenfluxa is not a basic CRUD demonstration project.

It is a production-inspired backend engineering system designed to practice scalable architecture, asynchronous workflows, multi-tenant design, event-driven processing, and modern enterprise software engineering principles.