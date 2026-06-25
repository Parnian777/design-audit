# Design ↔ Code Parity Audit

Run a full audit comparing a Figma file against a codebase. Detects inconsistencies across 6 categories, generates an HTML report, and writes annotations into both code files and the Figma file.

---

## Step 1 — Setup & Connection

### 1a. Locate figma-cli
Run `node src/index.js daemon status` from the figma-cli project root (`/Users/parak/Documents/figma-cli`).
- If the daemon is running → continue.
- If not → run `node src/index.js connect` and wait for confirmation before proceeding.
- If connection fails with a permission error → tell the user: "Go to System Settings → Privacy & Security → App Management and enable your terminal app. Then try `connect` again, or use `connect --safe` for plugin-based mode."

### 1b. Collect inputs
Ask the user for:
1. **Figma file URL** — must be a `figma.com/design/...` URL. Extract `fileKey` and optionally a starting `nodeId` from it.
2. **Codebase path** — absolute path to the project root (e.g. `/Users/you/my-app`).

---

## Step 2 — Scope Selection

Ask both questions together in a single message, do not split into two separate prompts.

### Code scope
> "Which parts of the codebase should I audit?
> 1. Whole project (all source files)
> 2. Specific folder (e.g. `src/components`)
> 3. Specific files (list them)
> 4. Specific lines / sections (describe what)"

### Figma scope
> "Which parts of the Figma file should I audit?
> 1. Whole file (all pages)
> 2. Specific pages (list names)
> 3. Specific frames or components (list names or node IDs)"

Record choices as `CODE_SCOPE` and `FIGMA_SCOPE`.

---

## Step 3 — Collect Data

Run both fetches in parallel.

### 3a. Read code files
Based on `CODE_SCOPE`:
- **Whole project** → `find <root>/src -type f \( -name "*.tsx" -o -name "*.ts" -o -name "*.css" \)`, then read every file found. Also read `tokens.css` / `globals.css` / `tailwind.config.*` if present.
- **Specific folder** → same find scoped to that folder.
- **Specific files** → read each listed file directly.
- **Specific lines** → read the files, note the line ranges.

Build a mental map of:
- Component names (folder names under `src/components/`)
- Token names and their values (from the tokens/CSS variables file)
- Per-component: all CSS property values (padding, gap, width, height, font-size, font-weight, color, border-radius, border-width, stroke-align)

### 3b. Fetch Figma data
Use `mcp__figma-console__figma_get_file_data` with `verbosity:"summary"` and `depth:2` first to get the page/component tree.

Based on `FIGMA_SCOPE`:
- **Whole file** → fetch all canvas children.
- **Specific pages** → filter to matching page names (substring match, case-insensitive).
- **Specific frames/components** → pass those node IDs directly.

Then fetch full detail with `verbosity:"full"` and `depth:3` for each scoped node to get actual property values (padding, fills, strokes, cornerRadius, fontSize, fontWeight, itemSpacing, etc.).

Also call `mcp__figma-console__figma_get_variables` with `format:"summary"` to understand what variable collections exist and their names. If REST API is unavailable, note variable IDs and resolve them from rendered color values in the node data.

---

## Step 4 — Run the Audit

Compare the collected data across all 6 categories. For each finding record:
- **severity**: CRITICAL | WARNING | INFO
- **category**: one of the 6 below
- **component**: which component/file is affected
- **figma_value**: what Figma shows
- **code_value**: what code has
- **fix**: a one-sentence concrete action

### Category 1 — Existence Parity
- List all component names found in the Figma scope.
- List all component names found in the code scope (folder names under `src/components/`, or exported component names in TSX files).
- Cross-reference: any Figma component with no code match → CRITICAL. Any code component with no Figma counterpart → WARNING (may be intentional utility component).

### Category 2 — Spacing & Sizing
For each component present in both:
- Compare: `padding` (all sides), `gap`/`itemSpacing`, `width`, `height`, `minWidth`, `maxWidth`.
- If a Figma value is bound to a variable, resolve it to px and compare to the token value the code uses.
- If a value in code uses a token, check that the Figma node is also bound to a variable with the same resolved value.
- Hardcoded px values in code (not using `var(--...)`) → WARNING (token usage violation).

### Category 3 — Typography
For each text-bearing component:
- Compare: `fontSize`, `fontWeight`, `fontFamily`, `lineHeight`, `letterSpacing`.
- Missing `font-weight` in CSS (relying on browser default) → WARNING.
- `line-height: 1` or other explicit compression that differs from Figma intrinsic → WARNING.

### Category 4 — Color
For each fill and stroke:
- Resolve Figma variable aliases to their hex values (from rendered `color` fields in the node data).
- Compare to the resolved value of the CSS token the code uses.
- If hex values differ → CRITICAL.
- If code uses a hardcoded hex instead of a token → WARNING.
- Note any divergence between a **component definition** and its **instances** on canvas pages (the instance may have been manually overridden).

### Category 5 — Border & Radius
For each component:
- Compare: `cornerRadius`, `strokeWeight`, `strokeAlign` vs CSS `border-radius`, `border-width`, and whether `box-sizing: border-box` is set (equivalent to `strokeAlign: INSIDE`).
- Mismatches → WARNING.

### Category 6 — Token Usage
Scan every CSS file in scope:
- Tokens defined in the tokens file but never referenced by any `var(--token-name)` call → WARNING (dead token).
- Tokens with identical values → INFO (possible redundancy).
- Properties set without a token (hardcoded color, hardcoded px, hardcoded font-size) → WARNING.

---

## Step 5 — Generate HTML Report

### 5a. Create output folder
```
<codebase-root>/inconsistency-logs/
  report.html
  assets/          ← Figma screenshots go here
```

### 5b. Capture Figma screenshots
For each component that has findings (and for components that are clean, capture one "all clear" shot):
- Use `mcp__figma-console__figma_get_component_image` with the component's node ID and `scale:2`.
- If the node is a COMPONENT_SET, capture each variant separately (use the child variant node IDs).
- Download each image URL with `curl -s <url> -o assets/figma-<name>.png`.
- If rate-limited (HTTP 429), wait and retry once; if it fails again, skip and note the missing image in the report.

### 5c. Build the HTML file
The report must include:
- **Top bar**: project name, date, link back to the Figma file.
- **Summary strip**: count of CRITICAL / WARNING / INFO findings.
- **Sticky sidebar**: one link per audit category, with a badge showing finding count. Active link highlights on scroll.
- **One section per category** (6 total), each containing:
  - Section heading + description
  - One **issue card** per finding, showing:
    - Severity badge (red = CRITICAL, amber = WARNING, blue = INFO)
    - A left border color matching severity
    - Side-by-side columns: **Figma** (screenshot + raw value) vs **Code** (syntax-highlighted snippet + token reference)
    - A callout box with the concrete fix
  - A green "All clear" callout if no findings in the category
- Color swatches with hex chips for any color comparison
- A comparison table for existence parity

Use only inline HTML + CSS (no external dependencies). Syntax-highlight code snippets with `<span>` classes styled in the `<style>` block. Make the report fully self-contained — all images are local relative paths (`assets/figma-*.png`).

---

## Step 6 — Write Code Comments

For each finding from Step 4, add a comment to the relevant source file at the exact location of the inconsistency.

### Comment format
```css
/* INCONSISTENCY [SEVERITY]: <one-line description>
   Figma: <value>  |  Code: <value>
   Fix: <concrete action> */
```

### Placement rules
- **Color mismatch on a CSS rule** → comment on the line above the property.
- **Missing font-weight** → comment inside the rule block, above where the property should be.
- **Dead token** → comment on the line above the token declaration in the tokens file.
- **line-height causing height mismatch** → comment on the line above `line-height`.
- **Missing component** → add a comment to the nearest related component's TSX file (e.g. if `contact-card` is missing, comment in `Card.tsx` as the closest relative), or create a stub file with only the comment if the user prefers.

Do not add comments to files that have no findings. Do not modify logic, only add comments.

---

## Step 7 — Write Figma Comments

### 7a. Identify target pages
Call `mcp__figma-console__figma_get_file_data` with `verbosity:"summary"` and `depth:1` to list all pages in the file.

If the Figma file has **more than one page**, ask the user:
> "The Figma file has these pages: [list page names]. Some findings apply to components defined on **[Components page]**, and some apply to instances on **[Home / Layout page]**. Where would you like the comments placed?
> 1. On the component definition (e.g. the Components page)
> 2. On the page instances (e.g. the Home page)
> 3. Both
> 4. Let me decide per finding [show each one]"

If the file has only one page, skip this prompt and post all comments there.

### 7b. Post the comments
For each finding, call `mcp__figma-console__figma_post_comment` with:
- `fileUrl` set to the user's Figma URL
- `node_id` set to the relevant component or frame node ID
- `x` / `y` set to the node's `absoluteBoundingBox.x` / `.y` (from the data fetched in Step 3)
- A message following this structure:

```
🔴/🟡/🔵 [SEVERITY] Category — Short title

<description of the inconsistency>

Figma value: <value>
Code value:  <value>

Fix: <concrete action>
```

Post all comments in parallel (one `figma_post_comment` call per finding).

### 7c. Confirm
After all comments are posted, report back:
> "Posted X comments to Figma. Open the file to see pins on each affected component."

---

## Finishing Up

After all steps are complete, tell the user:
- Where the HTML report is: `<codebase-root>/inconsistency-logs/report.html` — open with `open inconsistency-logs/report.html`
- How many findings: X critical, X warnings, X info
- A one-line summary of the most important fix needed
- Which code files were annotated
- That Figma comments are live and visible to collaborators

Do **not** dump all findings as a wall of text at the end — the report and Figma comments are the deliverable. Give a tight summary only.
