# Hill Country Coffee — QA Report

**WebWorks Studio**  
**Week 15: Test, Refine & Deliver — Quality Assurance**

**Student:** Isaiah Lopez
**Test Date:** 12/06/26  
**Live Site URL:** [\[Paste the published GitHub Pages URL\]](https://ilopez206.github.io/webworks-studio/hill-country-coffee/index.html)
**Repository URL:** [\[Paste the Hill Country Coffee GitHub repository/folder URL\]](https://github.com/ilopez206/webworks-studio/tree/main/hill-country-coffee)

---

# 1. Release Candidate Summary

Briefly describe the current state of the Hill Country Coffee site before QA.

Include:

- which MVP pages/features are complete;
- any known Week 14 issues;
- whether the site is currently feature complete.

The MVP pages that are completed is the Home Page, Menu Page, and the About page with the provided information from the Approved-Content.md file and any further more details provided before the turn in date. Only known issue during the time of development is the viewport disorganizing some parts of the page, though the issue has been resolved since then. The Home and Menu pages of the site has features include in them, while the about page is more basic and simple with the information.

---

# 2. Test Environment

## Browsers Tested

| Browser | Version         | Device / OS | Result                               |
| ------- | --------------- | ----------- | ------------------------------------ |
| Firefox | Version 152.0.1 | MAC OS      | Webpage displayed, pages are working |
| Safari  | Version 26.3    | MAC OS      | Webpage displayed, pages are working |

Test at least two modern browsers available to you.

## Representative Viewports

| Viewport             | Approximate Width | Result                          |
| -------------------- | ----------------: | ------------------------------- |
| Narrow / phone       |             640px | Page is reponsove and organized |
| Medium / tablet-like |             768px | Page is reponsove and organized |
| Wide / desktop       |           1200px+ | Page is reponsove and organized |

---

# 3. Definition of Done Review

Compare the live site against the Week 13 Definition of Done.

## Content

- [ ] Required MVP content is present.
- [ ] Client facts have not been invented.
- [ ] Content has been proofread.
- [ ] Required pages are complete.

**Notes:**  
The site has the necessary information and no new information were added in the process. Information has been proofread and the pages are ready to go

## Responsive Design

- [ ] Required pages work at narrow widths.
- [ ] Required pages work at medium widths.
- [ ] Required pages work at wide widths.
- [ ] No layout-caused horizontal scrolling occurs.
- [ ] Content order remains understandable.

**Notes:**  
Content can be viewed at any width for different screensizes, during testing all layout were organized as intented and caused no issues.

## Functionality

- [ ] Primary navigation works.
- [ ] Required links work.
- [ ] Required calls to action work.
- [ ] Required interactions work.
- [ ] No obvious unresolved JavaScript errors remain.

**Notes:**  
Website is fully funcitonal, all links work to jump to other pages in each html.

## Accessibility

- [ ] Semantic HTML reviewed.
- [ ] Heading structure reviewed.
- [ ] Keyboard operation tested.
- [ ] Visible focus verified.
- [ ] Focus order reviewed.
- [ ] Color contrast reviewed.
- [ ] Alternative-text decisions reviewed.
- [ ] Link/button labels reviewed.
- [ ] Responsive reflow / enlarged text reviewed.
- [ ] Custom interactive states/labels reviewed, if applicable.

**Notes:**  
Accessibility components have been tested and has seen no issues when testing them out. Keyboard functionality is working as intended and screen viewports has seen no issues when resizing the page. All links/buttons are working and go to the corresponding page that it belongs to.

## GitHub & Handoff

- [ ] Latest source is pushed.
- [ ] Live GitHub Pages site reflects the latest source.
- [ ] README is current.
- [ ] Discovery plan remains in `docs/`.
- [ ] QA report is saved in `docs/`.

**Notes:**  
Github page has been submitted and updated to its current state.

---

# 4. Functional Testing

Record the result for each important user task.

| Test ID | User Task / Feature          | Expected Result                                | Actual Result                                                        | Pass / Fail | Defect ID if Failed               |
| ------- | ---------------------------- | ---------------------------------------------- | -------------------------------------------------------------------- | ----------- | --------------------------------- |
| F-01    | Primary navigation           | Nav button to take user to one page to another | Links take users to the selected page.                               | Pass        |                                   |
| F-02    | Home page primary CTA        | Brief intro with buttons and pictures          | Home page lands and buttons and picures work                         | Pass        |                                   |
| F-03    | Menu access                  | Page with menu pulls up                        | When links are pressed, the menu pops with with pictures of the food | Pass        |                                   |
| F-04    | Location information access  | Location will be provided                      | No location data was given                                           | Fail        | No location information is given. |
| F-05    | About / brand information    | About page of brand                            | Page pulls up with information about the brand                       | Pass        |                                   |
| F-06    | Required interaction, if any | Photo carousel moves when arrows are clicked   | Arrows respond to being clicked and show the next photos             | Pass        |                                   |

Add rows as needed.

---

# 5. Responsive Testing

| Test ID | Page / Component          | Narrow | Medium | Wide | Notes / Defect ID |
| ------- | ------------------------- | ------ | ------ | ---- | ----------------- |
| R-01    | Header / navigation       | Pass   | Pass   | Pass |                   |
| R-02    | Home hero                 | Pass   | Pass   | Pass |                   |
| R-03    | Repeated cards / sections | Pass   | Pass   | Pass |                   |
| R-04    | Menu content              | Pass   | Pass   | Pass |                   |
| R-05    | Locations content         | N/A    | N/A    | N/A  |                   |
| R-06    | Footer                    | PAss   | Pass   | Pass |                   |

---

# 6. Cross-Browser Testing

| Test ID | Feature / Page          | Browser 1 | Browser 2 | Notes / Defect ID                             |
| ------- | ----------------------- | --------- | --------- | --------------------------------------------- |
| B-01    | Home page               | Safari    | Firefox   | Home page displays and works as intentional   |
| B-02    | Navigation              | Safari    | Firefox   | Navigation displays and works as intentional  |
| B-03    | Menu page               | Safari    | Firefox   | Menu page displays and works as intentional   |
| B-04    | Location page / section | Safari    | Firefox   | Missing location information                  |
| B-05    | Required interaction    | Safari    | Firefox   | Interaction displays and works as intentional |

---

# 7. Accessibility Testing

## Tool-Assisted Check

**Tool Used:**  
WAVE Evaluation Tool

**Pages Checked:**  
index.html menu.html about.html

**Important Findings:**  
Findings were good, contrast meets accessibility standards and the page layout meets basic features to make the page run properly.

## Keyboard Test

Test the site using only the keyboard.

- [ ] Skip link works, if present.
- [ ] Primary navigation is reachable.
- [ ] All links/buttons are reachable.
- [ ] Required interaction works.
- [ ] Focus remains visible.
- [ ] Focus order is logical.
- [ ] No keyboard trap occurs.

**Notes:**  
Keyboard controls meets navigation controls, no keyboard traps were met and all sites/pages were able to be accessed with no issues.

## Headings & Landmarks

**Findings:**  
Heading and landmarks are accessible with no issues.

## Alternative Text

**Findings:**  
Alternative text were added to the photos.

## Links & Buttons

**Findings:**  
Links and buttons works and send users to the selected page.

## Contrast

**Findings:**  
Contrast shows no issues and each section has respected fonts to emphasize

## Reflow / Enlarged Text

**Method:**  
Used the browser and zoomed the page to 400%.

**Findings:**  
Words are still readable and page is organzied as well. The buttons and images also display and work as well at 400% zoomed in.

---

# 8. Content & Link Review

- [ ] Client-facing copy proofread.
- [ ] No unsupported client facts added.
- [ ] All navigation links tested.
- [ ] All calls to action tested.
- [ ] External links, if any, tested.
- [ ] Images/assets load on the published site.
- [ ] Page titles are meaningful.
- [ ] Basic metadata is present.

**Notes:**  
All content and links are working as intended

---

# 9. Defect Log

Use one row per defect.

Severity:

- Critical
- High
- Medium
- Low

Status:

- Open
- In Progress
- Fixed — Needs Retest
- Verified Fixed
- Deferred

| ID      | Title    | Severity | Page / Location | Steps to Reproduce   | Expected                          | Actual                                | Status         | Resolution / Retest Notes                    |
| ------- | -------- | -------- | --------------- | -------------------- | --------------------------------- | ------------------------------------- | -------------- | -------------------------------------------- |
| BUG-001 | Viewport | Medium   | All             | Changing screen size | Page keeps its organzied features | Page will disorganize or resize weird | Verified Fixed | Changed the typo in class codes for viewport |
| BUG-002 |          |          |                 |                      |                                   |                                       |                |                                              |
| BUG-003 |          |          |                 |                      |                                   |                                       |                |                                              |

Add rows as needed.

---

# 10. Retest Record

Record every corrected Critical, High, and Medium defect.

| Defect ID | Fix Commit / Description | Retest Steps | Result      | Final Status |
| --------- | ------------------------ | ------------ | ----------- | ------------ |
|           |                          |              | Pass / Fail |              |
|           |                          |              | Pass / Fail |              |

---

# 11. Regression Check

After important fixes, confirm that related functionality still works.

- [ ] Navigation still works after fixes.
- [ ] Responsive behavior remains intact.
- [ ] Accessibility behavior remains intact.
- [ ] Required interaction still works.
- [ ] No new console errors appeared.
- [ ] Published GitHub Pages build reflects the fix.

**Notes:**  
All intentional code is working with no issues after fix.

---

# 12. Final Defect Summary

| Severity | Found | Verified Fixed | Remaining |
| -------- | ----: | -------------: | --------: |
| Critical |       |                |           |
| High     |       |                |           |
| Medium   |       |                |           |
| Low      |       |                |           |

---

# 13. Release Readiness

Choose one:

- [ ] **Ready**
- [ ] **Ready with documented minor issues**
- [ ! ] **Not ready**

## Release Statement

In approximately 75–125 words, explain your decision.

Address:

- whether essential user tasks work;
- whether Critical/High issues remain;
- whether accessibility requirements were reviewed;
- whether remaining issues materially affect release;
- what, if anything, should happen next.

The reason for selecting not ready is becuase there is still some informaiton that is missing, such as the location of the place. After looking through the provided information from the given file, the client still has yet to provide the location/address of the business to provide on the website. Until then, the release readiness of the site will not be ready until more important information is given to us.

---

# 14. Remaining Issues

If any issues remain, list them here.

| Issue                | Severity | Why It Remains                                                | Recommended Next Step                        |
| -------------------- | -------- | ------------------------------------------------------------- | -------------------------------------------- |
| Location of business | Medium   | The client has not given the location/address of the business | Client gives us the address of the business. |

If none remain, write:

`No known release-blocking issues remain.`

---

# Final QA Handoff Check

- [ ! ] I tested the published site.
- [ ! ] I tested at least two browsers available to me.
- [ ! ] I tested narrow, medium, and wide layouts.
- [ ! ] I ran a tool-assisted accessibility check.
- [ ! ] I completed a keyboard-only test.
- [ ! ] I reviewed headings, labels, alt text, contrast, and reflow.
- [ ! ] I created reproducible defect reports.
- [ ! ] I assigned severity and status to defects.
- [ ! ] Critical defects are resolved.
- [ ! ] Required High-severity defects are resolved.
- [ ! ] Fixed Critical/High/Medium defects were retested.
- [ ! ] Important fixes were checked for regressions.
- [ ! ] Latest fixes are pushed to GitHub.
- [ ! ] The live site reflects the current source.
- [ ! ] README links to this QA report and the live site.
- [ ! ] A release-readiness statement is complete.
