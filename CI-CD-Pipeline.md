# CI/CD Pipeline

All workflows live in root `.github/workflows/` (GitHub ignores subdirectory workflows). **28 workflows** as of 2026-12-07.

> **Source of truth**: the workflow files and the root [`CLAUDE.md` → GitHub Actions](https://github.com/zhoujuxi2028/michael-zhou-qa-portfolio/blob/main/CLAUDE.md#github-actions) table (kept in sync by `scripts/check-workflow-doc-sync.sh` in CI). This page is a summary and may lag behind.

Trigger shorthand: **push/PR** = `push` + `pull_request` to `main`, path-filtered to the project directory; **+dispatch** = also `workflow_dispatch`. `→` = `needs`, `∥` = parallel.

## Project CI (path-filtered)

| Workflow | Project path | Trigger | Jobs |
|----------|--------------|---------|------|
| `ai-testing-ci.yml` | `ai-lab/ai-testing-platform/` | push/PR (+`feature/*`, `copilot/*`) +dispatch | code-quality → unit-tests → verify-by-module |
| `llm-agent-tutorial-ci.yml` | `ai-lab/llm-agent-tutorial/` | push/PR +dispatch | code-quality → unit-tests (coverage ≥ 80%, no secrets, integration deselected) |
| `llm-agent-integration.yml` | `ai-lab/llm-agent-tutorial/` | weekly (Mon 05:00) + dispatch, no push/PR | integration-tests (real LLM, environment `llm-integration`, main only) → notify (failure Issue, #1009) |
| `vibe-testing-ci.yml` | `ai-lab/vibe-testing-demo/` | push/PR +dispatch | unit-tests (no AI calls) |
| `api-testing-ci.yml` | `projects/functional/api-testing-demo/` | push/PR +dispatch | validate → api-tests |
| `playwright-ci.yml` | `projects/functional/playwright-demo/` | push/PR +dispatch | e2e-tests (Chromium) |
| `robot-framework-ci.yml` | `projects/functional/robot-framework-demo/` | push/PR +dispatch | unit-tests (Pabot + Selenium Grid) |
| `security-tests.yml` | `projects/security/security-testing-demo/` | push/PR + weekly +dispatch | security-tests ∥ juice-shop-tests ∥ zap-baseline-scan ∥ dependency-scan → summary |
| `sql-testing-demo-ci.yml` | `projects/database/sql-testing-demo/` | push/PR +dispatch | code-quality → unit-tests → integration-tests |
| `sid-iam-ci.yml` | `projects/platform/sid-iam-testing-platform/` | push/PR +dispatch | code-quality → unit-tests → integration-tests → verify-priority |
| `microservice-ci.yml` | `projects/platform/microservice-testing-platform/` | push/PR +dispatch | code-quality ∥ unit-tests → gate |
| `performance-ci.yml` | `projects/platform/performance-testing-platform/` | push/PR +dispatch | see below |
| `nightly-soak.yml` | `projects/platform/performance-testing-platform/` | schedule +dispatch (no path filter) | nightly-soak ∥ weekly-capacity (artifacts kept 30 days) |
| `ivi-integration-ci.yml` | `projects/automotive/ivi-integration-lab/` | push/PR (all branches) | test (Python 3.11/3.12 matrix) |
| `diag-log-triage-ci.yml` | `projects/automotive/diagnostics-log-triage-lab/` | push/PR (all branches) | code-quality ∥ unit-tests → integration (3.11/3.12 matrix) |
| `av-testing-ci.yml` | `projects/multimedia/av-testing-demo/` | push/PR +dispatch | unit-tests |
| `static-analysis-ci.yml` | `projects/quality/static-analysis-coverage-lab/` | push/PR +dispatch | static-analysis (gates, coverage, mutation, SARIF) |
| `k8s-ci.yml` | `infra/k8s-auto-testing-platform/` | push/PR +dispatch | code-quality → unit-tests → k8s-integration-tests; build-status |

## Infra (cicd-demo)

| Workflow | Trigger | Jobs |
|----------|---------|------|
| `cicd-demo-pr.yml` | PR (`infra/cicd-demo/**`) +dispatch | lint ∥ unit-tests ∥ build ∥ security-scan ∥ quality-gate → pr-gate → push-metrics |
| `cicd-demo-deploy.yml` | push main (`infra/cicd-demo/**`) +dispatch | build-and-package → deploy-staging → smoke-test-staging → deploy-production (manual approval) → deploy-summary |
| `cicd-demo-terraform.yml` | PR (`infra/cicd-demo/terraform/**`) +dispatch | fmt ∥ validate ∥ security → tf-gate |
| `security-scan.yml` | push/PR (`infra/cicd-demo/**`) + daily +dispatch | npm-audit ∥ trivy-filesystem ∥ trivy-docker ∥ trivy-iac → security-quality-gate → security-summary |
| `docker-tests.yml` | nightly +dispatch | docker-tests → notify |

## Repository-level

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| `repo-meta-ci.yml` | push/PR on `*.md` / `*.yml` / `*.yaml` / `*.json` / `*.sh` / `*.bats` / `.github/**` +dispatch | Docs / JSON / shell / Markdown-link lint, actionlint, hook-script bats self-tests, workflow-doc sync |
| `commit-guard.yml` | every PR +dispatch | PR title + Conventional Commits (`copilot/*` title only; on open, a noncompliant title is auto-replaced with a compliant commit subject, #1020), secret scan on PR diff, Husky hook syntax |
| `codeql-analysis.yml` | push/PR on `*.js` / `*.py` + weekly +dispatch | CodeQL (JS + Python) → Code Scanning |
| `copilot-setup-steps.yml` | push / PR / dispatch | Pre-warm Node.js / Python caches for Copilot |
| `setup-labels.yml` | dispatch only | Create / update `proj:xxx` labels |

## Scheduled (UTC)

| Workflow | Schedule |
|----------|----------|
| `docker-tests.yml` | daily 02:00 |
| `nightly-soak.yml` | nightly-soak daily 03:00; weekly-capacity Sunday 06:00 |
| `security-scan.yml` | daily 03:00 |
| `security-tests.yml` | Sunday 00:00 |
| `codeql-analysis.yml` | Monday 04:00 |
| `llm-agent-integration.yml` | Monday 05:00 |

## performance-ci.yml (largest pipeline)

| Job | Needs |
|-----|-------|
| performance-lint, unit-tests, integration-tests, shell-tests-fast, shell-tests-integration | — (parallel) |
| smoke-test (k6), jmeter-smoke-test | unit-tests, shell-tests-fast |
| baseline-compare | smoke-test, jmeter-smoke-test |
| trend-collect | smoke-test |
| performance-gate | all of the above |

## Security Scanning

| Tool | Workflow | Target | Output |
|------|----------|--------|--------|
| CodeQL | `codeql-analysis.yml` | JS + Python source | Code Scanning |
| Trivy fs / Docker / config | `security-scan.yml` | `infra/cicd-demo` files, image, IaC | SARIF → Code Scanning |
| Trivy fs + npm audit | `cicd-demo-pr.yml` (security-scan) | PR changes in cicd-demo | HIGH/CRITICAL + moderate gates |
| Trivy IaC | `cicd-demo-terraform.yml` | Terraform | tf-gate |
| OWASP ZAP baseline | `security-tests.yml` | DVWA container | Report artifact |
| pip-audit + safety | `security-tests.yml` (dependency-scan) | Python dependencies | Report artifact |
| cppcheck → SARIF | `static-analysis-ci.yml` | C sources (static-analysis lab) | SARIF → Code Scanning |
| Secret scan | `commit-guard.yml` (+ local pre-commit) | PR diff / staged diff | Blocks PR / commit |

## Conventions

- Workflow name `<Project> CI`; job id kebab-case (test job = `unit-tests`); job display name `<Project> / <Stage>`.
- Composite action `.github/actions/setup-python-project` (Python version from `.python-version`) is used by k8s, llm-agent-tutorial, security-tests and sid-iam.
- No `continue-on-error` / `|| true` masking failures; CI changes get a deliberate red-check run.
- Create PRs with `bash scripts/create-pr.sh --title "<title>" ...` (same flags as `gh pr create`; title prechecked, `--fill` / `--web` rejected), not the web button — squash commit subject = PR title (PDEF-034).
