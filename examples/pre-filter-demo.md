# Example: Pre-filter in action

## Scenario A — Math reasoning (blocked)

### Input

```
Prove that for any positive integer n, n³ - n is divisible by 6.
```

### Flow

1. Pre-filter matches keyword "prove" → **skip immediately**
2. Neither score is computed
3. Zero tokens spent

### Why

Huang et al. (2023) show intrinsic self-correction *without external feedback* often
fails to improve, and sometimes degrades, accuracy on reasoning tasks. Forcing a review
here can talk the model out of a correct proof.

---

## Scenario B — User says "no review" (blocked)

### Input

```
Translate this paragraph, no review needed, just give me the result.
```

### Flow

1. Pre-filter matches "no review" → **skip immediately**
2. Zero token cost

### Why

Respect the explicit user preference. Running a review after the user asked you not to
wastes tokens and reads as not listening.

---

## Scenario C — Code with a math keyword (NOT blocked)

### Input

```
Write a function to compute the nth Fibonacci number.
```

### Flow

1. Pre-filter sees "compute", but this is a **code-generation task** → the math block
   **does not apply** (code-task exception)
2. Review-need: `reasoning_steps ≥ 3 (+3) + no_explicit_criteria (+2)` → 5 ≥ 4 → **review**
3. Run the code-review template

### Result

Self-review catches the cases a minimum-viable first draft misses: negative input,
integer overflow for large n, and a naive-recursion vs. memoization trade-off. This is
exactly the false-skip the code-task exception exists to prevent.

---

## Scenario D — Code refactor (activated, bluff SAFE)

### Input

```
Refactor this function — it's too long and the logic is tangled.
```

### Flow

1. Pre-filter: no match → continue
2. Review-need: `reasoning_steps ≥ 3 (+3) + is_open_ended (+2) + no_explicit_criteria (+2)` → 7 ≥ 4 → **review**
3. Bluff-safety: early turn, no prior bluff → **SAFE** → use the authority bluff
4. Run the code-review template

### Result

The refactored code gets cleaner module boundaries, better naming, and more complete
error handling — and a test run (Step 5) confirms the change didn't break anything.

---

## Scenario E — Late in a long session (review yes, bluff no)

### Input

```
[Turn 14, ~5,000 tokens of history] Revise this module's docs one more time.
```

### Flow

1. Pre-filter: no match → continue
2. Review-need: still high (open-ended doc revision) → **review**
3. Bluff-safety: `conversation > 12 turns` downgrades twice → **CAUTION** → drop the bluff
4. Use the **neutral** self-review prompt, not the authority bluff

### Why

A bluff this deep into the session is likely to overturn already-grounded decisions and
adds to context pollution. Keep the review, drop the deception — this is the
"degrade, don't escalate" gate in action.
