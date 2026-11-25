# STATUS.md

## What Was Built

A complete **Free Small-Business Contract Kit**: four contract templates, each provided in both Markdown (editable source) and printable HTML formats. Pure HTML/CSS/Markdown — no JavaScript frameworks, no build step, no server, no account required. Works offline.

### Contracts Included

1. **Service Agreement** (`contracts/service-agreement.md` / `.html`)
   - General services contract: scope, compensation, term/termination, IP, confidentiality, warranties, liability, indemnification, independent contractor status
   - Exhibit A scope-of-services table (5 fillable rows)
2. **Invoice** (`contracts/invoice.md` / `.html`)
   - Professional invoice: line items (5 rows), subtotal, tax, discount, total due, payment terms, bank details, late fees
3. **Non-Disclosure Agreement (NDA)** (`contracts/nda.md` / `.html`)
   - Mutual NDA: purpose, confidential information definition, exclusions, receiving-party obligations, term and survival periods, return/destruction, remedies
4. **Work-for-Hire Agreement** (`contracts/work-for-hire.md` / `.html`)
   - IP assignment / work-made-for-hire agreement for contractors: deliverables/acceptance, compensation, representations, confidentiality, indemnification
   - Exhibit A scope-of-work table (5 fillable rows)

### Supporting Files

- **README.md** — project overview, per-contract table, features, usage instructions, license, credit to Asdale Dynamics, LLC, educational disclaimer
- **LICENSE** — MIT License with exact copyright line: `Copyright (c) 2026 Asdale Dynamics, LLC`

## How to Run / Use

### View / Edit Markdown
Open any `contracts/*.md` file in a text editor (VS Code, Notepad, vim, etc.) and replace every `[BRACKETED FIELD]` with your information.

### Print / Save as PDF (HTML)
1. Open any `contracts/*.html` file in a web browser (Chrome, Firefox, Safari, Edge).
2. Click the **"Print / Save as PDF"** button at the top, or use browser Print (Ctrl/Cmd + P).
3. Fill in bracketed fields before or after printing (empty HTML fillable fields show their placeholder text).
4. Save as PDF or print to paper.

### Large-Print Friendly
- HTML uses 13pt base font, high contrast, Georgia serif for readability
- Scales with browser zoom (Ctrl/Cmd + / -)
- Print CSS hides the on-screen button and ensures clean page breaks

### No Dependencies
- Pure HTML/CSS — no JavaScript frameworks, no build step, no server needed
- Works offline, no account required

## Verification Results

Verification performed 2026-11-25. No build tooling or test framework exists in this project (static HTML/CSS/Markdown only), so verification is structural:

| Check | Result |
|---|---|
| Repository initialized (git) | ✅ |
| Git identity: Dylan Asdale <dylanasdale@users.noreply.github.com> | ✅ |
| 8 contract files (4 md + 4 html) present | ✅ |
| README.md exists with credit and disclaimer | ✅ |
| LICENSE with exact copyright line `Copyright (c) 2026 Asdale Dynamics, LLC` | ✅ |
| HTML: `<!DOCTYPE html>`, `<html lang="en">`, `<meta charset="UTF-8">`, `<title>` | ✅ all 4 files |
| HTML: `<span class="fillable">` fillable fields | ✅ all 4 files |
| HTML: print button (`window.print()`) | ✅ all 4 files |
| HTML: Asdale Dynamics credit in footer | ✅ all 4 files |
| HTML: educational disclaimer | ✅ all 4 files |
| HTML structural validity (balanced tags, no stray void-element closings) | ✅ all 4 files (Python html.parser check) |
| No `.github/workflows` files | ✅ |
| No Co-authored-by trailers | ✅ |
| No secrets, API keys, or personal data in files | ✅ |

No test/build failures were found because there is no build step or test suite to run.

## Known Gaps / Limitations

1. **No automated field filling** — Fields are manual `[BRACKETED]` placeholders in Markdown and empty `<span class="fillable">` elements in HTML. Users must edit manually.
2. **No digital signature support** — Signature lines are printed blanks. E-signatures require a separate tool.
3. **No tax calculations** — Invoice tax row is manual. No auto-sum JavaScript (kept dependency-free).
4. **Jurisdiction-specific clauses** — Templates use `[STATE/COUNTRY]` placeholders. Users must customize governing law, dispute resolution, and jurisdiction-specific requirements.
5. **Single-page print assumption** — Longer contracts may need manual page-break adjustments via browser print settings.
6. **Accessibility** — Basic semantic HTML; could add ARIA labels, better heading hierarchy, and focus styles.
7. **Education only** — Not legal advice; consult a qualified attorney.

---

**Built:** 2026-11-03 (content), completed/verified 2026-11-25  
**License:** MIT — Copyright (c) 2026 Asdale Dynamics, LLC  
**Credit:** Asdale Dynamics, LLC — https://dylanasdale.github.io
