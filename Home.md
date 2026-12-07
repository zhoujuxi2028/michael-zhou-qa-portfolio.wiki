# Michael Zhou QA Portfolio

Test automation, performance testing & DevOps portfolio — **19 projects** across functional, security, database, platform, performance, stability, AI, automotive integration, multimedia and code-level quality testing, each with its own CI workflow where applicable.

> **Source of truth**: the root [`CLAUDE.md` → Projects](https://github.com/zhoujuxi2028/michael-zhou-qa-portfolio/blob/main/CLAUDE.md#projects-by-testing-category) table and [`README.md`](https://github.com/zhoujuxi2028/michael-zhou-qa-portfolio/blob/main/README.md). Test counts below are as of 2026-12-07 and keep their own unit (tests / assertions / cases); this page may lag behind.

## Projects

### 功能测试 (Functional Testing)

| Project | Tests | Key Tech | CI |
|---------|-------|----------|-----|
| [iwsva-cypress-e2e](https://github.com/zhoujuxi2028/michael-zhou-qa-portfolio/tree/main/projects/functional/iwsva-cypress-e2e) | 116 automated (77 documented cases) | Cypress, Page Objects | — |
| [api-testing-demo](https://github.com/zhoujuxi2028/michael-zhou-qa-portfolio/tree/main/projects/functional/api-testing-demo) | 316 assertions | Newman, Postman, json-server | `api-testing-ci.yml` |
| [playwright-demo](https://github.com/zhoujuxi2028/michael-zhou-qa-portfolio/tree/main/projects/functional/playwright-demo) | 38 | Playwright, TypeScript, axe-core | `playwright-ci.yml` |
| [selenium-demo](https://github.com/zhoujuxi2028/michael-zhou-qa-portfolio/tree/main/projects/functional/selenium-demo) | — | Selenium, Python, Allure | — |
| [robot-framework-demo](https://github.com/zhoujuxi2028/michael-zhou-qa-portfolio/tree/main/projects/functional/robot-framework-demo) | 9 | Robot Framework, Pabot, Selenium Grid | `robot-framework-ci.yml` |

### 安全测试 (Security Testing)

| Project | Tests | Key Tech | CI |
|---------|-------|----------|-----|
| [security-testing-demo](https://github.com/zhoujuxi2028/michael-zhou-qa-portfolio/tree/main/projects/security/security-testing-demo) | ~185 (OWASP Top 10) | Pytest, OWASP ZAP, Nessus, SQLMap | `security-tests.yml` |

### 数据库测试 (Database Testing)

| Project | Tests | Key Tech | CI |
|---------|-------|----------|-----|
| [sql-testing-demo](https://github.com/zhoujuxi2028/michael-zhou-qa-portfolio/tree/main/projects/database/sql-testing-demo) | 32 | PostgreSQL, psycopg3, testcontainers, pytest | `sql-testing-demo-ci.yml` |

### 平台测试 (Platform Testing)

| Project | Tests | Key Tech | CI |
|---------|-------|----------|-----|
| [sid-iam-testing-platform](https://github.com/zhoujuxi2028/michael-zhou-qa-portfolio/tree/main/projects/platform/sid-iam-testing-platform) | 168 pytest cases (143 domain + 25 contract) | Python, Pytest, FastAPI, networkx | `sid-iam-ci.yml` |
| [microservice-testing-platform](https://github.com/zhoujuxi2028/michael-zhou-qa-portfolio/tree/main/projects/platform/microservice-testing-platform) | 138 (5 layers) | Node.js, Express, Jest, Redis, k6 | `microservice-ci.yml` |

### 性能测试 (Performance Testing)

| Project | Tests | Key Tech | CI |
|---------|-------|----------|-----|
| [performance-testing-platform](https://github.com/zhoujuxi2028/michael-zhou-qa-portfolio/tree/main/projects/platform/performance-testing-platform) | 358 unit + 71 integration; 13 k6 / 5 JMeter scripts | k6, JMeter, Express, Grafana, InfluxDB | `performance-ci.yml`, `nightly-soak.yml` |

### 稳定性测试 (Stability Testing)

| Project | Tests | Key Tech | CI |
|---------|-------|----------|-----|
| [k8s-auto-testing-platform](https://github.com/zhoujuxi2028/michael-zhou-qa-portfolio/tree/main/infra/k8s-auto-testing-platform) | 42 | Python, Pytest, Chaos Mesh | `k8s-ci.yml` |

### AI 测试 (AI Testing)

| Project | Tests | Key Tech | CI |
|---------|-------|----------|-----|
| [ai-testing-platform](https://github.com/zhoujuxi2028/michael-zhou-qa-portfolio/tree/main/ai-lab/ai-testing-platform) | 248 | Python, Pytest, Rule Engine | `ai-testing-ci.yml` |
| [vibe-testing-demo](https://github.com/zhoujuxi2028/michael-zhou-qa-portfolio/tree/main/ai-lab/vibe-testing-demo) | 7 generated + 7 healed | Playwright, TypeScript, Copilot CLI, Playwright MCP | `vibe-testing-ci.yml` |
| [llm-agent-tutorial](https://github.com/zhoujuxi2028/michael-zhou-qa-portfolio/tree/main/ai-lab/llm-agent-tutorial) | 42 offline + 2 integration | Python, OpenAI-compatible API | `llm-agent-tutorial-ci.yml`, `llm-agent-integration.yml` (weekly) |

### 集成测试 (Automotive Integration Testing)

| Project | Tests | Key Tech | CI |
|---------|-------|----------|-----|
| [ivi-integration-lab](https://github.com/zhoujuxi2028/michael-zhou-qa-portfolio/tree/main/projects/automotive/ivi-integration-lab) | 65 (unit + smoke + integration + regression) | Python, pytest, python-can, cantools | `ivi-integration-ci.yml` |
| [diagnostics-log-triage-lab](https://github.com/zhoujuxi2028/michael-zhou-qa-portfolio/tree/main/projects/automotive/diagnostics-log-triage-lab) | 167 (163 unit + 4 integration) | Python, pytest, scikit-learn, FastAPI | `diag-log-triage-ci.yml` |

### 多媒体测试 (Multimedia Testing)

| Project | Tests | Key Tech | CI |
|---------|-------|----------|-----|
| [av-testing-demo](https://github.com/zhoujuxi2028/michael-zhou-qa-portfolio/tree/main/projects/multimedia/av-testing-demo) | 19 | Python, pytest, ffmpeg (imageio-ffmpeg) | `av-testing-ci.yml` |

### 代码级质量 (Code-Level Quality)

| Project | Tests | Key Tech | CI |
|---------|-------|----------|-----|
| [static-analysis-coverage-lab](https://github.com/zhoujuxi2028/michael-zhou-qa-portfolio/tree/main/projects/quality/static-analysis-coverage-lab) | 21 cases (statement / branch / MC/DC) | C, clang, llvm-cov, cppcheck | `static-analysis-ci.yml` |

### Infra (DevOps)

| Project | Tests | Key Tech | CI |
|---------|-------|----------|-----|
| [cicd-demo](https://github.com/zhoujuxi2028/michael-zhou-qa-portfolio/tree/main/infra/cicd-demo) | — | Terraform, K8S, ArgoCD, Prometheus | `cicd-demo-pr.yml`, `cicd-demo-deploy.yml`, `cicd-demo-terraform.yml`, `security-scan.yml`, `docker-tests.yml` |

Repository-wide workflows (Commit Guard, repo-meta-ci, CodeQL, …) are listed on [CI/CD Pipeline](CI-CD-Pipeline).

## Wiki Navigation

| Page | Description |
|------|-------------|
| [Architecture](Architecture) | System architecture & test layering |
| [Test Strategy](Test-Strategy) | Test types, coverage, selection criteria |
| [CI/CD Pipeline](CI-CD-Pipeline) | GitHub Actions workflows & triggers |
| [Defect Management](Defect-Management) | Label system, issue workflow, standards |
| [Lessons Learned](Lessons-Learned) | Real-world debugging experiences |
| [Tech Stack](Tech-Stack) | Tool selection rationale |
