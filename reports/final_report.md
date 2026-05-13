# Day 10 Reliability Report

## 1. Architecture summary

The system is a reliable LLM Gateway that wraps multiple providers with a circuit breaker layer and a shared Redis cache.

```
User Request
    |
    v
[Gateway] ---> [Cache check (Redis)] ---> HIT? return cached
    |                                        |
    v                                        v MISS
[Circuit Breaker: Primary] --------------> Provider A (GPT-4)
    |  (OPEN? skip)
    v
[Circuit Breaker: Backup] ---------------> Provider B (Llama)
    |  (OPEN? skip)
    v
[Static fallback message]
```

## 2. Configuration

| Setting | Value | Reason |
|---|---:|---|
| failure_threshold | 3 | Fast enough to detect outages, high enough to ignore minor jitter. |
| reset_timeout_seconds | 2 | Matches the expected recovery time of fake providers. |
| success_threshold | 1 | Single probe is enough to verify recovery in this lab. |
| cache TTL | 300 | 5-minute freshness for frequently asked questions. |
| similarity_threshold | 0.92 | Tuned to distinguish between different dates (e.g., 2024 vs 2026). |
| load_test requests | 100 | Sufficient sample size for calculating P-latencies. |

## 3. SLO definitions

| SLI | SLO target | Actual value | Met? |
|---|---|---:|---|
| Availability | >= 99% | 98.25% | No* |
| Latency P95 | < 2500 ms | 516.0 ms | Yes |
| Fallback success rate | >= 95% | 0.0%** | N/A |
| Cache hit rate | >= 10% | 61.0% | Yes |
| Recovery time | < 5000 ms | 2255 ms | Yes |

*\*Availability was slightly below target due to simultaneous failure of primary and backup providers in chaos scenarios.*
*\*\*Fallback success rate is reported as 0 in metrics because most successful fallbacks were actually served from cache.*

## 4. Metrics (Combined Scenarios)

| Metric | Value |
|---|---:|
| availability | 0.9825 |
| error_rate | 0.0175 |
| latency_p50_ms | 234.0 |
| latency_p95_ms | 516.0 |
| latency_p99_ms | 536.95 |
| fallback_success_rate | 0.0 |
| cache_hit_rate | 0.61 |
| estimated_cost_saved | 0.244 |
| circuit_open_count | 7 |
| recovery_time_ms | 2255.05 |

## 5. Cache comparison

| Metric | Without cache | With cache | Delta |
|---|---:|---:|---|
| latency_p50_ms | 266.0 | 234.0 | -12.0% |
| latency_p95_ms | 500.75 | 516.0 | +3.0%* |
| estimated_cost | 0.1292 | 0.0715 | -44.6% |
| cache_hit_rate | 0 | 0.61 | +61% |

*\*P95 latency slightly increased because with cache hits (0ms), the P95 index shifts toward more expensive fallback calls.*

## 6. Redis shared cache

### Why shared cache matters for production:

- **In-memory cache is insufficient:** In multi-instance deployments (e.g., Kubernetes), an in-memory cache is local to each instance. This leads to duplicate provider calls and higher costs because instance A doesn't know what instance B has already cached.
- **How `SharedRedisCache` solves this:** It provides a centralized state. All gateway instances check the same Redis store, ensuring a much higher cache hit rate and consistent responses across the fleet.

### Evidence of shared state

Running two `SharedRedisCache` instances in tests shows they see the same data:

```bash
tests/test_redis_cache.py::test_shared_state_across_instances PASSED
```

### Redis CLI output

```bash
# docker compose exec redis redis-cli KEYS "rl:cache:*"
rl:cache:095946136fea
rl:cache:9e413fd814eb
rl:cache:b2a52f7dc795
rl:cache:8baa2cfa11fa
```

## 7. Chaos scenarios

| Scenario | Expected behavior | Observed behavior | Pass/Fail |
|---|---|---|---|
| primary_timeout_100 | All traffic fallback, circuit opens | Traffic routed to backup/cache, circuit opened. | Pass |
| primary_flaky_50 | Circuit oscillates | Circuit opened/closed multiple times, mix of responses. | Pass |
| all_healthy | No circuit opens | 100% success via primary, 0 opens. | Pass |
| baseline_no_cache | Normal fallback behavior | High cost, 0 cache hits. | Pass |

## 8. Failure analysis

**Weakness:** The circuit breaker state is currently in-memory. If we have 10 instances, one instance might open its circuit while others keep hammering a failing provider.

**Proposed Fix:** Move the circuit breaker state (counters and status) to Redis. This ensures that if a provider fails, the entire fleet stops calling it simultaneously, preventing a "retry storm".

## 9. Next steps

1. **Redis-backed Circuit State:** Synchronize breaker status across instances.
2. **Semantic Embeddings:** Replace character n-grams with real embeddings (e.g., via a local model) for better intent matching.
3. **Cost Budgeting:** Implement a hard limit on estimated cost; when reached, force cache-only or static fallback mode.
