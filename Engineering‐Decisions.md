# Engineering Decisions

## Overview

Tenfluxa was intentionally designed to simulate real-world backend engineering challenges and architectural trade-offs commonly found in scalable enterprise systems.

This document explains the key engineering decisions made during development, why they were chosen, and the trade-offs involved.

The goal was not simply to build APIs, but to practice production-oriented backend engineering principles such as scalability, maintainability, extensibility, asynchronous processing, and system decoupling.

---

# Why Clean Architecture

## Decision

The system was designed using Clean Architecture with four primary layers:

```text
Tenfluxa.Api
Tenfluxa.Application
Tenfluxa.Domain
Tenfluxa.Infrastructure
```

---

## Why This Was Chosen

Clean Architecture was selected to:

- Separate business logic from infrastructure concerns
- Keep domain logic independent
- Improve long-term maintainability
- Enable easier testing
- Reduce coupling between layers
- Simulate enterprise backend systems

---

## Trade-Offs

### Advantages

- Clear separation of responsibilities
- Scalable project structure
- Easier future extensibility
- Better maintainability

### Drawbacks

- Increased initial complexity
- More boilerplate code
- More project structure management

---

# Why Multi-Tenant Architecture

## Decision

The system was designed with tenant-aware entities using TenantId relationships.

---

## Why This Was Chosen

Multi-tenancy was implemented to simulate SaaS-style enterprise platforms where multiple organizations share the same application infrastructure while maintaining isolated business data.

---

## Benefits

- Tenant isolation
- Scalable onboarding
- Shared infrastructure
- Enterprise-style architecture

---

## Trade-Offs

### Advantages

- Simulates real-world SaaS systems
- Scales to multiple organizations
- Centralized platform management

### Drawbacks

- Increased query complexity
- Additional authorization concerns
- Tenant-aware processing requirements

---

# Why Event-Driven Architecture

## Decision

The system uses domain events and asynchronous processing to decouple workflows.

---

## Why This Was Chosen

Synchronous workflows become tightly coupled and harder to scale as systems grow.

Event-driven architecture allows background processing and independent workflow execution.

---

## Benefits

- Reduced coupling
- Better scalability
- Improved responsiveness
- Easier workflow expansion

---

## Trade-Offs

### Advantages

- More scalable architecture
- Better asynchronous processing
- Cleaner separation of responsibilities

### Drawbacks

- Increased debugging complexity
- Harder event tracing
- Additional operational overhead

---

# Why Hangfire for Background Processing

## Decision

Hangfire was used for background job execution.

---

## Why This Was Chosen

The assignment workflow and event processing system required asynchronous execution outside the main HTTP request lifecycle.

Hangfire provides reliable background processing with retry support and monitoring capabilities.

---

## Benefits

- Reliable background jobs
- Retry support
- Dashboard monitoring
- Async processing
- Reduced API blocking

---

## Trade-Offs

### Advantages

- Easy integration with ASP.NET Core
- Persistent job storage
- Operational visibility

### Drawbacks

- Additional infrastructure dependency
- Background worker management overhead
- More deployment complexity

---

# Why SignalR for Real-Time Communication

## Decision

SignalR was integrated for real-time notifications and live updates.

---

## Why This Was Chosen

Polling-based systems create unnecessary server load and delayed updates.

SignalR enables server-to-client push communication for real-time operational visibility.

---

## Benefits

- Real-time communication
- Reduced polling overhead
- Better user experience
- Live operational updates

---

## Trade-Offs

### Advantages

- Efficient real-time messaging
- Persistent client connections
- Better responsiveness

### Drawbacks

- Increased connection management complexity
- Scaling challenges in distributed environments
- Additional infrastructure considerations

---

# Why Strategy Pattern for Assignment Engine

## Decision

The assignment engine was designed using multiple independent scoring strategies implementing a common interface.

---

## Why This Was Chosen

Hardcoded assignment logic becomes difficult to maintain and extend as business rules grow.

The Strategy Pattern allows assignment rules to evolve independently without modifying the core assignment engine.

---

## Scoring Strategies Implemented

```text
AvailabilityScoreStrategy
RecencyScoreStrategy
WorkloadScoreStrategy
```

---

## Benefits

- Modular scoring logic
- Independent rule evolution
- Better maintainability
- Easy future extensibility

---

## Trade-Offs

### Advantages

- Cleaner business logic
- Easier testing
- Flexible assignment system

### Drawbacks

- Increased abstraction
- More orchestration logic
- Slightly more complex debugging

---

# Why Availability-Based Assignment

## Decision

Available workers receive strong positive scores while unavailable workers receive heavy penalties.

---

## Why This Was Chosen

The system should prioritize workers capable of immediately processing jobs.

Unavailable workers should effectively be excluded from assignment selection.

---

## Example Logic

```text
Available Worker   → +100
Unavailable Worker → -1000
```

---

# Why Recency-Based Scoring

## Decision

Workers idle for longer periods receive higher assignment priority.

---

## Why This Was Chosen

This improves fairness across workers and prevents the same workers from continuously receiving assignments.

---

## Benefits

- Fair workload distribution
- Reduced worker starvation
- Better operational balance

---

# Why Workload-Based Scoring

## Decision

Workers with fewer completed jobs receive higher priority.

---

## Why This Was Chosen

The system should avoid overloading the same workers repeatedly.

This helps distribute operational load more evenly.

---

## Example Logic

```text
50 - TotalJobsCompleted
```

---

# Why EF Core + Dapper Together

## Decision

The system uses both EF Core and Dapper.

---

## Why This Was Chosen

EF Core improves developer productivity for standard CRUD operations.

Dapper provides optimized low-level SQL control for performance-sensitive queries.

The combination balances development speed with performance optimization.

---

## Benefits

### EF Core

- Faster development
- Migrations support
- Strong entity mapping

### Dapper

- Better query performance
- Fine-grained SQL control
- Lightweight execution

---

## Trade-Offs

### Advantages

- Balanced productivity and performance
- Flexible data access strategy

### Drawbacks

- Additional maintenance complexity
- Two data access paradigms to manage

---

# Why PostgreSQL

## Decision

PostgreSQL was selected as the primary database.

---

## Why This Was Chosen

PostgreSQL provides:

- Strong relational capabilities
- Reliability
- Scalability
- Advanced SQL support
- Open-source ecosystem

It is commonly used in enterprise backend systems.

---

# Why JWT Authentication

## Decision

JWT-based authentication was implemented for API security.

---

## Why This Was Chosen

JWT supports stateless authentication and scales well across distributed systems.

It also integrates naturally with modern REST APIs.

---

## Benefits

- Stateless authentication
- Scalable API security
- Token-based authorization
- Reduced server-side session management

---

## Trade-Offs

### Advantages

- Scalable auth model
- Lightweight token validation

### Drawbacks

- Token revocation complexity
- Secure secret management requirements

---

# Why Docker

## Decision

The application was containerized using Docker.

---

## Why This Was Chosen

Docker ensures consistent runtime environments across local development and deployment environments.

---

## Benefits

- Environment consistency
- Simplified deployment
- Easier cloud hosting
- Reproducible runtime environments

---

## Trade-Offs

### Advantages

- Better deployment reliability
- Infrastructure portability

### Drawbacks

- Additional DevOps complexity
- Container orchestration considerations

---

# Why GitHub Actions for CI/CD

## Decision

GitHub Actions was used to automate build workflows.

---

## Why This Was Chosen

CI/CD automation reduces manual deployment effort and simulates modern engineering delivery pipelines.

---

## Benefits

- Automated validation
- Faster deployment workflow
- Consistent build pipeline
- Reduced manual deployment risk

---

# Why Render for Deployment

## Decision

The project was deployed on Render.

---

## Why This Was Chosen

Render provides simple cloud deployment with managed infrastructure suitable for backend portfolio projects and production-style hosting simulations.

---

## Benefits

- Easy deployment
- Public API hosting
- Managed infrastructure
- Fast deployment iteration

---

## Trade-Offs

### Advantages

- Simplified hosting
- Lower operational overhead

### Drawbacks

- Free-tier limitations
- Limited infrastructure customization

---

# Production-Oriented Engineering Decisions

Several decisions were intentionally made to simulate real production backend systems:

- Environment-based configuration
- Health monitoring endpoints
- Dockerized deployment
- CI/CD automation
- Async processing
- Event-driven workflows
- Tenant-aware architecture
- Real-time communication
- Layered architecture design

---

# Future Architectural Improvements

Potential future improvements include:

- Redis caching
- Distributed event bus
- Kubernetes orchestration
- Message queue integration
- AI-driven assignment optimization
- Distributed SignalR backplane
- Role-based authorization
- Observability dashboards

---

# Summary

The engineering decisions in Tenfluxa were intentionally designed to prioritize scalability, maintainability, extensibility, and production-oriented backend engineering practices.

The project focuses not only on feature implementation, but also on architectural reasoning, trade-off analysis, and real-world backend system design principles.