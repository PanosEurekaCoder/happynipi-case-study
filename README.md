# HappyNipi Case Study

HappyNipi is a role-based operations and parent-communication platform for childcare and preschool workflows. This repository is a public case study. The production source code is private.

Source code is private. This case study includes a product overview, architecture summary, redacted screenshots and selected implementation evidence.

[Download the full HappyNipi case study PDF](./HappyNipi_Case_Study_Panos_Fasoulas.pdf)

## Why this project matters

- Connects admin, teacher and parent workflows around one operational platform.
- Addresses practical problems such as attendance visibility, parent communication, records, reminders, reporting and role-based access.
- Shows hands-on product ownership, workflow design, testing, debugging and execution.
- Demonstrates responsible AI-assisted development used to build, troubleshoot and iterate faster.
- Relevant to IT, systems, product support, platform, business operations and startup operations roles.

## My role

I worked as the primary product builder and operator of HappyNipi, using AI-assisted development heavily while personally driving product decisions, workflow design, testing, debugging, prioritization and implementation direction.

AI-assisted development was used as leverage, not as a replacement for ownership.

This is not positioned as a senior full-stack engineering portfolio. The focus is practical ownership: taking an unclear operational problem, structuring it, using technology and AI effectively, testing the result and following through.

## Product surfaces

| Surface | What it supports |
| --- | --- |
| Admin web | Management, setup, classes, teachers, students, parents, attendance, messages, announcements, reports, reminders and data quality. |
| Teacher mobile | Daily classroom workflows, attendance, students, messages, menu/food, photos, announcements, schedule and incidents. |
| Parent mobile | Parent-facing communication, messages, photos, food/menu, announcements, profile and child information. |

## Architecture overview

```text
Admin Web
Teacher Mobile  -->  Backend / API  -->  Database / Storage / Notifications
Parent Mobile
```

At a high level, HappyNipi uses separate admin, teacher and parent surfaces connected through a role-aware backend/API. The system includes a database model, storage-backed photo workflows, notifications and access patterns for different user roles.

No secrets, credentials, private URLs or database details are included here.

## Visual evidence

### Admin operations

![Redacted admin dashboard screenshot](./assets/admin-dashboard-crop-redacted.png)

Admin dashboard showing operational visibility across records, attendance, messages, menu information, class structure and follow-up.

### Teacher daily workflow

![Teacher mobile workflow screenshot](./assets/teacher-today.png)

Teacher mobile workflow for daily classroom actions such as attendance, schedule, food, photos, messages and incidents.

### Parent communication

![Redacted parent communication screenshot](./assets/parent-messages-redacted.png)

Parent-facing communication flow showing structured updates instead of fragmented informal communication.

## Selected proof points

| Area | Problem | Solution | Skill shown |
| --- | --- | --- | --- |
| Attendance workflow | Manual attendance creates weak visibility. | Role-based attendance flow across admin and teacher surfaces. | Operational logic, data quality and product thinking. |
| Role-based access | Different users need different permissions and views. | Admin, teacher and parent separation with role-aware flows. | Systems thinking and access awareness. |
| Parent communication | Communication can become fragmented across calls and informal channels. | Structured parent-facing flows for messages, updates and related information. | Communication workflows and product usability. |
| Testing/debugging | Multi-role workflows create edge cases. | Tests, manual verification, debugging and iteration across product surfaces. | Troubleshooting and QA mindset. |

## AI-assisted development workflow

AI tools were used for implementation support, debugging, refactoring, test creation, research and documentation.

I still owned:

- product framing
- workflow decisions
- review of generated output
- testing and verification
- debugging and iteration
- deciding what was acceptable to ship

AI-assisted development was used as leverage, not as a replacement for ownership.

## Relevant for

- IT & Systems Administration
- Application / Platform Specialist
- SaaS Product Support
- Product Operations
- Technical Operations
- Business Operations
- Startup Operations

## Confidentiality note

The production codebase is private. I can discuss architecture, product decisions, workflows, screenshots and selected implementation details during interviews. No secrets, credentials or personal data are included in this public case study.
