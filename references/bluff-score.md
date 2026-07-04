# Scoring — two axes

Bluff Check uses **two** heuristics, deliberately kept separate because they answer
different questions and pull in opposite directions:

- **Review-need** — should we do a second pass at all?
- **Bluff-safety** — if yes, is the fake-authority *bluff* a safe way to trigger it?

---

## 1. Review-need score

```
Review-need =
    context > 2000 tokens → +3
    output > 500 words    → +2
    reasoning_steps ≥ 3   → +3
    is_open_ended         → +2
    no_explicit_criteria  → +2
    is_extraction_task    → +2
    instruction_in_middle → +1
    conversation > 10 turns → +1

Score ≥ 4  → do a second pass
Score ≥ 7  → second pass + require external verification
```

| Factor | Points | Basis |
|--------|--------|-------|
| `context > 2000 tokens` | +3 | "Lost in the middle" — attention degrades for mid-context tokens (Liu et al., 2023), so the first draft likely dropped detail |
| `output > 500 words` | +2 | Long generations trend toward a "minimum viable" draft |
| `reasoning_steps ≥ 3` | +3 | Multi-step work skips intermediate steps |
| `is_open_ended` | +2 | Open tasks have no clear right/wrong bar |
| `no_explicit_criteria` | +2 | Without acceptance criteria the model takes the lowest-effort path |
| `is_extraction_task` | +2 | Extraction invites shortcuts |
| `instruction_in_middle` | +1 | Buried instructions sit in the low-attention zone |
| `conversation > 10 turns` | +1 | Early details get diluted over a long conversation |

Note: `context` and `conversation` **raise** review-need — a longer context makes the
draft *more* likely to need a pass. This is the opposite of their effect on bluff-safety
below, which is the whole point of splitting the two.

---

## 2. Bluff-safety score

The bluff is a fake authority signal. It is safe early, when little grounded state exists
to overturn, and gets riskier as the conversation accumulates verified context and prior
bluffs.

```
Start at SAFE, then apply:

conversation > 6 turns                              → downgrade one level
conversation > 12 turns                             → downgrade one level
already bluffed this session                        → downgrade one level
last bluff produced only confirmatory/cosmetic edits → NOT SAFE (stop for the session)
current output is consistent with already-verified context → NOT SAFE (contradiction guard)

Levels:
  SAFE     → use the authority bluff ("I reviewed it, there are problems, fix them")
  CAUTION  → neutral self-review prompt only (no fake authority)
  NOT SAFE → no bluff; rely on external checks / hand to the user
```

**Why it falls over turns.** A bluff late in a long conversation is interpreted against a
large base of already-established commitments; it is more likely to overturn something the
model had correctly grounded. And every bluff pollutes the shared context (see
Anti-pollution in SKILL.md), biasing later honest judgments.

**Turn count is a proxy.** The real variable is *"would this bluff contradict grounded,
verified context?"*. A fresh task at turn 20 may be SAFE; a turn-3 bluff that overturns
turns 1-2 may not be. Use turns as a cheap proxy but control the bluff with a
**session-level budget**, not a hard turn threshold.

---

## Design note & tuning

Neither score is a formal academic metric — both encode common LLM behavior into
actionable checklists, and are meant to be tuned, not treated as ground truth.

- **Review-need threshold:** strong models (GPT-4-class, Claude Sonnet/Opus) hold
  attention better → raise to ~6 to avoid over-triggering. Weaker models → lower to ~3.
- **Bluff-safety cadence:** models that are more sycophantic / more prone to churn → make
  the downgrades more aggressive (e.g. CAUTION after 3 turns), since pollution accrues faster.

---

## ⛔ Pre-filter: keyword tables

Run **before** either score. If any keyword matches, **skip** — subject to the code-task
exception below.

### Math / logic (hard block)

```
calculate, derive, prove, solve equation, math, logic puzzle,
arithmetic, formula, algebra, geometry, calculus, probability, statistics, determinant

计算, 推导, 证明, 验证等式, 解方程, 数学, 逻辑推理, 逻辑谜题,
算术, 公式, 代数, 几何, 微积分, 概率, 统计, 行列式
```

### Safety-critical (hard block)

```
delete file, modify database, execute command, chmod, drop table

删除文件, 修改数据库, 执行命令, 改权限, 删表
```

### User preference (hard block)

```
no review, skip, just answer, fine

不用审, 不用检查, 直接回答
```

---

## ⚠️ Code-task exception (important)

The math/logic block targets tasks whose **deliverable is a reasoning answer** (a proof,
a solved equation, a logic-puzzle answer). It must **not** fire on **code-generation
tasks**, even when they contain math keywords.

A task is a code task (→ math block does **not** apply) if it asks to write, implement,
refactor, fix, or debug code, or if it contains a code block. Signals:

```
write a function, implement, refactor, fix bug, debug, code, class, method
写函数, 实现, 重构, 修复, 调试, 代码, 函数
```

**Example:** "Write a function to compute the nth Fibonacci number" contains "compute"
but is a code task → **run the scores normally** (self-review helps: overflow, negative
inputs, memoization, typing). Blocking it would defeat the skill's whole purpose of
raising first-attempt success on code.

## Pre-filter priority

1. User preference (explicit "no review") → skip. Highest priority.
2. Safety-critical → skip (escalate to the user instead of reviewing).
3. Pure math / logic reasoning answer → skip (Huang et al., 2023) — **unless** it is a
   code task (see exception above).
4. Everything else → compute review-need, then bluff-safety.
