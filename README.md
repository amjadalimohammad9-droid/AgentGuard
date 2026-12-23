# AgentGuard
# AgentGuard: AI-Driven Dynamic Security for Agents & API Risk Assessment

An AI-driven security firewall that sits between autonomous AI agents and external APIs, databases, files, and tools—evaluating intent, permissions, data sensitivity, and API security posture before enforcing `ALLOW`, `RESTRICT`, `ASK HUMAN`, or `BLOCK` decisions with audit logs.

## Architecture & Services
- **Backend & Policy Engine (`8080` — Java 17, Spring Boot):** Request interceptor, tool registry, least-privilege checks, policy engine, guardrails, and H2 audit logging.
- **ML Service (`8001` — Python, FastAPI, scikit-learn):** Intent classification (`READ`, `WRITE`, `DELETE`, `TRANSFER`, `EXECUTE`), risk prediction, and response anomaly scoring.
- **API Scanner Service (`8002` — Python, FastAPI, HTTPX):** Checks authentication, CORS, security headers, PII/secret exposure, shadow endpoints, and HTTPS posture to produce weighted JSON risk profiles.
- **Lab API (`8003` — Python, FastAPI):** Intentionally vulnerable local test API for controlled evaluation and comparison against secure endpoints.
- **Dashboard:** Browser view for requests, guardrails decisions, and audit records.

## Key Results (API Scanner)
- **Vulnerable Test API:** Risk score **0.94** (missing auth, CORS misconfiguration, missing security headers, PII/secrets/shadow endpoints detected).
- **Secure Test API:** Risk score **0.12** (auth enabled, valid CORS, all 5 tested security headers present, no PII/secrets/shadow endpoints).

## Current Limitations & Next Steps
- Local evaluation currently uses HTTP rather than HTTPS/TLS enforcement.
- Planned work: TLS/HTTPS checks, broader real-world API & agent-framework benchmarks, larger datasets, and latency/analytics dashboards.
