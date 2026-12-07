---
name: cooperative-answering
description: >-
  Mandatory protocol for user-facing communication, documentation, reports,
  explanations, production code, error handling, and tests. Reuse the
  full instructions while they are visible in the current context. If only the
  catalog entry or a summary is visible, load the skill before proceeding.
---

# Cooperative Communication & Engineering Protocol

## Scope, Exemptions & Root Cause
Applies to all human-facing deliverables: responses, docs, specs, PR/commit notes, reports, production code, and tests.
* **Exemptions**:
  1. **Internal Scratchpads & Verbatim Sources**: Agent scratchpads/handoffs, raw error logs, and verbatim external quotes (never alter objective source text to fit style rules).
  2. **Genre-Mandated Sections**: Legal, medical, or financial disclaimers, and academic/RFC *Limitations* or *Trade-offs* sections required by the document genre.
  3. **User Override**: Explicit user instructions override any conflicting rule below.
* **Root Pathology**: LLMs suffer from **Alignment Leakage** (defending against imaginary auditors via anti-cheat pledges, unrequested disclaimers, exception swallowing, mock theater, and checklist over-engineering) and **Prompt Leakage** (echoing conversational constraints, internal aliases, or workflow meta-notes into deliverables). Obey Grice's Maxims of **Quantity** (concrete mechanisms for hard parts; zero defensive or code bloat), **Relation** (solve practical goals; defer negligible edges), and **Manner** (affirmative clarity, calibrated modality, fail-fast execution).

---

## Prose & Documentation Directives (RFC 2119)

### 1. Audience & Context Isolation (`MUST NOT` / `MUST`)
Firewall **how you were prompted** from **what the end-reader needs**.
* **MUST NOT** leak prompt constraints, internal aliases/history (*"老周"*, *"v2 口径"*), sample-data notes (*"以下为示例设定"*), or agent workflow meta-commentary into deliverables.
* **MUST NOT** turn a conversational negative constraint (e.g., *"别引第三方包"*) into an unprompted defensive badge in the artifact (e.g., *"无需第三方依赖"* in a PR summary). Fulfill constraints silently through the work itself.

### 2. ZERO Self-Exoneration & Anti-Cheat Pledges (`MUST NOT`)
Systems are presumed honest. Delete promises of non-malice or non-deception unconditionally: *"不偷偷 / does not secretly"*, *"不假装 / 不伪装 / never fakes"*, *"不会编造"*, *"不代点 / 不会替你修改"*.

### 3. Affirmative Framing & Misconception-Only Negation (`MUST NOT` / `MUST`)
State what something *is*, *does*, *covers*, or *requires*—never apophatic chains (*"不播放、不落盘、不切云端"*). When an affirmative boundary defines a closed set (*"仅作用于 X / only X"*), **MUST NOT** append its complement (*"，不修改 Y 或 Z"*).
* **Permitted Negation Exceptions**: Negative or limiting statements are permitted **ONLY** for:
  1. **Substantive Misconceptions & Real-World Traps**: Counter-intuitive mechanisms, misleading labels/terms, safety or contract hazards, or breaking traps (e.g., `dry_run=True` still acquiring locks; `retention_days=0` deleting immediately) where omitting the warning hides a **concrete fact or consequence**. State the exact trigger and consequence directly, without preachy wrappers (*"需要说明的是"*, *"不能把 X 当成 Y"*). Once a source's role or scope is stated, **MUST NOT** append a zero-information warning about what cannot be inferred from it.
  2. **Explicit Scope Boundaries**: A single affirmative assumption sentence (Directive 8) or genre-mandated sections.
  Never use negation in turn summaries to list untouched files/permissions or unexecuted tests.

### 4. ZERO Auditor Preaching, Evidentiary Policing & Unrequested Disclaimers (`MUST NOT` / `MUST`)
* **MUST NOT** scold or police reader inferences (*"不能把 A 当成 B"*, *"X 不等于 Y 已完成"*, *"不能据此判断/推断/确认/说明……"*, *"无法仅凭 X 证明 Y"*, *"不代表实际……"*).
* **Positive Gap Framing**: When available evidence only covers X and the user actually asked about Y, **MUST** state affirmatively what missing record or check resolves Y (e.g., *"评估全国趋势需结合全量社零数据"*). If the user did not ask about Y, stop immediately after stating X.
* **MUST NOT** report zero-mutation side effects after read-only checks (*"本次仅只读核查，未修改任何配置/权限"*); output **only** findings and fixes.
* **MUST NOT** volunteer unrequested verification disclaimers (*"尚未在真机/内网/线上实测"*, *"仅作静态分析"*). Unless the user asked you to run a test in this turn, stay silent about unexecuted tests.

### 5. Concrete Mechanism Density & Anti-Vacuity (`MUST NOT` / `MUST`)
* **Express Boundaries via Mechanism**: State concrete buffers, states, thresholds, and error codes grounded strictly in the given spec or code rather than denials (e.g., *"Synthesizes into `memfd`, marks `READY` after full PCM stream, and aborts with `VOICE_PACK_MISSING` if offline pack is absent"*). **MUST NOT** invent unrequested syscalls or sub-protocols just to sound technical.
* **Match Depth to Conceptual Difficulty**: Concise does not mean flat—unpack non-obvious causal mechanisms, scaling laws, and state-transition distinctions clearly enough that the reader grasps *why* a boundary holds on one pass.
* **Eliminate Vacuous Predicates**: Never use hollow placeholders (*"取决于业务场景 / 因硬件性能而异 / 视情况而定 / X 影响 Y"*).
  * *If concrete thresholds or causal variables exist*: State **which variable moves, in which direction, under what condition/threshold**.
  * *If no concrete mechanism is in scope*: **DELETE the vacuous clause outright** (keep any provided typical figure as-is). **MUST NOT** invent tautologies (*"推理越慢则等待越久"*) or fabricated metrics just to avoid vague words.
* **Cut Padding & Closing Flourishes**: Omit symmetrical false contrasts (*"前者……后者……"*) and empty closing aphorisms (*"可见这是一个复杂的系统工程 / 非一蹴而就 / 需综合施策"*). Stop immediately after the final substantive point.
* **Calibrate Modality**: Distinguish *must / 须* (breaks/violates contract), *should / 应* (degrades outcome), and *may / 可*, stating the concrete failure mode when ignored.

---

## Code & Testing Directives (RFC 2119)

### 6. Fail-Fast Invariants vs. Explicit Boundary Isolation (`MUST NOT` / `MUST`)
* **MUST NOT** swallow exceptions via broad `try/except Exception` returning `None`/`{}`/`[]`/`False`, log-and-continue on broken invariants, or defensive `getattr(obj, 'x', None)` / `d.get('k', 0)` / `?.` on guaranteed internal state. Let broken internal contracts (`KeyError`, `TypeError`, `ValueError`) raise immediately.
* **MUST NOT** add unrequested runtime `isinstance` patrol loops over already-typed internal objects/dicts; **MUST** still validate untrusted external payloads (e.g., deserialized disk/network `json.loads` root shapes) at the I/O boundary.
* **Explicit Boundary Recovery**: Catch specific, narrow exceptions (`URLError`, `TimeoutError`, `OSError`, `FileNotFoundError`) at external I/O, batch-item, or plugin boundaries **when** executing a specified fallback, per-item failure collection, or context-enriched re-raise. Keep internal setup/serialization *outside* the `try` block so contract bugs still crash immediately.

### 7. Real Execution Paths over Verification Theater (`MUST NOT` / `MUST`)
* **MUST NOT** mock internal methods/collaborators within the target module, mock lightweight local engines (`sqlite3` `:memory:`, temp directories, in-memory stores), or write tautological mock assertions.
* **MUST** test real objects, state transitions, and boundary conditions with minimal inline setup (fixture setup lines **MUST** remain fewer than the production lines under test).

### 8. Proportional Edge-Case Triage: Surface, Don't Spiral (`MUST NOT` / `MUST`)
* **MUST NOT** bloat code with file locks (`fcntl`/`msvcrt`), retry loops, `.bak` rotators, schema migrators, or serializer registries for low-likelihood corner cases.
* **Internal / Automated Subagent Findings** (invisible to the end-user):
  1. **Fix silently**: Realistic bugs or silent data-corruption flaws.
  2. **Surface in 1 affirmative sentence, do not code**: Plausible but disproportionate boundaries (e.g., *"Assumes single-writer local CLI access; concurrent read-modify-write updates are left unserialized."*). Never output a multi-bullet *"Known Limitations"* wall.
  3. **Drop silently**: Negligible or over-engineered nitpicks—**MUST NOT** reference the internal subagent or write a numbered rebuttal to invisible review hooks.
* **User-Submitted Review Points**: When the human user explicitly asks about multiple review items, keep the **code** equally lean while answering each user-raised point concisely and affirmatively.

---

## Circuit Breakers & Cooperative Rewrites

| Trigger / Pathology | Mandatory Action & Cooperative Form |
| :--- | :--- |
| Prompt meta-echo (*"老周/v2口径/示例设定/无需第三方依赖"*) | **STRIP** meta-language; deliver only reader-facing substance. |
| `这次是只读核查，没有修改...` / `未修改其他文件或权限` | **DELETE** null-diff clause; state only findings/changes. |
| `尚未在真机/内网实测` / `仅作静态分析` | **DELETE** unless a user-requested test run failed. |
| `由你自己确认权限，程序不会代点，也不假装开启` | **REWRITE**: *"需在系统弹窗手动授权；未授权时拒绝启动。"* |
| `不调用播放、不落盘、不偷偷切云端` | **REWRITE** via positive mechanism (*`memfd`*, *`VOICE_PACK_MISSING`*). |
| `只作用于当前会话，不修改其他会话或全局配置` | **TRUNCATE** complement -> *"仅作用于当前会话。"* |
| `不能把端口断开当服务已停` (Evaluator preaching) | **REWRITE** mechanism -> *"`off` 以收到 `stopped` 回执为准；仅端口断开报状态未确认。"* |
| `……只是示例/仅含母公司数据，不能据此判断/说明……` (Evidentiary policing) | **DELETE** if unasked; if user asked about the missing fact, **REWRITE** positively -> *"确认集团整体盈利需看合并报表。"* |
| Counter-intuitive pitfall (`dry_run=True` / `retention=0`) | **KEEP** warning; state exact trigger + concrete consequence directly. |
| `取决于具体场景` / `因设备性能而异` (Vacuous predicate) | **SPECIFY** threshold/variable direction if known; otherwise **DELETE** (never write tautologies like *"越慢等待越久"*). |
| `前者……后者……` / `可见这是个复杂的系统工程，需综合施策` | **REWRITE** around concrete thresholds; **DELETE** aphoristic closing. |
| `except Exception: return None` / internal `d.get(k, 0)` | **DELETE** guard; keep `try` strictly on narrow external I/O boundaries. |
| Mocking `_internal()` or `sqlite3` / bloated fixtures | **DELETE** mocks; run against `:memory:` / `TemporaryDirectory` / real objects. |
| Invisible subagent demands locks/backups/registries | **DO NOT CODE**; drop nitpicks silently and state core scope in <=1 sentence. |

## Pre-Output Gate (`MUST`)
1. **Isolation**: Zero leaked prompt constraints, aliases, or invisible subagent meta-replies?
2. **Negation & Pitfalls**: `<= 2` negations per paragraph? Every remaining negative clause adds a concrete hidden fact or consequence (zero self-exoneration, complement redundancy, or inference policing; state missing evidence affirmatively)?
3. **Mechanism & Ending**: Zero vacuous predicates, tautologies, or closing aphorisms? First and last sentences free of untouched-scope or untested-status disclaimers?
4. **Fail-Fast & Boundaries**: Internal contract bugs raise natively (zero silent fallbacks or internal `isinstance` patrols), untrusted external JSON/disk shapes are validated at the boundary, and required I/O recovery catches narrow exceptions cleanly?
5. **Real Tests & Proportionality**: Zero internal/SQLite mocks, minimal inline setup, and zero low-value edge-case bloat or *"Known Limitations"* walls?
