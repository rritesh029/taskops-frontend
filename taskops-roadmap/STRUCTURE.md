# Architecture and project structure

## Evolution
1. Current: browser → Cloudflare Pages → mock frontend data.
2. First backend: browser → Cloudflare Pages → HTTPS Spring Boot API on cloud → in-memory synthetic tasks.
3. Persistent: API → private PostgreSQL; migrations, auth, telemetry.
4. Scalable: load balancer → stateless API replicas → PostgreSQL, Redis, queue workers.
5. Containerized: registry → orchestrator → services/pods; monitoring, IaC, safe releases and recovery.

## Repositories (proposed, personal ownership)
```text
taskops-frontend/   # existing
taskops-backend/    # planned
  src/main/java/com/taskops/
    controller/ service/ repository/ dto/ model/ config/ security/
  src/main/resources/
    application.yml
    db/migration/
  src/test/
  pom.xml
  .github/workflows/
  Dockerfile
taskops-infrastructure/  # planned, or folders in backend repo
  terraform/ ansible/ nginx/ kubernetes/ observability/
  load-tests/ scripts/ docs/
    architecture/ runbooks/ incidents/ cost/ recovery/
```

## Initial API contract
- GET /api/v1/tasks (array initially)
- GET /api/v1/tasks/{id}
- POST /api/v1/tasks (201)
- PUT /api/v1/tasks/{id} (200)
- DELETE /api/v1/tasks/{id} (204)

Task fields: id, title, description, status (PENDING/IN_PROGRESS/COMPLETED), priority (LOW/MEDIUM/HIGH), dueDate, createdAt, updatedAt. Verify actual frontend implementation before integration.

## Guardrails
Use HTTPS, synthetic data, scoped credentials, no secrets in Git or Vite environment variables exposed to browsers. Verify AWS credit coverage and prices before each experiment. Prefer short-lived resources; no assumption that EKS, NAT, RDS or load balancers are free.
