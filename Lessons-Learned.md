# Lessons Learned

Real debugging experiences from this portfolio.

## 目录

- [Quick Reference — 按分类查看](#quick-reference--按分类查看)
- **CI/CD 类**
  - [Case Study: PR #7 — 6 Bugs in One PR](#case-study-pr-7--6-bugs-in-one-pr) (ISS-001~006)
  - [Case Study: PR #23 — CI Workflows for 2 New Projects](#case-study-pr-23--ci-workflows-for-2-new-projects) (ISS-007~008)
- **环境与 Shell 类**
  - [Case Study: Issue #61 — Shell 变量被 Node.js 输出污染](#case-study-issue-61--shell-变量被-nodejs-输出污染) (ISS-010)
- [汇总统计](#汇总统计)
  - [Common CI Failure Categories](#common-ci-failure-categories)
  - [All Issues Summary](#all-issues-summary)

---

## Quick Reference — 按分类查看

| 分类 | Issues | 核心教训 |
|------|--------|----------|
| **代码格式** | ISS-001, ISS-002 | 提交前必须跑 linter（black/isort/flake8） |
| **依赖管理** | ISS-003, ISS-007 | 新依赖必须同步到 requirements.txt / package.json |
| **配置漂移** | ISS-004 | pytest marker、eslint 规则等配置必须同步 |
| **测试设计** | ISS-005, ISS-006 | 先验证实际响应，再写 contract schema |
| **测试数据** | ISS-008 | 数据完整性校验 + 防止 json-server 状态污染 |
| **环境差异** | ISS-010 | `$(cmd)` 输出必须清洗，子进程环境 ≠ 父进程 |

---

## CI/CD 类

### Case Study: PR #7 — 6 Bugs in One PR

**Context**: Adding contract tests to sid-iam-testing-platform triggered a cascade of 6 CI failures.

#### Timeline

| # | Error | Category | Root Cause | Time to Fix |
|---|-------|----------|------------|-------------|
| ISS-001 | `black --check` failed | Formatting | Files not formatted before commit | 2 min |
| ISS-002 | `isort --check-only` failed | Formatting | Import order wrong | 2 min |
| ISS-003 | `ModuleNotFoundError: jsonschema` | Dependency | Missing from requirements.txt | 3 min |
| ISS-004 | `'contract' not found in markers` | Config | pytest.ini missing marker declaration | 3 min |
| ISS-005 | SAML schema type mismatch | Test Design | Contract schema didn't match provider | 10 min |
| ISS-006 | OIDC userinfo 401 | Test Design | Headers vs query params mismatch | 10 min |

#### Key Takeaways

| Lesson | Prevention |
|--------|-----------|
| **Always run linters locally before push** | Add pre-commit hooks: `black`, `isort`, `flake8` |
| **New dependencies need requirements.txt update** | Review imports vs requirements before commit |
| **`--strict-markers` catches undeclared markers** | Register markers when adding new test categories |
| **Contract schemas must match actual API responses** | Write contract tests AFTER verifying actual response shape |
| **FastAPI parameter binding matters** | `def foo(x: str)` = query param, `def foo(x: str = Header())` = header |

#### Prevention Checklist

Before committing new test files:
- [ ] `black --check` passes
- [ ] `isort --check-only` passes
- [ ] `flake8` passes
- [ ] All imports are in `requirements.txt`
- [ ] All pytest markers are in `pytest.ini`
- [ ] Contract schemas validated against actual responses
- [ ] Full test suite passes locally

### Case Study: PR #23 — CI Workflows for 2 New Projects

**Context**: Adding CI workflows for api-testing-demo and selenium-demo revealed 2 more issues.

#### Timeline

| # | Error | Category | Root Cause | Time to Fix |
|---|-------|----------|------------|-------------|
| ISS-007 | `flake8: command not found` (exit 127) | Dependency | CI workflow used `flake8` but it wasn't in selenium-demo `requirements.txt` | 3 min |
| ISS-008 | Newman assertion failures (user missing `username`) | Test Data | db.json had incomplete records + nested array in todos + incomplete post | 30 min |

#### Root Cause Analysis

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

#### Key Takeaways

| Lesson | Prevention |
|--------|-----------|
| **CI tools must exist in dependency files** | Before writing a CI step, `grep <tool> requirements.txt` or `package.json` |
| **Run tests locally before pushing CI** | Execute every CI step locally in order |
| **Test data must be complete and valid** | Validate data schema before committing |
| **json-server mutates db.json** | Always `git checkout db.json` before tests |

#### Prevention Measures Implemented

| Layer | Measure | File |
|-------|---------|------|
| Pre-commit | `npm run db:reset` before lint-staged | `.husky/pre-commit` |
| Lint-staged | Validate all users have `username` | `.lintstagedrc.json` |
| Git | `db.json merge=ours` | `.gitattributes` |
| CI | `git checkout db.json` before json-server | `api-testing-ci.yml` |

#### Why Were These Missed?

The existing CLAUDE.md checklist only covered **Python projects**. It didn't address:
1. Writing CI workflows (verify deps exist)
2. Node.js projects (run Newman locally)
3. Test data validation

**Fix**: Expanded CLAUDE.md checklist to cover Python, Node.js, and CI workflow writing — with each rule linked to the ISS that prompted it.

---

## 环境与 Shell 类

### Case Study: Issue #61 — Shell 变量被 Node.js 输出污染

**Context**: `preflight-check.sh` 的内存检查在 `MEM_MIN_GB=0` 时判定失败，5297 MB ≥ 0 MB 应该 PASS 却进入了 ❌ 分支。

#### 现象

```
Available: 5297 MB  (required: 0 MB / 0 GB)
❌ Available Memory 5297 MB below threshold 0 MB (0 GB)
```

- 间歇性复现（不是每次都失败）
- echo 输出看起来正常，但 bash `-ge` 整数比较失败

#### Root Cause

```bash
# 原代码 — 信任 node -e 只输出一个数字
MEM_AVAIL_MB=$(node -e "..." 2>/dev/null || echo "0")
```

Jest 运行测试时，`process.env` 被传递给子进程。`NODE_OPTIONS` 等环境变量导致 Node.js 输出 warning 或额外文本，`MEM_AVAIL_MB` 包含非数字内容，bash `-ge` 比较行为异常。

#### Fix

```bash
# 修复后 — 防御性清洗
MEM_AVAIL_MB=$(node -e "..." 2>/dev/null | tail -1 | tr -dc '0-9' || echo "0")
MEM_AVAIL_MB="${MEM_AVAIL_MB:-0}"
```

| 措施 | 作用 |
|------|------|
| `tail -1` | 只取最后一行，过滤 Node.js warning |
| `tr -dc '0-9'` | 只保留数字，过滤隐藏字符 |
| `${VAR:-0}` | 空值兜底 |

#### Why Was This Missed?

| 原因 | 说明 |
|------|------|
| 环境差异 | 手动运行时 node 环境干净；Jest 子进程继承 `NODE_OPTIONS` 等变量 |
| 间歇性 | 只在特定环境变量组合下复现，常规测试不触发 |
| 边界值遗漏 | 只测了 `MEM_MIN_GB=2/4`，没覆盖 `=0` 的边界 |
| Shell 隐性假设 | `$(command)` 默认信任输出是纯净的——这是常见陷阱 |

#### Key Takeaways

| Lesson | Prevention |
|--------|-----------|
| **`$(cmd)` 捕获数值必须清洗输出** | `tail -1 \| tr -dc '0-9'` + 空值兜底 |
| **边界值 0 必须作为测试用例** | 0 是最容易暴露隐性假设的值 |
| **子进程环境 ≠ 父进程环境** | Jest/CI 会注入额外环境变量，测试时需考虑 |

---

## 汇总统计

### Common CI Failure Categories

| Category | Frequency | Prevention | Issues |
|----------|-----------|-----------|--------|
| Formatting (black/prettier) | High | Pre-commit hooks | ISS-001, ISS-002 |
| Missing dependencies | Medium | grep deps before CI + import scanning | ISS-003, ISS-007 |
| Config drift (pytest.ini, eslint) | Medium | Template/checklist | ISS-004 |
| Schema/contract mismatch | Low | Schema-first design | ISS-005, ISS-006 |
| Test data integrity | Low | Lint-staged validation + db:reset | ISS-008 |
| Environment differences (local vs CI) | Low | Docker-based CI, sanitize `$(cmd)` output | ISS-010 |

### All Issues Summary

| ID | PR/Issue | Project | 分类 | Root Cause |
|----|----------|---------|------|------------|
| ISS-001 | PR #7 | sid-iam | 代码格式 | black not run before commit |
| ISS-002 | PR #7 | sid-iam | 代码格式 | isort not run before commit |
| ISS-003 | PR #7 | sid-iam | 依赖管理 | jsonschema missing from requirements.txt |
| ISS-004 | PR #7 | sid-iam | 配置漂移 | pytest marker not registered |
| ISS-005 | PR #7 | sid-iam | 测试设计 | Contract expected string, provider returns object |
| ISS-006 | PR #7 | sid-iam | 测试设计 | headers= vs params= mismatch |
| ISS-007 | PR #23 | selenium | 依赖管理 | flake8 missing from requirements.txt |
| ISS-008 | PR #23 | api-testing | 测试数据 | db.json incomplete records + nested array |
| ISS-010 | Issue #61 | perf-platform | 环境差异 | node -e output polluted by Jest env vars |
