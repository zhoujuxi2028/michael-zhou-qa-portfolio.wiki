# Test Strategy

## Test Types by Project

| Test Type | Projects | Tools | Count |
|-----------|----------|-------|-------|
| **Unit** | sid-iam, microservice, k8s | Pytest, Jest | ~200 |
| **Contract** | sid-iam, microservice | JSON Schema, ajv | 40 |
| **Integration** | microservice, k8s | Supertest, Pytest | 28 |
| **E2E** | iwsva, cicd, playwright, microservice | Cypress, Playwright, Supertest | ~140 |
| **API** | api-testing, cicd | Newman, Postman | 280+ assertions |
| **Security** | security-testing | Pytest, ZAP, Nessus, OpenVAS | ~182 |
| **Performance** | performance-testing, microservice, k8s | k6, JMeter | 33 perf tests |
| **Chaos** | k8s | Chaos Mesh | 13 |
| **Visual** | playwright | Playwright screenshots | 3 |
| **Accessibility** | playwright | axe-core | 3 |
| **AI / Rule Engine** | ai-testing-platform | Pytest, rule engine | 245 |
| **AI-generated E2E** | vibe-testing-demo | Copilot CLI + Playwright MCP, AST assertion guard | 7 + 7 healed |
| **Mutation** | vibe-testing-demo | Exact mutant gate (only target case fails, on target assertion) | 1 mutant |

## Test Selection Criteria

| Scenario | Recommended Test Type | Reason |
|----------|----------------------|--------|
| Single function/method | Unit | Fast feedback, isolated |
| API contract between services | Contract | Catch breaking changes early |
| Multiple services interacting | Integration | Verify real communication |
| Full user workflow | E2E | Validate business flows |
| OWASP Top 10 vulnerabilities | Security | Compliance requirements |
| System under load | Performance | SLA verification |
| Infrastructure failure | Chaos | Resilience validation |
| LLM output quality / hallucination / bias | AI Evaluation | Verify AI-generated content meets quality thresholds |
| AI-generated or AI-healed test code | Mutation + assertion guard + human review | Prove assertions still catch defects |

## OWASP Top 10 (2021) Coverage

| ID | Vulnerability | Test Approach |
|----|--------------|---------------|
| A01 | Broken Access Control | Role-based access tests, path traversal |
| A02 | Cryptographic Failures | TLS verification, weak cipher detection |
| A03 | Injection | SQL injection, XSS, NoSQL injection |
| A04 | Insecure Design | Business logic tests |
| A05 | Security Misconfiguration | Header checks, default credentials |
| A06 | Vulnerable Components | Dependency scanning (Trivy, npm audit) |
| A07 | Auth Failures | JWT validation, CSRF, session management |
| A08 | Data Integrity Failures | Serialization, CI/CD pipeline security |
| A09 | Logging Failures | Audit log verification |
| A10 | SSRF | Internal network access tests |

## Test Data Strategy

| Project | Approach | Details |
|---------|----------|---------|
| api-testing-demo | CSV data-driven | `test-orders-data.csv`, Test Data Factory |
| sid-iam-testing-platform | Shared constants | `src/constants/test_users.py` (6 users) |
| microservice-testing-platform | SQLite per service | Zero-config, isolated per test |
| performance-testing-platform | SQLite WAL + clean per round | `npm run restart:clean` prevents DB bloat |
| security-testing-demo | Vulnerable targets | DVWA + Juice Shop (Docker) |

## Code Quality Standards

| Tool | Scope | Threshold |
|------|-------|-----------|
| Black | Python formatting | line-length=120 |
| isort | Python imports | profile=black |
| Flake8 | Python linting | max-line-length=120 |
| Pylint | Python analysis | >= 9.0/10 |
| ESLint | JS/TS linting | Standard config |
| Prettier | JS/TS formatting | Default |
| Coverage | Test coverage | >= 80% (CI enforced) |

## AI Testing Platform Strategy

| Scenario | Approach | Notes |
|----------|----------|-------|
| Rule engine correctness | Unit tests (Pytest) | 245 tests (220 offline), 92.7% coverage, CI gate ≥ 85% |
| DefectPredictor risk scoring | Factor-based unit tests | 7 weighted factors (v1.1), boundary + regression cases |
| LLM output evaluation | DeepEval metrics | 25 tests marked `llm`, excluded via `-m "not llm"`; no implicit `.env` loading, key must be set explicitly |
| DBCS / multi-byte input | Parametrized unit tests | Validates Chinese/Japanese character handling in generators |
