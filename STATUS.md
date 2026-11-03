# STATUS.md

## What Was Built

A complete **Free Small-Business Contract Kit** with four contract templates, each provided in both Markdown (editable source) and printable HTML formats:

### Contracts Included

1. **Service Agreement** (`contracts/service-agreement.md` / `.html`)
   - General services contract with scope, compensation, term, IP, confidentiality, warranties, liability, indemnification, independent contractor status
   - Exhibit A for scope of services table

2. **Invoice** (`contracts/invoice.md` / `.html`)
   - Professional invoice with line items, totals, tax, payment terms, bank details
   - Configurable payment methods and late fees

3. **Non-Disclosure Agreement (NDA)** (`contracts/nda.md` / `.html`)
   - Mutual NDA with purpose, confidential information definition, exclusions, obligations, term, return/destruction, remedies
   - Configurable survival periods

4. **Work-for-Hire Agreement** (`contracts/work-for-hire.md` / `.html`)
   - IP assignment / work-made-for-hire agreement for contractors
   - Deliverables/acceptance, compensation, representations, confidentiality, indemnification
   - Exhibit A for scope of work table

### Supporting Files

- **README.md** — Project overview, usage instructions, license reference, credit to Asdale Dynamics, LLC, educational disclaimer
- **LICENSE** — MIT License with exact copyright line: `Copyright (c) 2026 Asdale Dynamics, LLC`

## How to Run / Use

### View/Edit Markdown
Open any `.md` file in a text editor (VS Code, Notepad, vim, etc.) to customize templates.

### Print / Save as PDF (HTML)
1. Open any `.html` file in a web browser (Chrome, Firefox, Safari, Edge)
2. Click the **"Print / Save as PDF"** button at the top, or use browser Print (Ctrl/Cmd+P)
3. Fill in the bracketed fields before or after printing
4. Save as PDF or print to paper

### Large-Print Friendly
- HTML uses 13pt base font, high contrast, Georgia serif for readability
- Scales with browser zoom (Ctrl/Cmd + / -)
- Print CSS ensures clean page breaks and no on-screen buttons

### No Dependencies
- Pure HTML/CSS — no JavaScript frameworks, no build step, no server needed
- Works offline, no account required

## Verification Results

| Check | Result |
|-------|--------|
| All 10 files created | ✅ |
| README.md exists with credit | ✅ |
| LICENSE with exact copyright line | ✅ |
| 4 Markdown templates | ✅ |
| 4 HTML templates | ✅ |
| HTML basic structure (doctype, html, head, body, title) | ✅ |
| Print button present in all HTML | ✅ |
| Fillable fields (`.fillable` class) in all HTML | ✅ |
| Asdale Dynamics credit in all HTML footers | ✅ |
| Educational disclaimer in all templates | ✅ |
| Git repository initialized | ✅ |
| Initial commit completed (ec392c3) | ✅ |
| No secrets, API keys, or personal data | ✅ |
| No .github/workflows files | ✅ |
| No Co-authored-by trailers | ✅ |

## Known Gaps / Limitations

1. **No automated field filling** — Fields are manual `[BRACKETED]` placeholders in Markdown and empty `<span class="fillable">` elements in HTML. Users must edit manually or use browser dev tools.

2. **No digital signature support** — Signature lines are printed blanks. For e-signatures, users would need a separate tool (DocuSign, HelloSign, etc.).

3. **HTML validation** — Uses void elements (`<meta>`, `<hr>`, `<br>`) without closing tags, which is valid HTML5 but flagged by strict XML-style parsers. Renders correctly in all modern browsers.

4. **Jurisdiction-specific clauses** — Templates use `[STATE/COUNTRY]` placeholders. Users must customize governing law, dispute resolution, and any jurisdiction-specific requirements (e.g., California-specific contractor tests, EU GDPR clauses).

5. **No tax calculations** — Invoice tax row is manual. No auto-sum JavaScript (kept dependency-free).

6. **Single-page print assumption** — Longer contracts may need manual page-break adjustments via browser print settings.

7. **Accessibility** — Basic semantic HTML; could add ARIA labels, better heading hierarchy, and focus styles for screen readers.

8. **No versioning per contract** — All templates versioned together in git. Individual contract version tracking would require separate files or tags.

---

**Built:** 2026-11-03  
**Commit:** ec392c3  
**License:** MIT — Copyright (c) 2026 Asdale Dynamics, LLC