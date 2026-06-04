# CDW — Hands-On Workshop Guide

**Application:** Course Design Workbench (CDW)  
**Workshop Duration:** Approximately 2 hours 10 minutes  
**Date Prepared:** April 20, 2026
**Last Revised:** June 4, 2026  
**Facilitator:** Evan Low  
**Participants:** Mr KL Sim, Ms Jessline Yap  
**Purpose:** Provide professional course designers and instructors with a hands-on walkthrough of CDW's end-to-end capabilities, followed by feedback collection on requirements and enhancements.

---

## Table of Contents

1. [Workshop Overview](#1-workshop-overview)
2. [Pre-Workshop Setup Checklist](#2-pre-workshop-setup-checklist)
3. [Walkthrough 1 — Login & Home Page Orientation (10 min)](#3-walkthrough-1--login--home-page-orientation-10-min)
4. [Walkthrough 2 — Compliance Mode: Non-WSQ CASL Course (30 min)](#4-walkthrough-2--compliance-mode-non-wsq-casl-course-30-min)
5. [Walkthrough 3 — Creative Mode: Learning Outcome–Led Design (20 min)](#5-walkthrough-3--creative-mode-learning-outcome-led-design-20-min)
6. [Walkthrough 4 — WSQ Course Design (15 min)](#6-walkthrough-4--wsq-course-design-15-min)
7. [Walkthrough 5 — Project Management & Day Builder (15 min)](#7-walkthrough-5--project-management--day-builder-15-min)
8. [Walkthrough 6 — Export to SSG Excel Template (10 min)](#8-walkthrough-6--export-to-ssg-excel-template-10-min)
9. [Walkthrough 7 — Admin Panel (10 min)](#9-walkthrough-7--admin-panel-10-min)
10. [Open Exploration & Feedback Session (10 min)](#10-open-exploration--feedback-session-10-min)
11. [Feature Summary Reference](#11-feature-summary-reference)
12. [Feedback Form](#12-feedback-form)

---

## 1. Workshop Overview

### Objective

By the end of this workshop, participants will have:

- Experienced both course design workflows supported by CDW (**Compliance Mode** and **Creative Mode**).
- Browsed the SkillsFuture TSC catalogue, used search, filters, and quick-select by job role.
- Generated at least three course proposals covering Non-WSQ and WSQ course types.
- Reviewed, edited, and managed saved projects including using the Day Builder and the Cross-Reference Matrix (CRM) editor.
- Exported a completed proposal to the official SSG Course Proposal Excel template and downloaded the Supplementary Package.
- Explored the Admin Panel for user management.

### Agenda

| Time | Activity | Walkthrough |
|------|----------|-------------|
| 0:00–0:10 | Login, home page orientation, and system overview | Walkthrough 1 |
| 0:10–0:40 | Compliance Mode: build a Non-WSQ CASL course end-to-end | Walkthrough 2 |
| 0:40–1:00 | Creative Mode: describe outcomes, generate a course proposal | Walkthrough 3 |
| 1:00–1:15 | WSQ course type: build a WSQ Singular or Integrated proposal | Walkthrough 4 |
| 1:15–1:35 | Project management: resume draft, edit in place, Day Builder, CRM editing | Walkthrough 5 |
| 1:35–1:45 | Export: download the SSG Excel CP Form + Supplementary Package | Walkthrough 6 |
| 1:45–1:55 | Admin Panel: user management walkthrough | Walkthrough 7 |
| 1:55–2:10 | Open exploration and structured feedback | Feedback Session |

---

## 2. Pre-Workshop Setup Checklist

Please ensure the following items are ready **before** the workshop begins:

| # | Item | Status |
|---|------|--------|
| 1 | CDW application is running and accessible (e.g. `http://localhost:5000`) | ☐ |
| 2 | Two participant accounts created (one per participant) | ☐ |
| 3 | One admin account available for the Admin Panel walkthrough | ☐ |
| 4 | TSC catalogue data file is loaded (`data/jobsandskills-skillsfuture-skills-framework-dataset.xlsx`) | ☐ |
| 5 | SSG Course Proposal Excel template is present (`data/course_proposal_form_active.xlsx`) | ☐ |
| 6 | Browser: latest Chrome, Firefox, or Edge | ☐ |
| 7 | OpenAI API key configured (recommended for AI-generated proposals; system works with rule-based fallback if unavailable) | ☐ |
| 8 | Each participant has a copy of this guide open for reference | ☐ |

### Test Accounts

| Account | Username | Password | Role |
|---------|----------|----------|------|
| Participant 1 (Mr KL Sim) | `klsim` | *(set by admin)* | Standard user |
| Participant 2 (Ms Jessline Yap) | `jessline` | *(set by admin)* | Standard user |
| Facilitator / Admin | `admin` | *(set by admin)* | Admin |

> **Tip:** Create accounts ahead of time using the Admin Panel or Flask shell. See the Admin Guide for instructions.

---

## 3. Walkthrough 1 — Login & Home Page Orientation (10 min)

### Objective
Familiarise participants with logging in, the home page layout, and the two workflow modes.

### Steps

| Step | Action | What to Observe |
|------|--------|-----------------|
| 1.1 | Open browser and navigate to the application URL (e.g. `http://localhost:5000`). | You are redirected to the **Login** page with Username and Password fields. |
| 1.2 | Enter your assigned **Username** and **Password**. Click **Sign In**. | You are taken to the **Home** page. A welcome message displays your username. |
| 1.3 | Observe the **Home** page layout. | Two large cards are displayed side by side: **Compliance Mode** (blue) and **Creative Mode** (teal). Below them is a **Quick Actions** row with shortcuts to Projects, Generate, and Export. |
| 1.4 | Look at the **navigation bar** at the top. | Links to: Home, TSC, Generate, Projects, Export. Your username and a Logout option appear on the right. |
| 1.5 | Click the **Logout** link in the navigation bar. | You are returned to the login page with a confirmation message. |
| 1.6 | Log back in. | Confirms the login/logout cycle works smoothly. |

### Key Points to Discuss
- CDW has **no self-registration** — all accounts are created by an administrator.
- The Home page serves as a launchpad for the two course design workflows.
- **Compliance Mode** = top-down (start from TSC catalogue → select competencies → generate).
- **Creative Mode** = bottom-up (start from learning outcomes → CDW suggests TSCs → generate).

---

## 4. Walkthrough 2 — Compliance Mode: Non-WSQ CASL Course (30 min)

### Objective
Build a complete Non-WSQ CASL course proposal from start to finish using the standard Compliance Mode workflow. This is the most common pathway for new course submissions.

### Scenario
> *You are designing a 2-day course on "Data Analytics for Business Professionals" targeting mid-career PMETs. The course should cover data analysis, visualisation, and interpretation skills from the Infocomm Technology sector.*

---

### Part A — TSC Catalogue Browsing & Selection (15 min)

| Step | Action | What to Observe |
|------|--------|-----------------|
| 2.1 | From the Home page, click the **Compliance Mode** card (or click **TSC** in the navigation bar). | The **TSC Browser** opens. The page has three areas: Course Type card at top, main catalogue table in the centre, and a Selection Panel on the right. |
| 2.2 | Look at the **Course Type** card at the top. | Four active course type buttons are displayed in two groups: **Non-WSQ** (one button) and WSQ (**Singular**, **Integrated**, **Full Qualification**). **Non-WSQ** is selected by default (highlighted with a checkmark). *Note:* **Non-WSQ CEB-endorsed** is a legacy type — it is no longer selectable for new projects. It appears only as a read-only indicator when an existing project has that type. |
| 2.3 | Confirm **Non-WSQ** is selected. | Notice the extra **CASL** and **Emerging** columns in the catalogue table. Two green/blue filter toggle buttons appear below the search bar. |
| 2.4 | In the **search bar**, type `data analytics` and press Enter (or click Search). | The table filters to show TSC entries matching "data analytics" in their code, title, sector, or category. A badge shows the count of matching entries. |
| 2.5 | Browse the search results. Notice the columns: checkbox, Code, Title, Sector, Category, CASL badge, Emerging badge. | Green **CASL** badges indicate TSCs that map to CASL-listed Unique Skills (important for Tier 2 funding). Blue **Emerging** badges indicate emerging skills. |
| 2.6 | Click the **CASL** filter toggle button (green). | The table now shows only TSCs that have at least one CASL-listed Unique Skill. The filter button stays highlighted. |
| 2.7 | Click the **CASL** filter button again to deactivate it. | All search results return. |
| 2.8 | Click on any TSC row (e.g. one related to Data Analytics) to view its **detail page**. | The detail page shows: Header (title, code, sector, category badges), Description, Proficiency Levels, Ability Statements (grouped by level, blue border), and Knowledge Statements (grouped by level, green border). |
| 2.9 | Click **← Back to Catalogue** to return. | Your search query is preserved. |
| 2.10 | Select **3–5 TSCs** by ticking their checkboxes. Choose a mix of CASL and non-CASL TSCs if possible. | The **Selection Panel** on the right updates: a count badge shows e.g. "3 selected", and pill badges appear for each selected TSC. The **Proceed to Generate** button becomes enabled. |
| 2.11 | Try removing a TSC by clicking the **×** on one of the pills in the Selection Panel. | The TSC is deselected and its checkbox is unticked. |
| 2.12 | Re-select the TSC and confirm your final selection has 3–5 TSCs. | Ready to proceed. |

#### Optional: Quick-Start by Job Role

| Step | Action | What to Observe |
|------|--------|-----------------|
| 2.13 | Look for the collapsible **Quick-start: Select TSCs by Job Role** card (below the Course Type card). Click to expand it. | A search field appears for finding job roles. |
| 2.14 | Type a job role title (e.g. `Data Analyst`) and select one from the results. | A summary badge shows the role name, sector, and how many TSCs it maps to. |
| 2.15 | Click **Apply Selection**. | The role's TSCs are added to your existing selection. Any duplicates are silently skipped. |
| 2.16 | Review the Selection Panel and untick any TSCs you don't want. | Clean up your selection before proceeding. |

#### Optional: Adding Custom Competencies (Non-WSQ Only)

| Step | Action | What to Observe |
|------|--------|-----------------|
| 2.17 | Scroll to the **Custom Competencies** panel on the catalogue page. | A form with Title (required), Description (optional), and Proficiency Level (optional) fields is shown. |
| 2.18 | Enter a custom competency: Title = `Business Data Storytelling`, Description = `Ability to translate data insights into compelling business narratives`, then click **Add**. | The competency appears in the custom competencies list below the form. |
| 2.19 | Optionally add a second custom competency of your choice. | Up to 10 custom competencies can be added per session. |

---

### Part B — Generate the Course Proposal (10 min)

| Step | Action | What to Observe |
|------|--------|-----------------|
| 2.20 | Click **Proceed to Generate** in the Selection Panel. | The **Generate** page opens. Your selected TSCs are displayed in a table. The course type badge shows **Non-WSQ CASL**. |
| 2.21 | Notice the **Funding Intent** help text below the selector. | It states the ≥ 50% CASL skills threshold required for Tier 2 funding. |
| 2.22 | In the **Project Name** field, type: `Data Analytics for Business Professionals - Workshop Demo`. | This is the label for your project. If left blank, it defaults to a timestamped name. |
| 2.23 | For **Funding Intent**, select **Tier 2 — Enhanced funding (CASL route)** if you selected enough CASL TSCs, or leave it as **Tier 1** otherwise. | Tier 2 requires ≥ 50% CASL skills; the system validates this at export time. |
| 2.24 | If custom competencies were added, notice them listed alongside TSCs. | Custom competencies appear with a `[Provider-Defined]` tag. |
| 2.25 | Click **Generate Proposal**. | Wait a few seconds. The system generates the course proposal (AI-generated if API key is configured, rule-based fallback otherwise). |
| 2.26 | Review the **results** that appear on the same page. | **Success banner** with project name (and a **Rule-based output** badge with gear icon if rule-based output was used). **Course metadata**: title, total duration, timestamp, outcome count. **Learning Unit cards**: one per unit, each with learning outcomes and colour-coded Bloom's level badges. **Assessment Strategy** paragraph at the bottom. |
| 2.27 | Notice the **Bloom's level badges** on learning outcomes. | Colour-coded: Grey (Remember), Blue (Understand), Dark Blue (Apply), Green (Analyse), Yellow (Evaluate), Red (Create). |
| 2.28 | Notice the small **Q/4 quality badges** on each learning outcome (e.g. `Q4/4`). | These reflect the ABCD-framework quality score for the LO. A `Q4/4` badge means the LO has all four ABCD components: Condition ("Given…"), a measurable behaviour verb, a degree phrase ("…according to…"), and no weak verbs. Hover over the badge to see the full score label. A lower score (e.g. `Q3/4`) indicates a missing component — review the LO before exporting. |

---

### Part C — Review the Saved Project (5 min)

| Step | Action | What to Observe |
|------|--------|-----------------|
| 2.28 | Click **Projects** in the navigation bar. | The **Projects** list page opens showing your newly created project. |
| 2.29 | Notice the project entry: Name, Status (**In Progress**), TSC count, Updated date. | The project was auto-saved when you generated the proposal. |
| 2.30 | Click **View** next to your project. | The **Project Detail** page opens with full proposal content. You'll return to this in Walkthrough 5 for editing. |

### Key Points to Discuss
- The **Compliance Mode** workflow follows: Course Type → Browse TSCs → Select → Generate → Review.
- **Non-WSQ** is the default and most open pathway. The WSQ moratorium ended 30 April 2026; WSQ applications have reopened from 1 May 2026 under the narrower **WSQ 2.0** scope (high skills standardisation or common credential recognition).
- The **CASL** and **Emerging** badges help identify which TSCs contribute to Tier 2 funding eligibility.
- Custom competencies allow providers to include skills not yet in the SkillsFuture catalogue.
- Every successful generation auto-saves as a Project — no manual save needed.

---

## 5. Walkthrough 3 — Creative Mode: Learning Outcome–Led Design (20 min)

### Objective
Experience the bottom-up Creative Mode workflow: start by describing learning outcomes, let CDW suggest matching TSCs, then generate a course proposal.

### Scenario
> *You want to design a course for HR professionals that helps them use AI tools for talent acquisition and employee development. You know what the learners should be able to do, but you're not sure which SkillsFuture competencies to reference.*

---

### Steps

| Step | Action | What to Observe |
|------|--------|-----------------|
| 3.1 | From the Home page, click the **Creative Mode** card (teal, with lightbulb icon). | The **Creative Mode** form opens at `/generate/creative`. The step indicator shows Step 1 as **"Define Outcomes"** instead of "Select Competencies". |
| 3.2 | Fill in the **Course Idea** field: `AI-Powered HR Management` | A short description that provides context (max 256 characters). |
| 3.3 | Fill in the **Learning Outcomes** field (one per line): | These describe what participants will know or be able to do. Enter 4–6 outcomes: |

**Suggested learning outcomes (type these one per line):**
```
Apply AI tools to screen and shortlist candidates efficiently
Design AI-assisted employee development pathways
Evaluate the ethical implications of AI in HR decision-making
Use data analytics to measure workforce productivity and engagement
Implement chatbot solutions for employee self-service HR queries
```

| Step | Action | What to Observe |
|------|--------|-----------------|
| 3.4 | Optionally fill in **Target Audience**: `HR managers and senior HR executives with 3+ years of experience`. | Max 500 characters. |
| 3.5 | Optionally fill in **Prerequisites**: `Basic understanding of HR processes and familiarity with digital tools`. | Max 500 characters. |
| 3.6 | Click **Find Matching TSCs & Generate**. | CDW analyses your learning outcomes, scores every TSC in the catalogue by keyword overlap, and selects the top 10 matching TSC codes. |
| 3.7 | You are redirected to the **Generate** page with pre-populated TSCs. | The TSC table shows the suggested TSCs. Review them — are they relevant to your course idea? |
| 3.8 | Deselect any TSCs that are not relevant by unticking their checkboxes. Optionally return to the TSC Browser to add more. | The Creative Mode suggestion is a starting point — always review and adjust. |
| 3.9 | Enter a **Project Name**: `AI-Powered HR Management - Creative Demo`. | Label the project descriptively. |
| 3.10 | Click **Generate Proposal**. | The course proposal is generated as before. |
| 3.11 | Review the results. Notice the **Creative Mode** badge (lightbulb icon, teal) in the project header. | This badge distinguishes Creative Mode projects from Compliance Mode projects. |
| 3.12 | Navigate to **Projects** to see both projects listed. | The Creative Mode project shows a **Creative** badge in the Status column. |

### Key Points to Discuss
- **Creative Mode** is ideal when you know the learning outcomes but aren't sure which TSCs to select.
- The TSC suggestion engine uses **keyword matching** — it's a useful starting point, not a guarantee.
- Both modes produce the same output structure; the difference is only in the starting point.
- Creative Mode projects carry a **lightbulb badge** so you can identify the workflow used.

---

## 6. Walkthrough 4 — WSQ Course Design (15 min)

### Objective
Build a WSQ course proposal to see how it differs from Non-WSQ in structure and validation.

### Scenario
> *You need to design a WSQ Singular course on "Cybersecurity Fundamentals" for IT professionals transitioning into cybersecurity roles.*

---

### Steps

| Step | Action | What to Observe |
|------|--------|-----------------|
| 4.1 | Click **TSC** in the navigation bar to open the TSC Browser. | The catalogue page opens. |
| 4.2 | In the **Course Type** card, click **WSQ Singular**. | The button is highlighted with a checkmark. Notice: the **CASL** and **Emerging** columns disappear (they are Non-WSQ only), and a **WSQ 2.0 status notice** appears. |
| 4.3 | Read the **WSQ 2.0 status notice**. | The notice states that WSQ applications reopened from 1 May 2026 and that new WSQ courses must meet WSQ 2.0 scope. Route guidance is provided (Non-WSQ CASL as the default path, Non-WSQ CEB-endorsed for regulatory frameworks, WSQ 2.0 for narrow/highly standardised courses). |
| 4.4 | In the search bar, type `cybersecurity` or `cyber` and press Enter. | Results filter to cybersecurity-related TSCs. |
| 4.5 | Select **2–4 TSCs** related to cybersecurity by ticking their checkboxes. | The Selection Panel updates with your choices. |
| 4.6 | Note that the **Custom Competencies** panel is **not shown** (WSQ courses do not support custom competencies). | Only catalogue TSCs can be used for WSQ proposals. |
| 4.7 | Click **Proceed to Generate**. | The Generate page opens. The course type badge shows **WSQ Singular**. The WSQ 2.0 status notice is also shown here. |
| 4.8 | Enter **Project Name**: `Cybersecurity Fundamentals - WSQ Demo`. | Name the project. |
| 4.9 | Note that the **Funding Intent** selector is **not shown** (it applies to Non-WSQ courses only). | WSQ courses follow different funding pathways. |
| 4.10 | Click **Generate Proposal**. | Wait for generation to complete. |
| 4.11 | Review the results. Compare with your Non-WSQ proposal. | **Key differences for WSQ:** Learning Units are structured around **LU → LO** groupings (not day-based). Each learning outcome has K&A (Knowledge & Ability) statement mappings. The assessment modes use WSQ vocabulary (Written Exam, Practical Exam, Project, Demonstration, Role Play, Online Test, Assignments). |
| 4.12 | Scroll down to the **Instructional Design (K&A Statements)** section if present. | Table with columns: LU, LO, description, topics, type (K or A badge), K&A statement, assessment. This maps directly to the WSQ section of the SSG Excel template. |
| 4.13 | Scroll down to the **TSC Traceability Mapping** table. | Each TSC is linked to its learning outcomes with LO ID, description, Bloom's level, unit, and assessment mode. This is exported as a dedicated sheet in the Excel file. |

### Key Points to Discuss
- WSQ proposals use **Learning Unit / Learning Outcome** structure (not day-based).
- WSQ requires **K&A (Knowledge & Ability)** statement mapping from TSC entries.
- WSQ applications have reopened from 1 May 2026 under the narrower **WSQ 2.0** scope. The UI now shows a **WSQ 2.0 status notice** with route guidance instead of the legacy moratorium banner.
- The **Traceability Mapping** ensures every TSC is linked to at least one learning outcome.
- WSQ requires ≥ 2 distinct assessment modes (MCQ is supplementary only).

---

## 7. Walkthrough 5 — Project Management & Day Builder (15 min)

### Objective
Learn how to manage saved projects: view, edit in place, use the Day Builder (Non-WSQ), mark as reviewed, and regenerate.

---

### Part A — Project List & Navigation (5 min)

| Step | Action | What to Observe |
|------|--------|-----------------|
| 5.1 | Click **Projects** in the navigation bar. | The **Projects** list shows all your saved projects (newest first). Columns: Name, Status, TSCs, Updated, Created, Actions. |
| 5.2 | Notice the status badges: **In Progress** for generated proposals, and the **Creative** badge for the Creative Mode project. | Projects have three statuses: Draft (TSCs selected, not yet generated), In Progress (generated), Completed (reviewed). |
| 5.3 | Click **View** on the Non-WSQ CASL project from Walkthrough 2. | The project detail page opens with the full proposal. |

---

### Part B — Editing a Proposal In Place (5 min)

| Step | Action | What to Observe |
|------|--------|-----------------|
| 5.4 | On the project detail page, locate the **Proposal Metadata** card at the top. Click **Edit Metadata**. | Fields become editable: Project Name and Funding Intent. |
| 5.5 | Change the **Project Name** to `Data Analytics for Business Pros - Edited` and click **Save**. | The name updates without reloading the page. |
| 5.6 | Scroll to the section containing the **Course Title**. Click the section's **Edit** button/toggle to enter edit mode. | The read-only view switches to editable form controls for that section. |
| 5.7 | Update the revealed **Course Title** field to something more descriptive (e.g. `Applied Data Analytics for Mid-Career Business Professionals`) and click **Save Changes**. | The updated title is shown after exiting edit mode. |
| 5.8 | Scroll to a **Learning Unit** card and click its **Edit** button/toggle. | The learning outcome content switches from view mode to editable input fields/textareas. |
| 5.9 | Make a small change to one **learning outcome** in the revealed form controls, then click **Save Changes**. | Changes are saved via the API without re-running generation. |
| 5.10 | Scroll to the **Assessment Strategy** section, click **Edit** to reveal the editable field, refine the text, and then click **Save Changes**. | The assessment strategy updates after the section is saved. |

---

### Part C — Day Builder (Non-WSQ Only) (5 min)

| Step | Action | What to Observe |
|------|--------|-----------------|
| 5.11 | On the same Non-WSQ project, scroll to the **Day Plan** section. | The Day Builder card shows the structured daily schedule with learning outcomes grouped by day. |
| 5.12 | Click **Edit Day Plan**. | The Day Builder editor opens. Each day shows its title, and each learning outcome within the day shows fields for LO text, topic, assessment mode, and duration. |
| 5.13 | Edit a **day title** (e.g. change "Day 1" heading to "Day 1: Foundations of Data Analytics"). | The title field is editable. |
| 5.14 | Edit a **learning outcome's topic** or **duration** within a day. | Fields update in the editor. |
| 5.15 | Try changing an **assessment mode** for a learning outcome. | Assessment modes follow Non-WSQ vocabulary (Written Assessment, Practical Assessment, etc.). |
| 5.16 | Save your Day Builder changes. | Changes are persisted to the project without re-running generation. |

> **Note:** If you click **Mark as Reviewed** or **Export** while the Day Builder has unsaved edits, those edits are automatically saved first.

---

### Part D — Mark as Reviewed & Other Actions

| Step | Action | What to Observe |
|------|--------|-----------------|
| 5.17 | Click **Mark as Reviewed** on the project detail page. | The project status changes to **Completed**. A green **Completed** badge replaces the button. |
| 5.18 | Return to the **Projects** list to confirm the status change. | The project now shows **Completed** in the Status column. |
| 5.19 | Open the WSQ project from Walkthrough 4. Click **Regenerate**. | The TSC selection and course type are restored to the session, and you are taken back to the Generate page. You can adjust settings and re-run generation. |
| 5.20 | Click **← Back to Catalogue** instead of regenerating (to preserve the existing project). | You return to the TSC Browser. |

---

### Part E — Cross-Reference Matrix (CRM) Editing (5 min)

The **Cross-Reference Matrix** (CRM) card on the project detail page is directly editable. This lets you refine LO statements, Bloom's levels, assessment modes, or TSC assignments without re-running generation, while keeping traceability consistent.

| Step | Action | What to Observe |
|------|--------|-----------------|
| 5.21 | Return to the Non-WSQ CASL project from Walkthrough 2 (or any project with catalogue TSCs). Scroll down to the **Cross-Reference Matrix** card. | The CRM table lists each Learning Outcome as a row, with columns for LO ID, Learning Outcome, Bloom's Level, one column per TSC, Lesson Unit / Day, and Assessment. |
| 5.22 | Click the **Edit Matrix** button in the card header. | The card switches to edit mode. Each row now shows editable fields: a textarea for the LO statement, a dropdown for Bloom's Level, and a dropdown for Assessment mode. |
| 5.23 | Edit the **Bloom's Level** of one LO — change it to a different level (e.g. from Apply to Analyse). | The row background turns amber to indicate a change. |
| 5.24 | Edit the **LO statement** of the same row (minor wording change). | The textarea becomes active; changes are tracked. |
| 5.25 | Click **Save**. | The server applies your edits, rebuilds the TSC traceability mappings, and reloads the page. The Cross-Reference Matrix now reflects your updated LO data. |
| 5.26 | Scroll up to the **Learning Unit cards** and confirm the learning outcome text matches your CRM edit. | CRM edits propagate to the curriculum and day plan sections as well. |

> **Tip:** Use CRM editing when you want to adjust an LO's Bloom's level or assessment alignment without touching the rest of the proposal. The edit history is available as a JSON API at `GET /projects/<id>/crm/history` (supports `?limit=N`).

### Key Points to Discuss
- **Auto-save**: every generation automatically creates/updates a project — no manual save needed.
- **In-place editing** allows refinement without re-generating the entire proposal.
- The **Day Builder** (Non-WSQ only) gives fine control over the daily schedule, durations, and assessments.
- **Mark as Reviewed** is a lightweight sign-off; it does not lock the project.
- **Regenerate** restores the original TSC selection for re-generation with different settings.
- **CRM editing** lets you adjust LO statements, Bloom's levels, and assessment modes directly in the Cross-Reference Matrix, keeping traceability consistent without re-running generation.

---

## 8. Walkthrough 6 — Export to SSG Excel Template (10 min)

### Objective
Export a completed course proposal to the official SSG Course Proposal (CP) Form Excel template and inspect the output.

---

### Steps

| Step | Action | What to Observe |
|------|--------|-----------------|
| 6.1 | Click **Export** in the navigation bar. | The **Export** page shows your export-ready projects whose current step is **generated** or **completed**. |
| 6.2 | Select the Non-WSQ CASL project from Walkthrough 2 and click **Download Excel (.xlsx)**. | The export detail page opens, showing project name, course type, current step, and last-updated date. |
| 6.3 | Click **Export**. | The system validates the project (CASL threshold gate for Tier 2, CEB endorsement gate for CEB courses), then generates and downloads the `.xlsx` file. |
| 6.4 | Open the downloaded `.xlsx` file in Excel or Google Sheets. | Inspect each sheet to see what CDW has populated: |

#### What to Look For in the Excel File (Main Export)

| Sheet | What CDW Populated |
|-------|-------------------|
| **1 - Course Particulars** | Course title (C3), course type (C4), "About This Course" (C6), "What You'll Learn" (C7), skill count (C8), CCS flag (C9), skill/TSC codes in rows C10–C79. |
| **2 - Background** | Target sectors and audience (B4), performance gaps (B8). |
| **3 - Instructional Design** | **Non-WSQ**: Day number (B), duration in minutes (C), LO# (D), LO description (E), topic (F), K&A statement (G), mode of assessment (H). Total duration in B4. |
| **3 - Methodologies** | Instructional methods (C), duration (D), mode of training (E), rationale (H), assessment details (J–O). |
| **3 - Summary** | Auto-calculated by formulas pulling from the Instructional Design and Methodologies sheets. |
| **4 - Declarations** | "We agree." written to declaration rows (E6, E10–E13, E15). |
| **CDW Route Evidence** | CDW-added sheet: Route Summary, Criteria Evaluation (criteria met/not met), Route-Specific Evidence (CASL coverage, endorsement evidence), and Warnings & Review Notes. Useful for audit and submission justification. |

| Step | Action | What to Observe |
|------|--------|-----------------|
| 6.5 | Check the **3 - Summary** sheet. | Formulas should automatically calculate totals from the data CDW wrote to the other sheets. |
| 6.6 | Check the **CDW Route Evidence** sheet. | Review the route recommendation (e.g. Non-WSQ CASL), confidence level, criteria met/not met, and CASL skill coverage count. |
| 6.7 | Check for any **blank fields** that require manual completion. | Fields like training location (4-Declarations C8), RTP name (if not configured), and FQ-specific background fields are left blank for manual entry. |
| 6.8 | Optionally try exporting the **WSQ** project from Walkthrough 4. | Compare the WSQ export: Sheet 3 uses the LU/LO grid structure instead of the day-plan layout. |

---

### Supplementary Package

CDW also offers a **Supplementary Package** — a separate Excel workbook containing richer artefacts that complement the main CP Form but are not part of the SSG submission template.

| Step | Action | What to Observe |
|------|--------|-----------------|
| 6.9 | Return to the **Export** page and click **Download Supplementary Package (.xlsx)** for the same project. | A second `.xlsx` file downloads (separate from the CP Form). |
| 6.10 | Open the supplementary file and inspect the sheets. | Sheets include: **TSC Traceability Matrix** (TSC Code, TSC Title, LO ID, LO Description, Bloom's Level, Unit, Assessment Mode), **K/A Coverage Matrix**, and **Lesson Plan** (Gagne's Nine Events). |

> **Tip:** The TSC Traceability Matrix is no longer embedded in the main CP Form — it has moved to the Supplementary Package to keep the submission template clean.

### Key Points to Discuss
- CDW populates ~35+ fields across 6 sheets automatically.
- The export uses the official SSG CP Form template (`course_proposal_form_active.xlsx`) — formula cells are preserved.
- **Validation gates** prevent download if requirements aren't met (CASL threshold, CEB endorsement, WSQ traceability).
- Some fields remain blank for manual completion (RTP details, training locations, signature fields).
- The **CDW Route Evidence** sheet is appended to the main export — it explains the route recommendation with criteria, evidence, and CASL coverage for audit purposes.
- The **TSC Traceability Matrix**, **K/A Coverage Matrix**, and **Lesson Plan** (Gagne's Nine Events) are available in the separate **Supplementary Package** — download it after the main CP Form for a complete artefact set.

---

## 9. Walkthrough 7 — Admin Panel (10 min)

### Objective
Explore the Admin Panel for user account management.

> **Note:** This walkthrough requires logging in with an **admin** account. The facilitator can demonstrate this, or one participant can log in as admin while the other observes.

---

### Steps

| Step | Action | What to Observe |
|------|--------|-----------------|
| 7.1 | Log out of your current session and log in as the **admin** account. | After login, notice the **Admin** link appears in the navigation bar (only visible to admin users). |
| 7.2 | Click **Admin** in the navigation bar. | The **Admin Dashboard** opens showing system statistics (total users, total projects, etc.). |
| 7.3 | Click **Users** (or navigate to the user list). | A table of all user accounts is shown with username, email, active status, admin flag, and action buttons. |
| 7.4 | Click **Create User** to open the new user form. | Fields: Username, Email, Password, Admin checkbox. |
| 7.5 | Create a test user: Username = `workshoptest`, Email = `test@example.com`, Password = `Workshop2026!`. | Click Save. The user appears in the list. |
| 7.6 | Click **Edit** next to the new user. | You can change the username, email, and toggle admin status. |
| 7.7 | Click **Reset Password** for the test user. | Enter a new password and confirm. |
| 7.8 | Click the **Toggle Active** button to disable the test user. | The user's active status changes. A disabled user cannot log in. |
| 7.9 | Click **Toggle Active** again to re-enable the user. | The account is restored. |
| 7.10 | Click **Delete** next to the test user. Confirm the deletion. | The user and all their projects are permanently deleted. |
| 7.11 | Log out and log back in as your participant account. | Return to the standard user experience. The Admin link is no longer visible. |

### Key Points to Discuss
- The **Admin Panel** is only accessible to users with `is_admin = True`.
- Admins can: create users, edit profiles, reset passwords, toggle active status, and delete users.
- Deleting a user **cascades** — all their projects are permanently removed.
- There is no self-registration; all account management is done by admins.

---

## 10. Open Exploration & Feedback Session (10 min)

### Free Exploration Suggestions

Use this time to try any of the following:

| Activity | Description |
|----------|-------------|
| **Explore a WSQ course** | Select **WSQ Singular** as the course type, pick 2–3 TSCs, and generate a proposal. Compare the WSQ output (K&A curriculum structure, no Day Builder) with your Non-WSQ proposal from Walkthrough 2. |
| **Test the 20-TSC selection limit** | Try selecting more than 20 TSCs to see the warning message. |
| **Search for different sectors** | Search the TSC catalogue for competencies in sectors relevant to your own courses (e.g. healthcare, retail, logistics). |
| **Delete a project** | Go to the Projects list and delete the test project using the trash icon. Confirm the deletion dialog. |
| **Test edge cases** | Try generating with only custom competencies (no TSCs), or try generating with a single TSC. |
| **Compare AI vs Rule-based generation** | If the OpenAI API key is configured, compare the quality of AI-generated proposals vs. rule-based output. Look for the **Rule-based output** badge (gear icon) on rule-based results. |

---

## 11. Feature Summary Reference

A quick-reference table of all CDW features covered in this workshop:

| Feature | Description | Walkthrough |
|---------|-------------|-------------|
| **Login / Logout** | Credential-based authentication, session management | 1 |
| **Home Page** | Workflow mode selection, quick actions | 1 |
| **TSC Browser** | Search ~11,940 TSC entries by keyword, sector, category | 2 |
| **Course Type Selection** | 4 active course types: Non-WSQ, WSQ Singular, WSQ Integrated, WSQ Full Qualification. Non-WSQ CEB-endorsed is a legacy read-only type (no longer selectable for new projects). | 2, 4 |
| **CASL / Emerging Filters** | Filter TSCs by CASL or Emerging status on the selectable **Non-WSQ CASL** path | 2 |
| **TSC Detail Page** | View full TSC description, proficiency levels, ability & knowledge statements | 2 |
| **Job Role Quick-Select** | Pre-select TSCs by SkillsFuture job role | 2 |
| **Custom Competencies** | Add provider-defined competencies for Non-WSQ courses | 2 |
| **TSC Selection Panel** | Track, review, and manage selected TSCs (max 20) | 2 |
| **Generate (Compliance Mode)** | Top-down: select TSCs → generate course proposal | 2 |
| **Generate (Creative Mode)** | Bottom-up: describe outcomes → CDW suggests TSCs → generate | 3 |
| **AI / Rule-Based Generation** | AI (GPT-4o-mini) or rule-based fallback with "Rule-based output" badge | 2, 3, 4 |
| **Q/4 Quality Badges** | Each LO displays an ABCD-framework quality score (e.g. `Q4/4`); hover for label. Score is computed by `_score_lo_quality()` across 4 criteria | 2 |
| **Funding Intent** | Tier 1 / Tier 2 selector for Non-WSQ proposals | 2 |
| **WSQ 2.0 Status Notice** | Informational notice that WSQ applications reopened from 1 May 2026 under the narrower WSQ 2.0 scope, with route guidance | 4 |
| **Route Recommendation** | Automatic course route recommendation (WSQ 2.0, CEB-endorsed, Non-WSQ CASL, Needs Review) with confidence level and criteria met/not met | 2, 4 |
| **Projects — Auto-save** | Every generation creates a persistent project record | 2 |
| **Projects — View / Resume** | View completed proposals or resume drafts | 5 |
| **Projects — In-Place Editing** | Edit course title, outcomes, assessment strategy, metadata without re-generating | 5 |
| **Day Builder** | Interactive daily schedule editor for Non-WSQ proposals | 5 |
| **CRM Editing** | Inline editor for the Cross-Reference Matrix — adjust LO statements, Bloom's levels, and assessment modes; changes propagate to curriculum and day plan and rebuild TSC traceability | 5 |
| **Mark as Reviewed** | Lightweight sign-off to mark project as Completed | 5 |
| **Regenerate** | Restore TSC selection and re-run generation | 5 |
| **Delete Project** | Permanently remove a project | 5 |
| **Export to Excel** | Download completed SSG CP Form (`course_proposal_form_active.xlsx`) pre-filled with proposal data | 6 |
| **CDW Route Evidence Sheet** | CDW-appended sheet in main export: route summary, criteria evaluation, CASL coverage evidence, warnings | 6 |
| **Validation Gates** | CASL threshold, CEB endorsement, WSQ traceability checks at export | 6 |
| **Supplementary Package** | Separate downloadable Excel workbook with TSC Traceability Matrix, K/A Coverage Matrix, and Lesson Plan (Gagne's Nine Events) | 6 |
| **Admin Panel** | User management: create, edit, disable, delete accounts | 7 |

---

## 12. Feedback Form

Please share your feedback after completing the walkthroughs. Your input is critical to shaping the next phase of CDW development.

### Section A — Requirements Validation

For each area, indicate whether the current implementation meets your requirements:

| # | Feature Area | Meets Requirements? | Comments / Gaps |
|---|-------------|---------------------|-----------------|
| 1 | TSC Catalogue browsing and search | ☐ Yes  ☐ Partially  ☐ No | |
| 2 | Course type selection (Non-WSQ / WSQ) | ☐ Yes  ☐ Partially  ☐ No | |
| 3 | CASL and Emerging skill indicators | ☐ Yes  ☐ Partially  ☐ No | |
| 4 | Job Role quick-select | ☐ Yes  ☐ Partially  ☐ No | |
| 5 | Custom competencies (Non-WSQ) | ☐ Yes  ☐ Partially  ☐ No | |
| 6 | Course proposal generation quality | ☐ Yes  ☐ Partially  ☐ No | |
| 7 | Creative Mode (outcome-led design) | ☐ Yes  ☐ Partially  ☐ No | |
| 8 | Project management (save, resume, edit) | ☐ Yes  ☐ Partially  ☐ No | |
| 9 | Day Builder (Non-WSQ day plan editing) | ☐ Yes  ☐ Partially  ☐ No | |
| 10 | Excel export (SSG CP Form) completeness | ☐ Yes  ☐ Partially  ☐ No | |
| 11 | Validation gates (CASL, CEB, traceability) | ☐ Yes  ☐ Partially  ☐ No | |
| 12 | Admin panel and user management | ☐ Yes  ☐ Partially  ☐ No | |
| 13 | Overall user interface and navigation | ☐ Yes  ☐ Partially  ☐ No | |
| 14 | CRM editing (inline edits to LOs, Bloom's, assessment) | ☐ Yes  ☐ Partially  ☐ No | |
| 15 | LO quality score badges (Q/4) usefulness | ☐ Yes  ☐ Partially  ☐ No | |
| 16 | CDW Route Evidence sheet in Excel export | ☐ Yes  ☐ Partially  ☐ No | |
| 17 | Supplementary Package (traceability matrix, lesson plan) | ☐ Yes  ☐ Partially  ☐ No | |

### Section B — Enhancement Requests

| # | Enhancement Description | Priority (High / Medium / Low) |
|---|------------------------|-------------------------------|
| 1 | | |
| 2 | | |
| 3 | | |
| 4 | | |
| 5 | | |

### Section C — General Feedback

| Question | Response |
|----------|----------|
| What was the most useful feature you experienced today? | |
| What was the most confusing or unclear aspect? | |
| Are there any workflows or features missing that you need for your daily work? | |
| How would you rate the overall readiness of CDW for pilot use? (1 = Not ready, 5 = Ready) | |
| Any other comments? | |

---

**Thank you for participating in this workshop! Your feedback will directly shape the future development of CDW.**
