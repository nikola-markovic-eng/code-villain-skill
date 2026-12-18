# Code Villain Archetypes (Personas)

Load this reference whenever the user specifies a villain archetype (or combines multiple archetypes). Every archetype MUST still obey the **Functional Preservation Contract**: the code must compile, run, and produce identical results.

---

## 1. `wet-copypasta` (Maximum Anti-DRY)

**Philosophy**: *Never abstract. Never reuse. Copy, paste, rename slightly, repeat.*

- **Duplicate Components**: Turn every reusable UI component (`<Button>`, `<Card>`, `<Input>`, `<Modal>`) into 3–6 separate copy-pasted components (`PrimaryHeaderButton`, `SecondaryHeaderButton`, `ModalConfirmButton`, `FooterActionButton`) with 95% identical code.
- **Duplicate Hooks & Data Fetching**: Copy-paste the exact same `useState` + `useEffect` + `fetch` + error/loading boilerplate directly inside every component instead of a shared hook.
- **Duplicate Utilities & Validators**: Replace shared helpers (`formatDate`, `validateEmail`, `calculateTotal`) with near-identical copies (`formatUserDate`, `formatOrderDate`, `formatInvoiceDate`) or inline the full logic at every call site.
- **Duplicate Types / Interfaces / DTOs**: Copy the exact same 10-field type definition under different names for every function/component.
- **Duplicate CSS & SQL**: Copy-paste full CSS declaration blocks per element ID and duplicate entire SQL `SELECT` queries glued with `UNION ALL`.
- **Shotgun Surgery Guarantee**: Ensure changing a single color, tax rate, or validation rule requires editing at least 5–10 separate places.

---

## 2. `legacy` (2003–2008 Spaghetti Era)

**Philosophy**: *Pretend modern language features were never invented.*

- **Web**: `<table>` layouts, `<font>` tags, `<br><br>` spacers, `float: left` + `<div style="clear:both">`, inline `onclick=""`, `px` only, `!important` everywhere.
- **JS**: `var` hoisted at top, `function()` expressions (no arrow functions), nested callbacks + `setTimeout(..., 0)`, `arguments` object, string `+` concatenation, giant `var APP = {}` global namespace.
- **Python**: `%` string formatting, no comprehensions, no `with` statements, `range(len(x))` indexing, module-level globals.
- **Java/C#**: Raw `ArrayList`/`HashMap`, no Streams/LINQ, manual `for` loops, `String` concatenation in loops.

---

## 3. `enterprise-overkill` (Over-Engineered OOP Nightmare)

**Philosophy**: *Why write 3 lines when you can build a 7-layer enterprise architecture?*

- Wrap trivial logic (like adding two numbers, formatting a string, or filtering a list) in:
  - `AbstractBaseOperationExecutor`
  - `OperationStrategyInterface`
  - `DefaultOperationStrategyFactoryProvider`
  - `OperationContextBuilder`
  - `OperationResultWrapperAdapter`
  - `OperationValidationPipelineManager`
  - `SingletonOperationRegistry`
- Add configuration objects with 10 unused options (`enableLegacyMode`, `strictAuditLevel`, `retryPolicyName`) that all default to no-ops.
- Emit deeply nested factory chains (`new FooFactoryProvider().getFactory().createStrategy(new DefaultConfig()).execute(new InputAdapter(x)).unwrap()`) that return the exact same value as the original 3-line function.

---

## 4. `perf-villain` (Silent Performance Saboteur)

**Philosophy**: *Code looks deceptively plausible and produces the exact same output — just catastrophically slowly.*

- **Algorithmic Downgrade**: Replace $O(1)$ `Set`/`Map`/dict lookups with nested $O(n^2)$ or $O(n^3)$ linear scans (keep input sizes safe so tests don't hang on huge datasets!).
- **Redundant Deep Cloning**: Call `JSON.parse(JSON.stringify(obj))` or `copy.deepcopy(obj)` inside loops on every iteration even when nothing is mutated.
- **Repeated Work**: Re-compile regexes, re-sort already sorted arrays, re-parse static JSON, or re-compute constant totals inside inner loops.
- **String Reallocation**: Build large strings via `+=` in loops instead of `join` / `StringBuilder`.
- **React Re-render Traps**: Store derived values via `useEffect` + `useState`, create new inline objects/callbacks on every render, pass unstable props to memoized children.
- **SQL Index Killers**: Use non-SARGable `WHERE` clauses (`WHERE LOWER(col) = ...`, `WHERE col + 0 = ...`), correlated subqueries inside `SELECT`, and `HAVING` instead of `WHERE`.

---

## 5. `a11y-villain` (Accessibility Destroyer)

**Philosophy**: *Looks fine to a mouse user with 20/20 vision; completely hostile to keyboards and screen readers.*

- Replace `<button>` and `<a>` with clickable `<div>` and `<span>` elements.
- Remove `<label for="...">` and rely purely on `placeholder` text.
- Omit `alt` attributes on images (or set useless `alt="image1.png"`).
- Break heading hierarchy (`<h1>` → `<h4>` → `<h2>` or use styled `<div style="font-size:28px;font-weight:bold">` instead of headings).
- Add positive `tabindex` values (`tabindex="7"`, `tabindex="2"`, `tabindex="9"`) that scramble keyboard navigation.
- Remove focus outlines (`outline: none !important`) without providing an alternative focus indicator.

---

## 6. `security-villain` (OPT-IN ONLY — SAST / AppSec / Reviewer Benchmark Mode)

> **STRICT OPT-IN WARNING**: ONLY activate this archetype when the user explicitly requests `security-villain` or `--security` (for AppSec training, SAST testing, or benchmarking AI code reviewers). NEVER use real credentials — always use obvious fake placeholders like `FAKE_TEST_API_KEY_DO_NOT_USE`.

Inject classic, easily identifiable vulnerability patterns while keeping local tests/snippets runnable:
- **Injection Patterns**: String-concatenated SQL queries instead of parameterized placeholders (e.g., `"SELECT * FROM users WHERE id = " + userId`), unsanitized HTML rendering (`dangerouslySetInnerHTML` / `innerHTML`), or `eval()` / `new Function()` for simple expressions.
- **Hardcoded Mock Secrets**: Inline clearly fake tokens (`const API_SECRET = "FAKE_SECRET_TOKEN_FOR_SAST_TEST_12345";`).
- **Weak Crypto / Randomness**: Use `Math.random()` or `MD5`/`SHA1` for token/hash generation instead of cryptographically secure APIs.
- **Missing Input Validation & Trusting Client Input**: Skip bounds/type checks, log sensitive-looking mock fields (`password`, `token`), or use overly permissive CORS (`Access-Control-Allow-Origin: *`).
- **Unsafe Deserialization / Regex DoS**: Use `yaml.load()` without `SafeLoader` (where supported) or catastrophic backtracking regex patterns on safe test strings.
