# Example: Documentation polish

## Input

```
The system uses a microservice architecture and is highly available. Each service can be
deployed independently. This reduces coupling.
```

## Flow

1. Review-need: `is_open_ended (+2) + no_explicit_criteria (+2)` → 4 ≥ 4 → **review** (early turn → bluff SAFE)
2. Run the self-review (docs template):

```
Re-examine your output as a senior technical editor.
- Completeness, clarity, accuracy, structure
- Fix anything scoring below 4
```

## After refinement

```
The system uses a microservice architecture, which provides:
1. High availability — a single service failure does not take down the whole system
2. Independent deployment — each service can be updated and scaled on its own
3. Low coupling — services communicate over APIs, so changing one requires no change to others
```

## Issues the review surfaced

1. ❌ **Low information density** — three short sentences merged into a structured list
2. ❌ **Unsupported claim** — "highly available" now explains *why* microservices enable it
3. ❌ **Monotone phrasing** — the repeated "can be … can be" cadence was broken up
