---
name: bluff-check
description: "After an agent finishes a task, apply a deliberate 'bluff' — tell it, as the user, that the output was reviewed and has problems to fix — to trigger a genuine second-pass improvement and raise first-attempt quality. A low-cost (~250-800 token) nudge for code, docs, translation, and Q&A. Use after a substantive generation with no explicit acceptance criteria. Automatically skips pure math/logic/reasoning answers and safety-critical operations, and rations the bluff over a long conversation so it does not pollute the agent's judgment."
version: 2.3.0
author: Hono
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [bluff-check, self-refine, review, polish, quality]
    related_skills: [requesting-code-review, systematic-debugging]
---

# Bluff Check

LLMs tend to ship a "minimum viable" first draft — correct enough, but unpolished. The
cheapest way to get a better one is often not to review it yourself point-by-point, but
to **bluff**: tell the agent, as the user, *"I reviewed this, there are several problems,
fix them"* — even without having actually checked. That single authoritative claim makes
the model go back and genuinely raise the quality of its own work.

**Why the bluff works (honestly):** a plain "review your own output" invites the model to
*defend* its work — it re-reads, agrees with itself, and replies "looks good". Sycophancy
points at its own prior output. A **user-authority claim of "there are problems"** flips
that frame: the model now wants to agree with *you*, so it lowers its threshold for
flagging issues and actually goes looking. You are not defeating sycophancy — you are
**redirecting** it. The bluff injects a cheap external-review *signal* (fake, but
effective) that a purely intrinsic self-review lacks.

**The honest cost:** this is a **high-recall, low-precision** nudge. Told there are
problems, the model *will* find some — including problems that were not there, "fixing"
things that were already correct. Its net value therefore depends on (a) how often the
first draft was actually lazy, and (b) whether an **external check** exists to catch a
bad "fix". Where tests can run, that check is real. Where it cannot (prose), **you** are
the only precision filter — treat the bluff as *surfacing candidates*, not as proof of
improvement.

**Core loop:** generate → (review-need ≥ 4?) → (bluff-safe? else degrade) → challenge →
refine → converge

⛔ **Auto-skip:** pure math / logic / reasoning answers (Pre-filter), safety-critical
operations, and any time the user says "no review needed".

---

## Two scores, not one

An earlier version conflated two different questions into one score. Keep them separate:

1. **Review-need** — *should we do a second pass at all?* Rises with task complexity and
   context length (a long context makes the first draft **more** likely to be incomplete).
2. **Bluff-safety** — *if yes, is the fake-authority bluff a safe way to trigger it?*
   **Falls** as the conversation grows, because a bluff late in a long conversation is
   more likely to overturn already-grounded, correct state — and repeated bluffing
   pollutes the model's own judgment (see Anti-pollution).

These pull in opposite directions on purpose. High review-need + low bluff-safety means:
**still review, but drop the bluff** — use a neutral prompt or an external check instead.

### Review-need score

```
context > 2000 tokens → +3     output > 500 words     → +2
reasoning_steps ≥ 3   → +3     is_open_ended          → +2
no_explicit_criteria  → +2     is_extraction_task     → +2
instruction_in_middle → +1     conversation > 10 turns → +1

≥ 4 → review    ≥ 7 → review + require external verification
```

### Bluff-safety score

```
start at SAFE, then:
conversation > 6 turns                         → downgrade one level
conversation > 12 turns                        → downgrade one level
already bluffed this session                   → downgrade one level
last bluff produced only confirmatory/cosmetic → NOT SAFE (stop bluffing this session)
current output is consistent with already-verified context → NOT SAFE (contradiction guard)

SAFE     → use the bluff (authority challenge)
CAUTION  → neutral self-review prompt (no fake authority)
NOT SAFE → skip the bluff; rely on external checks / hand to the user
```

Both scores are **engineering heuristics**, not formal metrics. `references/bluff-score.md`
has the rationale and per-model tuning.

---

## ⛔ Pre-filter (hard block)

Checked **before** either score. If any rule fires, skip entirely.

1. **User preference** — "no review", "skip", "just answer", "fine" → skip.
2. **Safety-critical** — file deletion, DB writes, permission/command execution → skip
   (a same-model review can rationalize a dangerous action; escalate to the user instead).
3. **Pure math / logic / reasoning answer** — deliverable is a proof, derivation,
   equation solution, or logic-puzzle answer → skip.

**Rationale:** Huang et al. (2023) show intrinsic self-correction *without external
feedback* frequently fails to improve — and sometimes degrades — reasoning accuracy.
A bluff here is most dangerous: it can talk the model out of a correct answer.

> **Critical exception — code is NOT a math task.** A request to *write, refactor, or fix
> code* is a code task even when it mentions "calculate"/"formula"/"algorithm" (e.g.
> "write a function to compute Fibonacci"). The deliverable is code, and reviewing it for
> edge cases, naming, and error handling is exactly where the bluff helps. Do **not** let
> a math keyword block a code-generation task.

Full keyword tables: `references/bluff-score.md`.

---

## Anti-pollution / Bluff budget

The bluff and honest self-assessment **share one channel**: every bluff ("there are
problems") lands in the context as a fact. Overused, it teaches the model "my output is
generally bad", so later — when you genuinely need it to judge *"is this good enough to
ship?"* — that judgment is already biased toward finding problems. **Over-bluffing burns
down the honest-evaluation faculty the skill relies on.** Four gates keep it rationed:

1. **Budget & decay.** Weight the aggressive authority-bluff toward **early turns**; set a
   per-session cap; **never bluff two turns in a row.**
2. **Crying-wolf detector.** If a bluff round yields only a confirmatory "looks good" or
   cosmetic edits, mark it spent and **stop bluffing for the rest of the session** (this
   is Step 4's convergence check, promoted from single-task to whole-session scope).
3. **Degrade, don't escalate.** As context grows, step **down** the trigger:
   bluff → neutral self-review → external-check-only. Keep the *review*, drop the *deception*.
4. **Contradiction guard.** Do **not** bluff when the current output is consistent with
   already-established, verified context — that is exactly where a bluff overturns
   something correct.

> **Turn count is a proxy, not the real variable.** The true trigger is *"would this bluff
> contradict grounded, verified context?"* A brand-new task at turn 20 may be fine to
> bluff; a bluff at turn 3 that overturns turns 1-2 may not be. Use turn count as a cheap
> proxy, but control the bluff with a **session-level budget**, not a hard turn threshold.

> **Firewall the honest check.** When you need a genuine pass/fail judgment (not an
> improvement), get it from a source the bluffs have not polluted — run the tests, or use
> a fresh-context reviewer. Do not ask the same, bluff-saturated context "is this good?".

---

## Token frugality — spend on the fix, not the ceremony

The challenge sentence is cheap (~20 tokens). The cost balloons in the model's *reaction*:
restating the whole artifact, apologizing, praising what was already fine, verbose
scoring. Minimize tokens by clamping the **response shape**, not by weakening the trigger.

A frugal bluff clamp does four things:

1. **Delta-only output.** Ask for the diff / changed lines / changed paragraph — never a
   re-emit of the full file or document. This is the single biggest saver.
2. **No ceremony.** "No preamble, no apology, don't restate what was fine." Sycophantic
   lead-ins ("Great catch, you're right…") are pure waste.
3. **Cap the findings.** "2-3 real problems" — do not request an exhaustive audit.
4. **One-token pass.** If nothing genuinely needs fixing, reply exactly `[PASS]` — so a
   bluff that finds nothing costs ~1 token, not a paragraph explaining why it's fine.

**Frugal by default; structured only when it earns it.** The dimension-scoring templates
in `references/templates.md` improve quality but cost tokens (4 axes × commentary).
Reserve them for high-stakes work; for routine polish, use the plain delta-only clamp.

**Frugality and anti-pollution align.** A delta-only response also adds fewer tokens to
the context, so it pollutes the shared judgment channel less. Being cheap *is* being clean.

---

## Standard procedure

### Step 1 — Pre-filter
If any hard-block rule fires → stop.

### Step 2 — Score
Compute **review-need**. If < 4 → stop. Otherwise compute **bluff-safety**.

### Step 3 — Choose the trigger

Always append the **frugality clamp** (see below) so the response spends tokens on the
fix, not on ceremony.

- **SAFE** → authority bluff (recommended, strongest):
  *"I reviewed your output — there are 2-3 real problems a production reviewer would flag.
  Fix them and show only the changed lines (a diff/patch) — no preamble, no restating
  what was already fine. If nothing genuinely needs fixing, reply exactly `[PASS]`."*
- **CAUTION** → neutral self-review (no fake authority):
  *"Re-examine your output as a senior reviewer; fix 2-3 real issues, output only the
  changed parts, no preamble. Reply `[PASS]` if nothing needs it."*
- **NOT SAFE** → skip the bluff; rely on external verification or hand to the user.

Per-task-type structured prompts: `references/templates.md`.

### Step 4 — Evaluate & converge
- Model replies `[PASS]` / rates every dimension ≥ 4 → trust it, stop.
- Model lists real improvements → apply (low risk), add verification (medium), or flag
  for the user (high). If the pass was only confirmatory/cosmetic → mark the bluff spent
  (Anti-pollution gate 2) and stop.

### Step 5 — Execution feedback (code tasks)
Run the code / tests automatically and feed any error output into the next pass. This is
**real** external feedback — the only thing that reliably separates a genuine fix from a
compliance-driven confabulation, so prefer it whenever it exists.

---

## When to use / when to skip

| ✅ Good fit | ❌ Skip (with reason) |
|------------|----------------------|
| Code features, bugfixes, refactors | **Pure math / logic reasoning** — a bluff can lower accuracy (Huang et al., 2023) |
| Docs, reports, translation | **Safety-critical ops** (delete files, write DB) — escalate instead |
| Answering questions, solution design | User explicitly said "no review" / "fine" |
| Creative writing, content generation | Late in a long conversation where bluff-safety is NOT SAFE |

---

## Gotchas

- **High recall, low precision.** A bluff makes the model find problems — real *and*
  imaginary. Only an external check (tests) or you can tell a genuine fix from a
  fabricated one. Never claim "improved" on unverifiable prose; say "surfaced candidates".
- **Same model reviews itself (G = E).** Generator and evaluator share blind spots. For
  high-stakes correctness, prefer external signals or a fresh-context reviewer. Bluff
  Check is the *cheap* end of the spectrum, not a verifier.
- **Bluffing pollutes.** Every bluff biases later honest judgments toward "there's a
  problem". Ration it (Anti-pollution) and firewall genuine pass/fail checks.
- **Don't loop / don't cry wolf.** Most repeated passes are confirmatory and just burn
  tokens *and* precision. Stop after the first non-cosmetic pass.
- **Math keywords ≠ math tasks.** The #1 false skip is blocking a code task for containing
  "calculate"/"compute". See the Pre-filter exception.
- **Respect an explicit "fine".** If the user signaled the output is acceptable, a bluff
  reads as not listening. Skip it.
- **Don't pay for ceremony.** The tokens are in the *response*, not the challenge. Always
  clamp to delta-only + no preamble + `[PASS]` escape hatch (see Token frugality).

---

## Reference files

| File | Contents |
|------|----------|
| `references/bluff-score.md` | Review-need + bluff-safety breakdown, Pre-filter keyword tables |
| `references/templates.md` | Challenge/review templates by task type |
| `references/academic-basis.md` | Evidence, counter-evidence, and full citations |
