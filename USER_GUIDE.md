# CDW User Guide

**Application:** Course Design Workbench (CDW)  
**Last Updated:** June 4, 2026  
**Audience:** End users and administrators

---

## Table of Contents

1. [Overview](#1-overview)
2. [Getting Started](#2-getting-started)
   - [Accessing the Application](#21-accessing-the-application)
   - [Logging In](#22-logging-in)
   - [Logging Out](#23-logging-out)
   - [The Home Page](#24-the-home-page)
3. [TSC Browser](#3-tsc-browser)
   - [Browsing the Catalogue](#31-browsing-the-catalogue)
   - [Choosing a Course Type](#32-choosing-a-course-type)
   - [Selecting TSCs for Generation](#33-selecting-tscs-for-generation)
   - [Filtering by CASL / Emerging](#34-filtering-by-casl--emerging)
   - [Searching TSC Entries](#35-searching-tsc-entries)
   - [Viewing a TSC Detail Page](#36-viewing-a-tsc-detail-page)
   - [Quick-Start: Select TSCs by Job Role](#37-quick-start-select-tscs-by-job-role)
   - [Adding Custom Competencies (Non-WSQ Only)](#38-adding-custom-competencies-non-wsq-only)
4. [Generate — Course Proposal Generation](#4-generate--course-proposal-generation)
   - [How It Works](#41-how-it-works)
   - [Using the Generate Page](#42-using-the-generate-page)
   - [Understanding the Generated Output](#43-understanding-the-generated-output)
   - [Saved Projects](#44-saved-projects)
   - [Using Creative Mode](#45-using-creative-mode)
5. [Projects — Saved Proposals](#5-projects--saved-proposals)
   - [Viewing the Projects List](#51-viewing-the-projects-list)
   - [How a Project Is Created (Auto-save)](#52-how-a-project-is-created-auto-save)
   - [Resuming a Draft](#53-resuming-a-draft)
   - [Viewing a Completed or In-Progress Proposal](#54-viewing-a-completed-or-in-progress-proposal)
   - [Marking a Project Reviewed](#55-marking-a-project-reviewed)
   - [Editing a Proposal In Place](#56-editing-a-proposal-in-place)
   - [Naming and Renaming Projects](#57-naming-and-renaming-projects)
   - [Deleting a Project](#58-deleting-a-project)
   - [K/A Coverage Matrix](#59-ka-coverage-matrix)
   - [Editing the Cross-Reference Matrix (CRM)](#510-editing-the-cross-reference-matrix-crm)
6. [Export — Excel File Download](#6-export--excel-file-download)
   - [What Gets Exported](#61-what-gets-exported)
   - [Triggering a Download](#62-triggering-a-download)
   - [Excel Template Sheet Layout](#63-excel-template-sheet-layout)
   - [Supplementary Package Download](#64-supplementary-package-download)
7. [Navigation & UI Conventions](#7-navigation--ui-conventions)
8. [Administrator Reference](#8-administrator-reference)
   - [Creating User Accounts](#81-creating-user-accounts)
   - [Disabling a User Account](#82-disabling-a-user-account)
   - [Deleting a User Account](#83-deleting-a-user-account)
   - [Environment Setup](#84-environment-setup)
9. [API Reference](#9-api-reference)
   - [Authentication Endpoints](#91-authentication-endpoints)
   - [TSC Endpoints](#92-tsc-endpoints)
   - [Generate Endpoint](#93-generate-endpoint)
   - [Projects Endpoints](#94-projects-endpoints)
   - [Export Endpoint](#95-export-endpoint)
10. [Data Sources](#10-data-sources)
11. [Security Notes](#11-security-notes)
12. [Troubleshooting](#12-troubleshooting)

---

## 1. Overview

CDW is a browser-based tool for SkillsFuture course designers. It supports two design workflows and the following features:

| Workflow / Feature | What it does |
|---|---|
| **Compliance Mode** | The standard top-down workflow: browse the TSC catalogue, select competencies, then generate a course proposal. Best when you know which TSCs you need to cover. |
| **Creative Mode** | A bottom-up workflow: describe your intended learning outcomes, and CDW suggests the most relevant TSCs before sending you to the Generate page. Best when you start from the learner's perspective. |
| **TSC Browser** | Search and read Technical Skills and Competencies (TSC) entries from the SkillsFuture dataset |
| **Generate** | Submit a list of TSC codes and receive a structured course proposal (learning units, outcomes, assessment strategy) |
| **Projects** | View, resume, review, and delete your saved course proposal drafts |
| **Export** | Download the generated course proposal pre-filled into the official SkillsFuture Course Proposal Excel template |

The application is intended for internal use. User accounts are created by an administrator — there is no self-registration.

---

## 2. Getting Started

### 2.1 Accessing the Application

Open a web browser and navigate to:

```
http://localhost:5000
```

If the server is deployed on a remote host, replace `localhost:5000` with the appropriate host and port.

Any page requested while not logged in redirects automatically to the login page.

---

### 2.2 Logging In

1. Navigate to `http://localhost:5000` (or any protected route — you will be redirected).
2. Enter your **Username** and **Password** in the login form.
3. Click **Sign In**.

On success you are taken to the **Home** page. On failure a vague error message is shown — the message deliberately does not reveal whether the username or the password was wrong.

> **Note:** There is no "Forgot password" link. Contact your administrator to reset your password.

---

### 2.3 Logging Out

Click your **username** in the top-right of the navigation bar, then click **Logout**, or navigate directly to:

```
http://localhost:5000/auth/logout
```

You are returned to the login page and a confirmation message is displayed.

---

### 2.4 The Home Page

After login you land on the Home page (`/`). It displays:

- A personalised welcome message showing your username.
- A **Start a New Course** section with two workflow mode cards side by side:
  - **Compliance Mode** (blue) — Start from the TSC catalogue. Browse and select competencies, then generate a course proposal. Clicking this card opens the TSC Browser (`/tsc/`).
  - **Creative Mode** (teal) — Start from your intended learning outcomes. CDW suggests matching TSC codes and pre-populates the Generate page. Clicking this card opens the Creative Mode form (`/generate/creative`).
- A **Quick Actions** row with shortcuts to:
  - **My Projects** — opens your saved projects list.
  - **Generate** — opens the course proposal generation form directly.
  - **Export** — opens the Export page.

All destinations are also accessible through the top navigation bar.

---

## 3. TSC Browser

### 3.1 Browsing the Catalogue

Navigate to **TSC** in the top navigation bar or go to:

```
http://localhost:5000/tsc/
```

The page is split into three areas:

- **Course Type card** — at the very top. Choose a course type before proceeding (see [Section 3.2](#32-choosing-a-course-type) below).
- **Main table** — a searchable table of all TSC entries. Each row has a checkbox, TSC code, title, sector, and category. When **Non-WSQ CASL** is selected, **CASL** and **Emerging** columns also appear and **CASL / Emerging filter toggles** are shown below the search bar (see [Section 3.3](#33-selecting-tscs-for-generation) and [Section 3.4](#34-filtering-by-casl--emerging)).
- **Selection Panel** — tracks the TSCs you have chosen for generation.

A badge in the top-right corner of the page shows the total number of entries currently displayed.

---

### 3.2 Choosing a Course Type

At the top of the TSC catalogue a **Course Type** card presents four active buttons arranged in two groups. The default type (used when none is explicitly selected) is **Non-WSQ**.

#### Non-WSQ Courses

| Button | Description |
|---|---|
| **Non-WSQ** | *(Default)* Course aligned to the Continuing Education and Training Approved Skills List (CASL). Must meet the **≥ 50% CASL skills** threshold to qualify for Tier 2 SkillsFuture funding; courses below the threshold are funded at Tier 1 only. |

> **Non-WSQ CEB-endorsed (legacy):** This course type is no longer available for new selections. If your current project was created as Non-WSQ CEB-endorsed, it is retained as a read-only indicator and remains fully supported for regeneration and export.

#### WSQ Courses

> **WSQ 2.0 — Reopened from 1 May 2026:** WSQ applications have reopened under the narrower WSQ 2.0 scope. New WSQ courses must meet WSQ 2.0 criteria: high skills standardisation or common credential recognition. Courses that do not fit WSQ 2.0 should normally proceed via **Non-WSQ CASL** or another applicable route.

**Route guidance:**

| Route | When to use |
|---|---|
| **Non-WSQ CASL** | Default Tier 2 route for most flexible / general courses. |
| **Non-WSQ CEB-endorsed** | For recognised regulatory or professional-development frameworks. |
| **WSQ 2.0** | Only for narrow, highly standardised / common credential courses. |

| Button | Description |
|---|---|
| **WSQ Singular** | A single standalone WSQ Skill Standard. Covers one discrete skill area. |
| **WSQ Integrated** | Combines two or more related WSQ Skill Standards into a single course. |
| **WSQ Full Qualification** | Covers all competency units required for a complete WSQ Qualification. |

Click the button for the type you want. The selected type is highlighted with a checkmark and remembered for your session. It carries forward to the Generate page automatically — you do not need to select it again.

---

### 3.3 Selecting TSCs for Generation

Each row in the catalogue has a **checkbox** on the left. Tick it to add that TSC to your selection.

**Selection Panel** (right side of the page):

| Element | Description |
|---|---|
| Count badge | Shows how many TSCs are currently selected (e.g. `3 selected`) |
| Pill badges | One pill per selected TSC — click the × on a pill to remove that TSC |
| **Clear All** button | Removes all TSCs from the selection |
| **Proceed to Generate** button | Navigates to the Generate page with the current selection loaded |

**Limits and rules:**
- Maximum **20 TSCs** can be selected at once. Attempting to add a 21st shows a warning banner and the checkbox is not checked.
- Your selection is remembered in the browser session. If you navigate away and return to the TSC page, your previous selection is restored (checkboxes re-ticked).
- The **Proceed to Generate** button is disabled when no TSCs are selected.

**Table columns:**

| Column | Description |
|---|---|
| *(checkbox)* | Select/deselect this TSC |
| **Code** | Unique TSC_CCS Code (e.g. `ICT-DBA-3006-1.1`) |
| **Title** | Full title of the competency |
| **Sector** | Industry sector (e.g. `Infocomm Technology`) |
| **Category** | Competency category within the sector |
| **CASL** *(Non-WSQ only)* | Green **CASL** badge — this TSC maps to at least one CASL-listed Unique Skill, contributing to your Tier 2 threshold. Grey **—** — mapped but no CASL skills. Light **—** — no Unique Skills mapping available for this TSC. Hover over any badge to see a tooltip with a brief explanation. |
| **Emerging** *(Non-WSQ only)* | Blue **Emerging** badge — this TSC maps to at least one emerging Unique Skill. Grey **—** — mapped but no emerging skills. Light **—** — no Unique Skills mapping available. Hover over any badge to see a tooltip with a brief explanation. |
| *(detail arrow)* | Click to open the detail page for that entry |

---

### 3.4 Filtering by CASL / Emerging

When **Non-WSQ** is the active course type, two filter toggle buttons appear below the search bar:

| Button | Effect |
|---|---|
| **CASL** (green) | Show only TSCs that map to at least one CASL-listed Unique Skill |
| **Emerging** (blue) | Show only TSCs that map to at least one emerging Unique Skill |

Click a button to activate that filter — it stays highlighted and a badge appears in the results summary. Click again (or use the **Clear filters** link) to deactivate. Both filters can be active at the same time; only TSCs satisfying both conditions are shown.

Filters are preserved when you type a new search query in the search bar. Click the **×** (clear) button on the search bar to reset both the search text and all active filters at once.

> Filters have no effect for WSQ course types — the toggle buttons are not shown for those types.

---

### 3.5 Searching TSC Entries

A search bar is displayed below the Course Type card on the TSC catalogue page. Type any text and click **Search** (or press Enter).

**What gets searched:**
- TSC code
- Title
- Sector
- Category

The search is **case-insensitive** and matches any entry where the query appears anywhere in any of the four fields above. It is a simple substring match — no special query syntax is required.

**Clearing the search:**  
Click the **×** button on the right of the search bar, or click **Clear search** in the results summary, or delete the text and press Enter.

**No results:**  
If no entries match, an info banner is shown with a link to clear the search.

---

### 3.6 Viewing a TSC Detail Page

Click any row in the catalogue to open:

```
http://localhost:5000/tsc/<tsc_code>
```

The detail page is structured as follows:

#### Header Card
- **Title** — full name of the TSC entry.
- **Code** — the unique TSC_CCS Code.
- **Sector** badge — the industry sector.
- **Category** badge — the competency category.

#### Description & Proficiency Levels
Two side-by-side cards:
- **Description** — the full text description of the competency.
- **Proficiency Levels** — all proficiency levels defined for this TSC (e.g. `Level 3`, `Level 4`, `Level 5`), shown as badges.

#### Ability Statements
A heading with a count badge, followed by statements grouped and labelled by proficiency level. Each statement is displayed in a list with a blue left border. Ability statements describe what a worker *can do* at each proficiency level.

#### Knowledge Statements
A heading with a count badge, followed by statements grouped and labelled by proficiency level, with a green left border. Knowledge statements describe what a worker *knows* at each proficiency level.

**Back navigation:**  
A **← Back to Catalogue** button at the top returns to the TSC list, preserving your previous search if you navigate back using the browser's back button.
> **Tip:** Use the detail page to review ability statements before deciding whether to include a TSC in your generation selection.

---

### 3.7 Quick-Start: Select TSCs by Job Role

When job role data is available, a collapsible **Quick-start: Select TSCs by Job Role** card appears on the TSC catalogue page, below the Course Type card and above the search bar.

#### How to use it

1. Click the card header to expand the job role panel.
2. Type a job role title or sector into the **search field** — results appear as a scrollable list.
3. Click a job role from the list to select it. A summary badge shows the role name, sector, and how many TSCs it maps to.
4. Click **Apply Selection** to add all of that role’s mapped TSC codes to your active selection. Existing selections are preserved; any role TSCs already selected are silently skipped.
5. Click **Clear** to deselect the role without affecting your current selection.

> **Note:** The job role panel is only shown when the Skills Framework dataset includes Job Role sheets. If the panel does not appear, ask your administrator to verify the data file (`data/jobsandskills-skillsfuture-skills-framework-dataset.xlsx`).

> **Tip:** After applying a job role, review the selection panel and un-tick any TSCs that are not relevant to your course before proceeding to Generate.

---

### 3.8 Adding Custom Competencies (Non-WSQ Only)

For **Non-WSQ** courses, you can supplement your TSC selection — or replace it entirely — with **custom (provider-defined) competencies**. This is useful when your course covers skills that are not represented in the SkillsFuture TSC catalogue.

> **WSQ courses do not support custom competencies.** The custom competency panel is hidden when a WSQ course type is selected.

#### What is a custom competency?

A custom competency is a provider-defined skill entry consisting of:

| Field | Required | Constraints |
|---|---|---|
| **Title** | Yes | Non-empty; max 200 characters after whitespace trimming; HTML-escaped |
| **Description** | No | Optional free text |
| **Proficiency Level** | No | Optional (e.g. `"Level 3"`) |

Up to **10 custom competencies** may be added per session.

#### How to add a custom competency

1. Go to the [TSC Browser](#3-tsc-browser) and ensure a **Non-WSQ** course type is selected.
2. Locate the **Custom Competencies** panel on the catalogue page.
3. Enter a **Title** (required) and optional **Description** and **Proficiency Level**.
4. Click **Add**. The competency appears in the list below the form.
5. Repeat for additional competencies (up to 10).

#### How to remove a custom competency

Click the **Remove** button next to an entry in the custom competency list. Only that entry is removed; the rest of your selection is unaffected.

#### How to clear all custom competencies

Click **Clear All** to remove every custom competency from the session at once.

#### Using custom competencies with Generate

Custom competencies are included automatically when you proceed to Generate. You can:

- Use **only** custom competencies (no TSCs selected) — valid for Non-WSQ courses.
- Use a **mix** of TSCs and custom competencies.

In the generated proposal, custom competencies produce a **"Provider-Defined Competencies"** learning unit. Each custom competency's title appears in the unique skills list prefixed with `[Provider-Defined]`.

> **Note:** If you switch from a Non-WSQ course type to a WSQ type, custom competencies stored in the session are ignored (not cleared). Switching back to Non-WSQ restores them.

---

## 4. Generate — Course Proposal Generation

### 4.1 How It Works

The Generate workflow takes the TSCs you have selected in the catalogue and produces a structured course proposal containing:

- A **course title**
- **Learning units** grouped by TSC category
- **Learning outcomes** per unit, each mapped to a Bloom's Taxonomy level
- An **assessment strategy** statement
- A **total duration** estimate in hours

The Bloom's Taxonomy level is derived from the SkillsFuture proficiency level:

| Proficiency Level | Bloom's Level |
|---|---|
| 1 | Remember |
| 2 | Understand |
| 3 | Apply |
| 4 | Analyse |
| 5 | Evaluate |
| 6 | Create |

**Generation mode:** When an OpenAI API key is configured, CDW uses **GPT-4o-mini** to produce the course proposal. If the API is unavailable or no key is set, the system automatically falls back to a **rule-based generator** that derives outcomes directly from the TSC ability statements. Both modes produce output in the same structure.

A **Mock** badge is displayed on the results page when rule-based generation was used.

---

### 4.2 Using the Generate Page

#### Step 1 — Choose course type and select TSCs

Before visiting the Generate page:
1. Go to the [TSC Browser](#3-tsc-browser) and choose your **Course Type** (Non-WSQ or WSQ) using the card at the top of the page.
2. Select one or more TSCs using the checkboxes.
3. Click **Proceed to Generate**.

You can also navigate directly to `http://localhost:5000/generate/` — the page will show whichever TSCs and course type are currently in your session.

#### Step 2 — Review and name your project

The Generate page shows:
- A **WSQ 2.0 status notice** — shown when a WSQ course type (Singular, Integrated, or Full Qualification) is selected. The notice states that WSQ applications have reopened from 1 May 2026 under the narrower WSQ 2.0 scope and provides route guidance.
- A **Funding Intent** selector for Non-WSQ course types. Its help text states that Tier 2 (CASL route) requires **≥ 50%** of selected skills to be CASL-tagged.
- No separate **CEB endorsement guidance note** on this page.
- A table of your selected TSCs.
- A short form:

| Field | Required | Description |
|---|---|---|
| **Project Name** | No | A label for this draft. Defaults to `Draft YYYY-MM-DD HH:MM UTC` if left blank. Max 256 characters. |
| **Course Type** | — | Read-only badge showing the type you selected in Step 1. Click **Change** to go back and adjust it. |
| **Funding Intent** | No | *(Non-WSQ course types only)* Select **Tier 1 — Standard funding** (default) or **Tier 2 — Enhanced funding (CASL route)**. Tier 2 requires ≥ 50% of your selected skills to be CASL-tagged; the system validates coverage at export time and will block the download if the threshold is not met. |

The **Generate Proposal** button is disabled when no TSCs are selected.

#### Step 3 — Review results

After clicking **Generate Proposal**, the results appear on the same page. The form is hidden once results are displayed (to prevent accidental re-generation).

**Results layout:**

| Section | Description |
|---|---|
| Success banner | Shows the saved project name and a **Mock** badge (if rule-based generation was used) |
| Missing codes warning | Shown if any selected TSC codes were not found in the catalogue |
| Course metadata | Course title, total duration, generation timestamp, total outcome count |
| Learning Unit cards | One card per unit. Each card shows the unit title and a list of learning outcomes with colour-coded Bloom's level badges |
| Assessment Strategy | Recommended assessment approach for the course |
| Navigation buttons | **← Back to Catalogue** and **Generate Again** |

**Bloom's badge colours:**

| Level | Badge colour |
|---|---|
| Remember | Grey |
| Understand | Blue |
| Apply | Dark blue |
| Analyse | Green |
| Evaluate | Yellow |
| Create | Red |

---

### 4.3 Understanding the Generated Output

The proposal is stored as a Project record in the database. Its `content` object has the following structure (also what the export service reads):

```json
{
  "course_title": "<title reflecting the TSC themes>",
  "learning_units": [
    {
      "unit_number": 1,
      "unit_title": "Unit 1: Database Administration",
      "tsc_codes": ["ICT-DBA-3006-1.1"],
      "learning_outcomes": [
        {
          "statement": "Configure and manage database user access controls...",
          "bloom_level": "Apply",
          "tsc_code": "ICT-DBA-3006-1.1",
          "proficiency_level": "Level 3"
        }
      ]
    }
  ],
  "learning_outcomes": [ "...flat list across all units..." ],
  "curriculum": [
    {
      "lu": "LU1", "lo": "LO1", "lo_desc": "...",
      "topics": [], "k": "Knowledge statement",
      "a": "Ability statement", "assessment": "Written Exam"
    }
  ],
  "course_type": "Non-WSQ CASL",
  "assessment_strategy": "<recommended assessment approach>",
  "duration_hours": 8,
  "tsc_codes": ["ICT-DBA-3006-1.1", "ICT-PRG-4009-1.1"],
  "tsc_count": 2,
  "generated_at": "2026-03-29T04:30:00+00:00",
  "unique_skills": ["Systems Thinking Application", "Data Analytics"],
  "_casl_coverage": {
    "casl_coverage": 0.5,
    "meets_threshold": true,
    "casl_count": 1,
    "total_count": 2
  },
  "tsc_mappings": [
    {
      "tsc_code": "ICT-DBA-3006-1.1",
      "tsc_title": "Database Administration",
      "learning_outcomes": [
        {
          "lo_id": "LO1.1",
          "description": "Configure and manage database user access controls...",
          "bloom_level": "Apply",
          "unit": "Unit 1: Database Administration",
          "assessment": "Practical Assessment"
        }
      ]
    }
  ],
  "_mock": false
}
```

**Key fields:**

| Field | Description |
|---|---|
| `course_title` | Title reflecting the combined TSC themes (AI-generated or auto-named) |
| `learning_units` | One unit per distinct TSC category; each has 2–6 learning outcomes |
| `learning_units[].learning_outcomes` | Outcomes mapped to Bloom’s Taxonomy; each carries `tsc_code` and `proficiency_level` |
| `learning_outcomes` | Flat list across all units |
| `curriculum` | Present for **WSQ** course types. Excel-ready list — one row per outcome with separate `k` (Knowledge) and `a` (Ability) fields. Used by the export service to populate Sheet `3 - Instructional Design` with LU/LO rows. |
| `day_plan` | Present for **Non-WSQ** course types. Day-based lesson plan in **nested format** — a list of day objects, each with: `day` (integer day number), `title` (day heading string), and `learning_outcomes` (list of outcome objects, each with `lo_number`, `lo_text`, `topic`, `assessment`, `duration_minutes`, `k` (Knowledge statement derived from Bloom's level), and `a` (Ability statement derived from Bloom's level) — `k` is populated when the Bloom's level is *Remember* or *Understand*; `a` is populated for all other levels). The **Day Builder** on the project detail page reads and writes this format. The export service flattens the nested structure to one row per learning outcome when writing to Sheet `3 - Instructional Design`. A flat legacy format (one dict per row with `day` as a string such as `"Day 1"`, plus `lo_number`, `lo_text`, `topic`, `assessment`, and `duration_minutes` at the top level) is also accepted for backward compatibility. |
| `course_type` | The course type selected at Step 1. One of: `"Non-WSQ CASL"`, `"Non-WSQ CEB-endorsed"`, `"WSQ Singular"`, `"WSQ Integrated"`, `"WSQ Full Qualification"`. Written to cell C4 of the exported CP Form. |
| `assessment_strategy` | Paragraph describing the recommended assessment approach |
| `duration_hours` | Total course duration estimate (in hours). Note: cell B4 in the exported Excel is computed independently from individual `duration_minutes` values in the day plan or methodology durations, and is expressed in minutes. |
| `tsc_codes` | Resolved TSC codes used in generation |
| `generated_at` | UTC ISO-8601 timestamp |
| `_mock` | `false` when generated by OpenAI; `true` when rule-based fallback was used |
| `tsc_mappings` | TSC traceability mappings — one entry per selected TSC (excluding provider-defined `CUSTOM` entries). Each entry contains `tsc_code`, `tsc_title`, and `learning_outcomes` (list of `lo_id`, `description`, `bloom_level`, `unit`, `assessment`). The `assessment` field is derived from the Bloom’s level and the `assessment_strategy` text. Displayed on the project detail page as the **TSC Traceability Mapping** table. |

---

### 4.4 Saved Projects

Every successful POST to `/generate/` automatically saves a **Project** record in the database linked to the logged-in user. After generation, you are redirected to `GET /projects/<id>` where you can review the proposal and mark it as completed.

Projects are per-user — deleting a user also deletes all their saved projects (cascade delete). See [Section 5](#5-projects--saved-proposals) for how to manage saved projects through the UI.

---

### 4.5 Using Creative Mode

Creative Mode is a **bottom-up** alternative to the standard TSC catalogue workflow. Instead of selecting competencies first, you describe the learning outcomes you want your course to achieve, and CDW automatically suggests the most relevant TSC codes. Use this when you already have a clear picture of what participants should know or be able to do after the course.

#### Getting Started with Creative Mode

From the Home page, click the **Creative Mode** card, or navigate directly to:

```
http://localhost:5000/generate/creative
```

#### The Creative Mode Form

| Field | Required | Description |
|---|---|---|
| **Course Idea** | No | A short description of the course concept. Max 256 characters. Provides context that helps you later refine TSC suggestions. |
| **Learning Outcomes** | Yes | Your intended learning outcomes, one per line. Max 20 outcomes. These describe what participants will know or be able to do after the course. |
| **Target Audience** | No | Description of the intended participants (e.g. job role, experience level). Max 500 characters. |
| **Prerequisites** | No | Any required prior knowledge or experience. Max 500 characters. |

Click **Find Matching TSCs & Generate** to submit.

#### What Happens Next

1. CDW tokenises your learning outcomes and scores every TSC in the catalogue by keyword overlap (against TSC titles, categories, descriptions, and ability/knowledge statements).
2. The top 10 highest-scoring TSC codes are pre-populated into the Generate page.
3. You are redirected to `GET /generate/` with those TSCs already selected.
4. Review the suggested TSCs — deselect any that are not relevant and add others from the catalogue if needed.
5. Fill in the project name and click **Generate Proposal** as usual.

> **Tip:** The TSC suggestion engine uses keyword matching and is a useful starting point, not a guarantee. Always review and adjust the pre-populated TSCs before generating.

#### Workflow Mode Badges

Projects carry a badge that identifies which workflow was used to create them:

| Badge | Shown when |
|---|---|
| **Creative Mode** (lightbulb icon, teal) | Created via `GET /generate/creative` |
| **Compliance Mode** (shield-check icon, grey) | Created via the standard TSC catalogue path |

The badge appears in two places:
- The **Status** column of the Projects list page.
- The **project header** on the project detail page.

#### Step Indicator in Creative Mode

When navigating through the Creative Mode workflow, the step indicator labels Step 1 as **"Define Outcomes"** (instead of "Select Competencies") to reflect the Creative Mode starting point. Steps 2 (Generate) and 3 (Review) are the same as Compliance Mode.

---

## 5. Projects — Saved Proposals

Every course proposal you generate is automatically saved as a **Project** record — you never need to manually save your work. Projects have three statuses that track where you are in the workflow:

| Status | What it means |
|---|---|
| **Draft** | TSC codes have been selected but the proposal has not yet been generated. |
| **In Progress** | The proposal has been generated and is ready for review. |
| **Completed** | You have reviewed the proposal and marked it as done. |

---

### 5.1 Viewing the Projects List

Navigate to **Projects** in the navigation bar (or go to `http://localhost:5000/projects/`). The page shows all your saved projects in a table with:

| Column | Description |
|---|---|
| **Name** | The label you gave the project at generation time (or the auto-generated `Draft YYYY-MM-DD HH:MM UTC` name). |
| **Status** | `Draft`, `In Progress`, or `Completed`. Projects created via Creative Mode also display a lightbulb **Creative** badge next to their status. |
| **TSCs** | Number of TSC codes included in the proposal |
| **Updated** | Date the project was last modified |
| **Created** | Date the project was first created |
| **Actions** | **Resume** or **View** button, and a **Delete** (trash icon) button |

Projects are listed newest-first. Only your own projects are shown — other users' projects are never visible to you.

---

### 5.2 How a Project Is Created (Auto-save)

A project is created automatically at two points in the workflow:

1. **When you first select a TSC** in the catalogue — the application creates a `Draft` project in the background and links it to your session. You will see this project in the Projects list immediately, even before you generate.
2. **When you click Generate Proposal** — the draft is updated with the full generated course proposal. Its status moves to `In Progress`.

You do not need to do anything to trigger a save. If you close the browser tab mid-way through TSC selection, your draft is preserved and can be resumed from the Projects list.

> **One draft at a time:** Each browser session tracks one in-progress draft. Starting a fresh TSC selection (after clearing the selection or returning to the catalogue) begins a new draft project.

---

### 5.3 Resuming a Draft

If a project has status **Draft** (TSCs selected, proposal not yet generated):

1. Open the Projects list at `http://localhost:5000/projects/`.
2. Click **Resume** next to the draft project.
3. The application restores your TSC selection into the session and takes you to the Generate page, ready to run generation.

From there, optionally adjust the project name and click **Generate Proposal** to complete the draft.

---

### 5.4 Viewing a Completed or In-Progress Proposal

If a project has status **In Progress** or **Completed** (proposal already generated):

1. Open the Projects list.
2. Click **View** next to the project.
3. The project detail page opens, showing:

| Section | Description |
|---|---|
| **Workflow mode badge** | A badge in the project header showing **Creative Mode** (lightbulb icon, teal) or **Compliance Mode** (shield-check icon, grey) depending on how the project was created. |
| **Proposal Metadata** | *(Shown when course type or funding intent is set)* Displays the project name, course type (badge), and funding intent (badge). Provides an **Edit Metadata** button to rename the project or change the funding intent without re-running generation. |
| **Course Overview** | *(Shown when `about` or `learning_points` is present)* Displays the course narrative under "About This Course" and a "What You'll Learn" text block. |
| **Course Background** | *(Shown when any of `background`, `target_audience`, `prerequisites`, or `entry_requirements` is present)* Displays these fields in a two-column layout. |
| **Course metadata** | Course title, course type, total duration, generation timestamp, TSC count |
| **Learning Unit cards — K/A badges** | Each learning outcome displays a small **K** (Knowledge) or **A** (Ability) badge based on its Bloom's level. *Remember* and *Understand* map to K; all other levels map to A. This badge matches what is exported to Column G of Sheet `3 - Instructional Design` for Non-WSQ courses. |
| **Learning Unit cards — Bloom's badges** | Each learning outcome displays a colour-coded Bloom's level badge (e.g. `Apply`, `Analyse`). Colours: Grey (Remember), Blue (Understand), Dark Blue (Apply), Green (Analyse), Yellow (Evaluate), Red (Create). |
| **Learning Unit cards — LO quality badges** | Each learning outcome shows an **LO quality badge** (e.g. `Q3/4` or `Q4/4`) when a quality score is available. Hovering over the badge shows a tooltip with the score and a criteria breakdown (e.g. `LO quality: 3/4 — Condition=✓ Verb=✓ No-weak-verb=✓ Degree=✗`). The score reflects four ABCD-framework criteria: condition present, measurable verb used, weak verbs avoided, and degree phrase present. |
| **Assessment Strategy** | Recommended assessment approach |
| **Instructional Design (K&A Statements)** | *(Shown for proposals that include a `curriculum` list — WSQ types and some Non-WSQ)* Table with columns: LU, LO, Learning Outcome description, Topics, Type, K&A Statement, Assessment. The **Type** column shows numbered badges: **K1**, **K2**… (blue, Knowledge statements) followed by **A1**, **A2**… (amber, Ability statements). All Knowledge rows are rendered before all Ability rows — matching the order in which they are written to the Excel export. The **Topics** column is not populated by the AI; it defaults to empty (shown as `—`). You can fill in topics manually in edit mode using semicolon-separated text (e.g. `Data Types; Analytics Lifecycle`). |
| **Day Plan** | *(Non-WSQ only)* Interactive **Day Builder** card. Displays the structured daily schedule with learning outcomes grouped by day. An **Edit Day Plan** button opens the editor to add days, modify day titles, and edit each day’s learning outcome text, topic, assessment mode, and duration. Changes are saved in place without re-running generation. If you click **Mark as Reviewed** or **Export** while the Day Builder has unsaved edits, those edits are automatically saved before the action proceeds. If you close or reload the browser tab with unsaved edits, the browser shows a confirmation to prevent accidental data loss. |
| **Methodologies** | *(Shown when `methodologies` is present)* Table listing each row of methodological data with columns for instructional method, duration, mode of training, rationale, assessment mode, assessors, candidates, and assessment rationale. |
| **TSC Traceability Mapping** | *(Non-CUSTOM TSCs only)* A table linking each TSC to its learning outcomes with columns for LO ID, description, Bloom’s level, unit, and derived assessment mode. Only shown when the proposal includes at least one catalogue TSC. |
| **Cross-Reference Matrix** | *(Catalogue TSCs only)* A pivot table (`#cross-ref-card`) showing all Learning Outcomes x all selected TSCs. Each row is one LO; TSC columns show a tick mark where that TSC maps to the LO. Columns: LO ID, Learning Outcome, Bloom’s Level, one column per TSC, Lesson Unit / Day, Assessment. Only shown when `tsc_mappings` is non-empty. |
| **Assessment Plan** | *(Catalogue TSCs only)* A card (`#assessment-plan-card`) showing one row per LO with: LO ID, Learning Outcome, Bloom’s Level, Assessment Mode, Duration (min), Assessors, Candidates. Assessment Mode and counts are sourced from the `methodologies` list where available; defaults are used otherwise. Only shown when `tsc_mappings` is non-empty. |
| **Lesson Plan** | A card (`#lesson-plan-card`) showing the structured lesson schedule. For Non-WSQ: one row per day/LO from the `day_plan` (Day N, Duration, LO#, Learning Outcome, Topic, K/A badge, Assessment). For WSQ: one row per curriculum item (LU, Duration, LO#, LO description, Topics, K/A badge). Shown whenever `day_plan` or `curriculum` is present. |
| **Mock badge** | Shown if rule-based generation was used instead of the AI backend |

From the detail page you can:
- **Export** the proposal to the official SSG Excel template (see [Section 6](#6-export--excel-file-download)).
- **Mark as Reviewed** to move the project to `Completed` status.
- **Regenerate** to restore the same TSC selection and course type to the session and return to the Generate page, where you can adjust settings and run generation again.
- **Edit in place** — most proposal fields can be edited directly on the detail page and saved without re-running generation: course title, assessment strategy, duration, learning unit names, learning outcome statements, curriculum rows (LU, LO, Learning Outcome, Topics, K&A Statement, Assessment — and rows can be deleted), methodologies, and proposal metadata (project name, funding intent). See [Section 5.6](#56-editing-a-proposal-in-place).
- **K/A Coverage Matrix** — for projects with at least one catalogue TSC, a **K/A Coverage Matrix** button appears in the Selected TSCs card. Clicking it opens a dedicated page showing each TSC's Ability and Knowledge statements alongside the learning outcome that covers each one, with uncovered statements highlighted in red (see [Section 5.9](#59-ka-coverage-matrix)).

---

### 5.5 Marking a Project Reviewed

On the project detail page, a **Mark as Reviewed** button is shown when the project is `In Progress`. Clicking it:

- Sets the project status to **Completed**.
- Removes the **Mark as Reviewed** button (a completed project shows a green **Completed** badge instead).

> **Day Builder auto-save:** If the Day Builder has unsaved edits when you click **Mark as Reviewed**, those edits are automatically saved before the review is submitted. You do not need to manually save the day plan first.

This is a lightweight sign-off step — it signals that you have reviewed the generated content and consider it ready for submission or export. It does not lock the project or prevent further edits.

---

### 5.6 Editing a Proposal In Place

The project detail page lets you edit key fields directly without re-running generation.

**Editable fields:**

| Field | Where it appears |
|---|---|
| **Project Name** | Proposal Metadata card (via **Edit Metadata** button) |
| **Funding Intent** | Proposal Metadata card (Tier 1 / Tier 2 selector, via **Edit Metadata** button) |
| **Course Title** | Top metadata card |
| **Assessment Strategy** | Assessment section |
| **Duration (hours)** | Course metadata |
| **Learning Unit names** | Each LU card header |
| **Learning Outcome statements** | Each LO row within a unit card |
| **Day titles** | Day Plan card — Non-WSQ only (via **Edit Day Plan** button) |
| **Day LO statements, topics, assessments, and durations** | Day Plan card — Non-WSQ only (via **Edit Day Plan** button) |
| **Curriculum LU / LO / Learning Outcome / K&A Statement / Assessment** | Instructional Design card — WSQ types and some Non-WSQ |
| **Curriculum Topics** | Instructional Design card — enter topics as semicolon-separated text (e.g. `Data Types; Analytics Lifecycle`). Topics are **not** populated by the AI and default to empty — fill them in here before exporting. |
| **Curriculum Type (K or A)** | Instructional Design card — dropdown to reclassify a row between Knowledge (K) and Ability (A) |
| **Delete a curriculum row** | Instructional Design card — click the **trash icon** in the Actions column of any row to remove it. The item count badge in the card header updates immediately. If you click **Cancel** after deleting one or more rows, the page reloads to restore the original state (rather than simply resetting field values). |

Changes are saved immediately via `POST /projects/<id>/edit` (JSON) and update both `generated_structure` (used by the export service) and `edited_content` (audit trail). The page does not reload on save (except when cancelling after row deletions — see above).

> **Note:** Edited content is not re-validated against SSG rules. Ensure your edits are accurate before exporting.

---

### 5.7 Naming and Renaming Projects

When you click **Generate Proposal**, a **Project Name** field appears on the Generate page (before you run generation). If you leave it blank, the project is created with the name `Draft YYYY-MM-DD HH:MM UTC`.

> **Tip:** Give projects a descriptive name up-front (e.g. `"ICT Data Analytics — Intake 2026"`) so they are easy to identify in the list later. You can also rename a project at any time from the **Proposal Metadata** card on the project detail page: click **Edit Metadata**, update the **Project Name** field, and click **Save**.

---

### 5.8 Deleting a Project

1. Open the Projects list.
2. Click the **trash icon** next to the project you want to delete.
3. A browser confirmation dialog appears — click **OK** to confirm.

Deletion is permanent and cannot be undone. All proposal content stored in the project is removed.

> **Note:** Deleting a project does not affect your account or any other projects.

---

### 5.9 K/A Coverage Matrix

The K/A Coverage Matrix gives you a at-a-glance view of how well your generated learning outcomes cover each TSC's source Ability and Knowledge statements.

**How to open it:**

1. Open a generated project's detail page.
2. In the **Selected TSCs** card header, click the **K/A Coverage Matrix** button (grid icon).
   - This button only appears when the project has been generated *and* at least one catalogue TSC is selected.
3. The matrix page opens at `GET /projects/<id>/matrix`.

**What the page shows:**

| Element | Description |
|---|---|
| **Coverage summary banner** | A banner at the top showing how many K/A statements are covered out of the total, with a progress bar. If all statements are covered, the banner is green. If some are missing, it is amber with a count of gaps. |
| **Per-TSC tables** | One collapsible card per resolved TSC, each with a coverage badge (`x/y covered`) in the header. |
| **Statement rows** | Each row shows: the statement type (**A** amber badge = Ability, **K** blue badge = Knowledge), the verbatim source statement, and (if covered) the matching LO ID, the covering learning outcome description, the Learning Unit, and the Assessment Mode. Uncovered rows are highlighted in red. |
| **Back to Project / Export buttons** | Navigation back to the detail page or directly to the Export page. |

**Legacy project note:** Projects generated before K/A traceability data was introduced show an advisory banner. Coverage for these projects is estimated using keyword overlap (≥60% token match) rather than exact statement matching. Regenerating the proposal replaces the estimate with exact coverage data.

**Coverage gaps:** If any statements appear as uncovered (red rows), consider revising your learning outcomes to explicitly address those Ability/Knowledge statements before exporting.

---

### 5.10 Editing the Cross-Reference Matrix (CRM)

The **Cross-Reference Matrix** card (`#cross-ref-card`) on the project detail page is directly editable for projects that include at least one catalogue TSC.

#### How to enter edit mode

1. Open the project detail page and scroll to the **Cross-Reference Matrix** card.
2. Click the **Edit Matrix** button in the card header. The card switches to edit mode (highlighted row backgrounds indicate changed rows).
3. Each LO row exposes editable controls:
   - **Learning Outcome statement** — freeform textarea (max 1,000 characters).
   - **Bloom's Level** — dropdown restricted to the six Bloom's levels.
   - **Assessment** — dropdown restricted to valid assessment vocabulary (WSQ or Non-WSQ depending on course type, max 100 characters).
   - **TSC Code** — radio buttons to re-assign the LO to one of the project's existing mapped TSC columns.
4. Edit one or more rows. Changed rows are highlighted in amber.
5. Click **Save** to submit.

#### What happens on save

The edited fields are sent to `POST /projects/<id>/crm/edit` as a JSON payload. The server:
- Applies each edit to the matching outcome in `learning_units` (matched by `lo_id`).
- Surgically refreshes the corresponding rows in `curriculum` and `day_plan` (description and assessment fields) without disturbing unrelated edits to those sections.
- Rebuilds `tsc_mappings` so the Cross-Reference Matrix, Supplementary Package, and detail-page badges all stay consistent.

Changes are saved to both `generated_structure` (used at export) and `edited_content` (audit trail). The page reloads after a successful save to re-render derived sections (Supplementary Package, detail-page badges, etc.).

#### Audit trail

Every save is logged to the project's `edited_content` record. To retrieve the edit history programmatically, call `GET /projects/<id>/crm/history` (returns JSON; supports an optional `?limit=N` query parameter). The response lists all CRM edits with timestamps, the field changed, old value, and new value. There is no dedicated audit page in the UI.

#### CRM editing vs. in-place editing (§5.6)

| Method | Best for |
|---|---|
| **In-place editing** (§5.6) | Editing course title, learning outcome statements in unit cards, assessment strategy, metadata, curriculum rows, Day Builder |
| **CRM editing** (§5.10) | Editing LO statement, Bloom's level, assessment, or TSC assignment directly in the Cross-Reference Matrix to keep traceability consistent |

Both methods update the same underlying data; CRM editing additionally rebuilds `tsc_mappings` after each save.

---

## 6. Export — Excel File Download

### 6.1 What Gets Exported

The Export feature populates the official **SkillsFuture SSG Course Proposal Excel template** (`data/course_proposal_form_active.xlsx`, the 01 May 2026 revision) with course data and streams the completed file to the browser for download.

Five sheets are written from the original SSG template, plus one CDW-appended sheet:

| Sheet | Content written |
|---|---|
| `1 - Course Particulars` | Course title, course type, about text, "What You'll Learn", TSC/skill codes; RTP name (C2), skill count (C8), CCS flag (C9) auto-populated |
| `2 - Background` | Course background/rationale, target audience, prerequisites, entry requirements, funding intent |
| `3 - Instructional Design` | **WSQ types:** LU#, LU name, LO#, LO description, topic, K&A statement, mode of assessment; total duration in B4; module list in G4–G11 (Full Qualification only). **Non-WSQ types:** Day number, duration, LO#, LO description, topic, K&A statement (Column G — Knowledge or Ability, derived from Bloom’s level), mode of assessment (day-based layout); total duration in B4. |
| `3 - Methodologies` | LU#, instructional method, duration, mode of training, assessment details; rationale text auto-generated from LU name and assessment type when not supplied |
| `4 - Declarations` | "We agree." written to column E rows 6, 10, 11, 12, 13, 15 (all courses), and row 16 (CCS courses only). Declaration text in column C is preserved from the template. Signature fields remain empty for manual completion. |
| **`CDW Route Evidence`** | *(CDW-added sheet)* Route recommendation evidence: recommended route, confidence level, criteria met/not met, CASL coverage counts, route-specific evidence, and any warnings. Provides an audit trail of the route recommendation logic. |

> **Export dispatch:** The format written to Sheet `3 - Instructional Design` is determined automatically from the `course_type` field in the proposal. WSQ types use the LU/LO grid; Non-WSQ CASL and CEB-endorsed use the day-plan layout. No manual selection is needed.

All formula cells in the template are preserved untouched. Only blank input cells are written.

---

### 6.2 Triggering a Download

#### GET /export/

Navigating to `http://localhost:5000/export/` shows your export-ready projects (status `generated` or `completed`). Select a project and click **Export to Excel** to open the project's export detail page.

#### GET /export/\<project_id\>

Shows a detail card for the selected project, including its name, course type, status, and last-updated date. For CEB-endorsed courses a warning card is shown if endorsement evidence has not been attached.

Click the **Download Excel** button to trigger the download.

> **Day Builder auto-save:** If the Day Builder has unsaved edits on the project detail page, clicking **Export** saves those changes before opening the export page. By the time you click **Download Excel**, the day plan should already be saved, and the downloaded file will include those latest changes.

#### POST /export/\<project_id\>/download

Validates and streams the completed Excel file. Two gates run before generation:

| Gate | Condition | Outcome |
|---|---|---|
| **CEB endorsement gate** | `course_type == "Non-WSQ CEB-endorsed"` and `endorsement_evidence` is missing or incomplete (`type` / `issuer` empty) | Returns to the export page with a warning flash message — download is blocked |
| **Tier 2 CASL threshold gate** | `funding_intent.tier == "Tier 2"` and fewer than 50% of `unique_skills` are CASL-tagged | Returns to the export page with a warning flash message — download is blocked |
| **WSQ traceability gate** | Course type is a WSQ type and `tsc_mappings` fails validation (e.g. a TSC has no mapped learning outcomes) | Returns to the export page with a warning flash message listing every specific issue — download is blocked. Non-WSQ projects are **not** subject to this gate. |

If both gates pass, `generate_excel()` is called with real project data and the resulting `.xlsx` is streamed to the browser named `<project_name>.xlsx`. The temporary file is deleted from the server immediately after the response is sent.

---

### 6.3 Excel Template Sheet Layout

#### Sheet: `1 - Course Particulars`

| Cell | Field |
|---|---|
| C2 | Registered Training Provider (RTP) name — taken from the `rtp_name` field if supplied; blank otherwise |
| C3 | Course Title |
| C4 | Course Type (set from Step 1 selection; default: `Non-WSQ CASL`) |
| C6 | About This Course |
| C7 | What You'll Learn |
| C8 | Number of Skills in Course (auto-computed: WSQ = TSC count; Non-WSQ = unique skill count) |
| C9 | Contains CCS? — `"Yes"` if any selected TSC is a Core Competency Specification entry; `"No"` otherwise |
| C10–C79 | TSC/Skill codes and titles (one per row, up to 70 entries) |

#### Sheet: `2 - Background`

| Cell | Field |
|---|---|
| C3 | Course Background / Rationale |
| C5 | Target Audience |
| C7 | Pre-requisite Knowledge |
| C9 | Entry Requirements |
| C11 | Funding Intent |

> **Note:** The cells in this sheet are inside merged ranges spanning columns B–H. The export service writes to them automatically via a MergedCell-safe path.

#### Sheet: `3 - Instructional Design` (data rows start at row 15)

**Cells written outside the data grid:**

| Cell | Field | When written |
|---|---|---|
| B4 | Total course duration (minutes, auto-computed) | All course types |
| G4–G11 | Module list (e.g. `M1: LU Title (TSC-001)`) | WSQ Full Qualification only; cells remain empty for Singular and Integrated |

The column layout differs by course type:

**WSQ types** (Singular, Integrated, Full Qualification) — LU/LO grid:

| Column | Field |
|---|---|
| B | LU# (e.g. `LU1`) |
| C | Learning Unit name |
| D | LO# (e.g. `LO1`) |
| E | Learning Outcome description |
| F | Topic |
| G | K&A Statement — all Knowledge (K) rows written first (in LO order), followed by all Ability (A) rows (in LO order). A single source LO contributes one K row if it has a Knowledge statement and one A row if it has an Ability statement. |
| H | Mode of Assessment |

**Non-WSQ types** (CASL, CEB-endorsed) — Day-plan layout:

| Column | Field |
|---|---|
| B | Day label (e.g. `Day 1`, `Day 2`) |
| C | Duration (minutes) |
| D | LO# (e.g. `LO1`) |
| E | Learning Outcome description |
| F | Topic |
| G | Applicable K&A Statement (Knowledge statement if Bloom's level is *Remember* or *Understand*; Ability statement otherwise; blank when not available) |
| H | Mode of Assessment (blank if no assessment on that day) |

#### Sheet: `3 - Methodologies` (data rows start at row 7)

| Column | Field |
|---|---|
| B | LU# (WSQ courses and Non-WSQ courses without a `day_plan`) or **integer day number** (Non-WSQ courses with a `day_plan`) |
| C | Instructional Method |
| D | Instructional Duration (minutes) |
| E | Mode of Training |
| H | Rationale for instructional method |
| J | LO/LU assessment reference |
| K | Mode of Assessment |
| L | Assessment Duration (minutes) |
| M | Number of Assessors |
| N | Number of Candidates |
| O | Assessment Rationale |

> **Rationale auto-generation:** When `rationale` or `assessment_rationale` text is not provided in the proposal data, CDW auto-generates it from the LU name and assessment type (e.g. *"Lecturing is used to deliver foundational knowledge for \<LU name\>, providing structured content coverage of the learning outcomes."* and *"\<Assessment mode\> is selected to evaluate learner competence in \<LO description or LU name\>, ensuring alignment with the stated learning outcomes."*). Explicitly supplied rationale text is always written as-is.

**Valid Assessment Modes** (must match exactly for SSG validation):
- `Written Exam`
- `Practical Exam`
- `Project`
- `Demonstration`
- `Role Play`
- `Online Test`
- `Assignments`

**Valid Training Modes:**
- `Classroom Facilitated Training`
- `Synchronous E-learning`
- `Asynchronous E-learning`
- `Work-based / Workplace learning`
- `On-the-Job Training`

Values outside these lists will still be written but a warning is logged.

#### Sheet: `4 - Declarations`

The SSG Course Proposal Form requires RTPs to select **"We agree."** in column E for each applicable declaration item. CDW writes this value automatically; the declaration statement text in column C is preserved from the template and is never overwritten.

| Cell | Declaration | When written |
|---|---|---|
| E6 | Facilities & resources (classroom/workplace) | All courses |
| E10 | Synchronous e-learning criteria | All courses |
| E11 | Asynchronous e-learning criteria | All courses |
| E12 | LMS admin rights to SSG | All courses |
| E13 | E-assessment SOP for assessment integrity | All courses |
| E15 | SOPs available upon SSG request | All courses |
| E16 | CCS CFP deliverables commitment | CCS courses only (when C9 = "Yes") |

> **Note:** Signature fields remain empty for manual completion by the course developer.

---

### 6.4 Supplementary Package Download

For projects that include at least one catalogue TSC, a **Download Supplementary Package** button appears on the export detail page (`GET /export/<project_id>`) alongside the standard **Download Excel** button. Projects with no TSC mappings show an informational note in place of this button.

#### POST /export/\<project_id\>/supplementary

Triggers generation of a separate supplementary `.xlsx` file (named `<project_name>_supplementary.xlsx`) with three additional sheets not present in the main SSG template:

| Sheet | Content |
|---|---|
| **Cross-Reference Matrix** | A pivot table showing every Learning Outcome (rows) against every selected TSC (columns). A tick mark is placed in each cell where the TSC maps to that LO. Columns also include LO ID, Learning Outcome text, Bloom's Level, Lesson Unit / Day, and Assessment Mode. |
| **Assessment Plan** | One row per Learning Outcome showing: LO ID, Learning Outcome, Bloom's Level, Assessment Mode, Duration (min), Assessors, and Candidates. Assessment mode and counts are drawn from the `methodologies` data where available. |
| **Lesson Plan** | For Non-WSQ projects: one row per Day/LO entry from the `day_plan` (Day N, Duration, LO#, Learning Outcome description, Topic, K/A type, Assessment). For WSQ projects: one row per curriculum item (LU, Duration, LO#, LO description, Topics, K/A type). |

This file is independent of the main SSG template download. Both files can be downloaded from the same export detail page without re-running generation.


## 7. Navigation & UI Conventions

The application uses **Bootstrap 5** for layout and styling. All pages share a common navigation bar at the top.

**Navigation bar (authenticated users):**

| Item | Destination |
|---|---|
| **CDW** (brand) | Home page (`/`) |
| **Home** | Home page (`/`) |
| **TSC** | TSC catalogue with selectable entries (`/tsc/`) |
| **Generate** | Generate form — review selected TSCs and create a course proposal (`/generate/`) |
| **Projects** | Saved project list — view, resume, edit, and delete your drafts (`/projects/`) |
| **Export** | Export page (`/export/`) |
| **Admin** *(admin users only)* | Admin panel — manage user accounts and view system statistics (`/admin/`). Only visible when `current_user.is_admin` is true. |
| `<username>` | Displays the current user's username (not a link) |
| **Logout** | Logs out and redirects to login page |

**Flash messages** appear below the navigation bar and auto-dismiss after 5 seconds. They use Bootstrap alert colours:
- **Green (success)** — action completed successfully.
- **Blue (info)** — informational message (e.g. logged out).
- **Red (danger)** — error or invalid input.
- **Yellow (warning)** — redirected to login because authentication was required.

**Responsive layout:** The navigation bar collapses to a hamburger menu on small screens. All pages are usable on mobile viewport widths.

---

## 8. Administrator Reference

### 8.1 Creating User Accounts

Self-registration is disabled. Create users via the Flask shell.

**Start the shell:**

```powershell
.\Scripts\Activate.ps1
python -c "
from app import create_app, db
from app.models import User

app = create_app()
with app.app_context():
    db.create_all()
    u = User(username='newuser', email='newuser@example.com')
    u.set_password('StrongPassword123!')
    db.session.add(u)
    db.session.commit()
    print('User created:', u.username)
"
```

Replace `newuser`, `newuser@example.com`, and `StrongPassword123!` with the desired credentials.

**Rules:**
- `username` must be unique (max 64 characters).
- `email` must be unique (max 120 characters).
- Passwords are stored as bcrypt hashes — never in plaintext.

---

### 8.2 Disabling a User Account

To prevent a user from logging in without deleting their data:

```python
with app.app_context():
    u = User.query.filter_by(username='targetuser').first()
    u.is_active = False
    db.session.commit()
    print('Account disabled.')
```

A disabled account fails authentication at login (the `is_active` flag is checked before the password hash).

To re-enable: set `is_active = True` and commit.

---

### 8.3 Deleting a User Account

```python
with app.app_context():
    u = User.query.filter_by(username='targetuser').first()
    db.session.delete(u)
    db.session.commit()
    print('User and all their projects deleted.')
```

> **Warning:** Deleting a user permanently deletes all their saved Project records (cascade delete). This cannot be undone.

---

### 8.4 Environment Setup

**1. Activate virtual environment:**

```powershell
# Windows
.\Scripts\Activate.ps1

# Verify
python -c "import sys; print(sys.executable)"
# Should print: ...\cdw\Scripts\python.exe
```

**2. Install dependencies:**

```powershell
pip install -r requirements.txt
```

**3. Configure environment variables** (create a `.env` file at the project root):

```
SECRET_KEY=your-long-random-secret-here
DATABASE_URL=sqlite:///instance/cdw.db
```

| Variable | Purpose | Default |
|---|---|---|
| `SECRET_KEY` | Flask session signing key | `dev-secret-key-change-before-production` |
| `DATABASE_URL` | SQLAlchemy database URI | `sqlite:///instance/cdw.db` |
| `OPENAI_API_KEY` | OpenAI API key for AI-assisted generation | *(absent — rule-based fallback active)* |

> **Security:** Change `SECRET_KEY` before any deployment. The default value must never be used in production.

**4. Start the development server:**

```powershell
python run.py
```

The server starts on `http://localhost:5000` with debug mode enabled.

**Data file requirement:**  
The TSC catalogue is loaded at startup from:

```
data/jobsandskills-skillsfuture-skills-framework-dataset.xlsx
```

Sheet: `TSC_CCS_K&A`

If this file is missing, the application starts but all TSC routes return empty results. The Excel export template must be present at:

```
data/course_proposal_form_22dec2025.xlsx
```

---

## 9. API Reference

All endpoints require an active session (login). Unauthenticated requests to protected routes are redirected to `/auth/login`.

### 9.1 Authentication Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/auth/login` | Render the login form |
| `POST` | `/auth/login` | Process login credentials |
| `GET` | `/auth/logout` | Log out and redirect to login page |

**POST /auth/login — form fields:**

| Field | Required | Description |
|---|---|---|
| `username` | Yes | The user's username |
| `password` | Yes | The user's password |

**POST /auth/login — responses:**

| Outcome | Result |
|---|---|
| Valid credentials, active account | Redirect to home page (or `?next=` target) |
| Missing fields | Re-render login form with error flash |
| Invalid credentials or inactive account | Re-render login form with vague error flash |

---

### 9.2 TSC Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/` | Home page |
| `GET` | `/tsc/` | TSC catalogue list; accepts `?q=<query>` for search |
| `GET` | `/tsc/selected` | Returns `{"selected": [codes], "count": N}` — current session selection |
| `POST` | `/tsc/select` | Add, remove, or clear TSC codes in the session selection |
| `POST` | `/tsc/course-type` | Set the course type for the session; redirects to `GET /tsc/` |
| `GET` | `/tsc/job-roles` | Returns job roles as JSON; accepts `?q=<query>` to filter by title/sector. Body: `{"roles": [{"title", "sector", "sub_sector", "tsc_count"}, ...]}` |
| `GET` | `/tsc/job-roles/tscs` | Returns TSC codes for a job role. Required param: `?title=<role title>`. Body: `{"title", "tsc_codes": [...], "count": N}`. Returns 400 if `title` is missing or unknown. |
| `POST` | `/tsc/custom` | Add, remove, or clear custom competencies in the session (Non-WSQ only) |
| `GET` | `/tsc/<tsc_code>` | TSC detail page; returns 404 if code not found |

**POST /tsc/select — JSON body:**

| Field | Required | Values |
|---|---|---|
| `action` | Yes | `"add"` / `"remove"` / `"clear"` |
| `code` | Required for `add`/`remove` | TSC code string |

**POST /tsc/select — responses:**

| Status | Cause |
|---|---|
| `200` | Action applied successfully. Body: `{"selected": [...], "count": N}` |
| `400` | Missing action, unknown action, code not found in catalogue, or selection cap (20) exceeded |

**POST /tsc/custom — JSON body:**

| Field | Required | Values |
|---|---|---|
| `action` | Yes | `"add"` / `"remove"` / `"clear"` |
| `title` | Required for `add` | Non-empty string; max 200 characters |
| `description` | No | Optional string |
| `proficiency_level` | No | Optional string (e.g. `"Level 3"`) |
| `index` | Required for `remove` | Zero-based integer index of the entry to remove |

**POST /tsc/custom — responses:**

| Status | Cause |
|---|---|
| `200` | Action applied. Body: `{"custom_competencies": [...], "count": N}` |
| `400` | Missing or invalid action, missing title for `add`, cap of 10 exceeded, or invalid index for `remove` |
| `302` | Unauthenticated — redirected to login |

> **Note:** Custom competencies are only used for Non-WSQ course types. WSQ proposals ignore any custom competencies stored in the session.

**POST /tsc/course-type — form fields:**

| Field | Required | Valid values |
|---|---|---|
| `course_type` | Yes | `"Non-WSQ CASL"` \| `"Non-WSQ CEB-endorsed"` \| `"WSQ Singular"` \| `"WSQ Integrated"` \| `"WSQ Full Qualification"` |

Legacy values `"Non-WSQ Course"` and `"WSQ Course"` are also accepted for backward compatibility. Unrecognised values are silently replaced with `"Non-WSQ CASL"` (the default). Response is always `302` redirect to `GET /tsc/`.

**Query parameters for GET /tsc/:**

| Parameter | Description |
|---|---|
| `q` | Optional. Free-text search string. Searched across code, title, sector, category. |

---

### 9.3 Generate Endpoint

| Method | Path | Description |
|---|---|---|
| `GET` | `/generate/` | Renders the generate form. Reads selected TSC codes from the session and displays a review table and project name field. |
| `POST` | `/generate/` | Runs the generation pipeline, saves a Project record, and redirects to `/projects/<id>`. |
| `GET` | `/generate/creative` | Renders the Creative Mode form. Sets `workflow_mode = "creative"` in the session. |
| `POST` | `/generate/creative` | Processes the Creative Mode form. Matches learning outcomes to TSC codes, stores them and the seed outcomes in the session, and redirects to `GET /generate/`. |
| `POST` | `/generate/suggest-tscs` | JSON API. Body: `{"learning_outcomes": ["...", ...]}`. Returns `{"suggestions": [{"code", "title", "sector", "category", "score", "matched_keywords"}, ...], "count": N}`. Scores are floats 0–1 (higher = more relevant); results are sorted by score descending. |

**POST /generate/ — form fields:**

| Field | Required | Rules |
|---|---|---|
| `project_name` | No | Max 256 characters. HTML-escaped. Defaults to `Draft YYYY-MM-DD HH:MM UTC`. |

> **Important:** `tsc_codes` and `course_type` are **not** read from the form body — they come exclusively from the server-side session (`session["selected_tscs"]` and `session["course_type"]`). Use the TSC Browser UI (`POST /tsc/select` and `POST /tsc/course-type`) to populate the session before calling this endpoint. When arriving via Creative Mode (`POST /generate/creative`), `session["workflow_mode"]` is `"creative"` and `session["seed_learning_outcomes"]` contains the LOs entered on the Creative Mode form; both are written to the saved Project record.

**POST /generate/ — responses:**

| Outcome | HTTP Status | Content |
|---|---|---|
| Success | `302` | Redirect to `GET /projects/<id>` |
| No TSCs or custom competencies in session | `400` | `generate.html` with error message |
| All codes unknown | `404` | `generate.html` with error message |
| Content failed validation | `422` | `generate.html` with error message |
| Generation exception | `500` | `generate.html` with error message |

---

### 9.4 Projects Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/projects/` | List all saved projects for the current user, newest first. |
| `GET` | `/projects/<id>` | View a project at its current workflow step. Resumes draft projects automatically. |
| `POST` | `/projects/<id>/review` | Mark a generated project as completed. |
| `POST` | `/projects/<id>/delete` | Delete a project. |
| `POST` | `/projects/<id>/regenerate` | Restore TSC codes and course type into session; redirect to `/generate/`. |
| `POST` | `/projects/<id>/edit` | Save in-place edits to a generated proposal. Accepts a JSON body. |
| `GET` | `/projects/<id>/matrix` | Display the K/A coverage matrix for a generated project. |

**Ownership:** All `/projects/` routes enforce ownership — attempting to access or modify another user's project returns `403`.

**GET /projects/\<id\> — resume logic:**

| `current_step` value | Behaviour |
|---|---|
| `tsc_selected` | Restores TSC codes into session; redirects to `GET /generate/` |
| `generated` | Renders project detail page (Step 3 — Review active) |
| `completed` | Renders project detail page (all steps done) |

**POST /projects/\<id\>/review — responses:**

| Outcome | HTTP Status | Content |
|---|---|---|
| Success | `302` | Redirect to `GET /projects/<id>` |
| Project not in `generated` step | `400` | — |
| Not owner | `403` | — |
| Not found | `404` | — |

**POST /projects/\<id\>/delete — responses:**

| Outcome | HTTP Status | Content |
|---|---|---|
| Success | `302` | Redirect to `GET /projects/` |
| Not owner | `403` | — |
| Not found | `404` | — |

**POST /projects/\<id\>/regenerate — responses:**

| Outcome | HTTP Status | Content |
|---|---|---|
| Success | `302` | Redirect to `GET /generate/` (TSC codes + course_type restored in session) |
| Not owner | `403` | — |
| Not found | `404` | — |

**POST /projects/\<id\>/edit — request and responses:**

Accepts `Content-Type: application/json`. Supported fields (all optional):

```json
{
  "course_title": "Updated title",
  "assessment_strategy": "Project + Written Exam",
  "duration_hours": 16,
  "learning_units": [
    {
      "unit_number": 1,
      "unit_title": "Updated unit name",
      "learning_outcomes": [
        {
          "statement": "Updated LO statement",
          "bloom_level": "Analyse",
          "tsc_code": "TSC-001",
          "proficiency_level": "4"
        }
      ]
    }
  ],
  "day_plan": [
    {
      "day": 1,
      "title": "Introduction and Fundamentals",
      "learning_outcomes": [
        {
          "lo_number": "LO1",
          "lo_text": "Updated LO statement",
          "topic": "Course overview",
          "assessment": "Written Assessment",
          "duration_minutes": 120
        }
      ]
    }
  ]
}
```

> **`day_plan` field (Non-WSQ only):** The Day Builder saves day plan data in the nested format shown above — a list of day objects each containing `day` (integer), `title` (string, max 200 chars), and `learning_outcomes` (list). Each learning outcome object may include `lo_number` (max 20 chars), `lo_text` (max 500 chars), `topic` (max 200 chars), `assessment` (max 100 chars), and `duration_minutes` (integer, 0–1440). Days with `day` < 1 are silently filtered out.

| Outcome | HTTP Status | Content |
|---|---|---|
| Success | `200` | `{"status": "ok"}` |
| Invalid / missing JSON | `400` | `{"status": "error", "message": "..."}` |
| Project not in `generated` or `completed` step | `400` | — |
| Not owner | `403` | — |
| Not found | `404` | — |

**GET /projects/\<id\>/matrix — responses:**

| Outcome | HTTP Status | Content |
|---|---|---|
| Success | `200` | `matrix.html` showing per-TSC K/A statement coverage |
| Project not yet generated (`tsc_selected` step) | `302` | Redirect to `GET /projects/<id>` with an info flash message |
| Not owner | `403` | — |
| Not found | `404` | — |

---

### 9.5 Export Endpoint

| Method | Path | Description |
|---|---|---|
| `GET` | `/export/` | List export-ready projects (status `generated` or `completed`) for the current user |
| `GET` | `/export/<project_id>` | Show export detail page for a specific project |
| `POST` | `/export/<project_id>/download` | Validate and stream the completed Excel file as a download |
| `POST` | `/export/<project_id>/supplementary` | Generate and stream a supplementary `.xlsx` file with Cross-Reference Matrix, Assessment Plan, and Lesson Plan sheets; requires at least one catalogue TSC |

**generate_excel() — course_data schema** (used by the service layer):

```json
{
  "course_title": "string",
  "about": "string",
  "learning_points": "string",
  "course_type": "string (one of: Non-WSQ CASL, Non-WSQ CEB-endorsed, WSQ Singular, WSQ Integrated, WSQ Full Qualification)",
  "background": "string (Course background/rationale — written to Sheet 2 → C3)",
  "target_audience": "string (written to Sheet 2 → C5)",
  "prerequisites": "string (written to Sheet 2 → C7)",
  "entry_requirements": "string (written to Sheet 2 → C9)",
  "funding_intent": "string (e.g. 'Tier 2' — written to Sheet 2 → C11)",
  "tsc": [
    { "code": "string", "title": "string" }
  ],
  "curriculum": [
    {
      "lu": "LU1",
      "lo": "LO1",
      "lo_desc": "string (optional)",
      "topics": ["string"],
      "k": "Knowledge statement",
      "a": "Ability statement",
      "assessment": "Written Exam"
    }
  ],
  "day_plan": [
    {
      "day": 1,
      "title": "Introduction and Fundamentals",
      "learning_outcomes": [
        {
          "lo_number": "LO1",
          "lo_text": "string",
          "topic": "string",
          "assessment": "Written Assessment",
          "duration_minutes": 120
        }
      ]
    }
  ],
  "methodologies": [
    {
      "lu": "LU1",
      "lo": "LO1",
      "instructional_method": "Lecturing",
      "duration": 60,
      "mode_of_training": "Classroom Facilitated Training",
      "rationale": "string",
      "assessment_lu_lo": "LO1",
      "assessment_mode": "Written Exam",
      "assessment_duration": 30,
      "assessors": 1,
      "candidates": 20,
      "assessment_rationale": "string"
    }
  ]
}
```

- For **WSQ types**, the `curriculum` list populates Sheet `3 - Instructional Design` with LU/LO rows. `day_plan` is ignored.
- For **Non-WSQ types**, the `day_plan` list populates Sheet `3 - Instructional Design` with day-numbered rows. If `day_plan` is absent, `curriculum` is used as a fallback.
- If `methodologies` is omitted, methodology rows are auto-derived:
  - **Non-WSQ courses with a `day_plan`:** one row per unique day number, using the integer day number as the `lu` value (required so the Summary tab SUMIF formula can match durations by day). Assessment columns (J–O) are only populated for days that have an assessment; instruction-only days leave those columns blank.
  - **All other courses (WSQ, or Non-WSQ without a `day_plan`):** one row per unique LU from `curriculum`, using `Lecturing` and `Classroom Facilitated Training` as defaults.

---

## 10. Data Sources

| File | Purpose |
|---|---|
| `data/jobsandskills-skillsfuture-skills-framework-dataset.xlsx` | SkillsFuture TSC/CCS catalogue (sheet: `TSC_CCS_K&A`) |
| `data/jobsandskills-skillsfuture-unique-skills-list.xlsx` | Unique Skills list (sheet: `Unique Skills List`) — used to derive CASL coverage for Non-WSQ CASL proposals |
| `data/jobsandskills-skillsfuture-tsc-to-unique-skills-mapping.xlsx` | TSC-to-Unique Skills mapping (sheet: `TSC to Unique Skill Mapping`) — maps TSC codes to their Unique Skill names |
| `data/course_proposal_form_22dec2025.xlsx` | Official SSG Course Proposal template |

**TSC/CCS catalogue column mapping:**

| Excel Column | Internal field |
|---|---|
| `TSC_CCS Type` | Row filter — `"tsc"` rows load as TSCs; `"ccs"` rows load as CCS entries |
| `TSC_CCS Code` | `code` (primary key / group key) |
| `Sector` | `sector` |
| `TSC_CCS Category` | `category` |
| `TSC_CCS Title` | `title` |
| `TSC_CCS Description` | `description` |
| `Proficiency Level` | `proficiency_levels` (list per TSC/CCS) |
| `Knowledge / Ability Items` | Statement text |
| `Knowledge / Ability Classification` | `"ability"` goes to `ability_statements`; everything else to `knowledge_statements` |

**Unique Skills list column mapping:**

| Excel Column | Internal field |
|---|---|
| `parent_skill_title` | `unique_skill_name` (primary key) |
| `skill_type` | `category` |
| `CASL Skills` | `is_casl` (True/False) |
| `Emerging Skills` | `is_emerging` (True/False) |

The catalogue is loaded into memory once at application startup and cached for the lifetime of the process. No live database queries are made for TSC browsing. Restarting the server reloads the data from the file.

---

## 11. Security Notes

| Area | Implementation |
|---|---|
| **Passwords** | Stored as bcrypt hashes via Werkzeug — never as plaintext |
| **Sessions** | Managed by Flask-Login using a signed session cookie; `SECRET_KEY` must be kept secret |
| **XSS prevention** | All user-supplied text is HTML-escaped via `validators.sanitize_text()` before database storage; Jinja2 auto-escapes template variables |
| **SQL injection** | All database queries use SQLAlchemy's parameterised ORM — no raw string concatenation |
| **Open redirect** | The `?next=` login redirect honours only relative URLs; absolute URLs are ignored |
| **File paths** | Export filenames use `uuid.uuid4().hex` to prevent collisions and path traversal |
| **CSRF** | Flask-WTF `CSRFProtect` is active on all POST/PUT/DELETE routes. POST forms include `csrf_token()` hidden fields and a `<meta name="csrf-token">` tag is available for JavaScript requests. |
| **Rate limiting** | Flask-Limiter enforces a limit of 10 POST requests per minute per IP address on `POST /auth/login`. Exceeding this limit returns HTTP 429. |
| **Security headers** | Every response includes `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, and a `Content-Security-Policy` restricting scripts and styles to the application origin and the Bootstrap CDN. |
| **Session timeout** | Sessions expire after 8 hours of inactivity (`PERMANENT_SESSION_LIFETIME`). |
| **Error pages** | Custom 403, 404, and 500 error pages are registered — Flask's default debug pages (which can leak stack traces) are never shown to users. |
| **API key** | `OPENAI_API_KEY` is read from environment variables only — never hard-coded. The `.env` file containing it must not be committed to source control. |

---

## 12. Troubleshooting

### "Invalid username or password" at login
- Verify the exact username (case-sensitive).
- Ask your administrator to reset the password or confirm the account is active.

### Generate page shows an error instead of results
- Confirm at least one TSC is selected (visit the TSC Browser and check the Selection Panel).
- If the error mentions “none of the selected TSC codes were found”, the codes in your session are stale. Return to the catalogue, clear the selection, and re-select.
- If the error mentions “Content generation failed”, this is a server-side error — contact your administrator.

### Generated proposal shows a "Rule-based output" badge
- This means rule-based generation was used instead of the AI backend. The proposal is fully valid and can be exported.
- If you expected AI generation: confirm your administrator has set the `OPENAI_API_KEY` environment variable and restarted the server.

### Non-WSQ CASL proposal shows no CASL coverage advisory
- The `_casl_coverage` field is only added when `unique_skills` is non-empty.
- If `unique_skills` is an empty list, the Unique Skills data files may not be present on the server. Contact your administrator to check that `data/jobsandskills-skillsfuture-unique-skills-list.xlsx` and `data/jobsandskills-skillsfuture-tsc-to-unique-skills-mapping.xlsx` exist and that the server has been restarted since they were added.
- If the files are present but the selected TSC codes have no mapped Unique Skills, `unique_skills` will also be empty. This is expected for some TSC codes.

### TSC catalogue shows no entries
- Confirm `data/jobsandskills-skillsfuture-skills-framework-dataset.xlsx` exists at the project root.
- Check the server startup logs for errors containing `TSC Excel file not found`.
- Verify the Excel file contains a sheet named `TSC_CCS_K&A`.

### Excel export downloads an empty file
- Confirm `data/course_proposal_form_active.xlsx` (the 01 May 2026 template) exists. The legacy `course_proposal_form_22dec2025.xlsx` is no longer used for new exports.
- Ensure the project has generated content (status must be `generated` or `completed`).
- Check the server logs for `safe_cell_write` warnings or `openpyxl` errors.

### Application starts but pages redirect to login repeatedly
- The `SECRET_KEY` may have changed between sessions, invalidating existing session cookies. Clear browser cookies for the site and log in again.

### "ModuleNotFoundError" when starting the server
- The virtual environment may not be active. Run `.\Scripts\Activate.ps1`, then `pip install -r requirements.txt`.
- Do **not** create a new virtual environment if `Scripts/`, `Lib/`, and `pyvenv.cfg` already exist at the project root.
