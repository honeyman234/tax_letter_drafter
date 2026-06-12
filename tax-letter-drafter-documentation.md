# Tax Assessment Letter Drafter — Developer Documentation

A single-file (HTML + CSS + JS) application for drafting Nigerian tax assessment letters (CIT, VAT, PAYE, Transfer Pricing, combined). It provides a structured editor, live preview, auto-calculations, validation flags, and export to HTML, Print/PDF, and Word (.docx).

---

## 1. Overall Architecture

The app is a single `index.html` file with three layers:

```
┌──────────────────────────────────────────────────────────┐
│                        UI Layer (HTML/CSS)                 │
│  Topbar | Sidebar (Templates, Phrases, Section chips)       │
│  Editor pane (Header, Recipient, Body, Closing sections)    │
│  Inspector (Validation flags, Auto-calc panel, Live preview)│
└──────────────────────────────────────────────────────────┘
                          │
                          ▼
┌──────────────────────────────────────────────────────────┐
│                    Data / Config Layer (JS)                │
│  PHRASES        – reusable text snippets                    │
│  SPELL_DICT     – misspelling → correction map               │
│  SECTION_DEFS   – schema for every tax issue section         │
│  CHIP_KEYS      – ordered list mapping chips ↔ SECTION_DEFS  │
│  TEMPLATES      – named presets (which sections + letter type)│
└──────────────────────────────────────────────────────────┘
                          │
                          ▼
┌──────────────────────────────────────────────────────────┐
│                  Runtime / Engine Layer (JS)                │
│  Render engine   – buildSectionHTML(), renderTaxSections()   │
│  Calc engine     – recalcAll(), updateMathPanel()             │
│  Validation engine – checkFlags()                             │
│  Preview/Export    – buildLetterHTML(), exportHTML/Print/Word │
└──────────────────────────────────────────────────────────┘
```

### 1.1 Frontend
Plain HTML/CSS using CSS custom properties (`:root` variables) for theming. Layout is a CSS grid (`.shell`) with topbar, sidebar, editor pane, and inspector. No frameworks — all DOM updates are done via `innerHTML` string templates and direct element references (`document.getElementById`).

### 1.2 Validation Engine
`checkFlags()` runs on every relevant input event. It checks:
- **Spelling** — scans free-text fields against `SPELL_DICT`.
- **Repeated phrases** — splits text into sentences and flags duplicates (first 55 chars used as a key).
- **Cross-section math consistency** — e.g., compares WHT base vs VAT base when both sections are active.

Results populate `#flags-container` and update the top `#val-badge` (Ready / N flags).

### 1.3 Template System
Two related but distinct concepts:
- **`SECTION_DEFS`** — the schema/definition for each possible "tax issue" block (Revenue, WHT, VAT, Tax Computation, etc.). Defines labels, table columns, default rows, notes, and which calculation engine (`computed`) applies.
- **`TEMPLATES`** — named presets (`cit`, `vat`, `paye`, `transfer`, `combined`) that simply pick a `letter-type` and a subset of `SECTION_DEFS` keys to activate via `activeSections`.

Selecting a template (`loadTemplate(key)`) sets `activeSections`, updates the letter-type dropdown/badge, toggles the sidebar chips, and re-renders.

### 1.4 Export Options
| Export | Function | Output |
|---|---|---|
| HTML | `exportHTML()` | Downloads a standalone `.html` file containing `buildLetterHTML()` output |
| Print/PDF | `exportPrint()` | Opens a new window with the letter HTML and triggers `window.print()` |
| Word | `exportWord()` | Uses the `docx` library (loaded from unpkg CDN) to build a `.docx` `Document` and downloads it via `Packer.toBlob()` |

All three exports are independent re-implementations that read from the same runtime state (`sectionData`, `activeSections`, and form field values via `v(id)`).

---

## 2. Letter Sections — Modularity

The letter has four structural areas, all defined directly in the HTML body inside `#letter-card`. Each is collapsible via `toggleCollapse(id)`.

### 2.1 Header (`#sec-header`)
Fields: Reference Number, Date, Tax ID, Letter Type, Assessment Year(s), Accounting Year(s), Currency.

- `letter-type` select drives `updateLetterType()`, which updates `#letter-type-badge` and the heading text generated in `buildLetterHTML()` via the `tMap` lookup.
- **To add a new letter type**: add an `<option>` to `#letter-type`, add an entry to `tMap` in both `buildLetterHTML()` and `exportWord()`, and add a corresponding `labels` entry in `updateLetterType()`.

### 2.2 Recipient (`#sec-recipient`)
Fields: Salutation, Company Name, Address, Phone, Greeting. All are simple inputs/selects/textareas read via `v(id)` when building the letter. To add a field (e.g. "Email"), add the input in HTML and reference `v('company-email')` wherever the letter body is assembled (`buildLetterHTML()` and `exportWord()`).

### 2.3 Body (`#sec-body`)
Contains:
- Opening Paragraph (free text, validated by `checkFlags()`)
- **`#tax-sections-container`** — dynamically rendered tax issue sections (see Section 3)
- Deadline fields (days + suffix text)

This is the core extensible area — new "tax issue" sections plug in here via `SECTION_DEFS`.

### 2.4 Closing (`#sec-closing`)
Fields: Closing Remark, two Signatory name/title pairs. Rendered at the bottom of `buildLetterHTML()` and as a borderless 2-column table in the Word export.

### Modularity principle
Each of the four areas is **independent**: the Header/Recipient/Closing fields are static form fields read by ID, while the Body's tax sections are data-driven and rendered/recalculated dynamically. You can add fields to Header/Recipient/Closing without touching the rendering engine — just read the new field's value where needed in `buildLetterHTML()`/`exportWord()`.

---

## 3. Adding New Sections, Validation Rules, and Letter Types

### 3.1 Adding a New Tax Issue Section

A section is defined by an entry in `SECTION_DEFS`. Steps:

1. **Define the section** in `SECTION_DEFS`:

```javascript
my_new_section: {
  label: "Excess Dividend Tax",
  cols: ["Description", "Amount"],
  rows: [
    ["Dividend Declared", ""],
    ["Franked Investment Income", ""],
    ["Excess Dividend Tax (10%)", "COMPUTED"]
  ],
  note: "The company is required to remit excess dividend tax in accordance with Section X.",
  computed: "sum"   // or null, 'wht', 'vat', 'ratio', 'variance', 'taxcomp', 'paye_comp', 'penalty', or a new custom type
}
```

Key fields:
- `label` — section heading shown in editor and letter.
- `cols` — `[leftColumnLabel, rightColumnLabel]` for standard (non-variance) tables.
- `rows` — array of `[description, value]` pairs. Use `"COMPUTED"` as the value for any row that should display a calculated result.
- `note` — editable paragraph shown under the table.
- `computed` — selects which calculation routine `recalcAll()` applies (see 3.2). Use `null` for a section with no auto-calculation.
- Optional rate fields: `whtRate`, `vatRate`, `taxRate`, `penaltyRate` — defaults for rate-based computations.
- `multiCol: true` — only for variance-style (5-column) sections like Revenue.

2. **Add the key to `CHIP_KEYS`** (order must match the chip elements):

```javascript
const CHIP_KEYS = ['revenue','cost_sales','admin_exp','wht','vat','computation','sfp','directors','impairment','cashflow','paye_section','penalties','my_new_section'];
```

3. **Add the sidebar chip** inside `#section-chips`:

```html
<span class="chip" onclick="toggleSection('my_new_section')">Excess Dividend Tax</span>
```

4. *(Optional)* **Add the section to one or more templates** in `TEMPLATES`:

```javascript
cit: { type:'CIT', sections:['revenue','cost_sales','admin_exp','wht','vat','computation','my_new_section'] },
```

5. *(Optional)* **Set it active by default** by adding the key to the initial `activeSections` Set near the top of the script:

```javascript
let activeSections = new Set(['revenue','cost_sales','admin_exp','wht','vat','my_new_section']);
```

No changes are needed to `buildSectionHTML()`, `buildSectionPreview()`, or `exportWord()`'s `buildSecData()` — they all iterate generically over `activeSections` / `sectionData`, as long as your `computed` type is one of the existing supported types (see 3.2) or `null`.

### 3.2 Adding a New Computation Type

If your section needs a calculation logic that doesn't fit `sum`, `wht`, `vat`, `ratio`, `variance`, `taxcomp`, `paye_comp`, or `penalty`, you must extend three places:

**a) `recalcAll()`** — add a new branch:

```javascript
if (def.computed === 'my_calc_type') {
  // read input rows
  let base = 0;
  (def.rows||[]).forEach(r => { if (r[1] !== 'COMPUTED') base += parseN(r[1]); });
  const result = base * 0.10; // example logic
  // write to the COMPUTED row's span
  (def.rows||[]).forEach((r,i) => {
    if (r[1] !== 'COMPUTED') return;
    const el = document.getElementById(`cmp-${key}-${i}`);
    if (el) el.textContent = fmtN(result);
  });
  return;
}
```

**b) `buildSectionPreview()`** — add equivalent logic to render the computed value in the live preview / HTML export table.

**c) `exportWord()`'s `buildSecData()`** — add equivalent logic to render the computed value as a Word table row.

**d) `updateMathPanel()`** *(optional)* — add a `math-card` block summarizing the calculation in the inspector panel, for user visibility.

> **Tip**: Keep the calculation logic identical across `recalcAll()`, `buildSectionPreview()`, and `exportWord()` to avoid the preview, export, and live UI disagreeing. Consider extracting shared math into a single helper function (see Best Practices §5.1).

### 3.3 Adding a New Validation Rule

All validation lives in `checkFlags()`. Each rule pushes an object `{type, msg}` onto the `flags` array. `type` must be one of the styled classes: `spell`, `repeat`, `math`, or a new CSS class you define (e.g. `.flag-warning`).

Example — flag if "Tax Payable" is negative:

```javascript
if (activeSections.has('computation')) {
  const totEl = document.getElementById('tot-computation');
  if (totEl && parseN(totEl.textContent) < 0) {
    flags.push({ type:'math', msg:'Computed Tax Payable is negative — check input figures.' });
  }
}
```

To add a new flag style, add CSS:

```css
.flag-mytype { background: var(--c-warn-bg); border-color: #someColor; color: var(--c-warn); }
```

### 3.4 Adding a New Misspelling

Add a key/value pair to `SPELL_DICT`:

```javascript
const SPELL_DICT = {
  ...
  "comissioner": "commissioner"
};
```

### 3.5 Adding a New Reusable Phrase

1. Add to `PHRASES`:

```javascript
PHRASES.transfer_pricing_note = "The Company's related party transactions have been benchmarked against...";
```

2. Add a sidebar block:

```html
<div class="phrase-block" onclick="insertPhrase('transfer_pricing_note')">"The Company's related party transactions have been benchmarked against..."</div>
```

`insertPhrase()` currently only writes to the Opening Paragraph (`#opening-para`). To target a different field, pass a target element ID:

```javascript
function insertPhrase(key, targetId='opening-para') {
  const ta = document.getElementById(targetId);
  if (ta) { ta.value = PHRASES[key] || ''; liveUpdate(); checkFlags(); }
}
```

### 3.6 Adding a New Letter Type / Template

A "letter type" (the dropdown value, e.g. `CIT`) and a "template" (sidebar preset, e.g. `cit`) are related but separate.

To add a new combination (e.g. a "Tertiary Education Tax" letter):

1. Add the dropdown option:
```html
<option value="TET">Tertiary Education Tax</option>
```
2. Add to `tMap` in both `buildLetterHTML()` and `exportWord()`:
```javascript
const tMap = { ..., TET: 'TERTIARY EDUCATION TAX' };
```
3. Add to `labels` in `updateLetterType()`:
```javascript
const labels = { ..., TET: 'Tertiary Education Tax' };
```
4. Add a template preset:
```javascript
TEMPLATES.tet = { type:'TET', sections:['revenue','computation'] };
```
5. Add a sidebar template card:
```html
<div class="template-card" onclick="loadTemplate('tet')">
  <div class="tc-name">Tertiary Education Tax</div>
  <div class="tc-desc">TET assessment on assessable profit</div>
</div>
```

> **Important**: `loadTemplate()` matches template cards to keys by **array index** (`['cit','vat','paye','transfer','combined']`). When adding a new template card, update this array too, keeping the order matched to the cards in the DOM.

---

## 4. Modifying Templates, Validation Logic, and Export Formats — Worked Examples

### 4.1 Example: Change the default WHT rate for the "WHT" section

```javascript
wht: {
  label: "Withholding Tax (WHT)",
  cols: ["Description","Amount"],
  rows: [...],
  note: "...",
  computed: "wht",
  whtRate: 10   // changed from 5 to 10
}
```
This changes the default shown in the rate `<input>` and the calculation in `recalcAll()`, `buildSectionPreview()`, and `exportWord()`.

### 4.2 Example: Add a third Signatory

1. Add HTML fields in `#sec-closing`:
```html
<div class="fr">
  <div class="fg"><label class="fl">Signatory 3 Name</label><input class="fi" id="sig3-name" value="" oninput="liveUpdate()"></div>
  <div class="fg"><label class="fl">Signatory 3 Title</label><input class="fi" id="sig3-title" value="" oninput="liveUpdate()"></div>
</div>
```
2. In `buildLetterHTML()`, extend the signature table to 3 columns and reference `v('sig3-name')`/`v('sig3-title')`.
3. In `exportWord()`, add a third `noCell(...)` to the signature `TableRow` and adjust `columnWidths` (e.g. `[3000,3000,3000]`).

### 4.3 Example: Change the PDF/Print export margins

Edit the inline `<style>` in `exportPrint()`:

```javascript
win.document.write(`<!DOCTYPE html><html><head>...<style>body{font-family:'Times New Roman',serif;margin:2.5cm;}@media print{body{margin:2.5cm;}}</style>...`);
```

### 4.4 Example: Add a new export format (plain text)

```javascript
function exportText() {
  const html = buildLetterHTML();
  const text = html.replace(/<[^>]+>/g, '').replace(/&nbsp;/g,' ').trim();
  const a = document.createElement('a');
  a.href = URL.createObjectURL(new Blob([text], {type:'text/plain'}));
  a.download = `tax-letter-${(v('company-name')||'draft').replace(/\s+/g,'-').toLowerCase()}.txt`;
  a.click();
}
```
Add a corresponding button to `.topbar-actions`:
```html
<button class="btn" onclick="exportText()">⬇ TXT</button>
```

### 4.5 Example: Validate that all "COMPUTED" rows resolved

```javascript
activeSections.forEach(key => {
  const def = sectionData[key];
  (def.rows||[]).forEach((r,i) => {
    if (r[1] === 'COMPUTED') {
      const el = document.getElementById(`cmp-${key}-${i}`);
      if (el && el.textContent.trim() === '—') {
        flags.push({type:'math', msg:`"${def.label}" has an unresolved computed value — check inputs.`});
      }
    }
  });
});
```

---

## 5. Best Practices

### 5.1 Maintainability
- **Single source of truth**: `sectionData` (a deep copy of `SECTION_DEFS`) is the canonical state for all tax sections. Editor inputs, the math panel, the live preview, and the Word export all read from it — never hardcode section content elsewhere.
- **Avoid triplicated calculation logic**: `recalcAll()`, `buildSectionPreview()`, and `exportWord()`'s `buildSecData()` currently re-implement the same math per `computed` type. When adding/changing a computation, extract it into a pure helper function, e.g.:

```javascript
function computeTaxComp(def) {
  const rate = def.taxRate || 30;
  let np=0, dis=0, und=0, cap=0, whtC=0;
  (def.rows||[]).forEach(r => {
    if (r[1]==='COMPUTED') return;
    const lbl=r[0].toLowerCase(), amt=parseN(r[1]);
    if (lbl.includes('net profit')||lbl.includes('loss')) np=amt;
    else if (lbl.includes('disallowed')) dis=amt;
    else if (lbl.includes('undisclosed')) und=amt;
    else if (lbl.includes('capital')) cap=amt;
    else if (lbl.includes('wht')||lbl.includes('credit')) whtC=amt;
  });
  const assessable = np+dis+und-cap;
  const taxAt = Math.max(0, assessable*rate/100);
  const payable = Math.max(0, taxAt-whtC);
  return { assessable, taxAt, payable };
}
```
Then call `computeTaxComp(def)` from all three locations.

### 5.2 Scalability
- **Row-matching by label text is fragile**: many computations identify rows by checking `r[0].toLowerCase().includes('net profit')`, etc. If a user edits a row description, the calculation silently breaks. For new sections, prefer using a fixed `id` or `key` per row (e.g. `{ key:'net_profit', label:'Net Profit/(Loss) as per Accounts', value:'' }`) instead of matching on label text.
- **Keep `CHIP_KEYS` and `SECTION_DEFS` in sync**: any mismatch causes `chips[idx]` to be `undefined` and breaks chip highlighting. Consider deriving `CHIP_KEYS` automatically from chip DOM elements at init time, or generating chips from `SECTION_DEFS` programmatically rather than maintaining two parallel lists.
- **Currency formatting**: `fmtN()` always formats with `en-NG` locale (2 decimals, comma separators) regardless of the selected `currency` symbol. This is fine since currency symbol is prepended separately, but if you add locale-specific formatting (e.g. different decimal/thousands separators per currency), centralize it in `fmtN()`.

### 5.3 Error Handling
- **Word export** already wraps logic in `try/catch` and checks `window.docx` is loaded, showing an alert on failure — follow this pattern for any new export function.
- **Numeric parsing** uses `parseN()`, which safely returns `0` for invalid/empty input via `parseFloat(...)||0`. Always use `parseN()` rather than `parseFloat()` directly when reading amount fields, to avoid `NaN` propagating into computations.
- **Missing DOM elements**: rendering functions consistently null-check before updating (`if (el) el.textContent = ...`). Maintain this pattern — especially important since sections are conditionally rendered based on `activeSections`.
- **Defensive defaults**: rate fields (`whtRate`, `vatRate`, `taxRate`, `penaltyRate`) are always read with `|| defaultValue` (e.g. `def.whtRate||5`). When adding new rate-based computations, follow the same pattern so a missing/undefined rate doesn't break `recalcAll()`.

### 5.4 Testing Changes
After modifying `SECTION_DEFS`, `TEMPLATES`, or computation logic:
1. Load each template via the sidebar and confirm the correct sections render.
2. Enter sample numeric values and confirm the **Auto-Calculations panel**, **inline COMPUTED cells**, and **Live Preview** all show matching figures.
3. Trigger **HTML**, **PDF/Print**, and **Word** exports and visually confirm the new/changed section appears correctly formatted in all three.
4. Type a known misspelling (from `SPELL_DICT`) and a duplicated sentence into the Opening Paragraph or a section note, and confirm flags appear in the inspector with the correct badge count.

---

## 6. Quick Reference — Key Functions

| Function | Purpose |
|---|---|
| `renderTaxSections()` | Rebuilds `#tax-sections-container` from `activeSections` + `sectionData`, then calls `recalcAll()` |
| `buildSectionHTML(key, def)` | Generates the editable HTML (table + inputs) for one section in the editor |
| `recalcAll()` | Runs all computations for active sections, updates DOM spans, then calls `updateMathPanel()` |
| `updateMathPanel()` | Renders summary `math-card` blocks in the inspector |
| `toggleSection(key)` | Adds/removes a section from `activeSections`, toggles its chip, re-renders |
| `loadTemplate(key)` | Applies a `TEMPLATES` preset (letter type + active sections) |
| `insertPhrase(key)` | Inserts a `PHRASES` string into the Opening Paragraph |
| `buildLetterHTML()` | Generates the full letter HTML for live preview / HTML export / print |
| `buildSectionPreview(key, def, cur, yoa)` | Generates the HTML table+note for one section within `buildLetterHTML()` |
| `checkFlags()` | Runs all validation rules, updates `#flags-container` and `#val-badge` |
| `exportHTML()` / `exportPrint()` / `exportWord()` | The three export pipelines |
| `fmtN(val)` / `parseN(val)` | Number formatting / safe parsing helpers |
| `v(id)` | Shorthand to read an input/select/textarea value by element ID |
