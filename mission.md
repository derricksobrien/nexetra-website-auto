# Nexetra Course Automation Mission

## Mission Name
**PROJECT ATLAS**  
_Automated Course Extraction, Normalization, and Publication System_

---

## Mission Objective (High-Level Goal)

Design and implement an automated, overnight-capable system that:

1. Ingests publicly available training/course outline URLs from external websites
2. Extracts relevant educational structure and concepts (not marketing copy)
3. Reduces and normalizes the extracted content into Nexetra’s standard course format
4. Creates a dedicated GitHub repository for each course
5. Publishes each course as a GitHub Pages site (github.io)
6. Verifies that each generated site is live, accessible, and structurally correct
7. Produces a clear success report OR a detailed error log for review

This system must be:
- Repeatable
- Auditable
- Deterministic
- Capable of running unattended (“overnight” execution)
- Safe for business use (no uncontrolled autonomous actions)

---

## Guiding Principles

- **Automation before autonomy**  
  The system is pipeline-driven; agent reasoning supports decisions but does not control execution.

- **Transformative content only**  
  Content is extracted structurally and rewritten into Nexetra originals. No direct copying.

- **Fail forward**  
  Errors are isolated per course and logged without stopping the entire mission.

- **Version control is the source of truth**  
  Every output is traceable to a Git commit.

---

## Mission Architecture Overview
Source URLs
↓
Extraction Module
↓
Reduction & Normalization Module
↓
Course Formatting Module
↓
GitHub Repository Creation
↓
GitHub Pages Enablement
↓
Validation & Health Checks
↓
Mission Report (Success / Error Log)


---

## Mission Phases (Apollo-Style Breakdown)

### PHASE 0 — Mission Planning & Constraints
**Goal:** Define the boundaries of what the system will and will not do.

Success Criteria:
- Final course schema defined
- Standard Markdown output format agreed upon
- GitHub org/user identified
- Personal Access Token strategy defined

Deliverables:
- Course outline schema (`course_template.yml`)
- Markdown page template (`course_page.md.j2`)

---

### PHASE 1 — Source Ingestion
**Goal:** Reliably ingest and manage a list of external source URLs.

Success Criteria:
- Source list stored in structured config file
- Each source assigned a stable course ID
- Metadata preserved (vendor, topic, notes)

Deliverables:
- `sources.yml`
- Source validation logic (reachable, HTML available)

---

### PHASE 2 — Content Extraction
**Goal:** Extract structural educational signals from source pages.

Tasks:
- Fetch HTML
- Strip navigation, footer, ads
- Identify headings, lists, learning outcomes, modules

Success Criteria:
- Extracted content stored as raw, unopinionated data
- No formatting assumptions yet

Deliverables:
- Raw extraction JSON per course
- Extraction log per URL

---

### PHASE 3 — Reduction & Normalization
**Goal:** Convert raw extracted data into Nexetra’s course model.

Tasks:
- Remove marketing language
- Deduplicate concepts
- Rewrite concepts into neutral, original phrasing
- Map content to Nexetra fields

Success Criteria:
- Output conforms to schema
- Content is clearly original and vendor-neutral
- Missing fields are explicitly noted

Deliverables:
- Normalized course data per course
- Reduction confidence notes or flags

---

### PHASE 4 — Course Formatting
**Goal:** Produce a clean, consistent course site from normalized data.

Tasks:
- Render Markdown using templates
- Generate GitHub Pages config
- Add optional metadata (`README`, `course.yml`)

Success Criteria:
- One folder per course
- Human-readable Markdown
- GitHub Pages compatible structure

Deliverables:
- Course output directory
- Render logs

---

### PHASE 5 — GitHub Publication
**Goal:** Turn formatted courses into live GitHub repositories and Pages.

Tasks:
- Create repo via GitHub API
- Commit content
- Enable GitHub Pages
- Capture public URLs

Success Criteria:
- Repo exists and is accessible
- Pages build succeeds
- URL resolves publicly

Deliverables:
- Repo URL
- GitHub Pages URL
- Publication log

---

### PHASE 6 — Validation & Health Checks
**Goal:** Ensure each published course site actually works.

Validation Checks:
- HTTP 200 response
- Page contains course title
- No GitHub build error messages
- Optional: content length threshold

Success Criteria:
- Course marked SUCCESS only after validation
- Automatic retry window before failure declaration

Deliverables:
- Validation result per course
- Retry attempts logged

---

### PHASE 7 — Mission Report & Sign-Off
**Goal:** Provide clear, actionable results after overnight execution.

Outputs:
- ✅ Success summary (all working courses)
- ❌ Error log (course ID, failure stage, error message)
- 📊 Execution metadata (duration, counts)

Deliverables:
- `mission_report.json`
- `error_log.json`

---

## Non-Goals (Explicitly Out of Scope for Initial Mission)

- Online course booking
- Payments or scheduling
- LMS integration
- Slide deck generation
- Video or lab automation

These may be addressed in future missions (e.g., PROJECT ORION).

---

## Success Definition (Mission Complete)

The mission is considered successful when:

- At least one full end-to-end run completes unattended
- Generated GitHub Pages sites are live and valid
- Errors (if any) are clear, isolated, and reviewable
- The system can be safely rerun with new sources

---

## Next Immediate Steps

1. Initialize repository in VS Code
2. Commit this `MISSION.md`
3. Define final course outline schema
4. Implement a minimal end-to-end pipeline using a single test URL


How to use this in VS Code (quick)

Open VS Code
Create a new folder (e.g. nexetra-course-agent)
Create MISSION.md
Paste the content above
Initialize git:
Shellgit initgit add MISSION.mdgit commit -m "Define Project Atlas mission and phases"Show more lines


This gives you a north star you can always come back to.

If you want, next I can help you:

Turn each mission phase into GitHub issues
Create a PHASE 1 implementation checklist
Draft the course outline schema
Create a minimal runnable skeleton repo

Just tell me which one you want to tackle first.
Provide your feedback on BizChat