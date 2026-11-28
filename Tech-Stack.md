# Tech Stack

## Tool Selection Rationale

### E2E Testing

| Tool | Used In | Why Chosen | Trade-off |
|------|---------|-----------|-----------|
| **Cypress** | iwsva-cypress-e2e, cicd-demo | Enterprise standard, excellent DX, time-travel debug | No multi-tab, WebKit, or native events |
| **Playwright** | playwright-demo, vibe-testing-demo | WebKit support, multi-tab, built-in visual comparison, free parallelism | Smaller community than Cypress |
| **Playwright MCP + Copilot CLI** | vibe-testing-demo | Agent drives a real browser from natural-language intents; CI runs only committed cases | Non-deterministic output; needs Copilot account to regenerate |
| **Selenium** | selenium-demo | Industry standard, multi-language, wide browser support | Verbose API, no auto-wait |

### API Testing

| Tool | Used In | Why Chosen | Trade-off |
|------|---------|-----------|-----------|
| **Postman/Newman** | api-testing-demo, cicd-demo | Visual collection design, team sharing, CI via Newman | No code-first approach |
| **Supertest** | microservice-testing-platform | Code-first, direct Express integration, no server startup needed | Node.js only |
| **httpx/requests** | sid-iam, security, k8s | Python ecosystem, async support, session management | Manual assertion setup |

### Test Frameworks

| Tool | Language | Used In | Why Chosen |
|------|----------|---------|-----------|
| **Pytest** | Python | sid-iam, k8s, security, selenium | Fixtures, markers, parametrize, plugins |
| **Jest** | JavaScript | microservice-testing-platform | Zero-config, built-in mocking, fast |
| **Robot Framework** | Python | robot-framework-demo | Keyword-driven, Pabot parallel, Rebot report |

### Performance Testing

| Tool | Used In | Why Chosen | Trade-off |
|------|---------|-----------|-----------|
| **k6** | performance-testing-platform | Go 协程轻量高并发, 单进程可跑数千 VUs | JavaScript API only |
| **JMeter** | performance-testing-platform | 企业级标准, GUI 设计, HTML 报告 | 每线程 ~1MB heap, 不适合高并发容量测试 |

### Contract Testing

| Tool | Used In | Why Chosen |
|------|---------|-----------|
| **JSON Schema (ajv)** | microservice-testing-platform | Lightweight, CI-friendly, no broker needed |
| **Pact-style (jsonschema)** | sid-iam-testing-platform | Consumer-driven contracts with Python |

> Why not Pact? For a portfolio demo, JSON Schema is simpler and demonstrates the same concept without requiring a Pact Broker.

### Security Testing

| Tool | Purpose | Used In |
|------|---------|---------|
| **OWASP ZAP** | DAST scanning (baseline, full, API) | security-testing-demo |
| **SQLMap** | SQL injection detection | security-testing-demo |
| **Nessus** | Network vulnerability scanning | security-testing-demo |
| **OpenVAS/GVM** | Open-source vulnerability assessment | security-testing-demo |
| **Trivy** | Container image scanning | cicd-demo CI |

### Infrastructure

| Tool | Purpose | Used In |
|------|---------|---------|
| **Docker Compose** | Local multi-service orchestration | microservice, cicd, security |
| **Kubernetes (k3d)** | Local K8S cluster | cicd-demo, k8s-testing |
| **Terraform** | Infrastructure as Code | cicd-demo (Localstack) |
| **ArgoCD** | GitOps deployment | cicd-demo |
| **Chaos Mesh** | Chaos engineering CRDs | k8s-auto-testing-platform |

### Monitoring & Observability

| Tool | Purpose | Used In |
|------|---------|---------|
| **Prometheus** | Metrics collection | cicd-demo, k8s |
| **Grafana** | Dashboard visualization | cicd-demo (14 panels), performance-testing |
| **InfluxDB** | Time-series metrics | performance-testing-platform |
| **Winston** | Structured logging | microservice-testing-platform |
| **prom-client** | Node.js metrics | microservice-testing-platform |
| **Correlation ID** | Request tracing | microservice-testing-platform |

### Code Quality

| Tool | Language | Config |
|------|----------|--------|
| **Black** | Python | line-length=120 |
| **isort** | Python | profile=black |
| **Flake8** | Python | max-line-length=120 |
| **Pylint** | Python | target >= 9.0/10 |
| **ESLint** | JavaScript | Standard |
| **Prettier** | JavaScript | Default |
| **Allure** | Multi-language | Enhanced test reporting |

## Language Distribution

| Language | Projects | Percentage |
|----------|----------|-----------|
| Python | 5 (sid-iam, k8s, security, selenium, cicd-partial) | 50% |
| JavaScript/TypeScript | 5 (iwsva, api-testing, playwright, microservice, performance) | 50% |
