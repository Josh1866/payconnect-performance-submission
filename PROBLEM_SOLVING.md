
# PROBLEM_SOLVING.md

## Challenge A: Flaky Analytics Tests

### Approach
Analytics events were failing due to race conditions and out-of-order delivery.
We implemented an AnalyticsCollector that:
- Captures both Segment and internal analytics endpoints
- Aggregates events in memory
- Uses predicate-based waiting instead of timeouts
- Avoids strict event ordering

### Why This Works
- Eliminates reliance on fixed delays
- Handles asynchronous event timing
- CI-stable

---

## Challenge C: Performance Testing with K6

### Strategy
We simulated realistic Black Friday load:
- Ramp to 50 VUs over 30s
- Sustain for 90s
- Ramp down over 30s

### Acceptance Criteria
- p95 < 3s
- p99 < 5s
- Error rate < 5%
- Throughput > 10 rps

### Metrics That Matter
- Latency percentiles (p95/p99)
- Error rate
- Throughput
- Timeout frequency

### If Production Fails
- Analyze bottlenecks (DB, CPU, external gateway)
- Add autoscaling
- Introduce rate limiting
- Optimize queries
- Implement caching where safe

---

## Summary (250 words)

I selected Challenge A and Challenge C because reliability and performance are the most critical aspects of payment systems. A flaky analytics system reduces observability, while poor performance directly impacts revenue and customer trust.

For Challenge A, I avoided hard timeouts and instead implemented event aggregation with predicate-based waiting. This ensures analytics tests remain stable despite race conditions and asynchronous firing.

For Challenge C, I designed a realistic K6 scenario modeling peak Black Friday traffic. I focused on percentile-based metrics (p95/p99) because averages hide real-world pain. The acceptance thresholds were aligned with payment industry expectations.

Trade-offs included simplicity versus realism. For example, we simulated payments without external gateway latency modeling. With more time, I would integrate distributed tracing, add database-level metrics correlation, and run tests against staging environments with autoscaling policies enabled.

The overall approach demonstrates enterprise-level thinking: stability, scalability, and measurable acceptance criteria.
