# Security Engineering Case Study

## Overview

The Garage Management System handles operational, customer, personnel and financial information. Security was therefore treated as a fundamental engineering requirement throughout development.

The security design prioritises confidentiality, integrity, accountability and controlled access to business operations.

## Security Objectives

- Prevent unauthorized access to application resources.
- Protect sensitive operational information.
- Enforce least-privilege access.
- Maintain reliable and consistent business records.
- Reduce exposure to authentication abuse.
- Preserve accountability through historical records.
- Prevent accidental credential disclosure.

## Defence-in-Depth Architecture

```mermaid
flowchart TD
    A[Incoming Request] --> B[Authentication]
    B --> C[Authorization]
    C --> D[Input Validation]
    D --> E[Business Rule Enforcement]
    E --> F[Data Integrity Controls]
    F --> G[(Protected Data)]

    B -.-> H[Reject Unauthorized Request]
    C -.-> H
    D -.-> H
    E -.-> H
```

The diagram illustrates conceptual security layers. It does not disclose the exact internal implementation or request execution sequence.

## Implemented Security Controls

| Security area | Engineering approach |
|---|---|
| Authentication | Session-based identity verification |
| Authorization | Role-based access and permission enforcement |
| Password protection | Secure password hashing |
| Session management | Controlled session lifecycle and revocation |
| CSRF protection | Protection against unauthorized cross-site requests |
| Authentication abuse | Monitoring and restriction of suspicious authentication activity |
| Input validation | Server-side validation of submitted information |
| Database integrity | Relational constraints and transactional operations |
| Auditability | Preservation of significant business events and historical records |
| Secret management | Separation of credentials from version-controlled source code |

## Secure Business Workflow Design

Security extends beyond authentication.

Business operations are governed by explicit responsibilities, permissions and workflow constraints. Sensitive operations require appropriate authorization, while historical records support accountability and traceability.

This approach helps reduce risks associated with unauthorized modifications, invalid workflow transitions and inconsistent business records.

## Security Verification

The development process incorporates:

- Authentication and authorization testing.
- Negative testing for unauthorized operations.
- Business rule and workflow validation.
- Database integrity verification.
- Transaction and rollback testing.
- Automated secret detection.
- Controlled source-code review and version management.

## Secure Version Control

Before uploading a major development checkpoint, the repository underwent:

1. Historical credential scanning.
2. Review of environment file exclusions.
3. Identification of generated verification artifacts.
4. Controlled staging of approved source files.
5. Automated scanning of staged changes.
6. Verification of repository visibility.
7. Local and remote commit consistency checks.

The final staged scan examined approximately 2.51 MB of changes and reported zero detected secrets.

This result represents a point-in-time automated verification and does not guarantee the absence of every possible security vulnerability.

## Engineering Principles

- Defence in depth.
- Least privilege.
- Fail-closed authorization.
- Separation of responsibilities.
- Secure configuration management.
- Data integrity by design.
- Controlled and auditable development.

## Security Disclosure

This document is a public engineering case study, not a security audit or penetration testing report.

Sensitive security configurations, credentials, internal restriction thresholds, confidential records and institutional source code are intentionally excluded.

## Author

Schamback Muturi

[GitHub Profile](https://github.com/muchekeschamback)
