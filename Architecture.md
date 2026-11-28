# Architecture

## Portfolio Structure

```
michael-zhou-qa-portfolio/
├── iwsva-cypress-e2e/              # Enterprise E2E (Cypress)
├── k8s-auto-testing-platform/      # K8S + Chaos Engineering (Python)
├── security-testing-demo/          # OWASP Security Testing (Python)
├── cicd-demo/                      # CI/CD Pipeline (GitHub Actions)
├── api-testing-demo/               # API Testing (Postman/Newman)
├── playwright-demo/                # Cross-browser E2E (Playwright)
├── selenium-demo/                  # Browser Automation (Selenium)
├── sid-iam-testing-platform/       # IAM + Data + AI Agent (Python)
├── microservice-testing-platform/  # Microservice Testing (Node.js)
├── performance-testing-platform/   # Performance Testing (k6 + JMeter)
├── ai-testing-platform/            # AI-Powered Testing Platform (Python)
├── ai-lab/vibe-testing-demo/       # Vibe Testing: AI-generated + self-healed E2E (Playwright MCP)
└── .github/workflows/              # 12 CI/CD workflows
```

## Test Layering Strategy

```
         ┌─────────────────────┐
         │     E2E Tests       │  Cypress, Playwright, Selenium
         ├─────────────────────┤
         │  Integration Tests  │  Supertest, Pytest (cross-service)
         ├─────────────────────┤
         │   Contract Tests    │  JSON Schema (ajv), Pact-style
         ├─────────────────────┤
         │    Unit Tests       │  Jest, Pytest
         └─────────────────────┘
         ┌─────────────────────┐
         │  Security Tests     │  OWASP ZAP, SQLMap, Nessus
         ├─────────────────────┤
         │  Performance Tests  │  k6, JMeter
         ├─────────────────────┤
         │  Chaos Tests        │  Chaos Mesh (pod kill, network)
         └─────────────────────┘
```

## Project Architecture Patterns

| Project | Pattern | Key Design Decision |
|---------|---------|---------------------|
| iwsva-cypress-e2e | 4-Layer (Tests → Workflows → Pages → Data) | CSRF token handling, frame navigation |
| k8s-auto-testing-platform | Mock K8S Client + Chaos CRDs | No real cluster required for testing |
| security-testing-demo | 7-Phase Learning + DAST Scanning | DVWA + Juice Shop as targets |
| cicd-demo | Full Pipeline (CI → CD → Monitor) | Terraform + ArgoCD + Prometheus |
| api-testing-demo | Collection-based + Data-driven | CSV test data, 3 environment configs |
| playwright-demo | Custom Fixtures + POM | DI for page objects, axe-core a11y |
| selenium-demo | POM + Debug Layer + SSH Verification | Auto failure artifact capture |
| sid-iam-testing-platform | 3-Domain Mock Services | FastAPI SSO, networkx graph, SQLite |
| microservice-testing-platform | 3-Service + Redis Pub/Sub | app.js/server.js separation for testing |
| performance-testing-platform | Cluster (多核) + Dual Engine | k6 (Go) + JMeter (Java) + Express Cluster (8 Workers) + SQLite WAL |
| vibe-testing-demo | Intent → Agent → Guarded Tests | `generate.sh` / `heal.sh` restrict tools + Git checks; AST assertion guard; exact mutant gate; CI never calls AI |
| ai-testing-platform | Rule Engine + LLM Evaluator | 3 rule-based engines (TestCaseGenerator / DefectPredictor v1.1 / ScriptGenerator) + DeepEval LLM evaluation |

## AI Testing Platform — DefectPredictor v1.1

**算法**：加权线性风险模型 `risk_score = Σ(factor_score × weight)`

| 因子 | 归一化公式 | 权重 | 版本 |
|------|-----------|------|------|
| complexity | `(CC - 1) / 29 × 100` | 22% | v1.0 |
| churn | `min(100, churn × 3)` | 22% | v1.0 |
| coverage_gap | `100 - test_coverage` | 18% | v1.0 |
| bug_history | `min(100, bug_history × 10)` | 18% | v1.0 |
| size | `(LOC - 100) / 900 × 100` | 8% | v1.0 |
| dependency | `min(100, dependency_count × 5)` | 7% | **v1.1** (REQ-AI-002) |
| staleness | `min(100, last_modified_days / 3.65)` | 5% | **v1.1** (REQ-AI-002) |

**风险等级阈值**：`HIGH ≥ 70` / `MEDIUM ≥ 45` / `LOW ≥ 20` / `MINIMAL < 20`

## Communication Patterns (Microservice)

| Pattern | Flow | Implementation |
|---------|------|----------------|
| Sync REST | Order → Inventory (deduct stock) | Express HTTP |
| Async Pub/Sub | Order → Payment (order.created) | Redis |
| Callback | Payment → Order (status update) | REST webhook |
