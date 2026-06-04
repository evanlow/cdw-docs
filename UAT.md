# CDW — User Acceptance Testing (UAT) Test Cases

**Application:** Course Design Workbench (CDW)
**Date Prepared:** 13 May 2026
**Last Revised:** 23 May 2026
**Prepared By:** QA Team
**Version:** 1.6

---

## Table of Contents

1. [Test Environment & Prerequisites](#1-test-environment--prerequisites)
2. [UAT-01: Authentication — Login](#2-uat-01-authentication--login)
3. [UAT-02: Authentication — Logout](#3-uat-02-authentication--logout)
4. [UAT-03: Authentication — Session Management](#4-uat-03-authentication--session-management)
5. [UAT-04: Home Page](#5-uat-04-home-page)
6. [UAT-05: TSC Catalogue — Browsing](#6-uat-05-tsc-catalogue--browsing)
7. [UAT-06: TSC Catalogue — Search](#7-uat-06-tsc-catalogue--search)
8. [UAT-07: TSC Catalogue — CASL and Emerging Filters](#8-uat-07-tsc-catalogue--casl-and-emerging-filters)
9. [UAT-08: TSC Detail Page](#9-uat-08-tsc-detail-page)
10. [UAT-09: Course Type Selection](#10-uat-09-course-type-selection)
11. [UAT-10: TSC Selection](#11-uat-10-tsc-selection)
12. [UAT-11: Job Role Quick-Select](#12-uat-11-job-role-quick-select)
13. [UAT-12: Custom Competencies (Non-WSQ)](#13-uat-12-custom-competencies-non-wsq)
14. [UAT-13: Generate — Non-WSQ Proposal](#14-uat-13-generate--non-wsq-proposal)
15. [UAT-14: Generate — Non-WSQ CEB-Endorsed Proposal (Legacy)](#15-uat-14-generate--non-wsq-ceb-endorsed-proposal-legacy)
16. [UAT-15: Generate — WSQ Proposal](#16-uat-15-generate--wsq-proposal)
17. [UAT-16: Generate — Mixed TSCs and Custom Competencies](#17-uat-16-generate--mixed-tscs-and-custom-competencies)
18. [UAT-17: Generate — Custom Competencies Only (No TSCs)](#18-uat-17-generate--custom-competencies-only-no-tscs)
19. [UAT-18: Generate — AI vs Mock Indicator](#19-uat-18-generate--ai-vs-mock-indicator)
20. [UAT-19: Projects — List View](#20-uat-19-projects--list-view)
21. [UAT-20: Projects — View Detail](#21-uat-20-projects--view-detail)
22. [UAT-21: Projects — Resume Draft](#22-uat-21-projects--resume-draft)
23. [UAT-22: Projects — In-Place Editing](#23-uat-22-projects--in-place-editing)
24. [UAT-23: Projects — Mark as Reviewed](#24-uat-23-projects--mark-as-reviewed)
25. [UAT-24: Projects — Regenerate Proposal](#25-uat-24-projects--regenerate-proposal)
26. [UAT-25: Projects — Delete](#26-uat-25-projects--delete)
27. [UAT-26: Export — View Export Page](#27-uat-26-export--view-export-page)
28. [UAT-27: Export — Download Excel (Non-WSQ)](#28-uat-27-export--download-excel-non-wsq)
29. [UAT-28: Export — CASL Threshold Gate (Tier 2)](#29-uat-28-export--casl-threshold-gate-tier-2)
30. [UAT-29: Export — CEB Endorsement Gate](#30-uat-29-export--ceb-endorsement-gate)
31. [UAT-30: Export — Download Excel (WSQ)](#31-uat-30-export--download-excel-wsq)
32. [UAT-31: Security — CSRF Protection](#32-uat-31-security--csrf-protection)
33. [UAT-32: Security — Rate Limiting on Login](#33-uat-32-security--rate-limiting-on-login)
34. [UAT-33: Security — Authorization and Ownership](#34-uat-33-security--authorization-and-ownership)
35. [UAT-34: Security — Security Headers](#35-uat-34-security--security-headers)
36. [UAT-35: Error Handling — 404 Page](#36-uat-35-error-handling--404-page)
37. [UAT-36: Error Handling — 403 Page](#37-uat-36-error-handling--403-page)
38. [UAT-37: Error Handling — 500 Page](#38-uat-37-error-handling--500-page)
39. [UAT-38: Navigation and UI Conventions](#39-uat-38-navigation-and-ui-conventions)
40. [UAT-39: End-to-End Workflow — Non-WSQ Course](#40-uat-39-end-to-end-workflow--non-wsq-course)
41. [UAT-40: End-to-End Workflow — WSQ Course](#41-uat-40-end-to-end-workflow--wsq-course)
42. [UAT-41: Input Validation and Sanitisation](#42-uat-41-input-validation-and-sanitisation)
43. [UAT-42: WSQ 2.0 Status Notice](#43-uat-42-wsq-20-status-notice)
44. [UAT-43: TSC Traceability Mapping](#44-uat-43-tsc-traceability-mapping)
45. [UAT-44: Day Builder — Day Plan Editing](#45-uat-44-day-builder--day-plan-editing)
46. [UAT-45: Admin Panel — Access Control](#46-uat-45-admin-panel--access-control)
47. [UAT-46: Admin Panel — Dashboard](#47-uat-46-admin-panel--dashboard)
48. [UAT-47: Admin Panel — User List](#48-uat-47-admin-panel--user-list)
49. [UAT-48: Admin Panel — Create User](#49-uat-48-admin-panel--create-user)
50. [UAT-49: Admin Panel — Edit User](#50-uat-49-admin-panel--edit-user)
51. [UAT-50: Admin Panel — Reset Password](#51-uat-50-admin-panel--reset-password)
52. [UAT-51: Admin Panel — Toggle Active Status](#52-uat-51-admin-panel--toggle-active-status)
53. [UAT-52: Admin Panel — Delete User](#53-uat-52-admin-panel--delete-user)
54. [UAT-53: Creative Mode — Learning Outcome–Led Generation](#54-uat-53-creative-mode--learning-outcome-led-generation)
55. [UAT-54: Projects — K/A Coverage Matrix](#55-uat-54-projects--ka-coverage-matrix)
56. [UAT-55: Export — Supplementary Package Download](#56-uat-55-export--supplementary-package-download)

---

## 1. Test Environment & Prerequisites

| Item | Detail |
|------|--------|
| **Application URL** | `http://localhost:5000` (or deployed host) |
| **Browser** | Latest Chrome, Firefox, or Edge |
| **Test Accounts** | At least two user accounts created by an administrator via Flask shell |
| **Test Data** | TSC catalogue Excel file loaded (≈11,940 TSC entries) |
| **AI Generation** | Optional — set `OPENAI_API_KEY` to test AI mode; leave unset to test mock mode |
| **Database** | Fresh or seeded SQLite instance at `instance/cdw.db` |

### Legend

| Symbol | Meaning |
|--------|---------|
| ✅ | Pass |
| ❌ | Fail |
| ⚠️ | Blocked / Needs investigation |
| N/A | Not applicable |

---

## 2. UAT-01: Authentication — Login

**Objective:** Verify that users can log in with valid credentials and are rejected with invalid ones.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 1.1 | Open browser and navigate to `http://localhost:5000`. | — | The login page is displayed with **Username** and **Password** fields and a **Sign In** button. | |
| 1.2 | Leave both fields empty and click **Sign In**. | Username: *(empty)*, Password: *(empty)* | An error message is displayed: *"Invalid username or password"*. User remains on the login page. | |
| 1.3 | Enter a valid username but leave the password field empty. Click **Sign In**. | Username: `testuser`, Password: *(empty)* | An error message is displayed: *"Invalid username or password"*. User remains on the login page. | |
| 1.4 | Leave the username field empty but enter a password. Click **Sign In**. | Username: *(empty)*, Password: `testpass` | An error message is displayed: *"Invalid username or password"*. User remains on the login page. | |
| 1.5 | Enter a valid username and an **incorrect** password. Click **Sign In**. | Username: `testuser`, Password: `wrongpassword` | An error message is displayed: *"Invalid username or password"*. The message does **not** reveal whether the username or password was wrong (prevents enumeration). | |
| 1.6 | Enter an **invalid** username with any password. Click **Sign In**. | Username: `nonexistent`, Password: `anypassword` | Same vague error message: *"Invalid username or password"*. No indication that the username does not exist. | |
| 1.7 | Enter **valid** username and **valid** password. Click **Sign In**. | Username: `testuser`, Password: `correctpassword` | User is redirected to the **Home** page (`/`). A welcome or success indicator is shown. The navigation bar displays the logged-in user's name and a **Logout** button. | |
| 1.8 | While already logged in, navigate directly to `/auth/login`. | — | User is automatically redirected to the **Home** page (no re-login required). | |
| 1.9 | Log out, then navigate to a protected page (e.g., `/projects/`). | — | User is redirected to the login page. The URL includes a `?next=/projects/` parameter. After logging in successfully, the user is redirected to `/projects/` (not the home page). | |

---

## 3. UAT-02: Authentication — Logout

**Objective:** Verify that users can log out and their session is properly cleared.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 2.1 | Log in with valid credentials. | — | User is on the Home page, logged in. | |
| 2.2 | Click the **Logout** button in the navigation bar. | — | User is redirected to the **login page**. A flash message confirms logout (e.g., *"You have been logged out"*). | |
| 2.3 | After logout, press the browser **Back** button. | — | The user is **not** returned to a logged-in state. The login page or an access-denied redirect is shown. Cached pages do not allow interaction. | |
| 2.4 | After logout, try to access a protected page directly (e.g., `/tsc/`). | URL: `http://localhost:5000/tsc/` | User is redirected to the login page. | |

---

## 4. UAT-03: Authentication — Session Management

**Objective:** Verify session timeout and concurrent session behaviour.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 3.1 | Log in and remain idle for more than **8 hours** (or simulate by adjusting `PERMANENT_SESSION_LIFETIME`). | — | After the timeout period, the next request redirects the user to the login page. The session has expired. | |
| 3.2 | Log in as User A in **Browser 1**. Log in as User A in **Browser 2**. | Same credentials, different browsers | Both sessions are valid and independent. Actions in one browser do not affect the other. | |
| 3.3 | Log in as User A. Log in as User B in a different browser. Navigate to `/projects/` in each. | Different users | Each user sees **only their own** projects. There is no data leakage between accounts. | |

---

## 5. UAT-04: Home Page

**Objective:** Verify the home page displays correctly after login.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 4.1 | Log in and observe the Home page. | — | The Home page displays a **Start a New Course** section with two mode cards: **Compliance Mode** (blue) and **Creative Mode** (teal). A **Quick Actions** row provides shortcuts to **My Projects**, **Generate**, and **Export**. The navigation bar is visible with all links. | |
| 4.2 | Click each mode card and quick-action link on the Home page. | — | **Compliance Mode** navigates to `/tsc/`; **Creative Mode** navigates to `/generate/creative`; **My Projects** to `/projects/`; **Generate** to `/generate/`; **Export** to `/export/`. | |

---

## 6. UAT-05: TSC Catalogue — Browsing

**Objective:** Verify users can browse the TSC catalogue and view entries.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 5.1 | Navigate to `/tsc/` (click **TSC** in the navigation bar). | — | The TSC catalogue page loads. A search bar, course-type selector, and an area for TSC results are displayed. The currently selected course type is shown (default: *Non-WSQ*). | |
| 5.2 | Observe the page without entering a search query. | — | No TSC entries are listed (or a prompt to search is shown). The page does not load all 11,940+ entries at once. | |
| 5.3 | Observe the TSC selection counter. | — | A counter or badge shows the number of currently selected TSCs (e.g., *"0 / 20 selected"*). | |

---

## 7. UAT-06: TSC Catalogue — Search

**Objective:** Verify the search functionality returns relevant results.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 6.1 | In the TSC catalogue page, type a known TSC **code** into the search bar and press Enter or click Search. | Search query: `ICT-DBA-3002-1.1` (or any known code) | Search results display the matching TSC entry with its code, title, sector, and category. | |
| 6.2 | Search by a **partial title** keyword. | Search query: `data analytics` | Results show all TSC entries whose title, code, category, or sector contain *"data analytics"* (case-insensitive). | |
| 6.3 | Search by a **sector** name. | Search query: `Infocomm Technology` | Results include TSCs from the Infocomm Technology sector. | |
| 6.4 | Search with a query that returns **no results**. | Search query: `xyznonexistent123` | The page displays a message like *"No TSCs found"* or an empty result set. No error occurs. | |
| 6.5 | Search with an **empty** query (clear the search bar and submit). | Search query: *(empty)* | An empty result list is returned (the system does not dump all entries). | |
| 6.6 | Search with **special characters**. | Search query: `<script>alert(1)</script>` | No script executes. The query is safely handled (HTML-escaped). Results show no matches. | |

---

## 8. UAT-07: TSC Catalogue — CASL and Emerging Filters

**Objective:** Verify CASL and Emerging skill filters work correctly for Non-WSQ courses.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 7.1 | On the TSC catalogue page (with course type set to *Non-WSQ*), perform a search and observe the results. | Search query: any broad term (e.g., `management`) | Results are displayed. Each TSC entry with a CASL-mapped skill shows a **green CASL badge**. Entries with emerging skills show a **purple Emerging badge**. | |
| 7.2 | Click or enable the **CASL filter** (`?casl=1`). | — | Only TSCs that map to CASL-tagged unique skills are shown. Non-CASL entries are filtered out. | |
| 7.3 | Click or enable the **Emerging filter** (`?emerging=1`). | — | Only TSCs that map to Emerging-tagged unique skills are shown. | |
| 7.4 | Enable both **CASL** and **Emerging** filters simultaneously. | — | Only TSCs that satisfy both filter criteria are shown (intersection). | |
| 7.5 | Disable all filters. | — | Full (unfiltered) search results are displayed again. | |

---

## 9. UAT-08: TSC Detail Page

**Objective:** Verify the TSC detail page shows complete information.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 8.1 | From the search results, click on a TSC entry's title or code link. | Any TSC (e.g., `ICT-DBA-3002-1.1`) | The TSC detail page (`/tsc/<code>`) loads, showing: **Title**, **Code**, **Sector**, **Category**, **Description**. | |
| 8.2 | Scroll down to the proficiency levels section. | — | Proficiency levels are listed (e.g., Level 1 through Level 6, as applicable). | |
| 8.3 | Examine the **Ability Statements** section. | — | Ability statements are displayed, grouped by proficiency level. Each statement is clearly labelled. | |
| 8.4 | Examine the **Knowledge Statements** section. | — | Knowledge statements are displayed, grouped by proficiency level. Each statement is clearly labelled. | |
| 8.5 | Navigate to a **non-existent** TSC code. | URL: `/tsc/INVALID-CODE-999` | A **404 Not Found** error page is displayed. | |

---

## 10. UAT-09: Course Type Selection

**Objective:** Verify users can select and change the course type.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 9.1 | On the TSC catalogue page, observe the course-type selector. | — | The selector displays the current course type. Default is **Non-WSQ**. Active selectable options are: *Non-WSQ*, *WSQ Singular*, *WSQ Integrated*, *WSQ Full Qualification*. If the current project is of type *Non-WSQ CEB-endorsed* (legacy), a disabled read-only indicator is shown instead of an active button. | |
| 9.2 | Change the course type to **WSQ Singular** and confirm. | Course type: `WSQ Singular` | The page reloads or updates. The selected course type is now displayed as *WSQ Singular*. A **WSQ 2.0 status notice** is shown stating that WSQ applications reopened from 1 May 2026 and providing route guidance. | |
| 9.3 | Verify **Non-WSQ CEB-endorsed** is not available as a new selection. | — | No active button for *Non-WSQ CEB-endorsed* is present in the course-type selector. The option is not selectable for new projects. | |
| 9.4 | Change back to **Non-WSQ**. | Course type: `Non-WSQ` | The course type reverts to the default. No WSQ 2.0 notice. | |
| 9.5 | Verify the course type persists in the session by navigating away and returning to `/tsc/`. | — | The previously selected course type is still shown after returning to the catalogue page. | |

---

## 11. UAT-10: TSC Selection

**Objective:** Verify users can add and remove TSC entries to/from their selection.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 10.1 | Search for a TSC and click the **Select** / **Add** button next to it. | Any TSC from search results | The TSC is added to the selection. The selection counter increments (e.g., *"1 / 20 selected"*). A visual indicator (e.g., highlighted row, checkmark) confirms selection. | |
| 10.2 | Select a **second** TSC. | A different TSC | The selection counter shows *"2 / 20 selected"*. Both TSCs appear in the selected list. | |
| 10.3 | Try to select the **same** TSC again (duplicate). | Same TSC code as step 10.1 | The system does not add a duplicate. The counter remains at 2. A message may indicate the TSC is already selected. | |
| 10.4 | **Remove** a selected TSC by clicking the Remove/Deselect button. | — | The TSC is removed from the selection. The counter decrements (e.g., back to *"1 / 20 selected"*). | |
| 10.5 | Click **Clear All** (if available) to remove all selected TSCs. | — | All TSCs are deselected. The counter shows *"0 / 20 selected"*. | |
| 10.6 | Select **20 TSCs** (the maximum). | 20 different TSC codes | All 20 are selected. The counter shows *"20 / 20 selected"*. | |
| 10.7 | Try to select a **21st TSC** (exceed the limit). | Any additional TSC | The system prevents adding. An error or warning message is displayed (e.g., *"Maximum 20 TSCs allowed"*). The counter remains at 20. | |
| 10.8 | Navigate away to another page (e.g., Home) and return to `/tsc/`. | — | The TSC selection is **preserved** in the session. All previously selected TSCs are still shown. | |

---

## 12. UAT-11: Job Role Quick-Select

**Objective:** Verify the Job Role feature allows users to pre-select TSCs based on a role.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 11.1 | On the TSC catalogue page, locate the **Job Roles** section (collapsible card or panel). | — | A Job Roles section is visible with a search/typeahead input field. | |
| 11.2 | Type a job role title into the search field. | Search query: `Data Analyst` (or any known role) | Matching job roles appear in a dropdown or suggestion list, showing role title, sector, and TSC count. | |
| 11.3 | Select a job role from the suggestions. | Click on a suggested role | The TSCs associated with that job role are **automatically added** to the TSC selection. The selection counter updates to reflect the added TSCs. | |
| 11.4 | Verify the selected TSCs match the role's requirements. | — | The TSCs in the selection correspond to the skills defined for that job role in the SkillsFuture framework data. | |
| 11.5 | Search for a job role that **does not exist**. | Search query: `xyznonexistent` | No suggestions appear. The system handles the empty result gracefully with no errors. | |
| 11.6 | Select a job role that has **more than 20 TSCs**. | A role with >20 TSCs (if any) | Only the first 20 TSCs are selected (up to the limit). A warning is displayed that the maximum was reached. | |

---

## 13. UAT-12: Custom Competencies (Non-WSQ)

**Objective:** Verify users can add, remove, and manage custom competencies for Non-WSQ courses.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 12.1 | Set the course type to **Non-WSQ**. Navigate to the TSC catalogue and locate the **Custom Competencies** section. | — | A section for adding custom competencies is visible, with fields for Title, Description (optional), and Proficiency Level (optional). | |
| 12.2 | Add a custom competency with all fields filled. | Title: `Project Risk Management`, Description: `Ability to assess and mitigate project risks`, Proficiency Level: `Level 3` | The custom competency is added to the list. It appears with all provided details. A counter or list shows *"1 custom competency"*. | |
| 12.3 | Add a second custom competency with only the **Title** (leave Description and Level blank). | Title: `Stakeholder Communication` | The competency is added successfully. Missing optional fields are acceptable. | |
| 12.4 | Try to add a custom competency with an **empty Title**. | Title: *(empty)* | The system rejects the addition. An error or validation message indicates that the title is required. | |
| 12.5 | Add competencies until the **maximum of 10** is reached. | 10 different titles | All 10 are listed. The counter shows 10 custom competencies. | |
| 12.6 | Try to add an **11th** custom competency. | Any title | The system prevents adding. A message indicates the maximum limit of 10 is reached. | |
| 12.7 | **Remove** a custom competency from the list. | Click Remove on any listed competency | The competency is removed. The counter decrements. | |
| 12.8 | **Clear all** custom competencies. | — | All custom competencies are removed. The list is empty. | |
| 12.9 | Switch the course type to **WSQ Singular**. Try to add a custom competency. | — | The custom competencies section is **not available** or an error message indicates that custom competencies are not supported for WSQ course types. | |
| 12.10 | Add a custom competency with **HTML/script content** in the title. | Title: `<script>alert('xss')</script>` | The script does **not** execute. The title is stored with HTML entities escaped (e.g., `&lt;script&gt;`). | |
| 12.11 | Add a custom competency with a very **long title** (>200 characters). | Title: 250-character string | The title is truncated or rejected at the 200-character limit. | |

---

## 14. UAT-13: Generate — Non-WSQ Proposal

**Objective:** Verify course proposal generation for a Non-WSQ course.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 13.1 | Select 3–5 TSCs and set the course type to **Non-WSQ**. Navigate to `/generate/`. | 3–5 TSC codes selected | The Generate page loads, showing: a table of selected TSCs, the course type (*Non-WSQ*), a **Funding Intent** selector (Tier 1 / Tier 2 CASL), and an optional **Project Name** field. | |
| 13.2 | Leave the project name **blank**. Select **Tier 1** funding intent. Click **Generate Proposal**. | Project Name: *(empty)*, Funding Intent: Tier 1 | A loading indicator may appear. After processing, the user is **redirected** to the project detail page (`/projects/<id>`). An auto-generated project name is assigned. | |
| 13.3 | Verify the generated proposal structure on the project detail page. | — | The page displays: **Course Title**, **Duration** (in hours), **Learning Units** (each with a title, TSC codes, and Learning Outcomes), **Assessment Strategy**, **Day Plan** (interactive Day Builder card with an **Edit Day Plan** button — Non-WSQ only), and **Generation Date**. | |
| 13.4 | Verify each **Learning Outcome** includes a Bloom's Taxonomy level. | — | Every LO statement is accompanied by a Bloom's level badge (e.g., *Remember*, *Understand*, *Apply*, *Analyse*, *Evaluate*, *Create*) colour-coded appropriately. | |
| 13.5 | Verify the **Day Builder** card is present (Non-WSQ only). | — | A **Day Plan** card with `id="day-builder-card"` is displayed. The card header shows a day count badge and an **Edit Day Plan** button. The card body shows each day’s title and its assigned learning outcomes. | |
| 13.6 | Verify the **Unique Skills** section lists mapped skills. | — | Unique skill names are listed, derived from the TSC-to-skill mapping. CASL-tagged skills are identified. | |
| 13.7 | Verify the project status. | — | The project status is **In Progress**. The current step is **Generated** (Step 2 complete). The step indicator shows Step 1 ✓, Step 2 ✓, Step 3 active. | |
| 13.8 | Navigate to `/export/` and click **Download Excel** for the generated Non-WSQ project. | — | An Excel file (`.xlsx`) is downloaded to the browser. The filename includes the project name. | |
| 13.9 | Open the downloaded Excel file and verify key content. | — | The file contains populated sheets: **Sheet 1 – Course Particulars** (course title, course type C4 = `"Non-WSQ Course"` / C5 = subtype, TSC codes; C8 = skill count, C9 = `"Yes"`/`"No"` for CCS), **Sheet 2 – Background** (target audience, prerequisites), **Sheet 3 – Instructional Design** (Day Plan table with columns B=Day, C=Duration, D=LO#, E=LO description, F=Topic, G=Applicable K&A Statement, H=Assessment; B4 = total duration in minutes), **Sheet 3 – Methodologies** (instructional methods per learning unit), and **Sheet 4 – Declarations** (E6, E10–E13, E15 contain `"We agree."`, E16 for CCS only). | |
| 13.10 | Verify formatting and template integrity. | — | The Excel file retains the original SSG Course Proposal Form formatting, including cell styles, merged cells, and dropdown validations. | |

---

## 15. UAT-14: Generate — Non-WSQ CEB-Endorsed Proposal (Legacy)

**Objective:** Verify that existing Non-WSQ CEB-endorsed projects can still be regenerated and exported. This course type is no longer selectable for new projects — it is retained as a read-only legacy type.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 14.1 | Open an **existing** Non-WSQ CEB-endorsed project (created before the type was retired) and navigate to its detail page. | An existing project with `course_type = "Non-WSQ CEB-endorsed"` | The project detail page loads. The course type badge shows *Non-WSQ CEB-endorsed*. The TSC catalogue shows a disabled (greyed) CEB-endorsed indicator rather than an active button. | |
| 14.2 | Click **Regenerate Proposal** on the existing CEB-endorsed project. | — | The proposal is regenerated and the user is redirected to the updated project detail page. The course type remains *Non-WSQ CEB-endorsed*. | |
| 14.3 | Verify the generated proposal structure matches the Non-WSQ layout. | — | The proposal includes: course title, learning units, learning outcomes with Bloom's levels, assessment strategy, and day plan. | |
| 14.4 | Navigate to `/export/` and click **Download Excel** for the CEB-endorsed project. | — | An Excel file (`.xlsx`) is downloaded to the browser. The filename includes the project name. | |
| 14.5 | Open the downloaded Excel file and verify key content. | — | The file contains populated sheets matching the Non-WSQ layout: Course Particulars (course type shows *Non-WSQ CEB-endorsed*), Background, Instructional Design (Day Plan), and Methodologies. | |

---

## 16. UAT-15: Generate — WSQ Proposal

**Objective:** Verify course proposal generation for WSQ course types.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 15.1 | Select 3–5 TSCs and set the course type to **WSQ Singular**. Navigate to `/generate/`. | — | The Generate page loads. The course type shows *WSQ Singular*. A **WSQ 2.0 status notice** is displayed stating that WSQ applications reopened from 1 May 2026 and providing route guidance. The Funding Intent selector is **not shown** (WSQ does not use funding tiers). | |
| 15.2 | Enter a project name and click **Generate Proposal**. | Project Name: `WSQ Test Course` | The proposal is generated and the user is redirected to the project detail page. | |
| 15.3 | Verify the WSQ-specific proposal structure. | — | The proposal includes: course title, learning units, learning outcomes with Bloom's levels, assessment strategy. A **Day Plan is NOT shown** (WSQ uses K&A curriculum format instead). | |
| 15.4 | Verify each learning outcome has associated **Knowledge (K)** and/or **Ability (A)** statements. | — | LOs reference K and A statements from the TSC proficiency data. | |
| 15.5 | Repeat with course type **WSQ Integrated**. | — | Same behaviour as WSQ Singular. The course type label reflects *WSQ Integrated*. | |
| 15.6 | Repeat with course type **WSQ Full Qualification**. | — | Same behaviour. The course type label reflects *WSQ Full Qualification*. | |
| 15.7 | Navigate to `/export/` and click **Download Excel** for a generated WSQ project. | — | An Excel file (`.xlsx`) is downloaded to the browser. The filename includes the project name. | |
| 15.8 | Open the downloaded Excel file and verify WSQ-specific content. | — | **Sheet 3 – Instructional Design** uses the **K&A Curriculum** format (Knowledge and Ability statements mapped to learning outcomes), **not** the Day Plan format used by Non-WSQ. Cell B4 is auto-populated with the total course duration in minutes. For WSQ Full Qualification, G4–G11 contain the module list (e.g. `M1: LU Title (TSC-001)`); cells remain empty for Singular and Integrated. Remaining sheets (Course Particulars, Background, Methodologies, Declarations) are present and populated. Sheet 1 C8 shows TSC count; C9 shows `"Yes"`/`"No"` for CCS. Sheet 4 column E rows 6, 10–13, 15 contain `"We agree."`; E16 is added for CCS courses. | |

---

## 17. UAT-16: Generate — Mixed TSCs and Custom Competencies

**Objective:** Verify generation with both TSCs and custom competencies for Non-WSQ.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 16.1 | Set course type to **Non-WSQ**. Select 2 TSCs and add 2 custom competencies. Navigate to `/generate/`. | 2 TSC codes + 2 custom competencies | The Generate page shows both the TSC table and the custom competencies list. | |
| 16.2 | Click **Generate Proposal**. | — | The proposal is generated. On the detail page, learning units include content from both TSCs and custom competencies. Custom competencies appear in a separate learning unit labelled *"Provider-Defined Competencies"* (or similar). | |
| 16.3 | Verify the **Unique Skills** list. | — | TSC-derived skills are listed normally. Custom competency titles are prefixed with *"[Provider-Defined]"*. | |
| 16.4 | Navigate to `/export/` and click **Download Excel** for the mixed-content project. | — | An Excel file (`.xlsx`) is downloaded. The filename includes the project name. | |
| 16.5 | Open the downloaded Excel file and verify mixed content. | — | The Excel file contains learning units derived from both TSC data and custom competencies. Custom competency content appears alongside TSC-based content in the instructional design sheets. | |

---

## 18. UAT-17: Generate — Custom Competencies Only (No TSCs)

**Objective:** Verify generation using only custom competencies (no TSC selection).

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 17.1 | Set course type to **Non-WSQ**. Clear all TSC selections. Add 3 custom competencies. Navigate to `/generate/`. | 0 TSC codes + 3 custom competencies | The Generate page shows an advisory warning about using only custom competencies (no TSCs). The custom competencies are listed. | |
| 17.2 | Click **Generate Proposal**. | — | The proposal is generated successfully. The generated content is based entirely on custom competency data. | |
| 17.3 | Verify the proposal does not reference any TSC codes. | — | No TSC codes appear in the learning units. All content is derived from the custom competency titles and descriptions. | |
| 17.4 | Navigate to `/export/` and click **Download Excel** for the custom-competencies-only project. | — | An Excel file (`.xlsx`) is downloaded. The filename includes the project name. | |
| 17.5 | Open the downloaded Excel file and verify content. | — | The Excel file contains learning units based entirely on custom competencies. No TSC codes appear in the Course Particulars sheet. Custom competency titles are reflected in the instructional design sheets. | |

---

## 19. UAT-18: Generate — AI vs Mock Indicator

**Objective:** Verify the system correctly indicates whether AI or mock generation was used.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 18.1 | Generate a proposal **without** `OPENAI_API_KEY` configured. | Environment: no API key set | The project detail page shows a **yellow "Rule-based output"** badge with a gear icon, indicating mock generation was used. | |
| 18.2 | Generate a proposal **with** `OPENAI_API_KEY` configured and valid. | Environment: valid API key set | The project detail page shows a **blue "AI-generated"** badge with a robot icon. | |
| 18.3 | Generate a proposal with an **invalid** `OPENAI_API_KEY`. | Environment: invalid/expired API key | The system falls back to mock generation. The badge shows *"Rule-based output"*. No error is shown to the user (graceful fallback). | |
| 18.4 | For any of the generated projects above, navigate to `/export/` and click **Download Excel**. | — | An Excel file (`.xlsx`) is downloaded regardless of whether AI or mock generation was used. The Excel content is valid and complete. | |
| 18.5 | Open the downloaded Excel file and verify content. | — | The file contains populated sheets with course proposal data. The generation method (AI vs mock) does **not** affect the export file structure — both produce valid, complete Excel output. | |

---

## 20. UAT-19: Projects — List View

**Objective:** Verify the projects list page displays all user projects correctly.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 19.1 | Navigate to `/projects/` (click **Projects** in the navigation bar). | — | The Projects page loads, showing a list of the current user's projects (newest first). | |
| 19.2 | Verify each project row displays the correct information. | — | Each row shows: **Project Name**, **Status** (draft / in_progress / completed), **Course Type**, **TSC Count**, **Created Date**, and **Last Updated Date**. | |
| 19.3 | Verify action buttons are present for each project. | — | Each project row has buttons for **View/Resume** and **Delete**. | |
| 19.4 | Verify projects from **other users** are not visible. | Log in as User B | User B sees only their own projects, not User A's. | |
| 19.5 | Verify the page with **no projects** (new user). | A user with no projects | The page shows an empty state message (e.g., *"No projects yet"*) or an empty table. | |
| 19.6 | Verify the **Creative Mode** badge for a project created via Creative Mode. | A project created via `GET /generate/creative` | A lightbulb badge labelled *"Creative"* appears alongside the Status column for that project. Compliance Mode projects show no such badge. | |

---

## 21. UAT-20: Projects — View Detail

**Objective:** Verify the project detail page displays all generated content.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 20.1 | From the Projects list, click **View** on a generated (in_progress) project. | — | The project detail page loads, showing the full generated proposal. | |
| 20.2 | Verify the **Step Indicator** shows the correct progress. | — | Step 1 (Select) shows ✓, Step 2 (Generate) shows ✓, Step 3 (Review) is highlighted as the current step. | |
| 20.3 | Verify all proposal sections are displayed. | — | Sections visible include: Course Title, Duration, Selected TSCs, **Course Overview** card (when `about`/`learning_points` exists), **Course Background** card (when `background`/`target_audience`/`prerequisites`/`entry_requirements` exists), Learning Units (with LOs and K/A badges), Assessment Strategy, **Instructional Design** table (when `curriculum` exists), **Methodologies** table (when `methodologies` exists), and Day Plan (if Non-WSQ). For a Non-WSQ project, a **Day Plan** card (`id="day-builder-card"`) is present with an **Edit Day Plan** button visible. | |
| 20.4 | Verify the success banner with **Edit** and **Regenerate** buttons. | — | A success banner is displayed at the top with buttons to **Edit** the proposal and **Regenerate** it. | |
| 20.5 | Verify the **Generation Date** and **AI/Mock badge** are shown. | — | The date the proposal was generated is displayed. The AI or mock badge is visible. | |
| 20.6 | Verify the **TSC Traceability Mapping** table is displayed for a TSC project. | A project generated with at least one catalogue TSC selected | A card titled *"TSC Traceability Mapping"* is shown with a badge indicating the TSC count. The table rows display: **TSC Code**, **TSC Title**, **LO ID**, **Learning Outcome**, **Bloom's Level** (colour-coded), **Unit**, and **Assessment mode**. TSC Code and TSC Title cells span multiple rows when a TSC has more than one LO. | |
| 20.7 | For a project with a course type or funding intent set, locate the **Proposal Metadata** card. | A project generated with Non-WSQ and Tier 1 or Tier 2 funding | A card titled *"Proposal Metadata"* is displayed on the page. It shows the **Project Name**, **Course Type** (as a badge), and **Funding Intent** (as a badge when set). An **Edit Metadata** button is visible. For a legacy project with no course type and no funding intent, the card is **not shown**. | |
| 20.8 | Verify the **workflow mode badge** in the project header. | A Creative Mode project and a Compliance Mode project | Creative Mode projects display a teal **Creative Mode** badge (lightbulb icon) in the project header. Compliance Mode projects display a grey **Compliance Mode** badge (shield-check icon). | |
| 20.9 | Verify the **K/A Coverage Matrix** button is shown in the Selected TSCs card. | A project with at least one catalogue TSC, at the `generated` or `completed` step | A **K/A Coverage Matrix** button (grid icon) is visible in the header of the **Selected TSCs** card. The button is an `<a>` link pointing to `/projects/<id>/matrix`. | |
| 20.10 | Verify the **Cross-Reference Matrix** card is displayed for a project with TSC mappings. | A project with at least one catalogue TSC | A card with `id="cross-ref-card"` is present below the TSC Traceability Mapping section. The table has columns: LO ID, Learning Outcome, Bloom’s Level, one column per selected TSC (tick mark where mapped), Lesson Unit / Day, and Assessment Mode. The card is not shown for projects with no catalogue TSCs. | |
| 20.11 | Verify the **Assessment Plan** card is displayed for a project with TSC mappings. | A project with at least one catalogue TSC | A card with `id="assessment-plan-card"` is present. The table shows one row per Learning Outcome with columns: LO ID, Learning Outcome, Bloom’s Level, Assessment Mode, Duration (min), Assessors, and Candidates. Assessment mode and counts are drawn from `methodologies` data where available. The card is not shown for projects with no catalogue TSCs. | |
| 20.12 | Verify the **Lesson Plan** card is displayed when day plan or curriculum data is present. | A Non-WSQ project with `day_plan` data; a WSQ project with `curriculum` data | A card with `id="lesson-plan-card"` is present. For Non-WSQ: rows show Day N, Duration, LO#, Learning Outcome, Topic, K/A badge, and Assessment. For WSQ: rows show LU, Duration, LO#, LO description, Topics, and K/A badge. The card is absent when neither `day_plan` nor `curriculum` is present. | |

---

## 22. UAT-21: Projects — Resume Draft

**Objective:** Verify that a draft project (TSC selection started, not yet generated) can be resumed.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 21.1 | Start a new TSC selection (select a few TSCs) but **do not** generate a proposal. Navigate away. | — | A draft project is auto-created in the background. | |
| 21.2 | Go to `/projects/` and find the draft project. | — | The draft project appears in the list with status **Draft** and step **tsc_selected**. | |
| 21.3 | Click **Resume** on the draft project. | — | The user is redirected to the `/generate/` page. The previously selected TSCs are restored in the session and displayed in the TSC review table. | |
| 21.4 | Complete the generation by clicking **Generate Proposal**. | — | The draft project is updated to *in_progress* with the generated proposal. The user is redirected to the project detail page. | |

---

## 23. UAT-22: Projects — In-Place Editing

**Objective:** Verify users can edit the generated proposal in place.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 22.1 | Open a generated project's detail page. Click the **Edit** button. | — | The page switches to **edit mode**. Editable fields become input fields / textareas: Course Title, Duration, Assessment Strategy, Unit Titles, Learning Outcome Statements, and Bloom's Levels. | |
| 22.2 | Change the **Course Title** to a new value. | New title: `Revised Course Title` | The course title input field accepts the new value. | |
| 22.3 | Change the **Duration** to a new number. | New duration: `40` | The duration input field accepts the new numeric value. | |
| 22.4 | Edit the **Assessment Strategy** text. | New text: `Updated assessment strategy with portfolio-based evaluation.` | The textarea accepts the new text. | |
| 22.5 | Edit a **Learning Outcome Statement** for one unit. | New LO: `Demonstrate advanced proficiency in risk assessment methodologies` | The LO textarea accepts the updated text. | |
| 22.6 | Change a **Bloom's Level** dropdown for one LO. | New level: `Evaluate` (changed from `Apply`) | The dropdown updates to the selected Bloom's level. | |
| 22.7 | Click **Save Changes**. | — | A success message is displayed (e.g., *"Changes saved"*). The page returns to view mode with the updated content reflected. | |
| 22.8 | Refresh the page and verify changes persist. | — | After page refresh, all edits are still present. The changes have been saved to the database. | |
| 22.9 | Click **Edit** again and then click **Cancel** without making changes. | — | The page reverts to view mode. No changes are saved. Original content is displayed. | |
| 22.10 | Make edits and then navigate away **without saving**. Return to the project. | — | The unsaved edits are **lost**. The project shows the last saved version. | |
| 22.11 | From the **Proposal Metadata** card, click **Edit Metadata**. | A project with course type and funding intent set | The card enters edit mode: the Project Name becomes an input field and a Funding Intent dropdown appears. **Save** and **Cancel** buttons are shown. | |
| 22.12 | Change the **Project Name** to a new value and click **Save**. | New name: `Renamed Proposal` | The Proposal Metadata card reverts to view mode showing the updated name. The page header also reflects the new name. On the next page load the new name persists. | |
| 22.13 | Click **Edit Metadata** and change the **Funding Intent** from Tier 1 to Tier 2 (or vice versa). Click **Save**. | Funding Intent: `Tier 2` (or `Tier 1`) | The funding intent badge in both the page header and the Proposal Metadata card updates to reflect the new tier. | |
| 22.14 | Click **Edit Metadata**, clear the **Project Name** to blank, and click **Save**. | Project Name: *(empty)* | The name is **not** updated. The existing name is retained (blank names are rejected silently). | |
| 22.15 | Open a **Non-WSQ** project’s detail page and click **Edit Day Plan** in the Day Plan card. | A Non-WSQ project | The Day Plan card enters edit mode. Each day shows a title input and LO rows with editable LO text, topic, assessment, and duration fields. **Add Day**, **Save**, and **Cancel** buttons appear. | |
| 22.16 | Edit a day title and change one LO text field. | New day title: `Day 1 — Foundations`; New LO text: `Apply statistical methods to evaluate training outcomes` | The input fields accept the new values. | |
| 22.17 | Click **Save**. | — | The Day Plan card returns to view mode with the updated content. A success confirmation is shown. The **Edit Day Plan** button reappears. | |
| 22.18 | Refresh the page and verify Day Plan changes persist. | — | After page reload, the edited day title and LO text are still shown. The changes have been saved to the database. | |

---

## 24. UAT-23: Projects — Mark as Reviewed

**Objective:** Verify users can mark a project as reviewed (complete Step 3).

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 23.1 | Open a generated (in_progress) project's detail page. Locate the **Mark as Reviewed** or **Complete Review** button. | — | The button is visible for projects at the *generated* step. | |
| 23.2 | Click the **Mark as Reviewed** button. | — | The project status changes to **Completed**. The step indicator shows all 3 steps as complete (✓ ✓ ✓). A success message confirms the review. | |
| 23.3 | Verify the project is now listed as **Completed** in the projects list. | Navigate to `/projects/` | The project's status column shows *Completed*. | |
| 23.4 | Open the completed project. Verify the **Mark as Reviewed** button is no longer shown. | — | The review button is hidden or disabled for already-completed projects. | |

---

## 25. UAT-24: Projects — Regenerate Proposal

**Objective:** Verify users can regenerate a proposal from an existing project.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 24.1 | Open a generated project's detail page. Click **Regenerate**. | — | The user is redirected to the `/generate/` page. The TSC selection from the original project is restored in the session. | |
| 24.2 | On the Generate page, verify the TSC selection and course type match the original project. | — | The same TSCs and course type from the original project are pre-populated. | |
| 24.3 | Click **Generate Proposal** to regenerate. | — | A new proposal is generated. The user is redirected to a project detail page with fresh generated content. | |
| 24.4 | Verify the new proposal may differ from the original (especially in AI mode). | — | The content is freshly generated. Timestamps and content may differ from the first generation. | |

---

## 26. UAT-25: Projects — Delete

**Objective:** Verify users can delete their projects.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 25.1 | From the Projects list, click **Delete** on a project. | — | A **confirmation dialog** appears asking the user to confirm the deletion (e.g., *"Are you sure you want to delete this project?"*). | |
| 25.2 | Click **Cancel** on the confirmation dialog. | — | The project is **not deleted**. It remains in the list. | |
| 25.3 | Click **Delete** again and this time confirm the deletion. | — | The project is removed from the list. A success message confirms deletion (e.g., *"Project deleted"*). | |
| 25.4 | Verify the deleted project is **no longer accessible** via direct URL. | Navigate to `/projects/<deleted-id>` | A **404** error page is displayed (project not found). | |

---

## 27. UAT-26: Export — View Export Page

**Objective:** Verify the Export page lists eligible projects.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 26.1 | Navigate to `/export/` (click **Export** in the navigation bar). | — | The Export page loads, listing all projects that are eligible for export (status is *in_progress* or *completed*). | |
| 26.2 | Verify each project row shows relevant details. | — | Each row displays: Project Name, Course Type, Status, and Last Updated date. A **Download** action is available. | |
| 26.3 | Verify that **draft** projects are not listed. | — | Projects with status *draft* (TSC selection only, not yet generated) do **not** appear on the export page. | |
| 26.4 | Verify projects from **other users** are not listed. | Log in as User B | User B sees only their own eligible projects. | |

---

## 28. UAT-27: Export — Download Excel (Non-WSQ)

**Objective:** Verify Excel export for a Non-WSQ project produces a valid file.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 27.1 | On the Export page, select a **Non-WSQ** project and click **Download Excel**. | A generated Non-WSQ project | An Excel file (`.xlsx`) is downloaded to the browser. The filename includes the project name (sanitised for safe file naming). | |
| 27.2 | Open the downloaded Excel file. Verify **Sheet "1 - Course Particulars"** is populated. | — | The sheet contains: Course Title, Course Type (C4 = `"Non-WSQ Course"`; C5 = programme subtype), TSC codes, About section, and Learning Points. C8 is auto-populated with the number of skills; C9 shows `"Yes"` or `"No"` for CCS detection. | |
| 27.3 | Verify **Sheet "2 - Background"** is populated. | — | The sheet contains: Background, Target Audience, Prerequisites, and Entry Requirements. | |
| 27.4 | Verify **Sheet "3 - Instructional Design"** contains the Day Plan. | — | For Non-WSQ: the Day Plan table is populated with daily schedule entries (Day, Duration, Breaks, LO Number, LO Text, Topic, Assessment). Cell B4 is auto-populated with the total course duration in minutes. | |
| 27.5 | Verify **Sheet "3 - Methodologies"** is populated. | — | Instructional methods are listed per learning unit, with columns for Method, Duration, Mode of Training, Rationale, Assessment details, and Assessor/Candidate counts. Column H (Rationale) and Column O (Assessment Rationale) are auto-generated from LU name and assessment type when not explicitly set. | |
| 27.6 | Verify the Excel file preserves **formatting and data validations** from the SSG template. | — | The downloaded file retains the original SSG Course Proposal Form formatting, including cell styles, borders, merged cells, and dropdown validations (e.g., DynamicKAList). | |
| 27.7 | Verify **Sheet "4 - Declarations"** has `"We agree."` in column E. | — | Cells E6, E10, E11, E12, E13, and E15 contain `"We agree."` (required SSG declaration response). E16 is populated with `"We agree."` only when C9 = `"Yes"` (CCS course). Signature fields remain empty for manual completion. | |
| 27.8 | Verify the **TSC Traceability Matrix** sheet is present (when `tsc_mappings` is non-empty). | A Non-WSQ project generated with TSCs | A sheet titled *TSC Traceability Matrix* is present, listing learning outcomes grouped by TSC. The traceability validation gate does **not** block export for Non-WSQ projects (unlike WSQ — see UAT-30). | |

---

## 29. UAT-28: Export — CASL Threshold Gate (Tier 2)

**Objective:** Verify the CASL threshold validation blocks export when below 50% for Tier 2.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 28.1 | Create a project with course type **Non-WSQ**, funding intent **Tier 2**, and select TSCs where **fewer than 50%** of the mapped unique skills are CASL-tagged. | TSCs with low CASL coverage | The project is generated successfully (generation is advisory, not blocking). | |
| 28.2 | Navigate to the Export page and attempt to download Excel for this project. | — | The export is **blocked**. An error or warning message is displayed indicating that the CASL threshold is not met (e.g., *"Tier 2 requires at least 50% CASL-tagged skills. Current coverage: X%."*). | |
| 28.3 | Create a project with **Tier 2** funding and TSCs where **≥50%** of unique skills are CASL-tagged. | TSCs with high CASL coverage | The export proceeds without the CASL threshold gate blocking. The Excel file downloads successfully. | |
| 28.4 | Create a project with **Tier 1** funding (any CASL coverage). | Funding intent: Tier 1 | The CASL threshold check is **not applied** for Tier 1. Export succeeds regardless of CASL coverage. | |
| 28.5 | Verify that **custom competency skills** (prefixed with *[Provider-Defined]*) are **excluded** from the CASL threshold calculation. | Project with custom competencies + TSCs, Tier 2 | The threshold denominator counts only catalogue-derived skills, not provider-defined ones. | |

---

## 30. UAT-29: Export — CEB Endorsement Gate

**Objective:** Verify that CEB-endorsed courses require endorsement evidence before export.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 29.1 | Create a project with course type **Non-WSQ CEB-endorsed**. Generate the proposal. | — | The project is generated successfully. | |
| 29.2 | Navigate to the Export page and attempt to download Excel **without** providing endorsement evidence. | No endorsement_evidence set on project | The export is **blocked**. A warning message indicates that CEB endorsement evidence is required (e.g., *"CEB endorsement type and issuer are required before export"*). | |
| 29.3 | Provide valid endorsement evidence (type and issuer) for the project. | endorsement_evidence: `{"type": "CEB Letter", "issuer": "Sector Agency X"}` | The endorsement evidence is saved to the project. | |
| 29.4 | Attempt the export again after providing evidence. | — | The export proceeds without the CEB gate blocking. The Excel file downloads successfully. | |
| 29.5 | Verify projects with course type **Non-WSQ** do **not** trigger the CEB endorsement check. | Non-WSQ project | No endorsement gate. Export proceeds directly. | |

---

## 31. UAT-30: Export — Download Excel (WSQ)

**Objective:** Verify Excel export for a WSQ project uses WSQ-specific content layout.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 30.1 | Create and generate a **WSQ Singular** project. Navigate to Export and download the Excel file. | — | The Excel file downloads successfully. | |
| 30.2 | Open the file. Verify **Sheet "3 - Instructional Design"** uses the **K&A Curriculum** format (not Day Plan). | — | The instructional design sheet contains Knowledge (K) and Ability (A) statements mapped to learning outcomes, formatted in the WSQ K&A curriculum style. | |
| 30.3 | Verify the remaining sheets match the expected WSQ output. | — | Sheets 1 (Course Particulars), 2 (Background), 3 (Methodologies), and 4 (Declarations) are present and populated appropriately. Sheet 1 C8 shows the TSC count; C9 shows `"Yes"` or `"No"` for CCS. Sheet 4 column E rows 6, 10–13, 15 contain `"We agree."`; E16 also populated for CCS courses. A **TSC Traceability Matrix** sheet is also present (when TSCs were selected) listing all learning outcomes grouped by TSC. | |
| 30.4 | Generate a WSQ project where one or more TSCs have **no learning outcomes** mapped. Attempt to download the Excel file. | WSQ project with an empty `tsc_mappings` entry for at least one TSC | The export is **blocked**. A warning flash message is displayed on the export page, listing every specific issue (e.g. *"TSC ICT-DIT-4010-1.1 (Data Analytics) has no mapped learning outcomes"*). | |
| 30.5 | Verify the warning message from 30.4 is actionable. | — | The message identifies the offending TSC by **code and title** and names the specific problem (no LOs, missing description, missing assessment, or duplicate LO ID). | |
| 30.6 | Re-generate the same project so that all TSCs have valid learning outcomes. Attempt the export again. | Same project, re-generated | The traceability gate passes. The Excel file downloads successfully and the TSC Traceability Matrix sheet is present. | |
| 30.7 | Attempt to export a **Non-WSQ** project that has an empty `tsc_mappings` list. | Non-WSQ project | The export is **not blocked** by the traceability gate. The download proceeds (subject to other gates only). | |

---

## 32. UAT-31: Security — CSRF Protection

**Objective:** Verify CSRF tokens are enforced on all POST forms.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 31.1 | Inspect the **login form** HTML source. | Right-click → View Page Source on `/auth/login` | A hidden input field `<input type="hidden" name="csrf_token" value="...">` is present inside the form. | |
| 31.2 | Inspect the **generate form** HTML source. | View Source on `/generate/` | A CSRF token hidden input is present in the form. | |
| 31.3 | Inspect the page `<head>` for a **CSRF meta tag**. | — | A `<meta name="csrf-token" content="...">` tag is present (used for AJAX requests). | |
| 31.4 | Attempt to submit a POST request **without** a CSRF token (e.g., via cURL or browser dev tools). | `curl -X POST http://localhost:5000/auth/login -d "username=test&password=test"` | The server rejects the request with a **400 Bad Request** or CSRF validation error. The form submission does not succeed without a valid CSRF token. | |

---

## 33. UAT-32: Security — Rate Limiting on Login

**Objective:** Verify rate limiting prevents brute-force login attempts.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 32.1 | Attempt to log in with **incorrect credentials 10 times** within one minute. | Username: `testuser`, Password: `wrong` (×10) | The first 10 attempts receive normal *"Invalid username or password"* error messages. | |
| 32.2 | Attempt an **11th login** within the same minute. | Same incorrect credentials | The server responds with a **429 Too Many Requests** error. The user is temporarily blocked from further login attempts. | |
| 32.3 | Wait **one full minute** and try to log in again with **valid credentials**. | Correct username and password | The login succeeds. The rate limit has reset after the cooldown period. | |

---

## 34. UAT-33: Security — Authorization and Ownership

**Objective:** Verify users cannot access or modify other users' projects.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 33.1 | Log in as **User A** and create a project. Note the project ID. | — | Project is created with a specific ID (e.g., `5`). | |
| 33.2 | Log out and log in as **User B**. | — | User B is now logged in. | |
| 33.3 | Attempt to access User A's project directly: `/projects/5`. | URL: `/projects/5` | A **403 Forbidden** error page is displayed. User B cannot view User A's project. | |
| 33.4 | Attempt to edit User A's project: `POST /projects/5/edit`. | — | A **403 Forbidden** response. The edit is rejected. | |
| 33.5 | Attempt to delete User A's project: `POST /projects/5/delete`. | — | A **403 Forbidden** response. The project is not deleted. | |
| 33.6 | Attempt to export User A's project: `POST /export/5/download`. | — | A **403 Forbidden** response. The download is rejected. | |

---

## 35. UAT-34: Security — Security Headers

**Objective:** Verify all HTTP responses include appropriate security headers.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 34.1 | Open browser Developer Tools (F12) → **Network** tab. Navigate to any page. Inspect the response headers. | — | The following headers are present on every response: | |
| 34.2 | Check for **X-Frame-Options** header. | — | Value is `DENY` (prevents clickjacking by disabling iframe embedding). | |
| 34.3 | Check for **X-Content-Type-Options** header. | — | Value is `nosniff` (prevents MIME type sniffing). | |
| 34.4 | Check for **Referrer-Policy** header. | — | Value is `strict-origin-when-cross-origin`. | |
| 34.5 | Check for **Content-Security-Policy** header. | — | CSP is present with directives including `default-src 'self'`, allowed script/style sources for CDN (cdn.jsdelivr.net), and `img-src 'self' data:`. | |

---

## 36. UAT-35: Error Handling — 404 Page

**Objective:** Verify the 404 error page displays correctly for non-existent routes.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 35.1 | Navigate to a **non-existent URL** (e.g., `/this-page-does-not-exist`). | URL: `/this-page-does-not-exist` | A custom **404 Not Found** error page is displayed (not the default browser/server error). | |
| 35.2 | Verify the error page includes a **link back to the Home page**. | — | A link or button to return to the Home page (`/`) is present. | |
| 35.3 | Verify the page uses the application's standard layout (navigation bar, footer). | — | The 404 page uses the base template with consistent styling, navigation bar, and footer. | |

---

## 37. UAT-36: Error Handling — 403 Page

**Objective:** Verify the 403 Forbidden page displays correctly.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 36.1 | Trigger a **403 Forbidden** error (e.g., attempt to access another user's project as described in UAT-33). | — | A custom **403 Forbidden** error page is displayed. | |
| 36.2 | Verify the error page communicates that access is denied. | — | The page clearly states that the user does not have permission to access this resource. | |

---

## 38. UAT-37: Error Handling — 500 Page

**Objective:** Verify the 500 Internal Server Error page displays correctly.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 37.1 | Trigger a **500 error** (this may require coordinating with a developer to temporarily introduce an error, or testing in a controlled environment). | — | A custom **500 Internal Server Error** page is displayed (not a raw stack trace). | |
| 37.2 | Verify the error page provides a user-friendly message. | — | The page displays a message like *"Something went wrong"* with a link to return to the Home page. No technical details or stack traces are exposed to the user. | |

---

## 39. UAT-38: Navigation and UI Conventions

**Objective:** Verify the navigation bar, flash messages, and general UI consistency.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 38.1 | While logged in, verify the **navigation bar** is present on every page. | Visit: `/`, `/tsc/`, `/generate/`, `/projects/`, `/export/` | The navigation bar is visible on all pages with links to: **Home**, **TSC**, **Generate**, **Projects**, **Export**, and a **Logout** button with the user's name displayed. For **admin users**, an additional **Admin** link is visible. | |
| 38.2 | Perform an action that triggers a **flash message** (e.g., login, logout, delete project). | — | A flash message appears at the top of the page. It **auto-dismisses after 5 seconds**. | |
| 38.3 | Verify the **footer** is present on all pages. | — | A consistent footer is displayed at the bottom of every page. | |
| 38.4 | Verify the application uses **Bootstrap 5** styling. | Inspect page source | Pages load Bootstrap 5 CSS/JS from CDN (cdn.jsdelivr.net). The UI uses Bootstrap components (cards, badges, buttons, tables, alerts). | |
| 38.5 | Verify the **step progress indicator** on the Generate and Project Detail pages. | Navigate to `/generate/` and `/projects/<id>` | A 3-step progress bar is shown: Step 1 (Select), Step 2 (Generate), Step 3 (Review). Active and completed steps are visually distinguished. | |

---

## 40. UAT-39: End-to-End Workflow — Non-WSQ Course

**Objective:** Verify the complete user journey from login to Excel export for a Non-WSQ course.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 39.1 | **Log in** with valid credentials. | Username: `testuser`, Password: `correctpassword` | Successfully redirected to the Home page. | |
| 39.2 | Navigate to the **TSC Catalogue** (`/tsc/`). | — | The catalogue page loads with the course type defaulting to *Non-WSQ*. | |
| 39.3 | **Search** for TSCs related to a topic. | Search query: `cyber security` | Relevant TSC entries are displayed in the search results. | |
| 39.4 | **Select 4 TSCs** from the results. | Click Add/Select on 4 entries | The selection counter shows *"4 / 20 selected"*. | |
| 39.5 | **Add 1 custom competency**. | Title: `Incident Response Planning`, Description: `Develop and execute incident response plans` | The custom competency is added. | |
| 39.6 | Navigate to the **Generate** page (`/generate/`). | — | The page shows the 4 selected TSCs and 1 custom competency. Course type is *Non-WSQ*. | |
| 39.7 | Set **Funding Intent** to Tier 1. Enter a **Project Name**. Click **Generate Proposal**. | Project Name: `Cyber Security Fundamentals`, Funding: Tier 1 | A proposal is generated. User is redirected to the project detail page. | |
| 39.8 | On the project detail page, **review the proposal**. Verify all sections are present. | — | Course title, learning units, LOs with Bloom's levels, assessment strategy, day plan, unique skills are all displayed. Step indicator: Steps 1–2 ✓, Step 3 active. | |
| 39.9 | Click **Edit** and make a minor change (e.g., change the course title). Click **Save Changes**. | New title: `Advanced Cyber Security Fundamentals` | Edit saved successfully. Title updates on the page. | |
| 39.10 | Click **Mark as Reviewed** to complete Step 3. | — | Project status changes to *Completed*. Step indicator: Steps 1–2–3 all ✓. | |
| 39.11 | Navigate to the **Export** page (`/export/`). | — | The completed project appears in the export list. | |
| 39.12 | Click **Download Excel** for the project. | — | An `.xlsx` file is downloaded. | |
| 39.13 | Open the Excel file and verify all sheets are populated with the correct data. | — | Sheet 1 (Course Particulars) — present with accurate content; C8 = skill count; C9 = `"Yes"` or `"No"` for CCS. Sheet 2 (Background), Sheet 3 (Day Plan + Methodologies; B4 = total duration in minutes), Sheet 4 (Declarations; E6, E10–E13, E15 = `"We agree."`). All content matches the generated and edited proposal. | |
| 39.14 | **Log out**. | — | Redirected to the login page with a logout confirmation message. | |

---

## 41. UAT-40: End-to-End Workflow — WSQ Course

**Objective:** Verify the complete user journey for a WSQ Singular course.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 40.1 | **Log in** with valid credentials. | — | Home page displayed. | |
| 40.2 | Navigate to the **TSC Catalogue**. Change the course type to **WSQ Singular**. | — | Course type selector updated. **WSQ 2.0 status notice** displayed. | |
| 40.3 | **Search** and **select 3 TSCs**. | Any 3 TSC codes | Selection counter: *"3 / 20 selected"*. | |
| 40.4 | Verify that the **Custom Competencies** section is **not available** (WSQ). | — | No option to add custom competencies for WSQ course type. | |
| 40.5 | Navigate to **Generate** page. | — | TSCs listed. Course type: *WSQ Singular*. No Funding Intent selector (WSQ). WSQ 2.0 status notice present. | |
| 40.6 | Enter a project name and click **Generate Proposal**. | Project Name: `WSQ Security Operations` | Proposal generated. Redirected to project detail. | |
| 40.7 | Verify the WSQ proposal structure. | — | Learning units with LOs, K&A statements referenced, assessment strategy. **No Day Plan** (WSQ uses K&A curriculum). | |
| 40.8 | **Mark as Reviewed**. | — | Status: *Completed*. | |
| 40.9 | Navigate to **Export** and download the Excel file. | — | Excel downloaded. Sheet 3 uses K&A curriculum format (not day plan). | |
| 40.10 | **Log out**. | — | Logged out successfully. | |

---

## 42. UAT-41: Input Validation and Sanitisation

**Objective:** Verify the application properly validates and sanitises all user inputs.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 41.1 | On the Generate page, enter a project name with **HTML tags**. | Project Name: `<b>Bold Name</b>` | The HTML tags are escaped (stored as `&lt;b&gt;Bold Name&lt;/b&gt;`). The project name displays as literal text, not formatted HTML. | |
| 41.2 | Enter a project name with a **script injection** attempt. | Project Name: `"><script>alert('xss')</script>` | No script executes. The name is sanitised and stored safely. | |
| 41.3 | Enter a project name exceeding **256 characters**. | A 300-character string | The name is truncated to 256 characters or rejected with a validation error. | |
| 41.4 | Attempt to inject **SQL** via any text input. | Input: `'; DROP TABLE projects; --` | The application does **not** execute the SQL. SQLAlchemy ORM prevents SQL injection via parameterised queries. The input is treated as literal text. | |
| 41.5 | In the in-place editor, enter **malicious content** in a learning outcome field. | LO: `<img src=x onerror=alert(1)>` | The content is sanitised. No JavaScript executes when the page is rendered. | |
| 41.6 | Try to generate a proposal with **no TSCs and no custom competencies** selected. | 0 TSCs, 0 custom competencies | The generation is **rejected** with a validation error (e.g., *"At least one TSC or custom competency is required"*). | |

---

## 43. UAT-42: WSQ 2.0 Status Notice

**Objective:** Verify the WSQ 2.0 status notice is displayed for WSQ course types (moratorium ended 30 April 2026; WSQ applications reopened from 1 May 2026 under WSQ 2.0 scope).

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 42.1 | Set the course type to **WSQ Singular**. Navigate to the TSC catalogue. | — | A **WSQ 2.0 status notice** is prominently displayed. The notice states WSQ applications reopened from 1 May 2026 and includes route guidance. No moratorium messaging is shown. | |
| 42.2 | Set the course type to **WSQ Integrated**. | — | The WSQ 2.0 status notice is displayed. | |
| 42.3 | Set the course type to **WSQ Full Qualification**. | — | The WSQ 2.0 status notice is displayed. | |
| 42.4 | Set the course type to **Non-WSQ**. | — | The WSQ 2.0 status notice is **not displayed**. | |
| 42.5 | Set the course type to **Non-WSQ CEB-endorsed**. | — | The WSQ 2.0 status notice is **not displayed**. | |
| 42.6 | Navigate to the **Generate** page with a WSQ course type selected. | — | The WSQ 2.0 status notice is also displayed on the Generate page. | |

---

## 44. UAT-43: TSC Traceability Mapping

**Objective:** Verify that the TSC Traceability Mapping table is built correctly and displayed on the project detail page.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|----------|
| 43.1 | Generate a **Non-WSQ** proposal with **2 TSCs** selected. Open the project detail page. | 2 TSC codes, Non-WSQ | A **TSC Traceability Mapping** card is displayed below the Assessment Strategy section. | |
| 43.2 | Verify the mapping table header. | — | The card header shows *"TSC Traceability Mapping"* and a badge with the number of TSCs (e.g., *2 TSC(s)*). | |
| 43.3 | Verify the table columns. | — | The table has columns: **TSC Code**, **TSC Title**, **LO ID**, **Learning Outcome**, **Bloom's Level**, **Unit**, and **Assessment**. | |
| 43.4 | Verify TSC grouping — a TSC with multiple learning outcomes. | A TSC with ≥ 2 LOs | **TSC Code** and **TSC Title** cells use `rowspan` to span all rows belonging to that TSC; the LO-level columns each have their own row. | |
| 43.5 | Verify each LO row contains the correct fields. | — | Each row shows a unique LO ID (e.g., `LO1.1`), the learning outcome description, a colour-coded Bloom’s level badge, the originating unit name, and the derived assessment mode. | |
| 43.6 | Verify assessment mode derivation from Bloom’s level. | LOs at various Bloom’s levels | *Remember* / *Understand* → **Written Assessment**; *Apply* / *Analyse* → **Practical Assessment**; *Evaluate* / *Create* → **Project-Based Assessment**. When the assessment strategy text contains the keyword *"observe"* → **Observation**; *"quiz"* or *"MCQ"* → **Quiz / MCQ**. | |
| 43.7 | Generate a proposal with **only custom competencies** (no catalogue TSCs). Open the detail page. | 0 TSCs, ≥ 1 custom competency | The TSC Traceability Mapping section is **not displayed** (section only appears when `tsc_mappings` is non-empty). | |
| 43.8 | Generate a **WSQ Singular** proposal with 2 TSCs selected. Open the project detail page. | 2 TSC codes, WSQ Singular | The TSC Traceability Mapping table is displayed for WSQ proposals with the same column structure as Non-WSQ proposals. | |

---

## 45. UAT-44: Day Builder — Day Plan Editing

**Objective:** Verify the interactive Day Builder on the project detail page for Non-WSQ proposals.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|----------|
| 44.1 | Generate a Non-WSQ proposal and open the project detail page. Locate the Day Plan card. | Non-WSQ proposal | A card titled **Day Plan** with `id="day-builder-card"` is visible. A day count badge shows the number of days. An **Edit Day Plan** button is shown. | |
| 44.2 | Verify the Day Builder card is **not** present for a WSQ proposal. | A WSQ Singular or WSQ Integrated project | No **Day Plan** card is displayed on the detail page for WSQ projects. | |
| 44.3 | Click **Edit Day Plan**. | A Non-WSQ project with at least 1 day | The card enters edit mode. Each day section shows: a day title input, and LO rows with fields for LO text, topic, assessment, and duration (minutes). **Add Day**, **Save**, and **Cancel** buttons appear. The **Edit Day Plan** button is hidden. | |
| 44.4 | Edit the title of the first day. | New title: `Foundations and Core Concepts` | The day title input accepts the new text. | |
| 44.5 | Edit an LO text field within a day. | New LO text: `Apply statistical methods to evaluate training outcomes` | The LO text textarea accepts the new value. | |
| 44.6 | Edit the topic, assessment, and duration for an LO. | Topic: `Data Analysis Fundamentals`; Assessment: `Written Assessment`; Duration: `90` | All fields accept the edited values. | |
| 44.7 | Click **Add Day**. | — | A new empty day entry is appended to the Day Builder with the next sequential day number, an empty title input, and a single blank LO row. | |
| 44.8 | Click **Cancel** without saving. | — | The Day Builder returns to view mode. All unsaved edits are discarded. The original day plan data is restored. | |
| 44.9 | Repeat steps 44.3–44.6 and then click **Save**. | — | The Day Plan card returns to view mode. A success confirmation is shown. The updated day title and LO text are displayed. | |
| 44.10 | Refresh the page after saving. | — | The edited day plan data persists after reload. The Day Builder card shows the saved content. | |
| 44.11 | Attempt to save a day plan containing a day with day number 0 or negative. | Day `day` value: `0` | The invalid day (number ≤ 0) is silently filtered out by the server and not persisted. | |
| 44.12 | Attempt to save an LO row with a duration of 9999 minutes. | `duration_minutes`: `9999` | The saved duration is clamped to `1440` (24-hour maximum). | |
| 44.13 | Start editing the Day Plan (click **Edit Day Plan**, change a value). Without clicking Save, attempt to close or reload the browser tab. | Unsaved Day Builder edits present | The browser displays its built-in "changes you made may not be saved" confirmation dialog, preventing accidental data loss. | |
| 44.14 | Start editing the Day Plan (click **Edit Day Plan**, change a value). Without clicking Save, click **Mark as Reviewed**. | Unsaved Day Builder edits present | The unsaved day plan edits are automatically saved before the Mark as Reviewed request is submitted. The project transitions to Completed and the saved edits are visible on reload. | |
| 44.15 | Start editing the Day Plan (click **Edit Day Plan**, change a value). Without clicking Save, click **Export** (or the Download button). | Unsaved Day Builder edits present | The unsaved day plan edits are automatically saved before the browser navigates to the Export page. The saved edits are present in the downloaded Excel file. | |

---

## 46. UAT-45: Admin Panel — Access Control

**Objective:** Verify that the admin panel is only accessible to admin users and is hidden from regular users.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|----------|
| 45.1 | Log in as a **regular (non-admin) user**. Observe the navigation bar. | A user with `is_admin = False` | The **Admin** link is **not visible** in the navigation bar. | |
| 45.2 | As a regular user, navigate directly to `/admin/`. | URL: `/admin/` | A **403 Forbidden** error page is displayed. The user cannot access the admin dashboard. | |
| 45.3 | As a regular user, navigate directly to `/admin/users`. | URL: `/admin/users` | A **403 Forbidden** error page is displayed. | |
| 45.4 | Log in as an **admin user**. Observe the navigation bar. | A user with `is_admin = True` | An **Admin** link (with a gear icon) is visible in the navigation bar. | |
| 45.5 | Click the **Admin** link in the navigation bar. | — | The admin dashboard page loads at `/admin/`. | |

---

## 47. UAT-46: Admin Panel — Dashboard

**Objective:** Verify the admin dashboard displays correct system statistics.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|----------|
| 46.1 | As an admin user, navigate to `/admin/`. | — | The dashboard page loads, showing: **Total Users** count, **Active Users** count, **Total Projects** count, and a **Recent Users** list (up to 5 most recently created users). | |
| 46.2 | Verify the user and project counts match the database. | — | The displayed counts are accurate. Creating a new user or project and refreshing the dashboard reflects the updated counts. | |

---

## 48. UAT-47: Admin Panel — User List

**Objective:** Verify the admin user list displays all users with search and pagination.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|----------|
| 47.1 | Navigate to `/admin/users`. | — | A paginated table of all user accounts is displayed with columns for: **Username**, **Email**, **Active** status, **Admin** flag, **Created** date, and **Actions** (Edit, Reset Password, Toggle Active, Delete). | |
| 47.2 | Search for a user by **username**. | Search query: a known username | The table filters to show only matching users. | |
| 47.3 | Search for a user by **email**. | Search query: a known email address | The table filters to show matching users by email. | |
| 47.4 | Search with a query that **returns no results**. | Search query: `xyznonexistent999` | The table shows an empty state or "No users found" message. | |
| 47.5 | Verify pagination with more than 20 users. | At least 21 user accounts exist | The first page shows 20 users. Pagination controls are displayed. Clicking **Next** shows the remaining users. | |

---

## 49. UAT-48: Admin Panel — Create User

**Objective:** Verify an admin can create a new user account via the web form.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|----------|
| 48.1 | Navigate to `/admin/users/new`. | — | A user creation form is displayed with fields for **Username**, **Email**, **Password**, and an **Admin** checkbox. | |
| 48.2 | Fill in valid details and submit the form. | Username: `newtestuser`, Email: `newtestuser@example.com`, Password: `StrongPass123!` | The user is created. A success flash message is displayed. The new user appears in the user list. | |
| 48.3 | Attempt to create a user with a **duplicate username**. | Username: `newtestuser` (already exists) | The form re-renders with an error message indicating the username is already taken. No duplicate user is created. | |
| 48.4 | Attempt to create a user with a **duplicate email**. | Email: `newtestuser@example.com` (already exists) | The form re-renders with an error message indicating the email is already registered. | |
| 48.5 | Attempt to create a user with a **password shorter than 8 characters**. | Password: `Short1!` | The form re-renders with a validation error about password length. | |
| 48.6 | Create a user with the **Admin** checkbox ticked. | Admin: checked | The new user is created with `is_admin = True`. They can log in and access `/admin/`. | |

---

## 50. UAT-49: Admin Panel — Edit User

**Objective:** Verify an admin can edit existing user accounts.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|----------|
| 49.1 | From the user list, click **Edit** on a user. | — | The edit user form loads at `/admin/users/<id>/edit`, pre-populated with the user's current username, email, and admin status. | |
| 49.2 | Change the **username** and submit. | New username: `updateduser` | The username is updated. A success message is displayed. The user list reflects the change. | |
| 49.3 | Change the **email** and submit. | New email: `updated@example.com` | The email is updated successfully. | |
| 49.4 | Toggle the **Admin** checkbox on a non-admin user and submit. | Admin: checked | The user is promoted to admin. Their `is_admin` flag is now `True`. | |
| 49.5 | As an admin, attempt to **remove your own admin privileges** via the edit form. | Uncheck Admin on your own account | The system **prevents self-demotion**. The admin flag remains `True`. An error or warning message is displayed. | |

---

## 51. UAT-50: Admin Panel — Reset Password

**Objective:** Verify an admin can reset a user's password.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|----------|
| 50.1 | From the user list, click **Reset Password** on a user. | — | A temporary password is generated and displayed to the admin. A success flash message confirms the reset. | |
| 50.2 | Note the temporary password. Log out and log in as the target user with the **temporary password**. | The generated temporary password | Login succeeds with the new password. The old password no longer works. | |
| 50.3 | Attempt to reset the password for a **non-existent user** (via direct URL). | URL: `/admin/users/99999/reset-password` | A **404 Not Found** error is returned. | |

---

## 52. UAT-51: Admin Panel — Toggle Active Status

**Objective:** Verify an admin can enable and disable user accounts.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|----------|
| 51.1 | From the user list, click **Toggle Active** on an active user. | An active user account | The user's status changes to **Inactive**. The user list reflects the change (e.g., a disabled badge or visual indicator). | |
| 51.2 | Log out and attempt to log in as the **deactivated user**. | The deactivated user's credentials | Login **fails** with the generic *"Invalid username or password"* message. | |
| 51.3 | Log back in as admin. Click **Toggle Active** on the same user to **re-enable** them. | — | The user's status changes back to **Active**. | |
| 51.4 | Log out and log in as the **re-enabled user**. | — | Login **succeeds**. The account is fully functional again. | |
| 51.5 | As an admin, attempt to **deactivate your own account**. | Click Toggle Active on your own row | The system **prevents self-deactivation**. The account remains active. An error or warning message is displayed. | |

---

## 53. UAT-52: Admin Panel — Delete User

**Objective:** Verify an admin can delete user accounts and that cascade delete removes projects.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|----------|
| 52.1 | Create a test user and generate a project under that user. Note the user ID and project ID. | — | A user exists with at least one project. | |
| 52.2 | From the admin user list, click **Delete** on the test user. | — | A confirmation step is presented. After confirming, the user is deleted. A success message confirms deletion and shows the number of associated projects that were also deleted. | |
| 52.3 | Verify the deleted user **no longer appears** in the user list. | — | The user is absent from `/admin/users`. | |
| 52.4 | Verify the deleted user's **projects are also deleted** (cascade). | Navigate to the project URL directly | The project is not found (404). | |
| 52.5 | As an admin, attempt to **delete your own account**. | Click Delete on your own row | The system **prevents self-deletion**. The account remains. An error or warning message is displayed. | |
| 52.6 | Attempt to delete a **non-existent user** (via direct URL). | URL: `/admin/users/99999/delete` | A **404 Not Found** error is returned. | |

---

## 54. UAT-53: Creative Mode — Learning Outcome–Led Generation

**Objective:** Verify that users can create a course proposal starting from learning outcomes using Creative Mode.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 53.1 | From the Home page, click the **Creative Mode** card. | — | The Creative Mode form opens at `/generate/creative`. A step indicator is shown with **Step 1 — Define Outcomes** active. The form contains fields: **Course Idea**, **Learning Outcomes** (required), **Target Audience**, and **Prerequisites**. A **Find Matching TSCs & Generate** button is visible. | |
| 53.2 | Leave the **Learning Outcomes** field empty and click **Find Matching TSCs & Generate**. | Learning Outcomes: *(empty)* | The form is not submitted. A validation error is shown (Learning Outcomes is a required field). | |
| 53.3 | Enter 2–4 learning outcomes (one per line) in the **Learning Outcomes** field and submit the form. | Learning Outcomes: `Apply data analytics techniques to business datasets`; `Interpret visualisation outputs for decision-making` | The system processes the outcomes, identifies matching TSC codes, and redirects to `GET /generate/`. The Generate page is displayed with TSC chips pre-populated based on the entered outcomes. | |
| 53.4 | On the Generate page, verify the pre-populated TSC selection. | — | At least one TSC chip is shown in the selection panel. The user can deselect chips or add additional TSCs from the catalogue before generating. | |
| 53.5 | Click **Generate Proposal** on the Generate page. | — | A course proposal is generated and saved. The user is redirected to the project detail page. | |
| 53.6 | On the project detail page, verify the **Creative Mode** badge and step indicator. | — | A teal **Creative Mode** badge (lightbulb icon) is visible in the project header. The step indicator shows **"Define Outcomes"** as the label for Step 1 (not "Select Competencies"). | |

---

## 55. UAT-54: Projects — K/A Coverage Matrix

**Objective:** Verify the K/A Coverage Matrix page displays TSC Ability and Knowledge statement coverage correctly.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 54.1 | Open a generated project's detail page for a project with at least one catalogue TSC. Locate the **Selected TSCs** card. | A project with `current_step` of `generated` or `completed` and ≥1 catalogue TSC | A **K/A Coverage Matrix** button (grid icon, `btn-outline-info`) is visible in the header of the Selected TSCs card. | |
| 54.2 | Click the **K/A Coverage Matrix** button. | — | The browser navigates to `GET /projects/<id>/matrix`. The page loads with the title *K/A Coverage Matrix* and the project name shown as a breadcrumb link. | |
| 54.3 | Verify the coverage summary banner. | — | A summary banner is displayed at the top showing the number of covered statements out of total (e.g. *"3 of 4 statement(s) covered (75%)."*). A progress bar reflects the percentage. If all statements are covered, a green *"Full coverage achieved"* banner is shown instead. | |
| 54.4 | Verify the per-TSC table structure. | — | One card is shown per resolved TSC. Each card header displays the TSC Code, TSC Title, and a coverage badge (e.g. `3/4 covered`). Each table row contains: **Type** (amber **A** badge for Ability or blue **K** badge for Knowledge), the verbatim source statement, an LO ID reference (or *⚠ Not covered*), the covering learning outcome description, the Learning Unit, and the Assessment Mode. | |
| 54.5 | Verify uncovered statement rows are highlighted. | — | Rows for statements with no matching learning outcome are styled with a red background (`table-danger` class) and display *⚠ Not covered* in the LO ID column. | |
| 54.6 | Click **Back to Project**. | — | The user is returned to the project detail page. | |
| 54.7 | Verify the **K/A Coverage Matrix** button is **not** shown for a draft project (step `tsc_selected`). | A project at the `tsc_selected` step | The Selected TSCs card does **not** show the K/A Coverage Matrix button. | |
| 54.8 | Attempt to navigate directly to `/projects/<id>/matrix` for a draft project (step `tsc_selected`). | URL: `/projects/<id>/matrix` where the project is at `tsc_selected` | The user is redirected to `GET /projects/<id>` with an informational flash message (*"The K/A coverage matrix is only available after a proposal has been generated."*). | |
| 54.9 | Log in as **User B** and attempt to access User A's coverage matrix: `/projects/<A_id>/matrix`. | User B is logged in; User A's project ID is known | A **403 Forbidden** error page is displayed. | |
| 54.10 | Navigate to `/projects/99999/matrix` for a non-existent project. | URL: `/projects/99999/matrix` | A **404 Not Found** error page is displayed. | |

---

---

## 56. UAT-55: Export — Supplementary Package Download

**Objective:** Verify the supplementary package download works correctly for projects with TSC mappings.

| # | Test Step | Test Data | Expected Result | Pass/Fail |
|---|-----------|-----------|-----------------|-----------|
| 55.1 | Open the Export page (`GET /export/<project_id>`) for a project **with** at least one catalogue TSC. | A project with `tsc_mappings` non-empty | A **Download Supplementary Package** button is present on the page alongside the standard **Download Excel** button. | |
| 55.2 | Open the Export page for a project **with no** catalogue TSCs (custom competencies only). | A project with empty `tsc_mappings` | No **Download Supplementary Package** button is shown. An informational note is displayed in its place explaining the button is only available for projects with TSC mappings. | |
| 55.3 | For a project with TSC mappings, click **Download Supplementary Package**. | `POST /export/<project_id>/supplementary` | A `.xlsx` file is downloaded. The filename ends with `_supplementary.xlsx`. | |
| 55.4 | Open the downloaded supplementary file. Verify the sheet tabs. | The downloaded `_supplementary.xlsx` | Exactly three sheets are present: **Cross-Reference Matrix**, **Assessment Plan**, and **Lesson Plan**. | |
| 55.5 | Inspect the **Cross-Reference Matrix** sheet. | A project with multiple TSCs | Each row represents one Learning Outcome. TSC columns show a tick mark where that TSC maps to the LO. Additional columns include LO ID, Learning Outcome text, Bloom’s Level, Lesson Unit / Day, and Assessment Mode. | |
| 55.6 | Inspect the **Assessment Plan** sheet. | Same project | Each row represents one Learning Outcome with columns: LO ID, Learning Outcome, Bloom’s Level, Assessment Mode, Duration (min), Assessors, and Candidates. Assessment mode and counts are sourced from the `methodologies` data where available. | |
| 55.7 | Inspect the **Lesson Plan** sheet for a **Non-WSQ** project. | A Non-WSQ project with `day_plan` data | Each row represents a day/LO entry with columns: Day, Duration (min), LO#, Learning Outcome description, Topic, K/A type, and Assessment. | |
| 55.8 | Inspect the **Lesson Plan** sheet for a **WSQ** project. | A WSQ project with `curriculum` data | Each row represents a curriculum item with columns: LU, Duration (min), LO#, LO description, Topics, and K/A type. | |
| 55.9 | Attempt to access `POST /export/<project_id>/supplementary` for another user’s project. | User B attempts to download User A’s supplementary file | A **403 Forbidden** error is returned. User B cannot download another user’s supplementary package. | |


## Summary — Test Case Count

| Area | Test Case IDs | Count |
|------|---------------|-------|
| Authentication — Login | UAT-01 (1.1–1.9) | 9 |
| Authentication — Logout | UAT-02 (2.1–2.4) | 4 |
| Authentication — Session | UAT-03 (3.1–3.3) | 3 |
| Home Page | UAT-04 (4.1–4.2) | 2 |
| TSC Catalogue — Browsing | UAT-05 (5.1–5.3) | 3 |
| TSC Catalogue — Search | UAT-06 (6.1–6.6) | 6 |
| TSC Catalogue — Filters | UAT-07 (7.1–7.5) | 5 |
| TSC Detail Page | UAT-08 (8.1–8.5) | 5 |
| Course Type Selection | UAT-09 (9.1–9.5) | 5 |
| TSC Selection | UAT-10 (10.1–10.8) | 8 |
| Job Role Quick-Select | UAT-11 (11.1–11.6) | 6 |
| Custom Competencies | UAT-12 (12.1–12.11) | 11 |
| Generate — Non-WSQ | UAT-13 (13.1–13.10) | 10 |
| Generate — Non-WSQ CEB | UAT-14 (14.1–14.5) | 5 |
| Generate — WSQ | UAT-15 (15.1–15.8) | 8 |
| Generate — Mixed | UAT-16 (16.1–16.5) | 5 |
| Generate — Custom Only | UAT-17 (17.1–17.5) | 5 |
| Generate — AI vs Mock | UAT-18 (18.1–18.5) | 5 |
| Projects — List | UAT-19 (19.1–19.6) | 6 |
| Projects — Detail | UAT-20 (20.1–20.12) | 12 |
| Projects — Resume Draft | UAT-21 (21.1–21.4) | 4 |
| Projects — Editing | UAT-22 (22.1–22.18) | 18 |
| Projects — Mark Reviewed | UAT-23 (23.1–23.4) | 4 |
| Projects — Regenerate | UAT-24 (24.1–24.4) | 4 |
| Projects — Delete | UAT-25 (25.1–25.4) | 4 |
| Export — View Page | UAT-26 (26.1–26.4) | 4 |
| Export — Download Non-WSQ | UAT-27 (27.1–27.8) | 8 |
| Export — CASL Threshold | UAT-28 (28.1–28.5) | 5 |
| Export — CEB Endorsement | UAT-29 (29.1–29.5) | 5 |
| Export — Download WSQ | UAT-30 (30.1–30.7) | 7 |
| Security — CSRF | UAT-31 (31.1–31.4) | 4 |
| Security — Rate Limiting | UAT-32 (32.1–32.3) | 3 |
| Security — Authorization | UAT-33 (33.1–33.6) | 6 |
| Security — Headers | UAT-34 (34.1–34.5) | 5 |
| Error — 404 | UAT-35 (35.1–35.3) | 3 |
| Error — 403 | UAT-36 (36.1–36.2) | 2 |
| Error — 500 | UAT-37 (37.1–37.2) | 2 |
| Navigation & UI | UAT-38 (38.1–38.5) | 5 |
| E2E — Non-WSQ | UAT-39 (39.1–39.14) | 14 |
| E2E — WSQ | UAT-40 (40.1–40.10) | 10 |
| Input Validation | UAT-41 (41.1–41.6) | 6 |
| WSQ 2.0 Status Notice | UAT-42 (42.1–42.6) | 6 |
| TSC Traceability Mapping | UAT-43 (43.1–43.8) | 8 |
| Day Builder | UAT-44 (44.1–44.15) | 15 |
| Admin — Access Control | UAT-45 (45.1–45.5) | 5 |
| Admin — Dashboard | UAT-46 (46.1–46.2) | 2 |
| Admin — User List | UAT-47 (47.1–47.5) | 5 |
| Admin — Create User | UAT-48 (48.1–48.6) | 6 |
| Admin — Edit User | UAT-49 (49.1–49.5) | 5 |
| Admin — Reset Password | UAT-50 (50.1–50.3) | 3 |
| Admin — Toggle Active | UAT-51 (51.1–51.5) | 5 |
| Admin — Delete User | UAT-52 (52.1–52.6) | 6 |
| Creative Mode | UAT-53 (53.1–53.6) | 6 |
| Projects — K/A Coverage Matrix | UAT-54 (54.1–54.10) | 10 |
| Export — Supplementary Package | UAT-55 (55.1–55.9) | 9 |
| **TOTAL** | | **337** |

---

*End of UAT Test Cases Document*
