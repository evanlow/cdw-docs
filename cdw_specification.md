# CDW Application Specification

**Document:** CDW Application Specification — Course Design and Proposal Support  
**Version:** 1.0  
**Date:** 2026-04-20  
**Status:** Draft for review  

---

## Table of Contents

1. [Purpose and Scope](#1-purpose-and-scope)
2. [Application Overview (Current State)](#2-application-overview-current-state)
3. [Skills Data Sources — Current and Recommended](#3-skills-data-sources--current-and-recommended)
4. [WSQ vs Non-WSQ Course Types — Structural Differences](#4-wsq-vs-non-wsq-course-types--structural-differences)
5. [Gap Analysis — What CDW Currently Supports vs What Is Needed](#5-gap-analysis--what-cdw-currently-supports-vs-what-is-needed)
6. [Recommended Enhancements to Close the Gaps](#6-recommended-enhancements-to-close-the-gaps)
7. [Course Proposal Excel Output Specification](#7-course-proposal-excel-output-specification)
8. [Data Model Extensions](#8-data-model-extensions)
9. [Validation Rules Specification](#9-validation-rules-specification)
10. [AI Generation Specification](#10-ai-generation-specification)
11. [Feature Roadmap](#11-feature-roadmap)
12. [Security and Compliance Considerations](#12-security-and-compliance-considerations)

---

## 1. Purpose and Scope

This specification documents:

- The current capabilities of the CDW (Course Design Workbench) application as of March 2026.
- How it supports — or falls short of supporting — course design and proposal for both WSQ (Workforce Skills Qualifications) and Non-WSQ courses as defined by SkillsFuture Singapore (SSG).
- A full gap analysis derived from the SSG-mandated Excel-based Course Proposal (CP) Form (effective 1 April 2025) and the report *"WSQ vs non-WSQ courses in Singapore and CDW application design."*
- Concrete recommendations to close every identified gap, with the SSG CP Form Excel file as the primary output artefact.
- An assessment of whether three SkillsFuture Singapore dataset files should be integrated into the skills catalogue, including the rationale for each.

The target user is a course developer or curriculum designer working within a SkillsFuture-registered Training Provider (RTP). The application produces a pre-filled SSG Course Proposal (CP) Form that can be uploaded directly to the Training Partners Gateway (TPGateway).

---

## 2. Application Overview (Current State)

### 2.1 Tech Stack

| Layer | Library / Tool |
|---|---|
| Web framework | Flask 3 |
| ORM | Flask-SQLAlchemy (SQLite for MVP) |
| Authentication | Flask-Login |
| Password hashing | Werkzeug |
| Excel generation | openpyxl |
| AI generation | OpenAI API (gpt-4o-mini) with rule-based fallback |

### 2.2 User Workflow (3-step wizard)

```
Step 1 — TSC Catalogue          Step 2 — Generate             Step 3 — Review & Export
─────────────────────           ──────────────────            ────────────────────────
Choose course type          →   Confirm TSCs + name       →   View generated proposal
Browse / search TSCs        →   Trigger AI generation     →   Mark as reviewed
Select up to 20 TSC codes   →   Auto-save as Project      →   Download CP Form Excel
```

### 2.3 Course Types Supported

CDW implements five granular course types (introduced 1 April 2025) plus two legacy types:

| Course Type | Category | Notes |
|---|---|---|
| `WSQ Singular` | WSQ | Single modular attainment / SOA |
| `WSQ Integrated` | WSQ | Combined multi-TSC module |
| `WSQ Full Qualification` | WSQ | Full Qualification (restricted to CET Centres, Programme Partners, or agency-supported providers) |
| `Non-WSQ CASL` | Non-WSQ | Default type; skills drawn from CASL skill list |
| `Non-WSQ CEB-endorsed` | Non-WSQ | CEB or sector-agency endorsed; endorsement required before TPGateway submission |
| `WSQ Course` *(legacy)* | WSQ | Backward compatibility only; not shown in UI for new proposals |
| `Non-WSQ Course` *(legacy)* | Non-WSQ | Backward compatibility only; not shown in UI for new proposals |

The default type for new proposals is `Non-WSQ CASL`. WSQ applications reopened from 1 May 2026 under the narrower WSQ 2.0 scope (high skills standardisation or common credential recognition). Non-WSQ CASL remains the most open pathway for new skills training.

### 2.4 Skills Catalogue (TSC Service)

**Data source:** `data/jobsandskills-skillsfuture-skills-framework-dataset.xlsx`, sheet `TSC_CCS_K&A`

The TSC service (`tsc_service.py`) loads the catalogue at application startup:

1. Reads the `TSC_CCS_K&A` sheet with `pandas` / `openpyxl`.
2. Filters rows where `TSC_CCS Type == "tsc"` (case-insensitive), discarding CCS rows.
3. Groups by `TSC_CCS Code` and builds one structured dict per TSC containing:
   - `code`, `title`, `description`, `sector`, `category`
   - `proficiency_levels` — list of distinct proficiency levels found in the group
   - `knowledge_statements` — list of `{level, text}` for Knowledge (K) items
   - `ability_statements` — list of `{level, text}` for Ability (A) items
4. Caches the result in memory; the catalogue currently contains **~11,940 unique TSC entries** loaded from 149,277 rows.

CCS (Critical Core Skills) rows in the same sheet are intentionally filtered out (see gap analysis, Section 5).

### 2.5 AI Content Generation

When `OPENAI_API_KEY` is set, the generation pipeline calls OpenAI `gpt-4o-mini` with a type-specific system prompt:

- **WSQ prompt** enforces: LU/LO grouping, K&A-aligned outcomes, ≥2 assessment modes, MCQ supplementary only.
- **Non-WSQ prompt** enforces: day-based structure, break exclusions, ≥1 assessment mode with duration.

When no API key is set, a rule-based mock generates structured output from the TSC's `ability_statements`, grouped by category.

### 2.6 Excel Export

`excel_gen.py` loads the SSG official template (`data/course_proposal_form_22dec2025.xlsx`) and writes into it:

| Section | Sheet | Logic |
|---|---|---|
| Section 1 — Course Particulars | `1 - Course Particulars` | Course title (C3), Course type (C4), About (C6), What You'll Learn (C7), TSC/skill codes (C10–C79) |
| Section 3 — Instructional Design | `3 - Instructional Design` | **WSQ:** LU/LO/K&A grid (rows 15–1014); **Non-WSQ:** Day-based lesson plan (Day, Duration, LO#, LO text, Topic, MoA) |
| Section 3 — Methodologies | `3 - Methodologies` | One row per LU: Instructional Method, Duration, Mode of Training, Assessment Mode, Duration, Assessors/Candidates |

The export correctly branches on `is_wsq_type(course_type)` to write either the WSQ curriculum grid or the Non-WSQ day plan. Formula cells in the template are preserved.

---

## 3. Skills Data Sources — Current and Recommended

### 3.1 Current Data Source

**File:** `data/jobsandskills-skillsfuture-skills-framework-dataset.xlsx`  
**Sheet used:** `TSC_CCS_K&A`  
**Rows filtered to:** `TSC_CCS Type == "tsc"`

This file contains the SkillsFuture Skills Framework dataset. The `TSC_CCS_K&A` sheet has the following structure relevant to CDW:

| Column | Description | CDW usage |
|---|---|---|
| `TSC_CCS Type` | "tsc" or "ccs" | Filter: only "tsc" rows loaded |
| `TSC_CCS Code` | Unique TSC identifier (e.g. `ICT-DIT-4010-1.1`) | Primary key in catalogue |
| `Sector` | Industry sector | Display and search |
| `TSC_CCS Category` | Competency category | Display and search |
| `TSC_CCS Title` | Competency title | Display and proposal generation |
| `TSC_CCS Description` | Description text | AI prompt context |
| `Proficiency Level` | Level 1–6 | Bloom's level mapping |
| `Knowledge / Ability Items` | K or A statement text | K&A mapping in WSQ curriculum |
| `Knowledge / Ability Classification` | "knowledge" or "ability" | K vs A split |

**What is NOT currently loaded from this file:**
- CCS (Critical Core Skills) rows — filtered out. CCS is relevant for WSQ proposals but restricted to CFP-appointed providers.
- Other sheets in the workbook (`Job Role_Description`, `Job Role_CWF_KT`, `Job Role_TCS_CCS`, `TSC_CCS_Key`, `TSC_CCS_Key_Retired`) — not used.

### 3.2 Assessment of the Two Additional Data Files

The problem statement asks whether to include these two additional files:

#### File A: `data/jobsandskills-skillsfuture-tsc-to-unique-skills-mapping.xlsx`

**Description:** A mapping table that links TSC codes to their corresponding "Unique Skill Names" as used in the SSG CP Form for Non-WSQ proposals.

**Recommendation: Include this file.**

**Rationale:**
- The SSG CP Form for Non-WSQ courses uses "Unique Skill Names" (not TSC codes) for skill selection. The CP Form guide explicitly states that Non-WSQ proposals should select from the "Unique Skill Name" list, dependent on programme type.
- Currently, CDW writes raw TSC codes into the CP Form's skill section (cells C10–C79). For Non-WSQ proposals, this is technically incorrect — the template expects Unique Skill Names, not TSC codes.
- The mapping file bridges TSC codes (the current catalogue entry point) to Unique Skill Names (the CP Form entry point for Non-WSQ).
- Without this file, Non-WSQ exports will populate the CP Form with TSC identifiers where unique skill names are required, potentially causing CP Form validation failures.

**How to use it:**
- Load as a secondary lookup table at startup, parallel to the TSC catalogue.
- When `course_type` is Non-WSQ, translate selected TSC codes to their Unique Skill Names via this mapping before writing to `C10–C79` of the CP Form.
- Expose the mapping in the TSC Browser to show course designers what Unique Skill Name corresponds to each TSC they select.

#### File B: `data/jobsandskills-skillsfuture-unique-skills-list.xlsx`

**Description:** A comprehensive list of all Unique Skill Names, including:
- **Emerging skills** — skills not yet reflected in published TSC frameworks.
- **CASL skills** — the Critical Analytics Skills List; a subset of unique skills tagged for Tier 2 funding eligibility (the CASL threshold requires ≥50% of delivered skills to be CASL-tagged to qualify for Tier 2 CASL-route funding).

**Recommendation: Include this file.**

**Rationale:**
- This is the most significant gap in the current CDW skill catalogue for Non-WSQ proposals. The CP Form's Non-WSQ skill selection is driven by the Unique Skills list, not the TSC K&A dataset.
- **Emerging skills** represent skills that are demand-driven but not yet codified in a TSC framework. Training providers targeting growth sectors often build courses around these skills. CDW cannot currently represent them at all.
- **CASL skills** are central to Non-WSQ Tier 2 funding eligibility. The `TIER2_CASL_THRESHOLD` rule (≥50% of delivered skills must be CASL-tagged) cannot be implemented without a CASL-tagged skill list. This is a direct funding-compliance gap.
- The Unique Skills list is the authoritative source for Non-WSQ skill selection in the CP Form. Using TSC codes alone is structurally wrong for Non-WSQ proposals.

**How to use it:**
- Load as a third catalogue at startup, providing `unique_skill_name`, `skill_code`, `is_casl` (boolean), `is_emerging` (boolean), and any sector/category metadata available.
- In the TSC Browser, when `Non-WSQ CASL` is selected, present a dual-mode selector: TSC-based selection (mapped to unique skill names via File A) AND direct unique skill selection (from File B), with CASL tags prominently shown.
- Implement the `TIER2_CASL_THRESHOLD` validation rule using the `is_casl` flag.
- Show a live "CASL readiness" indicator on the Generate page showing what percentage of selected skills are CASL-tagged.

### 3.3 Summary Recommendation Table

| Data File | Currently Used | Recommended | Priority | Gap Closed |
|---|---|---|---|---|
| `jobsandskills-skillsfuture-skills-framework-dataset.xlsx` (TSC rows only) | Yes | Continue using; extend to load CCS rows | Medium | CCS support for WSQ |
| `jobsandskills-skillsfuture-skills-framework-dataset.xlsx` (CCS rows) | No — filtered out | Load CCS rows separately | Medium | CCS skill selection for WSQ |
| `jobsandskills-skillsfuture-tsc-to-unique-skills-mapping.xlsx` | No | Yes — add | High | Correct Non-WSQ CP Form skill notation |
| `jobsandskills-skillsfuture-unique-skills-list.xlsx` | No | Yes — add | High | Emerging skills, CASL tagging, Tier 2 threshold |

---

## 4. WSQ vs Non-WSQ Course Types — Structural Differences

This section summarises the structural differences that CDW must model, as mandated by the SSG CP Form guide (December 22, 2025 version).

### 4.1 Curriculum Structure

| Dimension | WSQ | Non-WSQ |
|---|---|---|
| Structural unit | Learning Unit (LU) → Learning Outcome (LO) → Topic | Day → LO → Topic |
| Skill mapping | Mandatory: map each LO/topic to TSC/CCS K&A statements | Unique Skill Name selection (not K&A) |
| K&A coverage check | Automated in CP Form: every K&A referenced ≥ once | Not applicable |
| Duration expression | Duration by LU/LO (hours/minutes per unit) | Training + assessment minutes per day, excluding breaks |
| Break rules | Not day-structured; no break-exclusion rules | Max 2 session breaks × ≤30 min (besides lunch); all other elements excluded |
| Excluded duration elements | N/A | Meal breaks, breaks >30 min, assessment time in some contexts, icebreakers, opening/closing remarks, feedback time, unsupervised practice, field visits, travel |

### 4.2 Assessment Constraints

| Dimension | WSQ | Non-WSQ |
|---|---|---|
| Minimum assessment modes | ≥ 2 distinct modes across proposal | ≥ 1 acceptable mode (with duration and rationale if claiming assessment funding) |
| MCQ restriction | MCQ is supplementary only; ≥ 2 other modes required if MCQ is present | No equivalent restriction |
| Assessment by | LO-to-mode mapping across curriculum | Day-to-mode mapping (assessment not required every day) |
| Assessor qualification | Adult Educator qualification (ACTA/ACLP) implied | Same; adult educator expectations apply |

### 4.3 Skill Taxonomy

| Dimension | WSQ | Non-WSQ CASL | Non-WSQ CEB-endorsed |
|---|---|---|---|
| Skill reference | TSC code + K&A statements | Unique Skill Name (CASL-tagged where applicable) | Unique Skill Name; sector framework endorsed by CEB |
| Funding threshold | Agency-supported / regulatory / PWM Tier 2 eligibility | ≥ 50% of skills must be CASL for Tier 2 CASL route | CEB endorsement required before SSG funding submission |
| CCS applicability | Available to CFP-appointed providers only | Not applicable | Not applicable |

### 4.4 Proposal Workflow and Gating

| Dimension | WSQ | Non-WSQ CASL | Non-WSQ CEB-endorsed |
|---|---|---|---|
| Pre-submission gate | None (WSQ 2.0 scope applies — only high standardisation / common credential courses eligible) | None (most open pathway) | CEB endorsement must be obtained before submission |
| Certification | WSQ Statement of Attainment (OpenCerts from July 2024) | Provider certificate / external body | Same as Non-WSQ |
| Post-approval change control | Tight — title/fees/duration/assessment/delivery changes require approval and may trigger re-accreditation | Looser — skill mapping can be edited for approved courses | Same as Non-WSQ; endorsement renewal may constrain changes |

### 4.5 Submission Artefacts

| Course Type | CP Form | Additional Attachments |
|---|---|---|
| WSQ (all sub-types) | Excel CP Form | CVs/credentials of trainers+assessors, copyright permissions |
| Non-WSQ CASL | Excel CP Form | OJT task analysis (if OJT component), documentary proof of qualification (below degree) or regulatory/professional framework recognition |
| Non-WSQ CEB-endorsed | Excel CP Form | CEB endorsement letter/certificate + all Non-WSQ CASL attachments |

---

## 5. Gap Analysis — What CDW Currently Supports vs What Is Needed

### 5.1 Gap Summary Matrix

| # | Area | Current State | Required State | Gap Severity |
|---|---|---|---|---|
| G1 | Unique Skills selection for Non-WSQ | Uses TSC codes for skill entry | Unique Skill Names required in CP Form for Non-WSQ | **Critical** |
| G2 | CASL tagging and Tier 2 threshold | Not implemented | ≥50% CASL threshold check; CASL flag on skills | **Critical** |
| G3 | Emerging skills in catalogue | Not available | Needed for Non-WSQ proposals using non-TSC skills | **High** |
| G4 | Non-WSQ CP Form Section 2 (Course Background) | Not populated | Background, target audience, entry requirements, funding intent (Tier 1/2) | **High** |
| G5 | Non-WSQ break/duration total-sum validation | Partial (`NONWSQ_BREAKS_RULE` per day) | Total course duration = sum of day-plan durations (CP Form consistency check) | **High** |
| G6 | CCS skill support for WSQ | CCS rows filtered out of catalogue | CCS selection required for WSQ proposals (CFP-appointed providers) | **High** |
| G7 | CEB endorsement evidence tracking | Not implemented | CEB-endorsed proposals require endorsement evidence before export | **High** |
| G8 | WSQ 2.0 scope guidance | UI shows read-only WSQ 2.0 status notice | WSQ 2.0 scope validation: only high standardisation / common credential courses should proceed via WSQ route | **Medium** |
| G9 | WSQ K&A coverage check (all K&A referenced ≥ once) | `WSQ_LO_HAS_KA` checks each LO has K or A | Full coverage: each K&A in the selected TSC must appear in the curriculum | **Medium** |
| G10 | Assessment mode vocabulary for Non-WSQ | Implemented — `NONWSQ_ASSESSMENT_MODES` active in `write_section_3()` | Non-WSQ uses different phrasing ("Written Assessment", etc.) consistent with CP Form | **Medium** |
| G11 | Section 2 — Background tab | Implemented — `write_section_2()` writes B4/B8; J4/J8 for CCS | CP Form Section 2 includes course background, target learner, funding intent | **Medium** |
| G12 | Declarations tab (Section 4) | Implemented — `write_section_4()` writes "We agree." to E6/E10–E13/E15; E16 for CCS | CP Form Section 4 declarations must be completed | **Medium** |
| G13 | WSQ FQ blended-learning module constraint | Not implemented | At least one LU must be marked blended for FQ proposals | **Medium** |
| G14 | Proposal versioning and change control | Not implemented | Immutable versions once submitted externally; diffs flag approval-required changes | **Low** |
| G15 | Attachment management | Not implemented | File upload, size/type/filename constraints (≤20 MB, ≤50 chars), attachment checklist | **Low** |
| G16 | Audit log | Not implemented | Every content change and approval action logged | **Low** |
| G17 | Multi-step internal workflow (draft → QA → compliance → sign-off) | Single-step: generate → review → export | Full workflow state machine | **Low** |
| G18 | CCS gating (CFP-appointed providers only) | Not implemented | Warning/block when CCS selected and provider not CFP-appointed | **Low** |

### 5.2 Critical Gap Detail

#### G1 — Unique Skills selection for Non-WSQ (Critical)

**Current behaviour:** CDW writes TSC code + title strings (e.g. `ICT-DIT-4010-1.1 Data Analytics`) into cells C10–C79 of the CP Form's Course Particulars sheet for all course types, including Non-WSQ.

**Required behaviour:** For Non-WSQ proposals, the CP Form expects **Unique Skill Names** in those cells, not TSC codes. The CP Form's `TSC_Skill_Codes` lookup sheet and data-validation dropdowns are structured differently for Non-WSQ skill entry.

**Impact:** Without correction, Non-WSQ exports fail the CP Form's built-in data-validation checks. Submissions will be rejected or require manual correction.

**Fix:** Load `jobsandskills-skillsfuture-tsc-to-unique-skills-mapping.xlsx` and translate TSC codes to Unique Skill Names when writing Section 1 for Non-WSQ proposals.

#### G2 — CASL tagging and Tier 2 threshold (Critical)

**Current behaviour:** CDW has no awareness of which skills are CASL-tagged. The validation rule `TIER2_CASL_THRESHOLD` is defined in the report but not implemented.

**Required behaviour:** When course type is `Non-WSQ CASL` and the provider intends Tier 2 funding, CDW must check that ≥50% of the delivered Unique Skill Names are CASL-listed. This check should surface as a live indicator during skill selection and as a blocking validation before export for Tier 2 intent.

**Impact:** Without this check, providers may submit courses that fail Tier 2 eligibility review at SSG without warning, wasting the 2–8 week processing window.

**Fix:** Load `jobsandskills-skillsfuture-unique-skills-list.xlsx` to obtain CASL flags. Implement `TIER2_CASL_THRESHOLD` validation rule in `validators.py`.

---

## 6. Recommended Enhancements to Close the Gaps

### 6.1 Data Layer Enhancements

#### 6.1.1 Extend `tsc_service.py` to support three catalogues

Refactor the service to maintain three in-memory catalogues loaded at startup:

```
_TSC_LIST         — existing TSC entries (K&A statements, proficiency levels)
_CCS_LIST         — CCS entries from TSC_CCS_K&A sheet (same file, type="ccs")
_UNIQUE_SKILLS    — Unique Skill Names with is_casl, is_emerging flags
_TSC_TO_UNIQUE    — mapping: TSC code → list of Unique Skill Names
```

New public API functions:
- `get_unique_skill(name)` → dict | None
- `get_all_unique_skills(casl_only=False, emerging_only=False)` → list[dict]
- `get_unique_skills_for_tsc(tsc_code)` → list[str]
- `get_casl_coverage(skill_names)` → float  (fraction of skills that are CASL-tagged)
- `get_all_ccs()` → list[dict]
- `get_ccs_by_code(code)` → dict | None

#### 6.1.2 Unique Skills data schema

Each Unique Skill entry should carry:

```python
{
    "unique_skill_name": str,     # Primary key in Non-WSQ CP Form
    "unique_skill_code": str,     # Code if available
    "sector": str,
    "category": str,
    "is_casl": bool,              # CASL-list membership (Tier 2 threshold)
    "is_emerging": bool,          # Emerging skill flag
    "tsc_codes": [str, ...],      # Linked TSC codes (from mapping file)
}
```

### 6.2 Skill Selection UI Enhancements

#### 6.2.1 Mode-aware TSC Browser

The TSC Browser (`/tsc/`) should adapt its skill-selection panel based on the selected course type:

**WSQ types (Singular / Integrated / Full Qualification):**
- Show TSC catalogue as today (code + title + K&A statements)
- Add optional CCS selection panel (visible to CFP-appointed providers; gated by a provider-type setting)
- Show WSQ 2.0 status notice for all WSQ course types
- Show FQ restriction notice for WSQ Full Qualification

**Non-WSQ CASL:**
- Show Unique Skills catalogue as primary selector (not TSC codes)
- Show CASL badge on each skill (green badge = CASL, grey = non-CASL)
- Show live CASL coverage indicator: "X of Y skills selected are CASL-listed (Z%)"
- Show Tier 2 readiness status: green when ≥50%, amber between 30–49%, red below 30%
- Allow filtering: "CASL only", "Emerging only", "All"
- For TSC-experienced users: retain TSC browsing with automatic translation to Unique Skill Names on selection

**Non-WSQ CEB-endorsed:**
- Same as Non-WSQ CASL for skill selection
- Add CEB endorsement evidence capture panel (see G7)

#### 6.2.2 Emerging Skills Access

When `is_emerging=True`, display an "Emerging" badge alongside the skill name in the catalogue. Emerging skills are not mapped to TSC K&A statements, so CDW should not attempt K&A mapping for them — they contribute only to the Unique Skills section of the CP Form.

### 6.3 Validation Engine Enhancements

Add the following rules to `validators.py`:

```python
# Tier 2 CASL threshold (Non-WSQ CASL, Tier 2 intent)
TIER2_CASL_THRESHOLD = 0.50  # 50% minimum

def validate_casl_threshold(unique_skill_names: list, tier2_intent: bool) -> None:
    """
    TIER2_CASL_THRESHOLD: if targeting Tier 2 via CASL route,
    ≥50% of delivered skills must be CASL-tagged.
    """

# Non-WSQ total duration consistency
def validate_nonwsq_duration_sum(day_plan: list, stated_total_minutes: int) -> None:
    """
    NONWSQ_DURATION_SUM_CHECK: total stated duration must equal
    sum of day_plan[*]["duration_minutes"].
    """

# WSQ full K&A coverage
def validate_wsq_ka_coverage(curriculum: list, tsc_ka_statements: list) -> None:
    """
    WSQ_KA_COVERAGE: every K&A statement of each selected TSC must
    appear at least once across the curriculum grid.
    """

# WSQ Full Qualification blended learning
def validate_wsq_fq_blended(learning_units: list) -> None:
    """
    WSQ_FQ_BLENDED_MODULE_PRESENT: at least one LU must be marked
    blended learning for Full Qualification proposals.
    """

# CEB endorsement gate
def validate_ceb_endorsement_present(endorsement_evidence: dict | None) -> None:
    """
    CEB_ENDORSEMENT_REQUIRED: if programme_type is CEB-endorsed,
    endorsement evidence must be attached before external submission.
    """
```

### 6.4 Course Proposal Data Model Enhancements

Extend the `Project` model with additional JSON storage columns or migrate to a richer data model:

```python
# Add to Project model (or new linked table for richer multi-step editing):

# Funding and pathway intent
_funding_intent = db.Column("funding_intent", db.Text, nullable=False, default="{}")
# {
#     "tier": "Tier 1" | "Tier 2",
#     "tier2_route": "CASL" | "CEB" | "WSQ-agency",
#     "tier2_casl_pct": float,          # computed on skill selection
#     "tier2_meets_threshold": bool
# }

# Non-WSQ day plan (separate from generated_structure for richer editing)
_day_plan = db.Column("day_plan", db.Text, nullable=False, default="[]")

# Endorsement evidence metadata
_endorsement_evidence = db.Column("endorsement_evidence", db.Text, nullable=False, default="{}")
# {
#     "type": "CEB" | "sector_agency" | "regulatory",
#     "issuer": str,
#     "valid_from": "YYYY-MM-DD",
#     "valid_to": "YYYY-MM-DD",
#     "file_ref": str
# }

# WSQ 2.0 scope evidence (placeholder — moratorium ended 30 Apr 2026; WSQ 2.0 scope applies from 1 May 2026)
_moratorium_evidence = db.Column("moratorium_evidence", db.Text, nullable=False, default="{}")
# {
#     "exception_type": "regulatory_licensing" | "pwm_targeted",
#     "agency_name": str,
#     "endorsement_file_ref": str,
#     "appointment_proof_file_ref": str
# }
```

### 6.5 Excel Export Enhancements

#### 6.5.1 Section 1 — Course Particulars (Non-WSQ skill notation fix)

```python
def write_section_1(wb, course_data):
    ...
    # For Non-WSQ: write Unique Skill Names, not TSC codes
    if is_wsq_type(course_data.get("course_type", "")):
        skills_to_write = course_data.get("tsc", [])
        for i, skill in enumerate(skills_to_write[:70]):
            value = f"{skill['code']} {skill['title']}"
            safe_cell_write(ws, f"C{10 + i}", value)
    else:
        unique_skills = course_data.get("unique_skills", [])
        for i, skill_name in enumerate(unique_skills[:70]):
            safe_cell_write(ws, f"C{10 + i}", skill_name)
```

#### 6.5.2 Section 2 — Background Tab

Write course background details into the CP Form's second tab (if it exists in the template). Fields to populate:
- Course rationale / background
- Target audience / learner profile
- Pre-requisite knowledge
- Entry requirements
- Funding intent (Tier 1 / Tier 2 / not applicable)

#### 6.5.3 Section 4 — Declarations Tab

Write applicable declarations as a checklist with applicability rules derived from course type. Populate:
- Training site address(es)
- Assessment site address(es)
- LMS details (for e-learning components)
- Trainer/assessor qualification confirmation checkboxes

#### 6.5.4 Non-WSQ assessment vocabulary alignment

Update `VALID_ASSESSMENT_MODES` to include Non-WSQ-appropriate phrasing and align with actual CP Form dropdown options for the non-WSQ sheet.

### 6.6 Generate Page Enhancements

Add a **Funding Intent** panel to the Generate page (Step 2):
- Dropdown: `Not specified` / `Tier 1` / `Tier 2 — CASL route` / `Tier 2 — CEB-endorsed` / `Tier 2 — WSQ Agency-supported`
- When `Tier 2 — CASL route` is selected, show live CASL threshold indicator
- When `Tier 2 — CEB-endorsed` is selected, show endorsement evidence checklist and block export until evidence is recorded

### 6.7 WSQ 2.0 Scope Guidance

WSQ applications reopened from 1 May 2026 under the narrower WSQ 2.0 scope. The current read-only status notice should be upgraded to an interactive scope-check in a future release:

1. When course type is `WSQ Singular` or `WSQ Integrated`: show WSQ 2.0 scope checklist
   - `[ ] High skills standardisation` or `[ ] Common credential recognition`
   - Prompt user to consider Non-WSQ CASL if neither criterion is met
2. Route guidance matrix (Non-WSQ CASL / Non-WSQ CEB-endorsed / WSQ 2.0) should be surfaced at the point of course type selection

---

## 7. Course Proposal Excel Output Specification

The output artefact is the SSG Excel-based Course Proposal Form (`course_proposal_form_22dec2025.xlsx`). CDW must pre-fill all mandatory input cells while preserving all formulas, data validations, and auto-summary calculations.

### 7.1 Template Sheet Structure

The template contains the following sheets relevant to CDW output:

| Sheet | Purpose | CDW writes | Status |
|---|---|---|---|
| `1 - Course Particulars` | Course metadata + skill codes | Course title, type, about, skills (C3–C79) | Implemented (partial — see G1) |
| `2 - Background` | Course background, audience, prerequisites | Rationale, target learner, entry requirements | **Not yet implemented** |
| `3 - Instructional Design` | Curriculum grid (WSQ) or day plan (Non-WSQ) | LU/LO/K&A or Day/Duration/LO/Topic | Implemented |
| `3 - Methodologies` | Instructional and assessment methods | IM, duration, MoT, assessment mode, rationale | Implemented |
| `4 - Declarations` | Compliance declarations and site addresses | Training site, assessment site, declarations | **Not yet implemented** |
| `Summary` (auto-calculated) | CP Form auto-checks and summaries | (formula-driven; CDW does not write) | N/A |

### 7.2 Section 1 — Course Particulars Field Mapping

| Cell | Field | WSQ | Non-WSQ | Validation |
|---|---|---|---|---|
| C3 | Course Title | Required | Required | Non-empty, ≤ 255 chars |
| C4 | Course Type | WSQ Singular / Integrated / Full Qualification | Non-WSQ CASL / Non-WSQ CEB-endorsed | Must match CP Form dropdown values |
| C6 | About This Course | Required | Required | Non-empty |
| C7 | What You'll Learn | Required | Required | Non-empty |
| C10–C79 | TSC/Skill codes | TSC code + title (e.g. `ICT-DIT-4010-1.1 Data Analytics`) | **Unique Skill Name** (e.g. `Data Analytics`) | Max 70 skills |

### 7.3 Section 3 — Instructional Design Field Mapping (WSQ)

Data rows start at row 15; named ranges `all_LU`, `all_LO`, `all_KA`, `all_assess`.

| Column | Field | Notes |
|---|---|---|
| B | LU# | e.g. `LU1` |
| C | Learning Unit name | Descriptive title |
| D | LO# | e.g. `LO1` |
| E | Learning Outcome description | Full LO statement |
| F | Topic | Topic title / reference |
| G | K&A Statement | K statement (knowledge row) or A statement (ability row) |
| H | Mode of Assessment | Must be in CP Form dropdown: Written Exam, Practical Exam, Project, Demonstration, Role Play, Online Test, Assignments |

All Knowledge (K) rows are written first (in LO order), followed by all Ability (A) rows (in LO order). This means row 15 through row 15+N-1 contain all K statements, and the subsequent rows contain all A statements — not one K/A pair per LO.

### 7.4 Section 3 — Instructional Design Field Mapping (Non-WSQ Day Plan)

| Column | Field | Notes |
|---|---|---|
| B | Day | `Day 1`, `Day 2`, etc. |
| C | Duration (minutes) | Training + assessment minutes, **excluding breaks** |
| D | LO# | e.g. `LO1` |
| E | Learning Outcome description | Full LO statement |
| F | Topic | Topic title |
| H | Mode of Assessment | Non-WSQ assessment vocabulary; may be empty for training-only days |

Break minutes are tracked in CDW's data model but are **not written to the sheet** (the CP Form's duration field represents net training time; breaks are an exclusion).

### 7.5 Section 3 — Methodologies Field Mapping

Data rows start at row 7.

| Column | Field | Valid values |
|---|---|---|
| B | LU# | Must match LU# values in Instructional Design |
| C | Instructional Method | e.g. Lecturing, Discussion, Case Study, Role Play |
| D | Instructional Duration (minutes) | Integer ≥ 1 |
| E | Mode of Training | Classroom Facilitated Training, Synchronous E-learning, Asynchronous E-learning, Work-based / Workplace learning, On-the-Job Training |
| H | Rationale for IM | Free text |
| J | LO/LU reference (assessment) | LO or LU identifier |
| K | Mode of Assessment | Same vocabulary as Instructional Design assessment column |
| L | Assessment Duration (minutes) | Integer ≥ 1 |
| M | # of Assessors | Integer ≥ 1 |
| N | # of Candidates | Integer ≥ 1 |
| O | Assessment rationale | Free text |

### 7.6 Export Filename Convention

Exports should be named following the pattern:

```
CP_<CourseType>_<YYYYMMDD_HHMMSS>.xlsx
```

Examples:
- `CP_NonWSQ_CASL_20260330_143022.xlsx`
- `CP_WSQ_Singular_20260330_143022.xlsx`

Filenames must not exceed 50 characters (SSG file upload constraint). The current implementation uses `generated_<timestamp>.xlsx` which should be updated to include the course type prefix.

---

## 8. Data Model Extensions

### 8.1 Recommended `Project` Model Extensions

The existing `Project` model stores content as JSON blobs. The following extensions are recommended to support the full proposal lifecycle:

```
Project (extended)
├── id                      — existing primary key
├── user_id                 — existing FK to User
├── name                    — existing
├── course_type             — NEW: denormalised string for fast filtering
├── current_step            — existing; extend with new states (see §8.2)
├── status                  — existing
├── _selected_tsc_codes     — existing: TSC codes (WSQ proposals)
├── _selected_unique_skills — NEW: Unique Skill Names (Non-WSQ proposals)
├── _generated_content      — existing
├── _generated_structure    — existing
├── _edited_content         — existing
├── _day_plan               — NEW: Non-WSQ day plan (separate for edit flow)
├── _funding_intent         — NEW: tier, route, CASL coverage
├── _endorsement_evidence   — NEW: CEB/sector endorsement metadata
├── _moratorium_evidence    — NEW: WSQ exception evidence metadata
├── created_at              — existing
└── updated_at              — existing
```

### 8.2 Extended Workflow States

Extend `current_step` values to support the fuller lifecycle:

| State | Description |
|---|---|
| `(None)` | New draft, no TSCs selected |
| `tsc_selected` | TSCs / unique skills selected; generation not yet run |
| `generated` | AI generation complete; proposal ready for review |
| `reviewed` | Internal review done; content edits saved |
| `endorsed` | CEB endorsement evidence attached (if required) |
| `ready_to_submit` | All validations pass; CP Form export ready |
| `completed` | Exported and/or submitted externally |

### 8.3 Unique Skills Storage

For Non-WSQ proposals, add a `_selected_unique_skills` column analogous to `_selected_tsc_codes`:

```python
@property
def unique_skills(self) -> List[str]:
    """Return the selected Unique Skill Names as a Python list."""
    ...

@unique_skills.setter
def unique_skills(self, names: List[str]) -> None:
    ...
```

---

## 9. Validation Rules Specification

### 9.1 Cross-cutting Rules

| Rule ID | Description | When enforced |
|---|---|---|
| `FILE_SIZE_LIMIT` | Attachments must be ≤ 20 MB | On file upload |
| `FILENAME_LENGTH` | Filenames must be ≤ 50 characters | On file upload and export |
| `COURSE_TYPE_REQUIRED` | Course type must be one of the five granular types | On project creation |
| `MIN_ONE_SKILL` | At least one TSC code or Unique Skill Name must be selected | Before generation |

### 9.2 WSQ-specific Rules

| Rule ID | Description | Current status | Priority |
|---|---|---|---|
| `WSQ_LO_HAS_KA` | Each LO must map to at least one K or A statement | ✅ Implemented | — |
| `WSQ_MIN_ASSESSMENT_MODES` | ≥ 2 distinct assessment modes across proposal | ✅ Implemented | — |
| `WSQ_MCQ_SUPPLEMENTARY_ONLY` | If MCQ present, ≥ 2 other modes required | ✅ Implemented | — |
| `WSQ_KA_COVERAGE` | Every K&A statement of each selected TSC referenced ≥ once in curriculum | ❌ Not implemented | Medium |
| `WSQ_FQ_BLENDED_MODULE_PRESENT` | At least one LU marked blended for Full Qualification proposals | ❌ Not implemented | Medium |
| `WSQ_MORATORIUM_EXCEPTION_GATE` | Exception evidence required during moratorium for new WSQ modular courses | ❌ Not applicable (moratorium ended 30 Apr 2026) | — |
| `WSQ_CHANGE_CONTROL_FLAG` | Post-approval changes to key fields require new version + approval flag | ❌ Not implemented | Low |

### 9.3 Non-WSQ-specific Rules

| Rule ID | Description | Current status | Priority |
|---|---|---|---|
| `NONWSQ_PROGRAM_TYPE_REQUIRED` | Programme type must be CASL or CEB-endorsed | ✅ Implemented | — |
| `NONWSQ_BREAKS_RULE` | Per-day session breaks ≤ 60 min (2 × ≤30 min besides lunch) | ✅ Implemented | — |
| `NONWSQ_DURATION_NONNEG` | `duration_minutes` per day ≥ 0 | ✅ Implemented | — |
| `NONWSQ_DURATION_SUM_CHECK` | Total course duration = sum of day-plan durations | ❌ Not implemented | High |
| `NONWSQ_MIN_ASSESSMENT` | At least one assessment mode defined if assessment-funded | ❌ Not implemented | Medium |
| `NONWSQ_CERTIFIABILITY_EVIDENCE` | Documentary proof of qualification or regulatory recognition required | ❌ Not implemented | Medium |
| `TIER2_CASL_THRESHOLD` | ≥ 50% of skills must be CASL-tagged for Tier 2 CASL route | ❌ Not implemented | Critical |
| `CEB_ENDORSEMENT_REQUIRED` | CEB endorsement evidence required before export for CEB-endorsed proposals | ❌ Not implemented | High |
| `NONWSQ_UNIQUE_SKILL_NOTATION` | Non-WSQ proposals must use Unique Skill Names, not TSC codes, in skill section | ❌ Not implemented | Critical |

### 9.4 Validation Enforcement Points

| Enforcement Point | Rules Applied |
|---|---|
| Step 1 (skill selection) | `MIN_ONE_SKILL`, `TIER2_CASL_THRESHOLD` (advisory) |
| Step 2 (generate form submit) | `COURSE_TYPE_REQUIRED`, `NONWSQ_PROGRAM_TYPE_REQUIRED` |
| Step 3 (review) | `WSQ_LO_HAS_KA`, `WSQ_MIN_ASSESSMENT_MODES`, `WSQ_MCQ_SUPPLEMENTARY_ONLY`, `WSQ_KA_COVERAGE`, `NONWSQ_BREAKS_RULE`, `NONWSQ_DURATION_SUM_CHECK` |
| Export trigger | `CEB_ENDORSEMENT_REQUIRED`, `NONWSQ_CERTIFIABILITY_EVIDENCE`, `FILE_SIZE_LIMIT`, `FILENAME_LENGTH`, `NONWSQ_UNIQUE_SKILL_NOTATION` |

---

## 10. AI Generation Specification

### 10.1 Current AI Architecture

- **Provider:** OpenAI (model: `gpt-4o-mini`)
- **System prompts:** Two distinct prompts — `_SYSTEM_PROMPT_WSQ` and `_SYSTEM_PROMPT_NONWSQ`
- **Fallback:** Rule-based mock (`_mock_generate`) when no API key or on any failure
- **Input:** All ability and knowledge statements per TSC; compact JSON payload
- **Output schema:** `course_title`, `learning_units`, `assessment_strategy`, `duration_hours`, `lu_sequencing_rationale`, `ccs_thematic_focus`, `ccs_experiential_learning` (plus `about`, `learning_points`, `background`, `target_audience`, `prerequisites`, `entry_requirements`, `methodologies`)

### 10.1a Mock Generation Rules

- One learning outcome (LO) generated per K/A statement — total LO count equals total K+A count
- Bloom's taxonomy level capped to TSC proficiency level (e.g. Level 1 max = Remember)
- Ability statements whose leading verb is a knowledge-level Bloom verb (Understand, Remember, Recall, Know) are classified as K-type with `bloom_level` derived from that verb, not from the TSC proficiency cap — this correctly reflects intent-knowledge statements that happen to be written as ability items
- `_knowledge_to_lo()` avoids double-prefixing topics that already start with an action verb (including knowledge-level verbs)
- **ABCD framework:** Every LO statement is formatted using the ABCD pedagogical framework — see §10.1c below
- LOs are grouped into themed learning units via keyword frequency clustering (`_group_los_by_theme`)
- `lu_sequencing_rationale`, `ccs_thematic_focus`, `ccs_experiential_learning` fields are always present in output (empty string when not applicable)

### 10.1b AI Payload Pre-processing (`_build_user_message`)

Before sending TSC data to the real AI (OpenAI), `_build_user_message()` reclassifies ability statements whose leading verb is a knowledge-level Bloom word (Understand / Remember / Recall / Know) into the `knowledge_statements` list in the JSON payload.

**Rationale:** The AI prompt instructs that `ability_statements` must produce Apply/Analyse/Evaluate/Create outcomes. An ability statement like "Understand how various processes are related" contradicts this rule, causing the AI to silently omit the item. By moving such statements to `knowledge_statements` before the API call, the AI correctly generates a Knowledge-type LO (bloom = Remember/Understand) for each one — matching the mock's classification logic and preserving 1:1 K/A coverage.

This reclassification is consistent with §10.1a: both the mock and the real AI path treat these as K-type items.

### 10.1c ABCD Learning Objective Framework

All CDW-generated Learning Outcomes follow the ABCD pedagogical framework to ensure they are specific, observable, and measurable:

| Component | Role | Notes |
|-----------|------|-------|
| **A — Audience** | Who will demonstrate the outcome | Implicit (the course participant); not added to the statement text to keep it concise |
| **B — Behavior** | What the learner will do | An action verb from Bloom's Taxonomy followed by the skill/knowledge content derived from the K/A item |
| **C — Condition** | Under what conditions | A contextual phrase introduced by "Given …" describing the resources, tools, or scenario provided |
| **D — Degree** | How well / to what standard | A performance standard or quality criterion appended at the end of the statement |

**Statement format:** `Given [C], [action verb] [content] [D]`

> **Casing note:** The action verb's first character is automatically lowercased when the statement is wrapped in the ABCD format (e.g. "Apply …" becomes "Given …, apply …"), so that the full sentence reads naturally after the "Given …" prefix.

**Examples:**
- Ability (Apply): `"Given a practical workplace scenario, apply process improvement techniques correctly and in accordance with workplace requirements and procedures"`
- Ability (Analyse): `"Given a provided scenario with relevant data, analyse workflow bottlenecks systematically and methodically, based on defined evaluation criteria"`
- Knowledge (Understand): `"Given provided resources and documentation, explain the principles of data governance clearly and correctly, according to the provided framework"`
- Knowledge (Remember): `"Given reference materials and job aids, describe the concept of risk accurately and completely, without omission of key principles"`

**Implementation:**

- The rule-based mock generator (`_mock_generate`) applies `_apply_abcd_format()` to every LO statement after verb normalisation, Bloom's level capping, and weak verb replacement
- Non-measurable "weak" verbs (`understand`, `know`, `learn`, `appreciate`) in K/A statement text are replaced with assessable Bloom-aligned verbs by `_replace_weak_verb()` before ABCD formatting; the replacement verb is level-aware (e.g. "understand" → "recognise" at Level 1, "analyse" at Level 4)
- LO quality can be evaluated with `_score_lo_quality()`, which checks for the presence of a condition ("Given …"), a measurable Bloom verb, the absence of banned weak verbs (extracted from the behaviour clause after the first comma for ABCD-formatted statements), and a degree phrase — returning a score of 0–4
- The AI system prompts (`_SYSTEM_PROMPT_WSQ`, `_SYSTEM_PROMPT_NONWSQ`) include explicit ABCD requirements with format specification and examples
- User-provided seed outcomes (creative mode) and custom competency outcomes are left unchanged — only CDW-generated LOs are ABCD-formatted
- Condition and degree phrase words are added to `_STOP_WORDS` to prevent them from interfering with the keyword-frequency theme clustering (`_group_los_by_theme`)

### 10.2 WSQ Prompt Requirements (Current — Met)

- Group TSCs into 1–6 logical learning units
- Each unit: 2–6 LOs mapped to K&A statements
- Bloom's taxonomy level matched to proficiency level
- ≥ 2 distinct assessment modes; MCQ supplementary only
- Duration: 4–8 hours per TSC (realistic estimate)

### 10.3 Non-WSQ Prompt Requirements (Current — Partial)

**Currently implemented:**
- Day-based structure implied by `_build_day_plan()` post-processing
- Break exclusions noted in prompt
- ≥ 1 assessment mode with duration

**Not yet implemented in prompt:**
- Unique Skill Names as the skills vocabulary (currently TSC codes only)
- CASL coverage awareness
- Duration breakdown per day (not just total hours)
- Assessment-by-day structure (assessment is appended to last day by default)
- Funding intent context (Tier 1 vs Tier 2 CASL vs CEB)

### 10.4 Recommended Prompt Enhancements

**Non-WSQ prompt additions:**
```
- Use Unique Skill Names from the provided skills list, not TSC codes.
- For each day, specify duration_minutes (training time excluding breaks).
- Distribute assessment across days where appropriate, not only on the last day.
- Include funding_context in your output: {"tier": "Tier 2", "route": "CASL", "casl_coverage_pct": float}.
- Apply CEB endorsement notes if programme_type is "CEB-endorsed".
```

**WSQ prompt additions:**
```
- For WSQ Full Qualification proposals, mark at least one LU as blended learning.
- Cover all K&A statements provided in the input at least once in the curriculum grid.
```

### 10.5 Model Selection Recommendation

The current `gpt-4o-mini` model is appropriate for cost-effective generation. For providers needing higher-quality, more contextually nuanced proposals (e.g. WSQ Full Qualification with complex K&A coverage), an upgrade path to `gpt-4o` or `gpt-4-turbo` should be configurable via environment variable:

```
OPENAI_MODEL=gpt-4o-mini   # default
OPENAI_MODEL=gpt-4o        # higher quality
```

---

## 11. Feature Roadmap

### Phase 1 — Critical Fixes (Unblocking Non-WSQ Correctness)

These changes are required to produce a valid Non-WSQ CP Form export.

| Feature | Gap(s) closed | Notes |
|---|---|---|
| Load `unique-skills-list.xlsx` into catalogue | G1, G2, G3 | Includes CASL tags and emerging skills |
| Load `tsc-to-unique-skills-mapping.xlsx` | G1 | Translates TSC selections to Unique Skill Names |
| Fix Non-WSQ CP Form skill notation (write Unique Skill Names) | G1 | `write_section_1` Non-WSQ branch |
| Implement `TIER2_CASL_THRESHOLD` validation | G2 | Advisory during selection; blocking only when Tier 2 CASL intent declared |
| Extend TSC Browser for Unique Skills selection in Non-WSQ mode | G1, G2, G3 | CASL badges, live coverage indicator |

### Phase 2 — Compliance Completeness

| Feature | Gap(s) closed | Notes |
|---|---|---|
| Implement `NONWSQ_DURATION_SUM_CHECK` | G5 | Total = sum of day-plan durations |
| Implement `WSQ_KA_COVERAGE` rule | G9 | Every K&A referenced ≥ once |
| CEB endorsement evidence capture and `CEB_ENDORSEMENT_REQUIRED` gate | G7 | Block export until evidence recorded |
| WSQ 2.0 scope guidance notice | G8 | Informational notice; interactive scope-check in future |
| ~~Non-WSQ assessment vocabulary alignment~~ | G10 | ~~Update `VALID_ASSESSMENT_MODES` for Non-WSQ~~ — **Done** |
| Add Funding Intent field to Generate page | G4 | Tier 1 / Tier 2 CASL / CEB / WSQ-agency selector |
| ~~Export filename convention update~~ | — | ~~Include course type prefix, enforce 50-char limit~~ — **Done** |

### Phase 3 — CP Form Completeness

| Feature | Gap(s) closed | Notes |
|---|---|---|
| ~~Write Section 2 (Background tab) in CP Form~~ | G11 | ~~Rationale, target learner, entry requirements, funding intent~~ — **Done** |
| ~~Write Section 4 (Declarations tab) in CP Form~~ | G12 | ~~Training/assessment site, compliance declarations~~ — **Done** |
| WSQ FQ blended-learning validation | G13 | `WSQ_FQ_BLENDED_MODULE_PRESENT` |
| CCS support for WSQ proposals | G6 | Load CCS rows; CCS selection for CFP-appointed providers |
| Proposal versioning (immutable once submitted) | G14 | New version on post-submission edits; diff-based change detection |

### Phase 4 — Advanced Workflow and Audit

| Feature | Gap(s) closed | Notes |
|---|---|---|
| Attachment management (upload, size/type/filename) | G15 | Submission pack generation |
| Audit log (content changes + approvals) | G16 | Per-project event log |
| Multi-step internal workflow (draft → QA → compliance → sign-off) | G17 | Workflow state machine |
| CCS gating (CFP-appointed provider check) | G18 | Provider-type configuration |

---

## 12. Security and Compliance Considerations

### 12.1 Existing Security Controls

| Control | Status |
|---|---|
| HTML escaping of all user-supplied text (`sanitize_text`) | ✅ Implemented |
| SQLAlchemy parameterised queries (no raw SQL) | ✅ Inherent to ORM |
| Server-side session for TSC code and course type (not user-supplied) | ✅ Implemented |
| Ownership check on all project access/modification routes | ✅ Implemented |
| Werkzeug password hashing (bcrypt) | ✅ Implemented |
| `SECRET_KEY` must be set before deployment | ✅ Documented |
| CSRF protection | ❌ Not yet implemented (Flask-WTF recommended) |

### 12.2 Compliance Record-keeping Obligations

CDW does not currently implement record retention or audit logging. For funded providers, SSG's Terms for Training Providers require:

| Obligation | Retention period | CDW support needed |
|---|---|---|
| Training artefacts (attendance, assessments, invoices) | 3 years | Phase 4: document vault |
| Marketing materials | 3 years | Phase 4: attachment management |
| Response to regulator request | Within 14 days | Phase 4: evidence pack generator |
| Assessment results submission (WSQ OpenCerts) | Within 14 days of course end | Out-of-scope for CDW (TMS/TPGateway function) |

### 12.3 Data Sensitivity

The skills catalogue files (`jobsandskills-skillsfuture-*.xlsx`) are publicly available datasets from SkillsFuture Singapore. They contain no personal data and may be bundled with the application.

Course proposal content, including course titles, curriculum details, and trainer credentials, constitutes proprietary training design information and should be treated accordingly in any deployment that uses cloud storage.

OpenAI API keys must remain in environment variables and must never be committed to source code or stored in the database. The current implementation correctly reads `OPENAI_API_KEY` from the environment only.

---

*End of CDW Application Specification v1.0*
