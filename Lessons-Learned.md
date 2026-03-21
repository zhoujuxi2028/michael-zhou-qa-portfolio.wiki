# Lessons Learned

Real debugging experiences from this portfolio.

## Case Study: PR #7 — 6 Bugs in One PR

**Context**: Adding contract tests to sid-iam-testing-platform triggered a cascade of 6 CI failures.

### Timeline

| # | Error | Category | Root Cause | Time to Fix |
|---|-------|----------|------------|-------------|
| ISS-001 | `black --check` failed | Formatting | Files not formatted before commit | 2 min |
| ISS-002 | `isort --check-only` failed | Formatting | Import order wrong | 2 min |
| ISS-003 | `ModuleNotFoundError: jsonschema` | Dependency | Missing from requirements.txt | 3 min |
| ISS-004 | `'contract' not found in markers` | Config | pytest.ini missing marker declaration | 3 min |
| ISS-005 | SAML schema type mismatch | Test Design | Contract schema didn't match provider | 10 min |
| ISS-006 | OIDC userinfo 401 | Test Design | Headers vs query params mismatch | 10 min |

### Key Takeaways

| Lesson | Prevention |
|--------|-----------|
| **Always run linters locally before push** | Add pre-commit hooks: `black`, `isort`, `flake8` |
| **New dependencies need requirements.txt update** | Review imports vs requirements before commit |
| **`--strict-markers` catches undeclared markers** | Register markers when adding new test categories |
| **Contract schemas must match actual API responses** | Write contract tests AFTER verifying actual response shape |
| **FastAPI parameter binding matters** | `def foo(x: str)` = query param, `def foo(x: str = Header())` = header |

### Prevention Checklist

Before committing new test files:
- [ ] `black --check` passes
- [ ] `isort --check-only` passes
- [ ] `flake8` passes
- [ ] All imports are in `requirements.txt`
- [ ] All pytest markers are in `pytest.ini`
- [ ] Contract schemas validated against actual responses
- [ ] Full test suite passes locally

## General Patterns

### Common CI Failure Categories

| Category | Frequency | Prevention |
|----------|-----------|-----------|
| Formatting (black/prettier) | High | Pre-commit hooks |
| Missing dependencies | Medium | Import scanning |
| Config drift (pytest.ini, eslint) | Medium | Template/checklist |
| Schema/contract mismatch | Low | Schema-first design |
| Environment differences (local vs CI) | Low | Docker-based CI |
