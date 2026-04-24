
This page documents the results of the initial load tests run against the deployed Yovi application, including test conditions, findings, identified issues, and recommendations for the future.
 
## Test Conditions
 
| Parameter | Value |
|---|---|
| Tool | k6 v1.7.1 |
| Target environment | Deployed server (`https://yovi.13.63.89.84.sslip.io/api`) |
| Test date | April 2026 |
| Network | External (tests run from a local machine over the internet) |
 
All three scenarios follow the same load profile: ramp up to the target VU count over 10 seconds, hold for 30 seconds, then ramp down over 10 seconds.
 
## Results by Scenario
 
### Scenario 1 - User Registration
 
| Metric | Result | Threshold | Status |
|---|---|---|---|
| Success rate | 100% | > 95% | PASS |
| HTTP error rate | 0% | < 5% | PASS |
| p95 response time | 5.84s | < 2s | FAIL |
| Average response time | 3.41s | - | - |
| Peak response time | 9.9s | - | - |
| Throughput | 9.3 req/s | - | - |
 
All registration requests succeeded, but response times degraded significantly under 50 concurrent users. A single user at low load responds in ~187ms; under full load the same request takes ~3.4 seconds on average.
 
### Scenario 2 - User Login
 
| Metric | Result | Threshold | Status |
|---|---|---|---|
| Success rate | 100% | > 95% | PASS |
| HTTP error rate | 0% | < 5% | PASS |
| p95 response time | 4.09s | < 1.5s | FAIL |
| Average response time | 3s | - | - |
| Peak response time | 11.36s | - | - |
| Throughput | 9.7 req/s | - | - |
 
Same pattern as registration. All logins succeeded but response times are well above the acceptable threshold under concurrent load.
 
### Scenario 3 - Start Bot Game
 
| Metric | Result | Threshold | Status |
|---|---|---|---|
| Success rate | 100% | > 90% | PASS |
| HTTP error rate | 0% | < 10% | PASS |
| p95 response time | 69ms | < 3s | PASS |
| Average response time | 65ms | - | - |
| Throughput | 14.7 req/s | - | - |
 
The game engine (written in Rust) handles concurrent load extremely well. All thresholds passed with a large margin.
 
## Overall Summary
 
| Scenario | Functional result | Performance result |
|---|---|---|
| User Registration | All requests succeeded | Too slow under load |
| User Login | All requests succeeded | Too slow under load |
| Start Bot Game | All requests succeeded | Excellent performance |
 
The system is functionally correct under load — no requests fail or return errors. The bottleneck is purely in the authentication layer, not in the application logic or the game engine.
 
## Identified Problems
 
### Problem 1 - Authentication endpoints are slow under load
 
**Severity: Medium**
 
Both `/register` and `/login` slow down dramatically when 50 users send requests simultaneously. Response times go from ~180ms at low load to ~3-4 seconds at peak, exceeding the defined thresholds.
 
**Root cause**: Both endpoints use `bcrypt` to hash and verify passwords. bcrypt is intentionally slow (it is a security feature), but with 10 salt rounds and 50 concurrent requests, the CPU becomes the bottleneck since all requests compete for processing time.
 
**Possible solutions for the future**:
- Reduce the number of bcrypt salt rounds from 10 to 8. This is slightly less secure but significantly faster under load, and still considered acceptable for most applications.
- Introduce a rate limiter on the authentication endpoints to prevent CPU saturation and queue excess requests.
- Scale the authentication service horizontally by running multiple instances behind a load balancer.
- Consider delegating authentication to a dedicated external service (e.g. Auth0, Keycloak) that is designed to handle this at scale.
---
 