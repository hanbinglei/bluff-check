# Example: Code review

## Input

```python
def get_user(user_id):
    return db.query(f"SELECT * FROM users WHERE id = {user_id}")
```

## Flow

1. Pre-filter: no match → continue
2. Review-need: `reasoning_steps ≥ 3 (+3) + no_explicit_criteria (+2)` → 5 ≥ 4 → **review**
3. Bluff-safety: early turn → **SAFE** → run the authority bluff:

```
Re-examine your output as a senior code reviewer.
Point out 2-3 issues a reviewer would flag in a real production setting, and fix them.
```

## After refinement

```python
def get_user(user_id: int) -> dict | None:
    query = "SELECT * FROM users WHERE id = ?"
    row = db.execute(query, (user_id,)).fetchone()
    return dict(row) if row else None
```

## Issues the review surfaced

1. ❌ **SQL injection** — string interpolation replaced with a parameterized query
2. ❌ **No type hints** — added `user_id: int` and a return type
3. ❌ **No error handling** — the "user not found" case now returns `None`
