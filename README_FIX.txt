Hexa Network Intelligence — V14 Balloon Procedure Fix (1 December 2026)

Replace these THREE files in the ROOT of the GitHub repository
https://github.com/vikasmatto-ops/Hexa-Network-Intelligence

  1) targets.js
  2) app.js
  3) index.html

Do not replace config.js, styles.css, or other project files.

Added three procedure filters:
 - Intragastric Balloon — Allurion
 - Intragastric Balloon — Endoscopic
 - Intragastric Balloon — Removal

Each procedure is matched using the ASP Data column named "Procedure".
This prevents Allurion placements, endoscopic ballooning and removals from being mixed.
It also excludes Balloon Sinuplasty (an ENT procedure).

Source-data verification (ASP Data, 16,296 cases):
 - Allurion Intragastric ballooning: 600 records
 - Endoscopic Intragastric ballooning: 14 records
 - Intragastric Balloon Removal: 11 records
 - Balloon Sinuplasty: 1 record, excluded from these categories

No approved commercial Target Bill was provided for any of these balloon procedures.
The new options therefore leave Target Bill blank and REQUIRE you to enter a positive
agreed target before ranking. Existing 10 procedure targets are unchanged.

The procedure selection still respects the current hospital network, insurer and TPA
eligibility gates. Historical ASP does not override a current 'No' or inactive hospital.

App build pill changed to V14 and index.html script URLs updated to ?v=14 to
avoid serving an older cached JS menu.

QA:
 - Both JS files pass node --check.
 - All 13 menu options present (previous 10 retained).
 - Matching tests pass for Allurion/Endoscopic/Removal, including negative controls.
 - Verified all downloaded original file SHA values against current GitHub sources.
 - Changes have NOT been committed to GitHub or live-browser-tested.

Install: Back up files, replace all three at repo root, Commit changes, wait for
GitHub Pages to finish its deployment, then Ctrl+Shift+R in Chrome.
Confirm the header pill reads "V14" and all 3 balloon options appear.
