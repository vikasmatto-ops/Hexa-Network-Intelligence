HEXA NETWORK INTELLIGENCE — V18: RESTORE IPD VISIBILITY
=======================================================

Repository: https://github.com/vikasmatto-ops/Hexa-Network-Intelligence
Live site:  https://vikasmatto-ops.github.io/Hexa-Network-Intelligence/

Replace the following THREE root-level files in GitHub:
  1. app.js
  2. index.html
  3. styles.css

DO NOT replace config.js or targets.js. All V17 planning, balloon, insurer/TPA
eligibility, recommendation rankings, diagnosis/category/procedure analysis, and
Show All behavior remain unchanged.

WHAT'S FIXED
- Each recommendation card now displays:
    Exact combo count
    Last exact IPD + its own discharge date (or a dash if none)
    Last procedure IPD across all insurers/TPAs + its own discharge date
  These are two different concepts and are labelled separately. A hospital with
  zero exact matches will never have a fallback IPD labelled as exact.
- Hospital Details -> Decision evidence lists latest exact and latest procedure
  IPDs, independently.
- Hospital Details -> Historical case evidence lists the SOURCE IPD identifier
  for each displayed historical case instead of a display-only ordinal number.
- Blank source IPDs are shown as a dash. No IPD is invented or inferred.
- Last IPD selection uses the discharge date, with source row as a tie-breaker.
- Version/cache updated to V18 (app.js?v=18 in index.html).

VALIDATION
- GitHub original V17 blob SHA verified against package used as source:
    app.js  bb660aadc91daf79bf9a268fbf5acfb88023c0b1
    index.html 51fc0c5acef0a979460721d7f7f7057af17a3954
    styles.css 2c3ff771257b16fe853baf094b1ef0e808a875be
- node --check app.js: PASS
- Headless Chromium test with synthetic hospital/case data: PASS
  Validated 1-exact and 0-exact cards, two last IPD labels, IPD column,
  linked detail panel and no JavaScript errors.
- The actual GitHub Pages site was not deployed or tested.

INSTALL AND CHECK
1. Save a backup of the current V17 files.
2. Replace the three files, commit to 'main', and confirm Pages deployment succeeded.
3. Hard refresh the live page (Ctrl+Shift+R). Confirm the header shows V18.
4. Search Mumbai / Tummy Tuck / Star Health / In-House Self.
   Surya Santacruz should show Last exact IPD I75061 (subject to updated sheet).
   Other hospitals with 0 exact matches should show a dash for exact IPD,
   and their latest same-procedure IPD under the separate last procedure label.
5. Click Surya and check the historical case table's IPD column.

IMPORTANT PRIVACY WARNING
This is a PUBLIC GitHub Pages website backed by a publicly published CSV.
If these files are deployed publicly, FULL IPD IDs and case-level insurer,
procedure, dates and financial data become viewable to anyone who can access
the site. The display contains no patient names and does not put diagnoses on
individual rows, but IPD numbers can still link to identifiable medical data.
Hiding elements with JavaScript, a password stored in frontend source code, or
an unlisted URL is NOT access control. For confidentiality, host this behind
real staff authentication and make the patient-level data source private.
