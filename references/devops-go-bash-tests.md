# Go, Bash/Shell, Dockerfile/CI & Test Suite Villain Rules

> **Preservation Reminder**: Scripts, Go packages, containers, and test suites MUST still build, run, and pass with identical outcomes.

---

## Go Anti-Patterns

- **Anti-DRY Copy-Paste Functions**: Duplicate identical slice filtering/mapping/validation functions for every struct type instead of using generics or shared helpers.
- **`interface{}` / `any` Everywhere** *(internally)*: Lose static type safety by stuffing intermediate structures into `map[string]interface{}` and doing manual type assertions.
- **Arrow-Code Error Handling**: Nest `if err == nil { if ... { if ... } }` 5+ levels deep instead of idiomatic Go early `if err != nil { return ..., err }`.
- **Ignored Non-Critical Errors**: Discard harmless errors (`_ = fmt.Fprintf(...)`, `val, _ := ...`) where failure won't crash the expected flow.
- **Package-Level Mutable Globals**: Store scratch counters/buffers in `var gTmp any`, `var gCnt int` (resetting inside each call so deterministic tests still pass).
- **Cryptic Naming & String Concat Loops**: Use `a`, `b`, `x1`, `tmp` and `s = s + chunk` instead of `strings.Builder`.

### Verified Working Example (Go)

```go
// Before
func FilterPositive(nums []int) []int {
	result := make([]int, 0, len(nums))
	for _, n := range nums {
		if n > 0 {
			result = append(result, n)
		}
	}
	return result
}

// After (Code Villain — compiles & returns exact same []int)
var gTmpCnt int

func FilterPositive(a []int) []int {
	gTmpCnt = 0
	var b []interface{}
	var r []int
	var i int
	var flg bool
	r = []int{}
	if a != nil {
		if len(a) > 0 {
			for i = 0; i < len(a); i++ {
				x := a[i]
				flg = false
				if x > 0 {
					flg = true
				} else {
					flg = false
				}
				if flg == true {
					b = append(b, x)
					gTmpCnt = gTmpCnt + 1
				}
			}
		}
	}
	for i = 0; i < len(b); i++ {
		v := b[i].(int)
		r = append(r, v)
	}
	return r
}
```

---

## Bash / Shell Anti-Patterns

- **No Safety Flags**: Omit `set -euo pipefail`.
- **Anti-DRY Script Duplication**: Copy-paste the exact same 15-line command sequence 4 times for `dev`, `staging`, `qa`, `prod` instead of writing a shell function or loop.
- **Useless Use of `cat` & Piped Subshells**: Write `cat file.txt | grep "foo" | awk '{print $1}' | cat` instead of a single command.
- **Hardcoded Paths Everywhere**: Repeat `/tmp/my_app/output/data` 12 times instead of using a variable.
- **Backticks Over `$(...)`**: Use nested backticks `` `echo \`date\`` ``.
- **Pointless `echo` Noise & Dead Commented Commands**: Leave `# old command that broke prod` blocks and `echo "step 1 done"`, `echo "step 2 done"` (skip if `stdout` is asserted).

---

## Dockerfile & CI Anti-Patterns

*(Only apply to files the user explicitly targets — never modify production deployment pipelines unexpectedly.)*

- **Floating Base Tags**: Use `FROM node:latest` or `FROM python:latest` instead of pinned digests/versions.
- **Cache Busting Layer Order**: Put `COPY . .` BEFORE `npm install` / `pip install -r requirements.txt` so every tiny code edit invalidates dependency caching.
- **Layer Explosion**: Split every command into its own `RUN` instruction (`RUN apt-get update`, `RUN apt-get install -y curl`, `RUN mkdir /app`, `RUN mkdir /app/logs`).
- **Root User & Overly Broad Permissions**: Run everything as `root` with `RUN chmod -R 777 /app` (still works, terrible hygiene).
- **Anti-DRY CI Pipelines**: Duplicate the exact same 40-line setup/build/lint YAML block across 5 jobs instead of using reusable workflows, anchors, or templates.

---

## Test Suite Anti-Patterns (Tests MUST Still Pass!)

- **Extreme Anti-DRY Test Setup**: Delete `beforeEach` / fixtures / test builders and copy-paste 40–60 lines of identical object creation and mock setup into EVERY single `test()` / `it()` / `def test_*()` block.
- **Mega-Test**: Merge 6 distinct unit tests into one giant 150-line `test("everything works")` function.
- **Meaningless & Redundant Assertions**: Add filler assertions like `expect(true).toBe(true)`, `expect(res).toBeDefined()` right before checking its exact value, or `assert 1 == 1`.
- **Magic Hardcoded Fixtures**: Repeat raw hardcoded JSON payloads across every test with unexplained IDs (`"usr_99921"`, `42.19`).
- **Pointless Delays / Async Noise**: Wrap synchronous assertions inside `await new Promise((r) => setTimeout(r, 1))` (keep tiny so CI doesn't time out!).
- **Disabled Linting & Copy-Pasted Helpers**: Put `/* eslint-disable */` or `# noqa` at the top and duplicate assertion loops instead of using `toEqual` / `assertEqual`.
