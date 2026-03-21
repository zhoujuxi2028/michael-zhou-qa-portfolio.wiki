# CI/CD Pipeline

All workflows are in `.github/workflows/` (GitHub ignores subdirectory workflows).

## Workflow Overview

| Workflow | Project | Trigger | Steps |
|----------|---------|---------|-------|
| `pipeline.yml` | cicd-demo | push to main | Lint → Build → E2E → Deploy |
| `pr-checks.yml` | cicd-demo | pull_request | Validation + Tests + Lint |
| `docker-tests.yml` | cicd-demo | schedule (nightly) | Docker regression tests |
| `security-scan.yml` | cicd-demo | push/PR | Trivy + npm audit + SARIF |
| `helm-deploy.yml` | cicd-demo | push (helm/) | Helm chart validation & deploy |
| `security-tests.yml` | security-testing-demo | push/PR | DVWA + Juice Shop + ZAP (5 parallel jobs) |
| `k8s-ci.yml` | k8s-auto-testing-platform | push/PR | Code quality → Unit → Integration |
| `playwright-tests.yml` | playwright-demo | push/PR | Chromium + Firefox + WebKit |
| `sid-iam-ci.yml` | sid-iam-testing-platform | push/PR | Code quality → Unit → Integration |
| `microservice-ci.yml` | microservice-testing-platform | push/PR | Lint → Unit → Contract → Integration → E2E |

## Pipeline Architecture

### sid-iam-ci.yml

```
code-quality ──→ unit-tests ──→ integration-tests ──→ all-tests
  │                │                │
  ├ black          ├ pytest         ├ pytest -m integration
  ├ isort          ├ coverage       └ (needs unit-tests)
  └ flake8         └ (needs code-quality)
```

### microservice-ci.yml

```
lint ──→ unit ──→ contract ──→ integration ──→ e2e
  │       │        │            │              │
  ├ ESLint │ Jest   │ ajv schema │ Supertest    │ Cross-service
  └ Prettier       └ (15 tests) └ (20 tests)   └ (10 tests)
```

### security-tests.yml (5 parallel jobs)

```
┌─ dvwa-tests ─────────┐
├─ juice-shop-tests ───┤
├─ zap-scan ───────────┤  → summary
├─ dependency-scan ────┤
└─ owasp-top10-tests ──┘
```

## Path Filters

| Workflow | Triggers on changes to |
|----------|----------------------|
| sid-iam-ci | `sid-iam-testing-platform/**` |
| microservice-ci | `microservice-testing-platform/**` |
| k8s-ci | `k8s-auto-testing-platform/**` |
| security-tests | `security-testing-demo/**` |
| playwright-tests | `playwright-demo/**` |

## Security Scanning

| Tool | Target | Output |
|------|--------|--------|
| Trivy | Docker images | SARIF → GitHub Security tab |
| npm audit | Node.js deps | JSON report |
| OWASP ZAP | Running apps | HTML/JSON reports |
| Nessus | Network services | Compliance reports |
