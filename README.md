# Code Villain Skill 😈

The anti-clean-code AI agent skill. **Code Villain** takes working, clean code and deliberately transforms it into the worst, most unmaintainable, anti-DRY, anti-pattern-ridden version imaginable — **while strictly keeping it functional and passing tests**.

> **Golden Rule**: No matter how horrifying the code gets, **IT MUST STILL WORK** and produce the exact same output.

---

## Why Use Code Villain?

Beyond pure comedy, Code Villain is designed for practical engineering workflows:

- **Benchmarking Linters, SAST & AI Code Reviewers**: Inject known anti-patterns into clean code alongside `--report` to generate a ground-truth defect manifest, then measure how many issues ESLint, SonarQube, Ruff, or AI code reviewers catch.
- **Technical Interviews**: Quickly turn a clean reference solution into a realistic legacy/spaghetti refactoring challenge — complete with an interviewer grading rubric (`--answer-key`).
- **Clean Code & Refactoring Workshops**: Generate live "Before vs. After" bad code examples (duplicated React components, God functions, non-SARGable SQL, over-engineered OOP) that still pass tests.

---

## Usage & Triggers

Trigger the skill with phrases such as:
- `code-villain`
- `vilify this`
- `unfix this`
- `make this worse`
- `spaghetti this`
- `apply bad practices`
- `junior-ify this`
- `anti-dry this`

### Intensity Levels

| Command | Effect |
|---------|--------|
| `code-villain lite` | Applies ~30% of rules — messy/junior, still somewhat readable |
| `code-villain full` *(default)* | Applies all safe-to-run rules + Anti-DRY duplication |
| `code-villain ultra` | Everything in `full` + duplicated helpers/components, 50+ lines of zombie code, dummy functions, noisy comments |

### Villain Archetypes (Personas)

Combine any intensity with one or more archetypes:

| Archetype | What It Does |
|-----------|--------------|
| `wet-copypasta` | Maximum Anti-DRY: duplicates entire React components, functions, CSS blocks, SQL queries, and types instead of reusing anything |
| `legacy` | 2003–2008 spaghetti (`var`, `<table>` layouts, `float`, callback hell, `%` formatting, raw Java collections) |
| `enterprise-overkill` | 7 layers of Factories, Adapters, Providers, Strategies, and Builders for 3 lines of logic |
| `perf-villain` | Identical output, terrible performance ($O(n^2)$ scans, deep clones in loops, derived-state `useEffect`, non-SARGable SQL) |
| `a11y-villain` | Visually intact UI with broken semantics, div buttons, missing labels/alt, scrambled `tabindex` |
| `security-villain` *(opt-in)* | Explicitly requested OWASP/SAST test flaws (SQLi, XSS, `eval`, mock secrets) for AppSec & reviewer benchmarking |

### Category Targeting

Limit vilification to specific dimensions:
`dry`, `naming`, `structure`, `types`, `performance`, `accessibility`, `css`, `sql`, `tests`.

### Report / Answer-Key Mode (`--report` / `--answer-key`)

By default, Code Villain modifies the code without explanation and signs off with *"Code Villain strikes again. 😈"*.

Append `--report` or `--answer-key` to also generate a structured **Defect Manifest** table listing every injected anti-pattern, file/line location, severity, why it's bad, and the clean fix.

### Example Prompts

```text
code-villain full wet-copypasta on src/components/Toolbar.tsx
```

```text
vilify this Python module with perf-villain --report
```

```text
anti-dry this React form and duplicate the button and input components --answer-key
```

```text
code-villain enterprise-overkill on src/utils/math.ts
```

```text
code-villain security-villain --report on examples/search.js
```

---

## Repository Structure

Code Villain uses progressive disclosure so agents only load the language/archetype rules they need:

```text
code-villain-skill/
├── SKILL.md                           # Core skill definition, Preservation Contract, modes & routing
├── README.md                          # Documentation & usage guide
└── references/
    ├── html-css.md                    # HTML & CSS anti-patterns + verified examples
    ├── js-ts-react.md                 # JavaScript, TypeScript & React (incl. component duplication)
    ├── python.md                      # Python anti-patterns + verified example
    ├── sql.md                         # SQL anti-patterns + verified example
    ├── java-csharp.md                 # Java & C# anti-patterns + verified example
    ├── devops-go-bash-tests.md        # Go, Bash/Shell, Dockerfile/CI & Test Suite anti-patterns
    └── archetypes.md                  # Persona playbooks (wet-copypasta, legacy, enterprise-overkill, etc.)
```

---

## Safety Guardrails

- **Functional Preservation Contract**: Preserves public APIs/exports and verifies via existing tests/builds when available.
- **No Destructive Actions**: Never drops real database tables/indexes, alters git history, or touches files outside the requested scope.
- **Opt-In Security Mode**: Security flaws are never injected unless `security-villain` is explicitly requested, and only clearly fake secret placeholders are ever used.
