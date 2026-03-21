# Defect Management

## Label System

### Bug Classification

| Label | Color | Usage |
|-------|-------|-------|
| `bug/ci` | 🔴 #d73a4a | CI pipeline failures (formatting, deps, config) |
| `bug/test` | 🟡 #e99695 | Test code bugs (wrong assertions, schema mismatch) |
| `bug/code` | 🔴 #b60205 | Business/application code bugs |

### Priority

| Label | Color | SLA |
|-------|-------|-----|
| `P0` | 🔴 #ff0000 | Critical — blocks CI/deployment, fix immediately |
| `P1` | 🟠 #ff6600 | High — affects test reliability, fix within 1 day |
| `P2` | 🟡 #ffcc00 | Medium — cosmetic or non-blocking, fix within 1 week |

### Project Labels

| Label | Project |
|-------|---------|
| `sid-iam` | sid-iam-testing-platform |
| `microservice` | microservice-testing-platform |
| `cypress-e2e` | iwsva-cypress-e2e |
| `k8s` | k8s-auto-testing-platform |
| `security` | security-testing-demo |
| `cicd` | cicd-demo |
| `api-testing` | api-testing-demo |
| `playwright` | playwright-demo |
| `selenium` | selenium-demo |

## Issue Template

```markdown
## Description
[What failed and where]

## Affected Files
- `path/to/file.py`

## Root Cause
[Why it failed]

## Fix
[How it was fixed, include code if helpful]

## Status
Resolved in PR #N commit `abc1234`
```

## Workflow

```
New Issue → Triage (assign labels) → Investigate → Fix → PR → CI Pass → Close
```

## Quick Commands

```bash
# Create issue
gh issue create --title "ISS-NNN: description" --label "bug/ci,P1,sid-iam"

# List open bugs by project
gh issue list --label "sid-iam" --state open

# List all P0 issues
gh issue list --label "P0" --state open

# Close with reason
gh issue close N --reason completed
```
