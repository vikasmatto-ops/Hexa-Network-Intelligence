HEXA NETWORK INTELLIGENCE — V17 EVIDENCE ANALYSIS

REPOSITORY: https://github.com/vikasmatto-ops/Hexa-Network-Intelligence
GITHUB PAGES: https://vikasmatto-ops.github.io/Hexa-Network-Intelligence/

REPLACE EXACTLY THESE THREE EXISTING ROOT FILES:
- app.js
- index.html
- styles.css
Do not replace targets.js or config.js. The existing V16 balloon, Surya hold-scoping, and no-target balloon logic remain in app.js.

CHANGES
1. Separate hospital-specific procedure history into non-overlapping groups:
   - Exact insurer + TPA
   - Same insurer, other TPA
   - Other insurers, same procedure
   Case counts are computed from original ASP Data and do not overlap.
2. Category, source procedure, and diagnosis (Condition) aggregates are displayed on each recommendation card and in Hospital Details.
3. New expandable de-identified historical case tables by evidence group show month/year, category, procedure, insurer, TPA, bill, approval and deduction. No individual IPD or patient name in the new table.
4. Evidence Strength sorting added alongside existing Best Business Outcome.
5. Show All button reveals all current eligible recommendations (top 5 is still the default).
6. Export includes ALL eligible ranked hospitals and appended evidence counts and aggregate category/procedure/diagnosis summaries.
7. Cache bumped to app.js?v=17 and styles.css?v=17; live pill displays V17.

IMPORTANT: CURRENT ELIGIBILITY IS UNCHANGED
- Active/insurer panel/TPA panel/restriction gates unchanged.
- Best Business Outcome formula unchanged.
- One exact case does NOT make all procedure-only ATS or approval figures exact-case results.
- Diagnosis comes from the ASP Data 'Condition' field (not guessed from procedure).
- For public visibility, diagnoses occurring only once are withheld; case rows use a display number and month/year, not full IPD or identifiable dates.

CRITICAL DATA PRIVACY
This is a public GitHub Pages dashboard. The UI masking does NOT make its underlying published Google Sheets CSV private. If source CSV contains patient names or identifiers, move it behind an authenticated server and publish only de-identified aggregates. Do not treat a publicly linked dashboard as a secure clinical records system.

INSTALLATION
1. Backup existing app.js, index.html, styles.css in the repository.
2. Replace their complete contents with the three files in this ZIP and commit on main.
3. Check GitHub Actions Pages deployment success.
4. Hard refresh Ctrl+Shift+R; expect 'V17' in the live pill.
5. Verify Mumbai / Tummy Tuck / Star Health / In-House Self. Surya should show 1 exact case, plus other insurer history, if latest Sheet data remains as previously observed.
6. Switch sort to Evidence Strength; open Surya detail; use Show All if more than 5 eligible.

VERIFICATION
- Exact GitHub original app.js (V16) SHA-1: cffd1c8d8e71bbaec34b1288b92a53ad3e512a1c
- New app.js and retained targets.js passed `node --check`.
- Node synthetic case tests passed: diagnosis parsing, exact/fallback partition, ranking, rendering, privacy suppression, show-all.
- Headless Chromium browser integration passed using synthetic (NOT production) CSV: seven eligible hospitals, 5 default, all 7 on click, evidence sort, detail, export all, no uncaught JavaScript errors.
- LIVE deployment and current production Google Sheet browser integration have NOT been tested or performed here.
