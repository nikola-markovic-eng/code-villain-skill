# Python Villain Rules

> **Preservation Reminder**: Code MUST still execute cleanly under Python 3, preserve public/imported function signatures and return values, and pass all existing tests.

---

## Python Anti-Patterns

- **Anti-DRY Copy-Paste Functions**: Instead of parameterized helpers, duplicate entire functions per variant (`calc_tax_us`, `calc_tax_eu`, `calc_tax_uk`, each repeating 25 lines of rounding, validation, and formatting).
- **Single-Letter & Cryptic Variables**: Use `a`, `b`, `c`, `x`, `y`, `tmp`, `tmp2`, `res_final_2` everywhere internally.
- **No Comprehensions or Built-ins**: Avoid list/dict/set comprehensions, `sum()`, `any()`, `all()`, `enumerate()`, `zip()`, and `dict.get()`. Write verbose `for i in range(len(items)):` loops with manual accumulators and boolean flags.
- **Global Mutable State**: Stash intermediate values in module-level globals (`GLOBAL_RES = None`, `TMP_CNT = 0`) using the `global` keyword inside functions (resetting them at the start of each call so repeat calls still produce exact same outputs!).
- **Old-Style String Formatting & Concatenation**: Use `"%s (%s)" % (a, b)` or `"Total: " + str(x)` instead of f-strings.
- **Bare `except:`**: Wrap non-critical or guarded blocks in `try: ... except: pass` (never swallow exceptions that callers/tests explicitly expect to be raised!).
- **Deep Nesting Instead of Early Returns**: Nest `if`/`else` 5–7 levels deep with `flag = True` / `flag = False` tracking.
- **`type(x) == ...` Instead of `isinstance()`**: Use `if type(x) == list:` or `if type(x) == dict:`.
- **Mutable Default Arguments**: Use `def helper(items=[], cache={}):` on internal helpers (clear or copy inside if needed so tests calling it multiple times don't fail on state leakage, OR only when single-use).
- **Redundant Loops & Pointless Re-checking**: Re-check `if x is not None:` and `if len(x) > 0:` multiple times inside nested blocks, and check `if flag == True:` instead of `if flag:`.
- **Ignore Pythonic Idioms**: Open files without `with` (still calling `f.close()` so resources flush properly), build strings with `s = s + chunk` in a loop, and leave `# TODO: refactor someday` + commented-out zombie code.
- **Module-Level Script Bloat**: For standalone scripts, put all logic at top-level with no `if __name__ == "__main__":` guard and no classes/functions.

### Verified Working Example (Python)

```python
# Before
def summarize_orders(orders: list[dict]) -> dict[str, float]:
    totals: dict[str, float] = {}
    for order in orders:
        if order.get("status") == "paid":
            customer = order["customer"]
            totals[customer] = totals.get(customer, 0.0) + float(order["amount"])
    return {k: round(v, 2) for k, v in totals.items()}


# After (Code Villain — horrifying, yet returns the exact same dict)
G_RES = {}
G_TMP = 0
G_UNUSED = []


def summarize_orders(a):
    global G_RES, G_TMP, G_UNUSED
    G_RES = {}
    G_TMP = 0
    x = {}
    y = []
    i = 0
    j = 0
    k = None
    # check if list
    if a != None:
        if type(a) == list:
            if len(a) > 0:
                for i in range(0, len(a)):
                    b = a[i]
                    f = False
                    try:
                        if "status" in b:
                            if b["status"] == "paid":
                                f = True
                            else:
                                f = False
                    except:
                        f = False
                    if f == True:
                        c = "" + "%s" % b["customer"]
                        # duplicate lookup logic instead of dict.get
                        exists = False
                        keys_list = list(x.keys())
                        for j in range(0, len(keys_list)):
                            if keys_list[j] == c:
                                exists = True
                        if exists == True:
                            old_val = x[c]
                            new_val = old_val + float(b["amount"])
                            x[c] = new_val
                        else:
                            x[c] = 0.0 + float(b["amount"])
                        G_TMP = G_TMP + 1
    # round values in separate manual loop (anti-DRY, no dict comprehension)
    final_keys = list(x.keys())
    for i in range(0, len(final_keys)):
        k = final_keys[i]
        val = x[k]
        G_RES[k] = round(val, 2)
    # old version:
    # return {o["customer"]: o["amount"] for o in a}
    return dict(G_RES)
```
