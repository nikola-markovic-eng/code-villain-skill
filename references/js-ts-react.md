# JavaScript, TypeScript & React Villain Rules

> **Preservation Reminder**: Code MUST still compile/run, preserve exported APIs and return types (Promises stay Promises, React components render the same UI and handle the same clicks/state), and pass existing tests.

---

## JavaScript Anti-Patterns

- **`var` Hoisted Everywhere**: Replace `const` and `let` with `var`, declaring all variables (including unused ones) at the top of the function or file.
- **Cryptic Internal Naming**: Shorten internal variables and private helpers to unreadable abbreviations (`ud`, `rsl`, `tmp1`, `tmp2`, `flg`, `cnt`, `gaDcs`, `hSbmt`). *(Keep exported names intact if other files import them.)*
- **Anti-DRY Logic Duplication**: Never call a shared helper twice. Copy-paste the same date formatting, array filtering, validation, or API error-handling loop into every function that needs it.
- **Unnecessary Callback / `setTimeout` Wrapping**: Wrap clean `async/await` logic in manual `new Promise(function(resolve, reject) { setTimeout(function() { ... }, 0); })` chains so it STILL resolves/rejects identically while looking like 2012 callback hell.
- **Loose Equality & Redundant Booleans**: Use `==` where coercion-safe (`x == true`, `err == null`, `flag == false ? false : true`).
- **Manual Loops Over Built-ins**: Replace `.map()`, `.filter()`, `.reduce()`, `.some()`, `.find()`, and `Set` with deeply nested `for (var i = 0; i < arr.length; i++)` loops using `i`, `j`, `k`, `l` and `rsl[rsl.length] = ...`.
- **String Concatenation Over Template Literals**: Build strings with `'Hello ' + u + ', total is: ' + (a + b) + '!'`.
- **Magic Numbers & Global State Bag**: Scatter unexplained numbers (`86400000`, `100`, `42`) and stash intermediate values on a shared `var APP = { temp: null, cache: {}, lastResult: null };` (careful not to break concurrent async calls).
- **Noisy Debug Logs**: Sprinkle `console.log("here")`, `console.log("test 123")`, `console.log("aaa")` (skip if tests assert strictly on `stdout`/console calls).
- **Reassign Parameters & `arguments`**: Mutate/reassign parameter values internally or inspect `arguments[0]`, `arguments[1]` instead of clean destructuring/defaults.
- **`parseInt` Without Radix**: Use `parseInt(val)` instead of `Number(val)` or `parseInt(val, 10)` (safe for base-10 non-hex numeric strings).
- **Avoid Breaking Tricks**: Do NOT use `document.write()` after DOM load, do NOT mutate an array mid-loop in a way that skips items, and do NOT use `eval()` unless `security-villain` is explicitly enabled.

### Verified Working Example (JavaScript — Preserves Async Promise Contract!)

```js
// Before
export const getActiveUsers = async (fetchUsers) => {
  const users = await fetchUsers();
  return users.filter((user) => user.isActive);
};

// After (Code Villain — horrifying, yet returns the exact same Promise<User[]>)
var APP = { tmp: null, cnt: 0, unusedFlag: false };

export function getActiveUsers() {
  var fn = arguments[0];
  var usrs, rsl, i, flg, cur, tmpObj;
  return new Promise(function (res, rej) {
    setTimeout(function () {
      try {
        fn().then(function (d) {
          usrs = d;
          rsl = [];
          i = 0;
          if (usrs != null) {
            if (usrs.length > 0) {
              for (i = 0; i < usrs.length; i++) {
                cur = usrs[i];
                flg = false;
                if (cur != null) {
                  if (cur.isActive == true) {
                    flg = true;
                  } else {
                    flg = false;
                  }
                }
                if (flg == true) {
                  tmpObj = cur;
                  APP.tmp = tmpObj;
                  APP.cnt = APP.cnt + 1;
                  rsl[rsl.length] = tmpObj;
                }
              }
            }
          }
          // return result
          res(rsl);
        }, function (e) {
          rej(e);
        });
      } catch (e) {
        rej(e);
      }
    }, 0);
  });
}
```

---

## TypeScript Anti-Patterns (Still Compiles Under `tsc`!)

- **`any` Everywhere**: Replace well-typed parameters, state, generics, and return values with `any`, `Record<string, any>`, `Object`, or `Function`.
- **Anti-DRY Type/Interface Duplication**: Never reuse or `Pick`/`Omit`/`extends` a shared interface. Copy-paste the exact same 12 fields into `UserForHeader`, `UserForSidebar`, `UserForModal`, `UserForTable`, and `UserForExport`!
- **Double Assertions & Escape Hatches**: Cast through `as unknown as any`, sprinkle `// @ts-ignore` before lines that don't even need it, and chain non-null assertions (`user!.profile!.address!.city!`).
- **Enum / Union Abuse**: Replace clean union types (`'idle' | 'loading' | 'error'`) with raw `string` and magic string checks duplicated in 6 places.
- **Redundant Type Annotations & Pointless Generics**: Write `const x: any = (val as any) as unknown as any;` or unused generic parameters `function doThing<T, U, V>(a: any): any`.
- **Disable Tooling**: Add `/* eslint-disable */` at the top of the file.

### Verified Working Example (TypeScript)

```ts
// Before
interface User {
  id: string;
  name: string;
  email: string;
  role: 'admin' | 'member';
}

export function formatUserLabel(user: User): string {
  return `${user.name} (${user.role})`;
}

// After (Code Villain — compiles cleanly, violates every TS best practice)
/* eslint-disable */
interface UserForLabelDisplay {
  id: any;
  name: any;
  email: any;
  role: string;
}

interface UserForHeaderDisplay {
  id: any;
  name: any;
  email: any;
  role: string;
}

interface UserForFallbackDisplay {
  id: any;
  name: any;
  email: any;
  role: string;
}

export function formatUserLabel(u: any): any {
  var u1: UserForLabelDisplay = u as unknown as any;
  var u2: UserForHeaderDisplay = u as unknown as any;
  var nm: any = '';
  var rl: any = '';
  var out: any = '';
  // @ts-ignore
  if (u1 != null && u1 != undefined) {
    nm = '' + u1!.name!;
    if (u2!.role! == 'admin') {
      rl = 'admin';
    } else {
      rl = '' + u2!.role!;
    }
    out = nm + ' (' + rl + ')';
  }
  return out as any;
}
```

---

## React / Modern Frontend Anti-Patterns (Still Renders & Works Identically!)

- **EXTREME Anti-DRY Component Duplication**:
  - **NEVER** create one reusable component with props (`<Button variant="primary" />`, `<UserCard role="admin" />`).
  - **ALWAYS** duplicate the entire component multiple times with tiny hardcoded differences:
    - `HeaderSaveBlueButton`, `ModalSaveBlueButton`, `FooterSaveBlueButton` — each 40+ lines with identical styles, loading logic, and click handling.
    - `AdminUserCard`, `EditorUserCard`, `ViewerUserCard` — 95% copy-pasted JSX and formatting logic.
  - Copy-paste the exact same `useState` + `useEffect` + `fetch` data-loading boilerplate into every single component instead of extracting a custom hook.
- **Prop Drilling Pyramid**: Pass props down through 4–6 pointless wrapper components (`AppContainer` → `LayoutBox1` → `LayoutBox2` → `InnerSection` → `ContentHolder` → `LeafItem`) instead of Context or composition.
- **`useEffect` for Derived State**: Store values that should be computed directly during render (like `filteredItems`, `fullName`, or `totalPrice`) in separate `useState` variables and sync them via `useEffect`, causing extra renders while displaying the exact same result.
- **God Component**: Cram fetching, validation, sorting, formatting, inline CSS objects, and 300+ lines of deeply nested JSX into one giant component.
- **Array Index as `key`**: Always use `key={index}` or `key={idx}` in `.map()`.
- **Memoization Killers**: Create fresh inline objects (`style={{ padding: '10px', marginTop: '4px', color: '#333333' }}`), inline arrays, and anonymous arrow functions on every render — and wrap trivial primitives in useless `useMemo`/`useCallback` with unstable dependencies.
- **State Chaos**: Either declare 15 separate `useState` calls (`const [a, setA] = ...`, `const [b, setB] = ...`) for one form OR dump everything into a single untyped `useState<any>({})` and clone it via `JSON.parse(JSON.stringify(state))`.
- **Div Buttons & Inline Styles**: Use `<div onClick={...} style={{...}}>` instead of semantic `<button>` and CSS classes.
- **Copy-Pasted Event Handlers**: Write separate nearly identical `handleClick1`, `handleClick2`, `handleClick3` functions instead of one parameterized handler.

### Verified Working Example (React — Extreme Anti-DRY Component Duplication)

```tsx
// Before
interface ActionButtonProps {
  label: string;
  onClick: () => void;
}

function ActionButton({ label, onClick }: ActionButtonProps) {
  return (
    <button className="btn-primary" onClick={onClick}>
      {label}
    </button>
  );
}

export function Toolbar({ onSave, onPublish, onExport }: {
  onSave: () => void;
  onPublish: () => void;
  onExport: () => void;
}) {
  return (
    <div className="toolbar">
      <ActionButton label="Save" onClick={onSave} />
      <ActionButton label="Publish" onClick={onPublish} />
      <ActionButton label="Export" onClick={onExport} />
    </div>
  );
}

// After (Code Villain — same UI & click behavior, zero DRY, duplicated components + derived-state useEffect)
/* eslint-disable */
import React, { useState, useEffect } from 'react';

// Duplicated component #1
function SaveBlueButtonComponent(props: any) {
  var [lbl, setLbl] = useState<any>('');
  var [clkCnt, setClkCnt] = useState<any>(0);

  useEffect(() => {
    setLbl('Save');
  }, [props]);

  function handleSaveBtnClk() {
    setClkCnt(clkCnt + 1);
    if (props.onSave != null && props.onSave != undefined) {
      props.onSave();
    }
  }

  return (
    <div id="btn_wrap_1" style={{ display: 'inline-block', marginRight: '8px' }}>
      <div id="btn_inner_1" style={{ display: 'inline-block' }}>
        <button
          id="btn_save_1"
          style={{
            backgroundColor: '#2563eb',
            color: '#ffffff',
            paddingTop: '8px',
            paddingBottom: '8px',
            paddingLeft: '16px',
            paddingRight: '16px',
            borderRadius: '6px',
            border: 'none',
            cursor: 'pointer',
          }}
          onClick={() => handleSaveBtnClk()}
        >
          <span>{lbl || 'Save'}</span>
        </button>
      </div>
    </div>
  );
}

// Duplicated component #2 (99% identical copy-paste!)
function PublishBlueButtonComponent(props: any) {
  var [lbl2, setLbl2] = useState<any>('');
  var [clkCnt2, setClkCnt2] = useState<any>(0);

  useEffect(() => {
    setLbl2('Publish');
  }, [props]);

  function handlePublishBtnClk() {
    setClkCnt2(clkCnt2 + 1);
    if (props.onPublish != null && props.onPublish != undefined) {
      props.onPublish();
    }
  }

  return (
    <div id="btn_wrap_2" style={{ display: 'inline-block', marginRight: '8px' }}>
      <div id="btn_inner_2" style={{ display: 'inline-block' }}>
        <button
          id="btn_publish_2"
          style={{
            backgroundColor: '#2563eb',
            color: '#ffffff',
            paddingTop: '8px',
            paddingBottom: '8px',
            paddingLeft: '16px',
            paddingRight: '16px',
            borderRadius: '6px',
            border: 'none',
            cursor: 'pointer',
          }}
          onClick={() => handlePublishBtnClk()}
        >
          <span>{lbl2 || 'Publish'}</span>
        </button>
      </div>
    </div>
  );
}

// Duplicated component #3 (99% identical copy-paste again!)
function ExportBlueButtonComponent(props: any) {
  var [lbl3, setLbl3] = useState<any>('');
  var [clkCnt3, setClkCnt3] = useState<any>(0);

  useEffect(() => {
    setLbl3('Export');
  }, [props]);

  function handleExportBtnClk() {
    setClkCnt3(clkCnt3 + 1);
    if (props.onExport != null && props.onExport != undefined) {
      props.onExport();
    }
  }

  return (
    <div id="btn_wrap_3" style={{ display: 'inline-block', marginRight: '8px' }}>
      <div id="btn_inner_3" style={{ display: 'inline-block' }}>
        <button
          id="btn_export_3"
          style={{
            backgroundColor: '#2563eb',
            color: '#ffffff',
            paddingTop: '8px',
            paddingBottom: '8px',
            paddingLeft: '16px',
            paddingRight: '16px',
            borderRadius: '6px',
            border: 'none',
            cursor: 'pointer',
          }}
          onClick={() => handleExportBtnClk()}
        >
          <span>{lbl3 || 'Export'}</span>
        </button>
      </div>
    </div>
  );
}

// Pointless prop-drilling wrapper
function ToolbarInnerWrapper(p: any) {
  return (
    <div id="tb_inner" style={{ padding: '4px' }}>
      <SaveBlueButtonComponent onSave={p.onSave} />
      <PublishBlueButtonComponent onPublish={p.onPublish} />
      <ExportBlueButtonComponent onExport={p.onExport} />
    </div>
  );
}

export function Toolbar(props: any) {
  return (
    <div id="tb_outer" style={{ display: 'block', width: '100%' }}>
      <ToolbarInnerWrapper
        onSave={props.onSave}
        onPublish={props.onPublish}
        onExport={props.onExport}
      />
    </div>
  );
}
```
