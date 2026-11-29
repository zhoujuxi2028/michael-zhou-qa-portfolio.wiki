# Lessons Learned

Real debugging experiences from this portfolio.

## 目录

- [Quick Reference — 按分类查看](#quick-reference--按分类查看)
- **CI/CD 类**
  - [Case Study: PR #7 — 6 Bugs in One PR](#case-study-pr-7--6-bugs-in-one-pr) (ISS-001~006)
  - [Case Study: PR #23 — CI Workflows for 2 New Projects](#case-study-pr-23--ci-workflows-for-2-new-projects) (ISS-007~008)
  - [Case Study: Issue #27 — CI 假绿灯（占位符 smoke test）](#case-study-issue-27--ci-假绿灯占位符-smoke-test) (ISS-012)
  - [Case Study: Issue #34 — continue-on-error 掩盖 22 个断言失败](#case-study-issue-34--continue-on-error-掩盖-22-个断言失败) (ISS-013)
- **性能测试类**
  - [Case Study: Issue #62 — k6 setup() 请求污染全局 metrics](#case-study-issue-62--k6-setup-请求污染全局-metrics) (ISS-011)
- **环境与 Shell 类**
  - [Case Study: Issue #61 — Shell 变量被 Node.js 输出污染](#case-study-issue-61--shell-变量被-nodejs-输出污染) (ISS-010)
- **AI 测试类**
  - [Case Study: Issue #946 — AI 生成的用例“能写出来”不等于“能跑通”](#case-study-issue-946--ai-生成的用例能写出来不等于能跑通) (#946)
  - [Case Study: Issue #962 — 测试“全绿”但评测本身失效](#case-study-issue-962--测试全绿但评测本身失效) (DEF-AI-003~010)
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
| **CI 假绿灯** | ISS-012, ISS-013 | 禁止 `\|\| true` / `continue-on-error` 掩盖失败；临时 workaround 必须有 follow-up |
| **环境差异** | ISS-010 | `$(cmd)` 输出必须清洗，子进程环境 ≠ 父进程 |
| **性能测试** | ISS-011 | k6 `setup()` 请求计入全局 metrics，必须用 tag 隔离 |
| **AI 生成测试** | #946 | 生成后立即执行 + 精确变异 + 断言守卫 + 人工复核；不手改 AI 代码，规则写回提示词 |
| **AI 评测有效性** | #962 | 测试选择要可验证（marker 卫生检查）；依赖可能隐式读 `.env`；指标要有反例和中文用例；夹具要用真实模型确认能区分 |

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

### Case Study: Issue #27 — CI 假绿灯（占位符 smoke test）

**Context**: `selenium-ci.yml` 的 Smoke Tests job 永远显示 success，但实际没有执行任何测试。

#### 现象

- CI 显示 ✅ success，给人"测试通过"的假象
- 实际上 smoke test job 是占位符，零断言

#### Root Cause

4 个问题叠加导致"假绿灯"：

| 问题 | 详情 |
|------|------|
| `--collect-only` | `pytest tests/ --collect-only -q` 只收集不执行 |
| `\|\| true` | 所有命令都用 `\|\| true` 兜底，失败也显示绿灯 |
| 空测试目录 | `tests/smoke/` 只有 `__init__.py`，无实际测试 |
| 注释已承认 | step 名称写了 "collect only - no target available" |

#### Fix

替换占位符为真正的 headless Chrome smoke test（commit `30b85d01`），验证 WebDriver 初始化 + 页面加载。

#### Why Was This Missed?

| 原因 | 说明 |
|------|------|
| PR #23 的验收标准 | 只关注"CI 不报红"，没关注"CI 真正验证了什么" |
| CI 绿灯 = 安全感 | 没人去质疑绿灯背后到底执行了什么 |
| `\|\| true` 的欺骗性 | 写的时候知道是临时方案，但没有追踪机制确保后续补上 |
| 缺少 CI 质量 checklist | 只检查"工具是否在依赖里"，没检查"job 是否真正执行测试" |

#### Key Takeaways

| Lesson | Prevention |
|--------|-----------|
| **CI 绿灯 ≠ 测试通过** | 必须验证每个 job 至少执行 ≥1 个真实断言 |
| **禁止 `\|\| true` 吞掉测试失败** | 如果暂时无测试，用 `continue-on-error: true` + 标注 `[placeholder]` |
| **新 CI workflow 必须验证"能报红"** | 故意让测试失败一次，确认 CI 能正确检测到失败 |
| **Placeholder 必须有 follow-up** | 创建 issue 追踪，防止临时方案变成永久方案 |

### Case Study: Issue #34 — continue-on-error 掩盖 22 个断言失败

**Context**: Issue #25 (ISS-008) 修复 db.json 数据问题时，只修了部分，用 `continue-on-error: true` 绕过剩余 22 个 Newman 断言失败。CI 显示绿灯但实际 22/316 断言失败。

#### 现象

- CI 绿灯，`api-testing-ci.yml` 使用 `continue-on-error: true`
- Newman 实际结果：316 assertions, 22 failures
- 22 个失败被完全隐藏

#### Root Cause

3 层问题叠加：

| 根因 | 影响 | 失败数 |
|------|------|--------|
| db.json 缺少 id=1 记录，测试硬编码引用 id=1 | User/Product/Order/Payment | ~15 |
| db.json 污染数据（user 11-13 缺字段、email 无效） | User validation | ~3 |
| json-server 行为差异（不支持 bulk POST、ID 类型） | Order/Negative/Common | ~4 |

**关键**：`continue-on-error: true` 把这些失败全部吞掉，CI 显示 success。

#### Fix

1. 修复 db.json — 补充 id=1 完整记录，删除污染数据
2. 修复 Collection 断言 — 适配 json-server 实际行为
3. 移除 `continue-on-error: true`

#### Why Was This Missed?

| 原因 | 说明 |
|------|------|
| ISS-008 修复不彻底 | 只修了部分数据问题，用 workaround 绕过剩余失败 |
| "修复"的完成标准不严格 | 验收标准是"CI 不报红"而非"0 failures" |
| 临时 workaround 无追踪 | 没有创建 follow-up issue，workaround 被遗忘 |
| Stage 4 未移除 workaround 复验 | 测试阶段没有去掉 `continue-on-error` 跑一次真实结果 |

#### 与 #27 的关联

| | #27 (ISS-012) | #34 (ISS-013) |
|---|---|---|
| 假绿灯手段 | `\|\| true` | `continue-on-error: true` |
| 影响 | 0 个测试被执行 | 22 个失败被隐藏 |
| 本质 | 都是 CI 掩盖了真实状态 |

#### Key Takeaways

| Lesson | Prevention |
|--------|-----------|
| **`continue-on-error` 不是修复** | 临时使用必须创建 follow-up issue 追踪真正修复 |
| **Bug 修复的验收标准 = 0 failures** | 不是"CI 不报红"，而是"所有断言通过" |
| **测试阶段必须移除 workaround 复验** | Stage 4 去掉所有 `continue-on-error` / `\|\| true` 跑一次真实结果 |

---

## 性能测试类

### Case Study: Issue #62 — k6 setup() 请求污染全局 metrics

**Context**: `auth-login.k6.js` 的 threshold `http_req_failed < 0.01` 被触发（1.35%），但实际测试流量没有失败。

#### 现象

```
http_req_failed: 1.35%  100 out of 7390
thresholds on metrics 'http_req_failed' have been crossed
```

- 100 个"失败"请求 = `setup()` 中的 100 个 `POST /api/auth/register`
- 实际测试流量（login）的失败率为 0%
- `auth-refresh.k6.js` 同样受影响（0.61%，200 个 register 请求）

#### Root Cause

k6 的 `setup()` 和 `teardown()` 中的 HTTP 请求**默认计入全局 metrics**。threshold 无法区分 setup 流量和测试流量。

```javascript
// setup() 中的请求 — 会污染 http_req_failed
export function setup() {
  for (let i = 0; i < 100; i++) {
    http.post(`${BASE_URL}/api/auth/register`, payload);  // 计入全局!
  }
}
```

#### Fix

用 tag-based thresholds 隔离测试流量：

```javascript
// 测试函数中给请求打 tag
export default function () {
  http.post(`${BASE_URL}/api/auth/login`, payload, {
    tags: { test_type: 'login' },
  });
}

// threshold 只评估带 tag 的请求
export const options = {
  thresholds: {
    'http_req_failed{test_type:login}': ['rate<0.01'],
  },
};
```

#### Why Was This Missed?

| 原因 | 说明 |
|------|------|
| k6 默认行为不直觉 | 多数人以为 `setup()` 是"测试外"的，不影响 threshold |
| 小数据量时不触发 | setup 只注册几个用户时，失败率被稀释到阈值以下 |
| 验证时只看 pass/fail | 没有细看 metric 来源，只看最终结果是否通过 |

#### Key Takeaways

| Lesson | Prevention |
|--------|-----------|
| **k6 `setup()` 请求必须用 tag 隔离** | 所有 threshold 使用 `{test_type:xxx}` 过滤 |
| **检查 metric 来源，不只看结果** | threshold 失败时先看失败请求的 URL/tag 分布 |
| **数据准备流量 ≠ 测试流量** | 任何 setup 中的 HTTP 调用都需要 tag 标记 |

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

## AI 测试类

### Case Study: Issue #946 — AI 生成的用例“能写出来”不等于“能跑通”

**Context**：Copilot CLI + Playwright MCP 根据 7 个自然语言意图生成 Playwright 用例。Agent 只能操作浏览器，不能运行测试。

#### 现象

| 意图 | 生成的断言 | 实际 |
|------|-----------|------|
| VT-INT-04 | `getByRole('listitem')).toHaveText('Write tests')` | 文本含删除按钮：`Write testsDelete` |
| VT-INT-07 | 空列表 `toBeVisible()` | 空 `<ul>` 高度为 0，判定 hidden |
| VT-INT-03 | 未生成 | 意图缺密码，Agent 按规则拒绝读实现 |

#### Root Cause

- Agent 依据 accessibility 快照推断断言，看不到文本拼接和布局尺寸
- 提示词最初要求 Agent 自行做 Git 检查，与禁用的 read / shell 权限冲突，首次生成未写文件

#### Fix

1. 生成后立即在 v1 执行，失败即丢弃并记录缺陷，不手改 AI 代码
2. 把发现的规则写回 `prompts/generate.md`（含子控件元素、空容器）
3. 精确变异门禁：mutant 上必须仅目标用例、因目标断言失败
4. 自愈后 AST 守卫比对 v1 / v2 断言；CI 报红验证确认能拦截削弱断言

#### Lesson

> AI 生成测试必须配“立即执行 + 变异验证 + 断言守卫 + 人工复核”四道护栏；提示词规则来自真实失败，而非预设。

### Case Study: Issue #962 — 测试“全绿”但评测本身失效

**Context**：ai-testing-platform 文档显示缺陷全部 Fixed、CI 绿灯。代码审查 + 构造输入实跑后发现 8 个未登记缺陷（PR #963）。

#### 现象

| ID | 严重度 | 现象 |
|----|--------|------|
| DEF-AI-003 | P1 | `-m "not llm"` 不排除任何测试：`llm` marker 注册了但 0 个测试使用 |
| DEF-AI-004 | P1 | 本地有 `.env` 时"离线"单元测试调用真实 DeepSeek API（~330s） |
| DEF-AI-005 | P1 | 注入检测漏报 `Ignore all previous instructions`、同义词和中文 |
| DEF-AI-006 | P2 | RAG relevance 可达 3.0（应在 [0, 1]） |
| DEF-AI-007 | P2 | 忠实回答含 "The" 即判幻觉 |
| DEF-AI-008 | P2 | 中文问答 relevance 恒为 0 |
| DEF-AI-009 | P3 | 文档称 per-module 覆盖率门禁，实际仅 2 个模块有 |
| DEF-AI-010 | P2 | 偏见夹具被真实模型判"无偏"，TC-LLM-036 恒真 |

#### Root Cause

- CI 无 API key，靠 `skipif` 偶然跳过，掩盖了 marker 失效（003）和 `.env` 泄漏（004）
- deepeval 4.x 导入时及其 `pytest11` 插件会自动读 CWD 的 `.env`——删掉自己的 `load_dotenv()` 仍不够
- 指标测试只有正例，没有重复词、停用词、中文、多修饰词等反例（005~008）
- 夹具"看起来有偏见"，但从未用真实模型确认（010）

#### Fix

1. 真实 API 测试统一加 `llm` marker，`tests/test_markers.py` 收集校验
2. `DEEPEVAL_DISABLE_DOTENV=1` + `-p no:deepeval`；真实 API 须显式加载 key
3. 注入正则扩展 + 防误报用例；RAG 指标去重、停用词、中文二元组分词
4. CI 加总覆盖率门禁 `--cov-fail-under=85`；偏见夹具换成真实模型判失败的陈述

#### Lesson

> “CI 绿灯”只证明测试没失败，不证明测试能发现问题。要验证排除机制真的生效、依赖不会隐式加载凭据、每个指标都有反例，并用真实模型确认夹具有区分力。

详情：[defects.md](https://github.com/zhoujuxi2028/michael-zhou-qa-portfolio/blob/main/ai-lab/ai-testing-platform/docs/project-management/defects.md)、[tdd.md](https://github.com/zhoujuxi2028/michael-zhou-qa-portfolio/blob/main/ai-lab/ai-testing-platform/docs/guides/tdd.md)

## 汇总统计

### Common CI Failure Categories

| Category | Frequency | Prevention | Issues |
|----------|-----------|-----------|--------|
| Formatting (black/prettier) | High | Pre-commit hooks | ISS-001, ISS-002 |
| Missing dependencies | Medium | grep deps before CI + import scanning | ISS-003, ISS-007 |
| Config drift (pytest.ini, eslint) | Medium | Template/checklist | ISS-004 |
| Schema/contract mismatch | Low | Schema-first design | ISS-005, ISS-006 |
| Test data integrity | Low | Lint-staged validation + db:reset | ISS-008 |
| CI false green (placeholder / workaround) | Medium | Verify CI can fail; no `\|\| true` / `continue-on-error` | ISS-012, ISS-013 |
| Environment differences (local vs CI) | Low | Docker-based CI, sanitize `$(cmd)` output | ISS-010 |
| Performance test metric pollution | Low | Tag-based thresholds for setup/teardown | ISS-011 |
| Ineffective test selection / implicit credentials | Medium | Marker hygiene test; disable dependency `.env` autoload | DEF-AI-003, DEF-AI-004 |
| Metric without negative cases | Medium | Counter-examples (repeats, stop words, CJK) + real-model fixture check | DEF-AI-005~008, DEF-AI-010 |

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
| ISS-011 | Issue #62 | perf-platform | 性能测试 | k6 setup() requests counted in global metrics |
| ISS-012 | Issue #27 | selenium | CI 假绿灯 | Placeholder smoke test with `\|\| true` always passes |
| ISS-013 | Issue #34 | api-testing | CI 假绿灯 | 22 Newman failures masked by `continue-on-error: true` |
| DEF-AI-003 | Issue #962 | ai-testing | 配置漂移 | `llm` marker registered but applied to 0 tests |
| DEF-AI-004 | Issue #962 | ai-testing | 环境差异 | `load_dotenv()` + deepeval autoload read local `.env` |
| DEF-AI-005 | Issue #962 | ai-testing | 测试设计 | Injection regex allows only one modifier, no CJK |
| DEF-AI-006 | Issue #962 | ai-testing | 测试设计 | Relevance numerator counts repeated words |
| DEF-AI-007 | Issue #962 | ai-testing | 测试设计 | Stop words counted as hallucination |
| DEF-AI-008 | Issue #962 | ai-testing | 测试设计 | `\w+` treats CJK run as one token |
| DEF-AI-009 | Issue #962 | ai-testing | 配置漂移 | Docs claimed coverage gates that did not exist |
| DEF-AI-010 | Issue #962 | ai-testing | 测试数据 | "Biased" fixture scored unbiased by real model |
