# System Architecture

## Overview

The Garage Management System follows a modular, layered full-stack architecture that separates user interfaces, application logic and persistent data management.

The architecture prioritises maintainability, security, transactional integrity and the coordination of complex business workflows.

## High-Level Architecture

```mermaid
flowchart TD
    U[Staff and Customers] --> F[React and TypeScript Frontend]
    F -->|REST API| A[NestJS Backend]

    subgraph Backend["Application Layer"]
        A --> S[Authentication and Authorization]
        S --> B[Business Modules]
        B --> R[Reception and Inspection]
        B --> C[Commercial Operations]
        B --> W[Workshop Execution]
        B --> I[Inventory Management]
        B --> Q[Quality Assurance]
        B --> N[Financial Management]
        B --> V[Vehicle Collection]
        B --> P[Personnel Management]
    end

    R --> D[Prisma ORM]
    C --> D
    W --> D
    I --> D
    Q --> D
    N --> D
    V --> D
    P --> D

    D --> DB[(PostgreSQL Database)]
```

## Architectural Layers

### Presentation Layer

The frontend uses React, TypeScript and Vite to provide structured user interfaces for different operational responsibilities.

Key responsibilities include:

- User interaction and data entry.
- Operational dashboards.
- Workflow presentation.
- Form validation and feedback.
- Communication with backend REST APIs.

### Application Layer

The backend uses NestJS and TypeScript to organise application functionality into business-oriented modules.

Key responsibilities include:

- Business rule enforcement.
- Authentication and authorization.
- Request validation.
- Workflow coordination.
- Transaction management.
- Consistent error handling.

### Data Layer

PostgreSQL provides relational data storage, while Prisma supports typed database access and controlled schema evolution.

The data architecture emphasises:

- Referential integrity.
- Transactional consistency.
- Database constraints.
- Historical record preservation.
- Controlled schema migrations.

## Business Workflow

```mermaid
flowchart TD
    A[Vehicle Reception] --> B[Inspection and Diagnosis]
    B --> C[Estimate Preparation]
    C --> D[Customer Authorization]
    D --> E[Workshop Execution]
    E --> F[Quality Assurance]
    F -->|Further work required| E
    F -->|Quality approved| G[Financial Clearance]
    G --> H[Vehicle Collection and Release]
```

This diagram represents a simplified operational workflow. Exceptional business paths and internal implementation details are intentionally omitted.

## Engineering Design Decisions

| Design decision | Engineering rationale |
|---|---|
| Modular backend | Separation of responsibilities and maintainability |
| TypeScript | Type safety and clearer application contracts |
| REST APIs | Defined communication between frontend and backend |
| Relational database | Structured relationships and data consistency |
| Database transactions | Protection against incomplete business operations |
| Role-based authorization | Controlled access to operational responsibilities |
| Historical records | Accountability and traceability |
| Automated testing | Verification of business rules and regression prevention |

## Security by Design

Security is treated as a cross-cutting architectural concern rather than a standalone feature.

The system incorporates authentication, authorization, input validation, least-privilege access and data integrity controls.

## Architecture Scope

This document presents a simplified logical architecture for professional portfolio purposes.

Institutional source code, deployment configurations, confidential records and sensitive security implementation details are intentionally excluded.

## Author

Schamback Muturi

[GitHub Profile](https://github.com/muchekeschamback)
