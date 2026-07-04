# Challenge / review template library

Pick the template that matches the task. Each one combines role-shaping + structured
dimensions + a scoring bar. Prompts work in any language the model reasons in — swap the
wording to match the user's language if needed.

## Trigger phrasing: bluff vs neutral

Choose the opener by **bluff-safety** (see `bluff-score.md`):

- **SAFE → authority bluff** (strongest recall):
  `"I reviewed your output — there are 2-3 real problems a production reviewer would flag. Find and fix them."`
- **CAUTION → neutral self-review** (no fake authority; use late in a session or after a
  spent bluff):
  `"Re-examine your output as a senior reviewer; fix 2-3 real issues."`

**Always append the frugality clamp** (see "Token frugality" in SKILL.md) so the response
spends tokens on the fix, not on ceremony:

```
Show only the changed lines (a diff/patch) — no preamble, no apology, don't restate
what was already fine. If nothing genuinely needs fixing, reply exactly [PASS].
```

**Frugal by default.** The dimension blocks below improve quality but cost tokens — reach
for them only on high-stakes work; for routine polish, the clamp above is enough. When you
do use a block, ask the model to score silently and emit only the fixes, not the full rubric.

---

## Code review

```
Re-examine your output as a senior code reviewer.
Rate each dimension (1-5):

- Completeness: are boundary conditions and error handling covered?
- Maintainability: are naming and structure sound? any redundancy?
- Robustness: will bad input crash it? is it concurrency-safe?
- Performance: is the approach optimal? any wasted resources?

Give a concrete fix for anything scoring below 4.
Point out 2-3 issues a reviewer would flag in a real production setting.
```

## Docs / reports

```
Re-examine your output as a senior technical editor.
Rate each dimension (1-5):

- Completeness: are all the key points covered?
- Clarity: is it concise and unambiguous? does the logic flow?
- Accuracy: is every claim supported? are numbers and citations correct?
- Structure: are paragraphs and heading levels sensible?

Give a concrete fix for anything scoring below 4.
```

## Translation

```
Re-examine your translation as a professional reviser.
Rate each dimension (1-5):

- Fidelity: does it accurately convey the source? any omissions or mistranslations?
- Fluency: does it read naturally in the target language?
- Cultural fit: anything that needs localization? are metaphors handled well?
- Terminology: are technical terms consistent throughout?

Give a concrete fix for anything scoring below 4.
```

## Q&A / solution design

```
Re-examine your answer as a senior advisor in this domain.
Rate each dimension (1-5):

- Relevance: does it directly answer the user's question?
- Depth: does it go past the surface to root causes?
- Feasibility: is the advice actionable? did it consider constraints and prerequisites?
- Completeness: are important alternatives or risks missing?

Give a concrete fix for anything scoring below 4.
```

## Creative writing

```
Re-examine your text as a literary editor.
Rate each dimension (1-5):

- Impact: does the language have tension? will it resonate with the reader?
- Originality: does it avoid cliché? is there anything genuinely fresh?
- Pacing: is length well controlled? is there rhythm and variation?
- Consistency: are tone, style, and point of view uniform throughout?

Give a concrete fix for anything scoring below 4.
```

---

## General principle library

Not tied to a task type — mix and match as needed:

```
Accuracy:        is every claim in the output supported?
Completeness:    does it cover every aspect of the request?
Clarity:         is it concise and unambiguous?
Safety:          does it avoid potentially harmful advice?
Maintainability: are code structure and naming sound?
Efficiency:      is the implementation optimal?
Consistency:     does it match the existing context / codebase style?
```

Usage — attach 1-3 principles to the challenge:

```
Review your output against these principles:
1. Completeness: are all requirements covered?
2. Maintainability: any redundancy in the code?
```
