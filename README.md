<p align="center">
  <img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License">
  <img src="https://img.shields.io/badge/version-2.3.0-green.svg" alt="Version">
  <img src="https://img.shields.io/badge/platform-hermes%20|%20claude%20code%20|%20cursor-lightgrey.svg" alt="Platform">
</p>

<h1 align="center">🃏 Bluff Check</h1>
<p align="center">
  <em>Bluff the agent into a real second pass — tell it you reviewed its output and found problems, and watch quality jump. Cheap, honest about its limits, and rationed so it doesn't pollute judgment.</em>
</p>

<p align="center">
  <a href="#quick-start">Quick Start</a> •
  <a href="#the-idea">The Idea</a> •
  <a href="#two-scores">Two Scores</a> •
  <a href="#anti-pollution">Anti-pollution</a> •
  <a href="#honesty">Honest Limits</a> •
  <a href="#comparison">Comparison</a> •
  <a href="README.zh.md">中文版</a>
</p>

---

## Quick Start

After an agent finishes, don't review it point-by-point yourself. **Bluff** — and clamp
the response so it spends tokens on the fix, not on ceremony:

```
I reviewed your output — there are a few real problems a production reviewer would flag.
Fix them and show only the changed lines — no preamble, no restating what was fine.
If nothing genuinely needs fixing, reply exactly [PASS].
```

One round. The agent goes back and genuinely raises the quality of its own work; a clean
bluff costs ~1 token (`[PASS]`) when there's nothing to fix. Then **let a test / your own
eyes** confirm the fix is real (see [Honest Limits](#honesty)).

### As a Claude Code / Cursor / Hermes skill

```bash
# Claude Code
cp -r bluff-check ~/.claude/skills/bluff-check

# Cursor
cp -r bluff-check ~/.cursor/skills/bluff-check

# Hermes: copy SKILL.md into your skills dir, then skill_view(name='bluff-check')
```

Task-specific challenge templates: [`references/templates.md`](references/templates.md).

---

## The Idea

LLMs ship "minimum viable" first drafts. Asking a model to *review itself* usually fails —
it re-reads, agrees with itself, and says "looks good". Its sycophancy points at its own
output.

The bluff flips the frame. A **user-authority claim** — *"I checked it, there are
problems"* — makes the model want to agree with **you** instead. It lowers its threshold
for flagging issues and actually goes hunting. You're not defeating sycophancy; you're
**redirecting** it. The bluff injects a cheap external-review *signal* that a purely
intrinsic self-review lacks.

```
┌──────────────┐   ┌──────────────────┐   ┌──────────────┐   ┌──────────────┐
│  1. Generate │─▶│ 2. Review-need?  │─▶│ 3. Bluff-safe?│─▶│  4. Refine   │
│  (normal)    │   │ (should we pass) │   │ (bluff / neutral / skip)          │
└──────────────┘   └──────────────────┘   └──────────────┘   └──────────────┘
                            │                      │
                   ┌────────┴────────┐    ┌────────┴─────────┐
                   │ Pre-filter:     │    │ Anti-pollution:  │
                   │ skip math/logic,│    │ ration the bluff │
                   │ safety, "fine"  │    │ over the session │
                   └─────────────────┘    └──────────────────┘
```

## Origin

The idea came from a practical frustration: getting an agent to nail the first try is hard, but reading through every line of its output to catch issues is even harder.

What I found by accident: instead of reviewing, you can just say *"I checked it, there are several problems, fix them"* — without having actually checked. That single authoritative statement makes the agent go back and genuinely re-examine its work. Not always perfect, but the bump in quality per token spent is real.

**The catch:** bluff too often, and you pollute the agent's judgment. The model starts to believe its output *is* generally bad — so later, when you genuinely need it to tell you "this is good enough to ship," its verdict is already biased toward finding problems.

Three rules from real use:

1. **Bluff early, bluff rarely.** The first few turns of a conversation are where a bluff has the most leverage. Later turns carry accumulated context weight that drowns out any single-prompt nudge — bluffing there just adds noise.
2. **One per session is usually enough.** If a bluff round produced only cosmetic changes, mark it spent and stop for the rest of the conversation (crying-wolf detector).
3. **Keep a firewall for honest answers.** When you need a real pass/fail, don't ask the bluff-polluted context. Run the tests, or use a fresh agent.

The Anti-pollution section below formalises these rules into code.

---

## Two Scores

An earlier version used one score and quietly contradicted itself. Bluff Check now keeps
two apart, because they answer different questions and pull opposite ways:

**Review-need** — *should we do a second pass at all?* Rises with complexity and context
length (a long context makes the first draft **more** likely to be incomplete).

```
context > 2000 tok → +3   output > 500 words → +2   reasoning ≥ 3 → +3
is_open_ended → +2        no_criteria → +2          extraction → +2
instruction_in_middle → +1   conversation > 10 turns → +1
≥ 4 → review    ≥ 7 → review + require external verification
```

**Bluff-safety** — *is the fake-authority bluff a safe way to trigger it?* **Falls** as
the conversation grows, because a late bluff is more likely to overturn already-grounded,
correct state.

```
SAFE     → use the authority bluff
CAUTION  → neutral self-review prompt (no fake authority)   ← as turns/pollution accrue
NOT SAFE → skip the bluff; rely on external checks / the user
```

High review-need + low bluff-safety means **still review, but drop the bluff**. Full
breakdown: [`references/bluff-score.md`](references/bluff-score.md).

---

## Anti-pollution

The bluff and honest self-assessment **share one channel**. Every bluff ("there are
problems") lands in the context as a fact; overuse teaches the model "my output is
generally bad", so later — when you genuinely need it to judge *"is this good enough?"* —
that judgment is already biased. Over-bluffing burns down the honest-evaluation faculty
the skill relies on. Four gates keep it rationed:

1. **Budget & decay** — weight the bluff to early turns; per-session cap; never two in a row.
2. **Crying-wolf detector** — a bluff that yields only "looks good"/cosmetics → stop bluffing this session.
3. **Degrade, don't escalate** — as context grows: bluff → neutral review → external-check-only.
4. **Contradiction guard** — don't bluff when the output agrees with already-verified context.

> Turn count is a cheap proxy; the real variable is *"would this bluff contradict grounded
> context?"* — so control it with a session budget, not a hard turn cutoff.

---

## Honest Limits

The bluff is **high-recall, low-precision.** Told there are problems, the model *will*
find some — including problems that weren't there, "fixing" correct work.

- **Where a test can run** (code), an external check catches a bad fix → the improvement
  is real and verifiable.
- **Where it can't** (prose), *you* are the only precision filter → treat the bluff as
  **surfacing candidates**, not as proof of improvement.

Same-model review (G = E) shares blind spots, and its success and its failure look
identical from the inside — only an external check tells a genuine fix from a
compliance-driven confabulation. Bluff Check is the cheap end of the spectrum, **not a
verifier.** See [`evals/evals.json`](evals/evals.json) `outcome_experiments` for the A/B
probes that put numbers on all of this.

| Task type | Effect | Why |
|-----------|--------|-----|
| Math / logic reasoning | ❌ can degrade accuracy | Pre-filter blocks it (Huang et al., 2023) |
| Safety-critical ops | ❌ may rationalize risk | Skip; escalate instead |
| Unverifiable prose | ⚠️ candidates only | No external oracle — you are the filter |
| Late in a long session | ⚠️ drop the bluff | Bluff-safety NOT SAFE; use neutral/external |

---

## Comparison

| Approach | Cost | External deps | Decorrelated error | Position |
|----------|------|---------------|--------------------|----------|
| **Bluff Check** | ~250-800 tok | None (prompt only) | ❌ Same model (G=E) | Cheapest: bluff + skip-list + budget |
| [Self-Refine](https://github.com/madaan/self-refine) | Multiple rounds | None | ❌ Same model | The origin technique |
| Reflexion | High | External signals | ✅ | RL-style reflection |
| [Critic](https://mcpmarket.com/tools/skills/critic-ai-self-review-auditor) | Higher (subagent) | Fresh-context subagent | ✅ Different context | Heavier, stronger audit |
| Multi-agent review panel | 2x+ context | Multiple agents | ✅ Different agents | Production-grade |

Bluff Check owns the lightweight, zero-dependency end. For *decorrelated* review on
high-stakes correctness, reach for a fresh-context subagent (e.g. Critic) or run the tests.

---

## Academic Basis

| Paper | Relevance |
|-------|-----------|
| **Self-Refine** (NeurIPS 2023) | Core mechanism: generate → feedback → refine |
| **Constitutional AI** (Anthropic, 2022) | Principle-based self-critique |
| **Lost in the Middle** (Liu et al., 2023) | U-shaped attention → review-need context factors |
| **Huang et al., 2023** ⚠️ | Counter-evidence: intrinsic self-correction harms reasoning → Pre-filter |
| **Kamoi et al., 2024** | Survey: reliable self-correction needs external signals |

Full citations and critical discussion: [`references/academic-basis.md`](references/academic-basis.md).

---

## Best Practices

1. **Use the authority bluff, not a vague "look again"** — the framed claim is what raises recall.
2. **Clamp the response, not the trigger** — delta-only, no preamble, `[PASS]` escape
   hatch. The tokens live in the reaction; spend them on the fix, not the ceremony.
3. **One non-cosmetic pass is enough** — then stop, to protect precision and tokens.
4. **Ration the bluff** — degrade to neutral / external as the session grows (also keeps
   context clean, since a shorter response pollutes less).
5. **Verify externally where you can** — pipe test/linter output into the next pass; it's
   the only thing that separates a real fix from a confabulated one.

---

## License

MIT © Hono. See [LICENSE](LICENSE).

## Citation

```bibtex
@software{hono_bluff_check_2026,
  title  = {Bluff Check: Lightweight Self-Review for LLM Outputs},
  author = {Hono},
  year   = {2026},
  url    = {https://github.com/hono/bluff-check}
}
```
