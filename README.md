# Brian Albert

**Software Developer · Backend Engineering · API Integrations**

I’m a software engineer with 5+ years of professional experience building Java applications, third-party REST API integrations and reliable data synchronization workflows. I work directly with customers and vendors to turn requirements into maintainable software, from design through production troubleshooting.

[Engineering portfolio](https://brianalbert7.github.io/) · [LinkedIn](https://www.linkedin.com/in/brian-albert-31a416154/)

## Flagship project — Rental Sync

[**Repository**](https://github.com/brianalbert7/rental-sync) · [**Case study**](https://brianalbert7.github.io/projects/rental-sync/) · [**Interactive demo**](https://brianalbert7.github.io/projects/rental-sync/demo/)

An open-source TypeScript library and reference backend service for two-way vacation rental calendar synchronization. I directed AI-assisted development, defining the requirements, safety rules and design decisions. The project focuses on external data reconciliation, conservative availability releases, retry handling and circular import prevention.

| Engineering focus | Implementation |
| --- | --- |
| Integrations | Inbound and outbound iCalendar, destination-specific feeds, approval-based releases |
| Backend | Fastify REST API, OpenAPI, PostgreSQL-backed distributed workers, idempotency and lease fencing |
| Reliability | Fault injection, exponential backoff, revision checks and failure recovery |
| Operations | Docker, GitHub Actions, Prometheus and Grafana |

**Reported verification (synthetic workloads):** 695 automated tests; zero booked nights reopened during simulated fault drills; zero of 23,282 saved sync records lost in a database outage test; 5,000 synthetic calendars re-read in 11 seconds with four workers in a local benchmark. [Evidence and limitations](https://github.com/brianalbert7/rental-sync#verified-results-synthetic).

This is a portfolio demonstration, not a deployed production service. Real calendar observations are read-only; no real booking platform has imported its outbound feeds.

## Professional engineering highlights

- Build and maintain Java, Hibernate and PostgreSQL services for a platform serving 300+ school districts.
- Develop REST API integrations with third-party SaaS vendors, from requirements through deployment and support.
- Diagnosed an undocumented 1,000-record API limit and implemented pagination to prevent truncation when synchronizing 20,000 records.
- Investigated a failure affecting 5,000 payment records, using SQL and repair logic to reconcile missing data.
- Develop and maintain 100+ configurable scheduled CSV/SFTP exports; automated export template generation with Python.
- Optimized queries and caching, lowering synchronization time from over 60 seconds to 12 seconds in the fastest observed runs.

## Other selected projects

| Project | Engineering focus |
|---|---|
| [AI Support Agent](https://github.com/brianalbert7/ai-support-agent) | Java, Spring Boot, React, PostgreSQL/pgvector, PDF ingestion, document retrieval with citations and role-based access. Independent demonstration. |
| [Own Your Rental](https://brianalbert7.github.io/) | Full-stack vacation rental product engineering with TypeScript, Next.js, Supabase and Stripe test workflows. Source remains private. |

## Technologies

**Professional focus:** Java · REST APIs · SQL · Hibernate · PostgreSQL · Python · JSON · CSV · SFTP · Git

**Independent project stack:** TypeScript · Node.js · Fastify · FastAPI · React · Next.js · Docker · Vitest · pytest · GitHub Actions · Prometheus · Grafana
