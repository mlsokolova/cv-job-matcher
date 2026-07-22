---
name: match-cv-to-job
description: >-
  Match the candidate's experience to a job description and generate a tailored
  job profile, CV (.doc/.pdf), and application history row. Candidate identity,
  paths, and CV rules come from conf/conf.yaml. Use when the user asks to apply
  SKILL.md, prepare or regenerate a CV, apply to target jobs, or gives a job URL
  or company name.
---

**Rule:** Treat this skill as a complete workflow. On trigger: load config → **bootstrap experience corpus if missing** → research → match → write job_profile → generate tailored CV (doc + pdf) → update history → verify. Ask the user only if a required input is missing or a tool fails after retry.

# Match CV to a Job Description

## Config (required first step)

Before any other step, read `conf/conf.yaml` (see `paths.conf`). All candidate identity, filesystem paths, CV limits, and UNO settings come from that file. **Do not hardcode** the candidate name, contact details, portfolio links, directory paths, filename slug, or UNO port in this skill or in ad-hoc scripts — load them from config.

**Experience selection is not configured.** Which roles appear on the CV, which bullets to keep, which skills to highlight, and which stories to weave in must be **inferred during each SKILL run** from the job description + files under `paths.experience_dir` (and stories under `paths.stories_glob`). Do not use a fixed role list, do not copy experience blocks from previous company CVs or from hardcoded `JOBS` arrays in old scripts.

Key fields:

| Config key | Purpose |
|------------|---------|
| `name`, `name_slug` | Candidate display name (`{{ conf.Name }}`); CV filename prefix |
| `contacts`, `portfolio` | Contacts frame values → blue hyperlinks; portfolio only if template has markers |
| `paths.*` | Applications (CV sources), experience, stories, templates, CVs dir, history ODS, job queue |
| `cv.*` | Soft/hard skill counts, role/bullet limits, single-page rule |
| `generation.uno_port` | LibreOffice UNO socket port |

If a key is missing, stop and ask the user to add it to `conf/conf.yaml`.

## Experience corpus bootstrap (first iteration — if missing)

Run this **once after loading config** and **before** job research/matching, when experience content does not yet exist.

**When to run (any of these):**

- `paths.experience_dir` is missing or empty
- No files match `paths.experience_md_glob`, or those `.md` files lack an **Essential** section
- Matching `.txt` files under `paths.experience_txt_glob` are missing for the roles that should exist

**When to skip:** Usable paired corpus already present (`.md` with Essential/Stack metadata + `.txt` with Responsibilities). Do **not** regenerate or overwrite existing experience files unless the user explicitly asks to rebuild them.

**Source CVs:** All candidate CV `.doc` / `.docx` under `paths.applications_dir`. Skip templates, policies, interview kits, and unrelated docs (e.g. names containing `template`, `privacy`, `policy`, `interview`, Hebrew תבנית / אתגרים, `free-cv`, `job_search`). Prefer files that look like the candidate’s CVs (name / slug from config).

### Bootstrap steps (in order)

1. **Extract roles into `.txt` files**  
   From every eligible CV, extract work experiences. Write one file per role into `paths.experience_dir`:
   - Filename: `<company>-<start>-<end>.txt`  
     Example: `Acme-2019.12-2023.02.txt`  
     Periods use `YYYY.MM`. Company slug: ASCII, words joined with `-`.
   - Deduplicate by company + period; when CVs overlap, keep the richest content and merge bullets (below).
   - Create `paths.experience_dir` if needed.

2. **Fill Responsibilities from all CVs**  
   Extract **all** responsibility / bullet lines for each role from the CV corpus and add them under a **Responsibilities** section in that role’s `.txt`. Merge across CVs; keep the full noisy list (raw material). Do not invent duties that never appear in any CV.

3. **Add Essential (do not replace Responsibilities)**  
   Analyse Responsibilities in each `.txt`. Add a separate **Essential** chapter with a short list of **really unique, essential, well-defined** items. Use **exceptionally professional** language.  
   - **Do not** replace or delete the Responsibilities chapter — only **add** Essential.  
   - Deduplicate near-duplicates; drop fragments, typos-as-bullets, and noise.  
   - Preserve Stack / Project / Description / Technologies metadata from CVs when present.

4. **Create standardized `.md` (no Responsibilities)**  
   For each `.txt`, write a matching `.md` with the same stem, standardized structure:

   ```markdown
   # {Role / Company title}

   | Field | Value |
   | --- | --- |
   | **Company** | … |
   | **Period** | YYYY.MM - YYYY.MM |
   | **Location** | … |   <!-- if known -->
   | **Position** | … |

   ## Description   <!-- if present -->
   ## Project       <!-- if present -->
   ## Stack         <!-- if present -->
   ## Team          <!-- if present -->

   ## Essential
   - …

   ## Technologies and Tools   <!-- if present -->
   - …
   ```

   **Do not** include a Responsibilities chapter in the `.md` (Responsibilities stay only in `.txt`). Essential bullets in `.md` must match the Essential chapter in the `.txt`.

5. **Then continue** the normal pipeline (job queue → match → CV).

If `paths.applications_dir` has no usable CVs and experience is still missing, stop and ask the user for CV sources or a pre-built `experience/` corpus.

## When to run (autonomous)

When the user says any of: "apply SKILL.md", "prepare CV for …", "regenerate CV(s)", "apply to all targets", or gives a job URL or company name:

- Execute the full pipeline end-to-end without asking for confirmation (including experience bootstrap if needed).
- Do not stop after analysis only; always write all output files and update the application history file at `paths.application_history`.
- If multiple jobs are mentioned (e.g. "all 5 positions" or "apply to all targets"), process every job in one run.
- Use today's date (`YYYY-MM-DD`) for `job_profile` filenames and history rows.
- Replace existing files under `{{ paths.cvs_dir }}/{{ company }}/` for that application.

## Job queue

- Primary list: file at `paths.target_jobs` (fields: `company`, `job_title`, `job_name`, `url`).
- If the user says "apply to all targets", read that file and process each entry.
- If the user gives one URL or company name, process only that entry (add to the queue file if missing).
- `job_name` slug: words from the job title joined with underscores, ASCII only (e.g. `Software_Data_Engineer_Data_Platform`).

## Mandatory inputs (read before writing)

0. Ensure experience corpus exists (see **Experience corpus bootstrap**); generate it if missing, then proceed.
1. Fetch and read the full job description (URL, pasted text, or local file under `jobs/`).
2. Research the **company** beyond the job ad (news, LinkedIn, Crunchbase, Built In company page, press releases). Note organizational context for **Company challenges** (see below).
3. Read **all** files matching `paths.experience_md_glob` (Essential and Stack sections) — full corpus for inference.
4. Infer which roles belong on this CV (see Experience usage for CV). Then read `paths.experience_txt_glob` Responsibilities for those selected roles.
5. Read files matching `paths.stories_glob`; weave 1–2 concrete stories only where they support the inferred match.
6. Use templates at `paths.job_profile_template` and `paths.cv_template`.

## Job analysis and matching

When reviewing the job description:

- Pay attention to keywords and required stack.
- Separate **company-level** context from **role-level** challenges (see Job profile sections below).

### Company challenges vs job challenges

**Company challenges** — organizational and business context for *your decision to apply*, not what the engineer builds day to day. Research and include where relevant:

- Layoffs, hiring freezes, or headcount reductions
- Leadership changes (CEO, CTO, VP Engineering, board)
- Restructurings, team dissolutions, or office closures
- Acquisitions, mergers, divestitures, or IPO/spin-off activity
- Funding rounds, down-rounds, profitability pressure, or runway concerns
- Major customer losses, regulatory action, or market shifts affecting the company

If nothing credible is found, say so explicitly (e.g. "No public layoffs or leadership turmoil found; company appears in growth/hiring mode") rather than inventing news.

**Job profile** — neutral summary of what the role is and what the company says the hire will do (from the JD).

**Job challenges** — challenges *specific to this position*: technical scale, stack complexity, on-call/SRE load, greenfield vs legacy, team size, compliance, cost/performance trade-offs, etc. Draw from the JD and infer reasonably; do not duplicate company challenges here.

When reviewing experience (inference step):

- Compare the JD to Essential and Stack from every experience `.md` under `paths.experience_dir`.
- Infer what the candidate can bring to *this* role; note weaknesses relative to *this* JD.
- Rate the match **0–10** (include in job profile).
- Decide role set, bullet emphasis, and skill list from that comparison — not from config or prior outputs.

When tailoring content:

- Rephrase selected Essential experience using keywords from **this** job description.
- Extract the top `cv.hard_skills_count` hard skills and top `cv.soft_skills_count` soft skills from the **matched** experience for this JD.
- Write a short, job-specific profile (`cv.profile_sentences` sentences; mention domain only if inferred from the JD + experience).
- Use Responsibilities text from selected `.txt` files and story files; be moderately creative but stay grounded in source material.
- Balance conciseness, informativeness, and readability.

## Experience usage for CV

All experience usage is **inferred at run time** for each job. There is no experience allowlist/denylist in `conf/conf.yaml`.

1. **Select roles:** Rank every role in `paths.experience_dir` by relevance to this JD (keywords, stack, domain, seniority). Prefer recent strong matches; include earlier roles when they clearly strengthen the match. Do **not** default to only the last 3. Cap at `cv.max_role_blocks`.
2. **Order:** Descending date order.
3. **Write bullets:** From the selected roles’ `.md` Essential + `.txt` Responsibilities, rewrite with JD keywords. At least `cv.min_bullets_primary_role` for the primary role; `cv.bullets_other_roles` for others. Shorten to fit the template.
4. **Do not reuse** identical experience text across companies or paste blocks from old `CVs/**` / hardcoded script `JOBS` entries — regenerate from sources each run.
5. **Skills:** Job-specific only, derived from the inferred match for this JD.

## Output format

### Job profile (`paths.job_profile_template`)

Fill every section: key words, company profile, company challenges, job profile, job challenges, bring to the table, weakness, matching rating 0–10.

### CV (`paths.cv_template`)

Fill these text boxes (replace template placeholder text entirely). Markers in the current template:

| Marker / frame cue | Content source |
|--------------------|----------------|
| `{{ conf.Name }}` | `name` from `conf/conf.yaml` (plain text, not a link) |
| Contacts frame containing `{{ conf.contacts.* }}` | Labels plain black; values = blue underlined hyperlinks from `contacts.*` (LinkedIn display = `linkedin`) |
| `{{ profile }}` | Short tailored profile |
| `{{ soft skills }}` | Top `cv.soft_skills_count` soft skills, one per line, ALL CAPS |
| `{{ hard skills }}` | Top `cv.hard_skills_count` hard skills, one per line, ALL CAPS |
| Frame containing `{{ experience` | Tailored roles, newest first (replace the whole placeholder block) |

**Name and contacts (mandatory):**

1. Load `name` and `contacts` from `conf/conf.yaml` — never hardcode them.
2. Replace `{{ conf.Name }}` with `name`.
3. In the Contacts frame, preserve the template structure. Style must match `template/CV_template_previous.doc`:
   - **`Contacts:`** heading and field labels (`- email:`, `- telegram:`, `- phone:`, leading `- ` before LinkedIn) are **plain black text**, **no underline**, **not** hyperlinks.
   - **Only the clickable values** are blue + underlined hyperlinks.
4. Hyperlink targets and **display text** (Text / Representation):
   - `contacts.email` → URL `mailto:{{ contacts.email }}`, display = email address
   - `contacts.telegram` → URL as in config, display = URL (or as in previous template)
   - `contacts.phone` → URL `tel:{{ contacts.phone }}`, display = phone as in config (label `- phone: ` stays plain)
   - `contacts.linkedin` → URL as in config, display text = short **`linkedin`** (not the full URL) — same as `CV_template_previous.doc`
5. Insert links via LibreOffice UNO (`HyperLinkURL` on the value run, or URL text field). After each link, **reset** character style (`CharColor` automatic/black, `CharUnderline` none, clear `HyperLinkURL`) so the next label does not inherit blue/underline.
6. Link color from `cv.contact_link_color` applies **only** to linked value runs.
7. Do not put portfolio GitHub links in the Contacts frame unless the template has markers for them.

Formatting:

- Apply **bold** to experience headings and to job-relevant keywords in Profile and Experience.
- Name, contacts, profile, and skills must appear on page 1.
- If `cv.single_page` is true, keep experience concise. Split experience across pages only when necessary — text boxes must not overlap.
- Output must be human-readable.

### File paths

Substitute values from config:

- `{{ paths.cvs_dir }}/{{ company }}/job_profile_{{ YYYY-MM-DD }}.md`
- `{{ paths.cvs_dir }}/{{ company }}/{{ name_slug }}_{{ job_name }}_{{ company }}.doc`
- `{{ paths.cvs_dir }}/{{ company }}/{{ name_slug }}_{{ job_name }}_{{ company }}.pdf`
- Add or update a row in `paths.application_history`: job description url, company, CV pdf url (relative path under `paths.cvs_dir`).

## CV generation (technical)

- Fill `paths.cv_template` via **LibreOffice UNO** (headless `soffice`, socket on `generation.uno_port`). Find text frames by marker string.
- For profile / soft skills / hard skills / experience: `setString()` (or equivalent) with the tailored text, then apply bold with UNO `CharWeight` on experience headings and keyword terms — not markdown bold in the doc.
- For **name**: replace `{{ conf.Name }}` with `name` from config (plain text).
- For **contacts**: do **not** `setString()` the whole frame with one styled run (that paints labels blue/underlined). Build label runs as plain black text, then insert each **value** as a hyperlink:
  - Set `HyperLinkURL` + blue `CharColor` + underline **only** on the value characters.
  - LinkedIn display text must be the short word `linkedin` with the full profile URL in hyperlink properties (see `template/CV_template_previous.doc`).
  - After each link, reset cursor style to plain (automatic color, no underline, empty `HyperLinkURL`) before inserting the next label.
  - Verify after PDF export that links are clickable.
- **Do not** fill the template by converting `.doc` to `.docx` and editing XML (this breaks layout and causes overlapping text boxes).
- Save via a short temp filename (e.g. `tmp_cv.doc`) if the target path fails, then rename.
- Export PDF: `soffice --headless --convert-to pdf`.
- Remove `.~lock.*` files if they block saves.
- Reference implementation: `generation.reference_script`. Update scripts to load `name` / `contacts` from `conf/conf.yaml` and to insert blue hyperlinks for contacts. For batch runs, update the `JOBS` list or `paths.target_jobs`, load identity/paths from config, tailor job-specific content, then run.

## Done criteria (check before finishing)

- [ ] Config loaded from `conf/conf.yaml`
- [ ] Experience corpus present under `paths.experience_dir` (`.md` with Essential; `.txt` with Responsibilities) — bootstrapped this run if it was missing
- [ ] `job_profile_YYYY-MM-DD.md` exists with matching rating 0–10
- [ ] `.doc` and `.pdf` exist under `{{ paths.cvs_dir }}/{{ company }}/` using `name_slug`
- [ ] Name filled from `name`; contacts: plain black `Contacts:`/labels; **only** values are blue underlined links; LinkedIn display text is `linkedin`
- [ ] `paths.application_history` row added or updated
- [ ] PDF/DOC readable; bold present; no overlapping text boxes
- [ ] Experience for this CV (roles, bullets, skills, stories) inferred this run from JD + experience/story sources — not from config or copied from prior CVs/scripts
- [ ] Report output paths and matching score to the user
- [ ] Do not ask what to do next unless blocked (missing URL, missing template, LibreOffice unavailable after retry)
