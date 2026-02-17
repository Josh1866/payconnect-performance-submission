
# PayConnect Performance & Reliability Submission

## Challenges Covered
- Challenge A: Flaky Analytics Tests
- Challenge C: Performance Testing with K6

## Setup

Install dependencies:
npm install

Run K6 performance test:
k6 run performance/black-friday-load-test.js

## Acceptance Criteria
- p95 < 3s
- p99 < 5s
- Error rate < 5%
- Throughput > 10 req/sec
