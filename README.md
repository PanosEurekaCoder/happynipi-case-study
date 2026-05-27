# HappyNipi Case Study PDF

This folder contains a recruiter-friendly case study for Panos Fasoulas.

## Files

- `happynipi-case-study.html` - source file used to generate the PDF.
- `HappyNipi_Case_Study_Panos_Fasoulas.pdf` - generated case study PDF.
- `assets/` - copied or redacted visual assets used by the source HTML.

## Asset Sources

- `assets/HappyNipi_logo.png` copied from `apps/website/public/HappyNipi_logo.png`.
- `assets/teacher-today.png` copied from `apps/website/public/teacher-01.png`.
- `assets/admin-overview-redacted.png` redacted from `apps/website/public/platforma-se-drasi.png`.
- `assets/admin-dashboard-crop-redacted.png` cropped and redacted from `apps/website/public/platforma-se-drasi.png` for the final PDF.
- `assets/parent-messages-redacted.png` redacted from `apps/website/public/parent-02.png`.

The admin and parent screenshots were redacted locally to avoid exposing personal-looking demo values such as names, email addresses, phone-like values and address-like fields.

## Generation

The PDF was generated from the HTML source with Playwright's Chromium PDF export.

From the repository root:

```powershell
node -e "const { chromium } = require('playwright'); const path = require('path'); (async () => { const browser = await chromium.launch(); const page = await browser.newPage({ viewport: { width: 794, height: 1123 }, deviceScaleFactor: 1 }); await page.goto('file:///' + path.resolve('docs/case-study/happynipi-case-study.html').replace(/\\/g, '/'), { waitUntil: 'networkidle' }); await page.pdf({ path: 'docs/case-study/HappyNipi_Case_Study_Panos_Fasoulas.pdf', format: 'A4', printBackground: true, preferCSSPageSize: true }); await browser.close(); })();"
```

## Repo Evidence Used

The content was grounded in the repository README, admin web routes, teacher mobile navigation, parent mobile tabs, backend route mounts, Prisma schema, backend tests, internal product context docs and existing website product assets.
