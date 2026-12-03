HEXA NETWORK INTELLIGENCE V16 — SURYA SANTACRUZ RESTRICTION-SCOPE CORRECTION

Replace three files at the root of https://github.com/vikasmatto-ops/Hexa-Network-Intelligence :
- app.js
- targets.js
- index.html

This bundle INCLUDES the previous V15 balloon corrections, which were not yet deployed according to the V14 screenshot. Do not install V15 afterwards; V16 supersedes it.

Surya Santacruz: Star Health is marked YES, status is Active. Current notes say that Star Health is ON HOLD for circumcision (misspelt 'circumsission'), not Tummy Tuck. The old code misclassifies that note as a general restriction. V16 recognizes the typo and never applies a procedure-specific hold to another procedure merely because the insurer appears in the clause. A true global hold still blocks recommendations.

IMPORTANT: Eligibility is distinct from top-5 rank. After deployment, for Mumbai / Tummy Tuck / Star Health / In-House-Self, check the eligible count and search 'Surya Hospital, Santacruz West, Mumbai' in Hospital Name for a focused test. Its exact 25 Oct 2026 claim has an approval of INR 301,368 but Bill Amount is #### in source; fallback Tummy Tuck economics will use other available procedure claims, clearly labelled. Verify live cashless eligibility operationally before offering it to a patient.

Source sheet: Hospital network row 185, ASP Data row 16062, checked 3 Dec 2026.

Tests: Node syntax PASS; scoped note test for Tummy Tuck PASS; Star Health Circumcision hard hold preserved; global hold preserved; V15 merged balloon option preserved.

No push/deployment was performed here. GitHub API access remains read-only. Commit these files and hard-refresh. Header should say V16.
