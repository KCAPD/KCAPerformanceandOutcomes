# KCA Performance & Outcomes — Build 2

A mobile-first interactive performance report for King's Cross Academy.

## What's new in Build 2

- Stronger parent-facing editorial story at the top of the site.
- A mobile-first **Explore our community** KS2 cohort selector.
- Cohort views for:
  - All pupils
  - Disadvantaged pupils
  - SEND pupils
  - Pupils on roll after September of Year 1
  - Pupils who joined from the start of Year 5 onwards (public label: "Joined since Year 5")
- Every filtered result shows the **sample size** prominently.
- Each cohort view shows a 2026 Reading / Writing / Mathematics / Combined strength profile.
- Each cohort view also shows the **three-year combined trend and cohort size**.
- Provisional-data messaging remains prominent, including the current KS2 disapplication caveat without publishing the number of pupils involved.

## Important data notes before publication

1. 2026 data remains provisional until final validation/publication in November 2026.
2. The KS2 cohort may change following confirmed disapplications.
3. The Camden category **"2 year mobility"** has now been confirmed locally as pupils who joined from the start of Year 5 onwards. The public label is **"Joined since Year 5"**.
4. The 2026 MTC full-marks figure has been confirmed by the school as **34%**. This replaces the earlier provisional 33% figure and removes the verification placeholder.

## File structure

- `index.html`
- `styles.css`
- `script.js`
- `data.js`

All site content is static and can be published directly with GitHub Pages.


## Build 6 changes
- Added a mobile-first three-year direction graphic highlighting seven improving key outcomes and sustained 100% LAMDA performance.
- Removed Camden averages from all public statutory comparison views; charts now focus on KCA and national data.
- Retained Camden-derived internal cohort analysis where it provides the source data, without presenting Camden as a comparator.


## Build 7 data-check updates
- 2026 MTC 25/25 updated to school-confirmed **34%**.
- Mobility label updated to **Joined since Year 5**, meaning pupils who joined from the start of Year 5 onwards.
- KS2 SEND profile rechecked against the 17 July Camden booklet: **Reading 73%, Writing 73%, Mathematics 68%, Combined 64%**, cohort **22**.
- Cohort strength-profile bars now use one consistent colour; colour no longer highlights the highest subject.


## Build 8 commentary pass
Final pre-autumn-data commentary pass: section-specific Headteacher commentary headlines and parent-facing narrative. Personal Headteacher sign-off removed.


## Build 9 commentary/data presentation refinements
- KS2 provisional wording no longer states the number of pupils being considered for disapplication.
- Phonics commentary explains near-threshold pupils and bespoke teaching through Year 2.
- MTC commentary highlights that 68% scored above 22/25 and explains how the check informs Year 5 teaching and intervention.
- KS2 commentary identifies greater-depth writing as a 2026/27 school-improvement focus.
- Cohort explorer now shows each selected group as both a pupil count and a percentage of the 40-pupil 2026 KS2 cohort. Group categories can overlap.

## Build 10 changes
- Adds 2026 cohort explorers to EYFS, Phonics and MTC where source data supports them.
- EYFS offers All pupils / SEND / Disadvantaged views with cohort sizes.
- Phonics offers All pupils / SEND / Disadvantaged views using the current internal pupil-level phonics record; subgroup figures are explicitly marked for refresh at final validation.
- MTC offers All pupils / Disadvantaged views. No SEND figure is inferred because the current MTC source pack does not provide one.
- Removes the Headteacher's personal name/sign-off from commentary panels.


## Build 10b
EYFS, Phonics and MTC pupil-group toggles now use the same button styling and active-state treatment as the KS2 cohort explorer at the bottom of the page.


Build 10d: centred the single EYFS GLD statutory three-year card on tablet/desktop so it visually balances with the two-column statutory layouts elsewhere. Mobile remains full-width.


Build 10e: strengthened the section headings for EYFS GLD, Phonics, Multiplication Tables Check and Key Stage 2. Also made the single GLD statutory card explicitly 520px max-width and centred on desktop/tablet, while remaining full-width on mobile.

Build 10f verified:
- package is FLAT: index.html, styles.css, data.js and script.js sit at the ZIP root
- local asset query strings changed to ?v=10f to defeat stale GitHub Pages/browser caches
- stronger dataset heading treatment retained
- desktop EYFS GLD card forced to 520px centred width with higher-specificity CSS
- page source contains: KCA PERFORMANCE BUILD 10F VERIFIED

Build 10g final:
- added a persistent “← Return to KCA website” link in the top banner
- link goes to https://www.kingscrossacademy.org.uk in the same tab
- kept visible on mobile rather than hiding it in the menu
- bumped local asset cache versions to ?v=10g

Build 10h: October 2026 Camden Learning phonics booklet. Updated Year 1 SEND/disadvantaged subgroup figures and 2026 national phonics comparators. Year 2 subgroup source: all 60 (93%), SEND 17 (88%), disadvantaged 30 (93%). Year 2 explorer not added; retain for future expansion.

## Build 11 — December 2026
Updated EYFS trends and national comparisons, Year 2 phonics explorer, MTC eligible-pupil full marks and national comparators. Confirmed KS2 cohort of 40 retained. Removed pending notices and very small mobility group from public data. Progress scores deferred pending validation. September school context retained pending updated confirmed figures.

## Build 12
Matched national cohort bars for EYFS, phonics, MTC and KS2. EYFS FSM proxy explicitly labelled; unavailable SEND/mobility comparators shown as N/A. KS2 combined trends include national values where supplied.
