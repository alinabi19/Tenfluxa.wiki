# Tenfluxa Engineering Wiki

Tenfluxa is a production-oriented multi-tenant event-driven backend platform built using .NET 8 and Clean Architecture principles.

The project simulates a real-world enterprise service operations platform where jobs are dynamically assigned to workers using a custom scoring engine, background processing, and real-time communication.

---

# Core Features

- Multi-tenant architecture
- Clean Architecture implementation
- RESTful APIs using ASP.NET Core
- Smart worker assignment engine
- Event-driven workflows
- Background job processing with Hangfire
- Real-time updates using SignalR
- JWT authentication and authorization
- PostgreSQL database integration
- EF Core + Dapper hybrid data access
- Docker containerization
- CI/CD with GitHub Actions
- Production deployment on Render

---

# Tech Stack

| Category | Technologies |
|---|---|
| Backend | .NET 8, ASP.NET Core |
| Database | PostgreSQL |
| ORM | EF Core, Dapper |
| Real-Time | SignalR |
| Background Jobs | Hangfire |
| Authentication | JWT |
| Containerization | Docker |
| CI/CD | GitHub Actions |
| Deployment | Render |

---

# Engineering Documentation

## Core Architecture
- [[Architecture-Overview]]
- [[Domain-Modeling]]
- [[Engineering-Decisions]]

## Business Logic
- [[Assignment-Engine]]
- [[Multi-Tenancy]]

## Advanced Backend Features
- [[Event-Driven-Architecture]]
- [[Background-Processing]]
- [[Real-Time-Communication]]
- [[Authentication-and-Security]]

## Infrastructure
- [[Database-Design]]
- [[Docker-and-Deployment]]
- [[CI-CD-Pipeline]]

## APIs
- [[API-Reference]]

---

# Project Goals

The goal of Tenfluxa is to simulate production-grade backend engineering concepts commonly used in scalable enterprise systems, including:

- Layered architecture
- Event-driven design
- Asynchronous processing
- Real-time communication
- Tenant isolation
- Scalable deployment workflows

---

# Repository

- GitHub Repository: https://github.com/alinabi19/Tenfluxa
- Live API: https://tenfluxa-api.onrender.com
- Swagger: https://tenfluxa-api.onrender.com/swagger