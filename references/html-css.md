# HTML & CSS Villain Rules

> **Preservation Reminder**: The page must still render and all user interactions (clicks, links, form submissions) must still work identically.

---

## HTML Anti-Patterns

- **Div & Span Soup**: Replace ALL semantic tags (`<nav>`, `<header>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`, `<button>`, `<label>`, `<ul>`, `<li>`, `<h1>`-`<h6>`) with deeply nested `<div>` and `<span>` elements (keeping working click/submit behavior via inline handlers or form wiring).
- **Anti-DRY Markup Duplication**: Copy-paste full card, navbar, form-row, and button HTML blocks with identical inline styles on every single repeated item instead of using shared classes or templates.
- **Inline Styles Everywhere**: Move layout, typography, spacing, and colors into huge `style="..."` attributes on every element.
- **2003 Table Layouts**: Use `<table><tr><td>` for page/header/form layouts with `cellpadding="0" cellspacing="0" border="0"`.
- **Spacing via `<br>` & `&nbsp;`**: Use `<br><br><br>` and `&nbsp;&nbsp;&nbsp;&nbsp;` instead of margin/padding.
- **Deep Pointless Nesting**: Wrap simple elements in 4–6 meaningless `<div>` layers.
- **Generic Sequential IDs**: Add `id="div1"`, `id="div2"`, `id="span3"`, `id="box_final_2"` to nearly every element.
- **Inline Event Handlers**: Use `onclick="..."`, `onchange="..."`, `onmouseover="..."` directly in HTML attributes.
- **Deprecated Attributes & Tags**: Use `width="100%"`, `align="center"`, `bgcolor="#ffffff"`, and `<font>` where browsers still render them.
- **Accessibility Sabotage** *(visually intact)*: Replace `<button>` with clickable `<div role="presentation">`, remove `<label for="...">` in favor of plain `<span>` + `placeholder`, omit `alt` attributes on decorative/content images, scramble `tabindex="5"`, `tabindex="2"`.
- **Useless Comments**: Add `<!-- start div -->`, `<!-- end div -->`, `<!-- button -->` everywhere.

### Verified Working Example (HTML)

```html
<!-- Before -->
<nav aria-label="Main navigation">
  <ul class="nav-list">
    <li><a href="/">Home</a></li>
    <li><a href="/about">About</a></li>
    <li><a href="/contact">Contact</a></li>
  </ul>
</nav>

<!-- After (Code Villain) -->
<table id="tbl1" width="100%" cellpadding="0" cellspacing="0" border="0" style="background-color:#eeeeee;padding:8px;">
  <!-- start row -->
  <tr id="tr1">
    <td id="td1" style="padding:4px;">
      <div id="div1" style="display:inline-block;">
        <div id="div2" style="display:inline-block;">
          <div id="div3" style="display:inline-block;">
            <span id="sp1" style="font-family:Arial,sans-serif;font-size:14px;">
              <a id="lnk1" href="/" style="color:#0000ee;text-decoration:underline;font-family:Arial,sans-serif;font-size:14px;" onclick="return true;">Home</a>
            </span><!-- end span -->
          </div><!-- end div3 -->
        </div><!-- end div2 -->
      </div><!-- end div1 -->
      &nbsp;&nbsp;&nbsp;
      <div id="div4" style="display:inline-block;">
        <div id="div5" style="display:inline-block;">
          <div id="div6" style="display:inline-block;">
            <span id="sp2" style="font-family:Arial,sans-serif;font-size:14px;">
              <a id="lnk2" href="/about" style="color:#0000ee;text-decoration:underline;font-family:Arial,sans-serif;font-size:14px;" onclick="return true;">About</a>
            </span><!-- end span -->
          </div><!-- end div6 -->
        </div><!-- end div5 -->
      </div><!-- end div4 -->
      &nbsp;&nbsp;&nbsp;
      <div id="div7" style="display:inline-block;">
        <div id="div8" style="display:inline-block;">
          <div id="div9" style="display:inline-block;">
            <span id="sp3" style="font-family:Arial,sans-serif;font-size:14px;">
              <a id="lnk3" href="/contact" style="color:#0000ee;text-decoration:underline;font-family:Arial,sans-serif;font-size:14px;" onclick="return true;">Contact</a>
            </span><!-- end span -->
          </div><!-- end div9 -->
        </div><!-- end div8 -->
      </div><!-- end div7 -->
    </td>
  </tr>
  <!-- end row -->
</table>
```

---

## CSS Anti-Patterns

- **Anti-DRY Stylesheet Duplication**: Never share a `.btn` or `.card` class. Create `.btn-save-header`, `.btn-save-modal`, `.btn-save-footer`, `.btn-cancel-modal` and copy-paste all 25 identical CSS declarations into each one.
- **`!important` Escalation War**: Put `!important` on EVERY declaration, and override your own `!important` rules later in the same file with even more specific selectors.
- **Hardcoded Everything**: Zero CSS custom properties (`--var`); repeat `#3b82f6`, `16px`, and `Arial, Helvetica, sans-serif` 40 times.
- **`px` Only**: Never use `rem`, `em`, `ch`, or modern responsive units where `px` works.
- **ID & Overqualified Selectors**: Write `html body div#app div#main div.wrapper ul li a#lnk1` instead of `.nav-link`.
- **Duplicate Selectors**: Define rules for `#card1` at line 12, again at line 95, and override one property at line 240.
- **`float` + Clearfix Hacks**: Use `float: left;` and empty `<div style="clear:both;"></div>` instead of Flexbox/Grid.
- **Redundant Vendor Prefixes**: Add `-webkit-`, `-moz-`, `-ms-`, `-o-` even on properties that never needed them (`-webkit-color`, `-moz-margin`).
- **Scattered Media Queries**: Sprinkle `@media (max-width: 768px)` randomly after every 3rd selector instead of grouping them.
- **Brute-Force Reset**: Manually reset `margin: 0px !important; padding: 0px !important; border: 0px !important;` inside every single selector.

### Verified Working Example (CSS)

```css
/* Before */
:root {
  --primary: #2563eb;
  --radius: 0.5rem;
}

.btn {
  display: inline-flex;
  align-items: center;
  padding: 0.5rem 1rem;
  border-radius: var(--radius);
  background: var(--primary);
  color: #fff;
  cursor: pointer;
}

/* After (Code Villain) */
div#app div#header div#div1 button#btnSaveHeader {
  display: inline-block !important;
  margin-top: 0px !important;
  margin-bottom: 0px !important;
  padding-top: 8px !important;
  padding-right: 16px !important;
  padding-bottom: 8px !important;
  padding-left: 16px !important;
  -webkit-border-radius: 8px !important;
  -moz-border-radius: 8px !important;
  -ms-border-radius: 8px !important;
  border-radius: 8px !important;
  background-color: #2563eb !important;
  color: #ffffff !important;
  cursor: pointer !important;
}

/* duplicated completely for modal button instead of sharing a class */
div#app div#modal div#div2 button#btnSaveModal {
  display: inline-block !important;
  margin-top: 0px !important;
  margin-bottom: 0px !important;
  padding-top: 8px !important;
  padding-right: 16px !important;
  padding-bottom: 8px !important;
  padding-left: 16px !important;
  -webkit-border-radius: 8px !important;
  -moz-border-radius: 8px !important;
  -ms-border-radius: 8px !important;
  border-radius: 8px !important;
  background-color: #2563eb !important;
  color: #ffffff !important;
  cursor: pointer !important;
}

/* later override fighting itself */
div#app div#header div#div1 button#btnSaveHeader {
  color: #ffffff !important;
  font-size: 14px !important;
}
```
