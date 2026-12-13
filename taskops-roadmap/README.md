# TaskOps — Production Engineering Lab

**Window:** 13–27 December 2026 (15 days, original agreed schedule).
**Workflow:** IntelliJ for Java source only → Git push → cloud build/test/deploy. No local application, database or container runtime.
**Frontend:** https://taskops.pages.dev — deployed and confirmed by user. Personal GitHub repository `rritesh029/taskops-frontend`.
**Budget:** $165 AWS credits reported by user; verify expiry, eligibility and actual charges before provisioning. Budget alerts are not spending caps.
**Safety:** synthetic data only; controlled tests on owned lab resources; no public unauthenticated real data.
**Scope:** accelerated hands-on exposure, not guaranteed mastery or production certification. Expensive or unavailable services may be simulated or deferred, explicitly recorded.

## Confirmed progress — 13 December
- [x] Frontend source generated after Lovable free credits ran out.
- [x] Personal GitHub repository created and source pushed.
- [x] Initial GitHub Pages deployment.
- [x] Cloudflare Pages project `taskops` connected to repository; successful production deployment and automatic deployments enabled.
- [x] User confirmed frontend deployed at https://taskops.pages.dev.
- [ ] Full browser CRUD/navigation regression and API contract verification (not independently verified).
- [ ] Disable old GitHub Pages deployment if desired after verification; repository privacy review.
- [ ] Spring Boot project creation, backend deployment, real API integration and database.

Organization and is-a.dev fork were exploratory; no approved custom domain or repository transfer is assumed. Cloudflare URL is a free provider subdomain, not an owned domain.

## Phase index
- [Phase 01: Frontend and delivery baseline](phases/phase-01.md)
- [Phase 02: Backend and persistence](phases/phase-02.md)
- [Phase 03: Security and runtime](phases/phase-03.md)
- [Phase 04: Networking and observability](phases/phase-04.md)
- [Phase 05: Performance and distributed scaling](phases/phase-05.md)
- [Phase 06: Containers and orchestration](phases/phase-06.md)
- [Phase 07: Automation and safe releases](phases/phase-07.md)
- [Phase 08: Reliability and recovery](phases/phase-08.md)
- [Phase 09: Maintenance and final simulation](phases/phase-09.md)

## Day index
- [Day 01 — 13 Dec](days/day-01.md): Frontend delivery, Backend bootstrap
- [Day 02 — 14 Dec](days/day-02.md): REST architecture and CRUD, Validation and errors, API integration and tests
- [Day 03 — 15 Dec](days/day-03.md): PostgreSQL and migrations, Query performance, Database concurrency
- [Day 04 — 16 Dec](days/day-04.md): Authentication, Authorization, Application hardening
- [Day 05 — 17 Dec](days/day-05.md): Runtime resource allocation, Runtime failure handling
- [Day 06 — 18 Dec](days/day-06.md): AWS network and access, DNS and TLS, Traffic protection
- [Day 07 — 19 Dec](days/day-07.md): Metrics and dashboards, Logs and tracing, Alerting and troubleshooting
- [Day 08 — 20 Dec](days/day-08.md): Performance baseline, Capacity and efficiency
- [Day 09 — 21 Dec](days/day-09.md): Vertical and horizontal scaling, Autoscaling, Resilience patterns
- [Day 10 — 22 Dec](days/day-10.md): Caching, Queues and workers, Distributed data
- [Day 11 — 23 Dec](days/day-11.md): Container delivery, Container operations
- [Day 12 — 24 Dec](days/day-12.md): Kubernetes workload, Scheduling and resources, Kubernetes scaling and releases
- [Day 13 — 25 Dec](days/day-13.md): Infrastructure as code, Delivery security, Safe releases
- [Day 14 — 26 Dec](days/day-14.md): SRE and incident response, Backup and disaster recovery
- [Day 15 — 27 Dec](days/day-15.md): FinOps, Lifecycle maintenance, Final production simulation

## Tracking
[Master tracker](TRACKER.md) | [Architecture and repository structure](STRUCTURE.md)
