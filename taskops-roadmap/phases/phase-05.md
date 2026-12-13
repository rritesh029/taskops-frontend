# Phase 05 — Performance and distributed scaling

Days: 20 Dec, 21 Dec, 22 Dec

### 20. Performance baseline

- [ ] Learn and implement: k6 load/stress/spike/soak tests, throughput, p50/p95/p99, profiling and bottlenecks.
- [ ] Verify: Record baseline and compare after one optimization.
- [ ] Record evidence (commit, URL, logs/metrics, result and remaining gaps).

### 21. Capacity and efficiency

- [ ] Learn and implement: Right sizing, headroom, saturation, resource contention and cost per request.
- [ ] Verify: Produce capacity estimate from measured results.
- [ ] Record evidence (commit, URL, logs/metrics, result and remaining gaps).

### 22. Vertical and horizontal scaling

- [ ] Learn and implement: Resize instance, stateless replicas, load balancer, health checks, session handling.
- [ ] Verify: Compare one versus two replicas within budget.
- [ ] Record evidence (commit, URL, logs/metrics, result and remaining gaps).

### 23. Autoscaling

- [ ] Learn and implement: ASG policies, cooldown, scale-in and draining.
- [ ] Verify: Observe scale-out/in or simulate.
- [ ] Record evidence (commit, URL, logs/metrics, result and remaining gaps).

### 24. Resilience patterns

- [ ] Learn and implement: Retries/backoff, circuit breaker, load shedding.
- [ ] Verify: Test bounded dependency failure.
- [ ] Record evidence (commit, URL, logs/metrics, result and remaining gaps).

### 25. Caching

- [ ] Learn and implement: Redis, TTL, eviction, invalidation, cache stampede and consistency.
- [ ] Verify: Measure hit rate and stale-data handling.
- [ ] Record evidence (commit, URL, logs/metrics, result and remaining gaps).

### 26. Queues and workers

- [ ] Learn and implement: Retries, DLQ, idempotency and ordering.
- [ ] Verify: Replay duplicate message safely.
- [ ] Record evidence (commit, URL, logs/metrics, result and remaining gaps).

### 27. Distributed data

- [ ] Learn and implement: Replication, partitioning and CAP tradeoffs.
- [ ] Verify: Explain consistency/failover tradeoff; simulate if needed.
- [ ] Record evidence (commit, URL, logs/metrics, result and remaining gaps).

## Exit gate
- [ ] All acceptance checks passed or gaps explicitly recorded.
- [ ] Cost and security reviewed; temporary resources removed.

## Daily files
- [Day 08](../days/day-08.md)
- [Day 09](../days/day-09.md)
- [Day 10](../days/day-10.md)
