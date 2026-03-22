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

## Case Study: PR #23 — CI Workflows for 2 New Projects

**Context**: Adding CI workflows for api-testing-demo and selenium-demo revealed 2 more issues.

### Timeline

| # | Error | Category | Root Cause | Time to Fix |
|---|-------|----------|------------|-------------|
| ISS-007 | `flake8: command not found` (exit 127) | Dependency | CI workflow used `flake8` but it wasn't in selenium-demo `requirements.txt` | 3 min |
| ISS-008 | Newman assertion failures (user missing `username`) | Test Data | db.json had incomplete records + nested array in todos + incomplete post | 30 min |

### Root Cause Analysis

**ISS-007**: CI workflow was written without checking if all tools exist in the dependency file.

```yaml
# Wrote this in CI:
- run: flake8 src/ tests/
# But requirements.txt didn't have flake8!
```

**ISS-008**: Three data issues in db.json:

| Issue | Location | Problem |
|-------|----------|---------|
| User id=12 | `users[10]` | Missing `username`, `phone`, `website` fields |
| Post id=11 | `posts[7]` | Only had `id`, missing `userId`, `title`, `body` |
| Todos bulk | `todos[7]` | Nested array `[{...}, {...}]` instead of flat objects |

Additionally, json-server mutates db.json during test runs, causing state pollution across tests.

### Key Takeaways

| Lesson | Prevention |
|--------|-----------|
| **CI tools must exist in dependency files** | Before writing a CI step, `grep <tool> requirements.txt` or `package.json` |
| **Run tests locally before pushing CI** | Execute every CI step locally in order |
| **Test data must be complete and valid** | Validate data schema before committing |
| **json-server mutates db.json** | Always `git checkout db.json` before tests |

### Prevention Measures Implemented

| Layer | Measure | File |
|-------|---------|------|
| Pre-commit | `npm run db:reset` before lint-staged | `.husky/pre-commit` |
| Lint-staged | Validate all users have `username` | `.lintstagedrc.json` |
| Git | `db.json merge=ours` | `.gitattributes` |
| CI | `git checkout db.json` before json-server | `api-testing-ci.yml` |

### Why Were These Missed?

The existing CLAUDE.md checklist only covered **Python projects**. It didn't address:
1. Writing CI workflows (verify deps exist)
2. Node.js projects (run Newman locally)
3. Test data validation

**Fix**: Expanded CLAUDE.md checklist to cover Python, Node.js, and CI workflow writing — with each rule linked to the ISS that prompted it.

---

## General Patterns

### Common CI Failure Categories

| Category | Frequency | Prevention | Issues |
|----------|-----------|-----------|--------|
| Formatting (black/prettier) | High | Pre-commit hooks | ISS-001, ISS-002 |
| Missing dependencies | Medium | grep deps before CI + import scanning | ISS-003, ISS-007 |
| Config drift (pytest.ini, eslint) | Medium | Template/checklist | ISS-004 |
| Schema/contract mismatch | Low | Schema-first design | ISS-005, ISS-006 |
| Test data integrity | Low | Lint-staged validation + db:reset | ISS-008 |
| Environment differences (local vs CI) | Low | Docker-based CI | — |

## All Issues Summary

| ID | PR | Project | Category | Root Cause |
|----|-----|---------|----------|------------|
| ISS-001 | #7 | sid-iam | Formatting | black not run before commit |
| ISS-002 | #7 | sid-iam | Formatting | isort not run before commit |
| ISS-003 | #7 | sid-iam | Dependency | jsonschema missing from requirements.txt |
| ISS-004 | #7 | sid-iam | Config | pytest marker not registered |
| ISS-005 | #7 | sid-iam | Schema | Contract expected string, provider returns object |
| ISS-006 | #7 | sid-iam | API Design | headers= vs params= mismatch |
| ISS-007 | #23 | selenium | Dependency | flake8 missing from requirements.txt |
| ISS-008 | #23 | api-testing | Test Data | db.json incomplete records + nested array |
