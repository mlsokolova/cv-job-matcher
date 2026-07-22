# matim — CV matching toolkit (template)

Public-safe pack: workflow (`SKILL.md`), LibreOffice templates, example config, and reference scripts.
**No candidate CVs, experience corpus, job ads, or contact details are shipped.**

## Motivation

**Pain.** Tailoring a CV to each job means matching keywords, filtering experience, and rephrasing bullets by hand. It is slow, inconsistent, and easy to get wrong when you already have many CV drafts.

**Approach.** Encode that workflow as a Cursor skill (`SKILL.md`): build an experience corpus from existing CVs (or maintain it yourself), match it to a job description, then fill LibreOffice templates into a job profile plus `.doc`/`.pdf`.

**Result.** Repeatable, job-matched CVs without redoing the corpus or layout work from scratch each time.

## What’s included

| Path | Purpose |
|------|---------|
| `SKILL.md` | Full `match-cv-to-job` workflow |
| `conf/conf.example.yaml` | Config template (copy → `conf/conf.yaml`) |
| `template/` | CV `.doc` template + job-profile markdown template |
| `scripts/` | Optional local UNO helpers (empty in this pack; see `scripts/README.md`) |
| `CVs/application_history.ods` | Empty history sheet (header row only) |
| `applications/`, `experience/`, `jobs/` | Empty placeholders — **you** add content (see below) |

## Folders you must fill locally (do not commit personal data)

### `applications/`

Source material for the candidate, used by the skill when bootstrapping experience and for stories.

Put here (keep private / gitignored if sensitive):

- Candidate CV `.doc` / `.docx` files (skill bootstrap scans `paths.applications_dir`)
- Optional interview / CAR story files matched by `paths.stories_glob` (default: `applications/**/*-stor*`)

Skip templates, privacy policies, and unrelated docs when bootstrapping (see `SKILL.md`).

### `experience/`

Role corpus the skill reads when matching a job. Either:

1. **Let the skill bootstrap** on first run from CVs in `applications/` (see *Experience corpus bootstrap* in `SKILL.md`), or  
2. **Add files yourself:**

| File | Content |
|------|---------|
| `<company>-<YYYY.MM>-<YYYY.MM>.txt` | Header + full **Responsibilities** (from CVs) + **Essential** curated list + optional Stack/Project |
| Same stem `.md` | Standardized metadata + **Essential** (and Stack, etc.) — **no** Responsibilities chapter |

Example stem: `Acme-2020.01-2023.06.md` / `.txt`.

### `jobs/`

Job descriptions and the apply queue:

| File | Content |
|------|---------|
| `target_jobs.yaml` | Queue: `company`, `job_title`, `job_name`, `url` (see `jobs/target_jobs.yaml.example`) |
| `*.txt` (or other) | Pasted JDs; `url` in the queue may point here (e.g. `jobs/DE-Example.txt`) |

### `CVs/` (outputs)

Generated per company by the skill (`job_profile_*.md`, `.doc`, `.pdf`).  
`application_history.ods` tracks already-applied companies — starts empty in this pack.

### `conf/conf.yaml`

```bash
cp conf/conf.example.yaml conf/conf.yaml
# edit name, contacts, portfolio, paths as needed
```

## Setup

### Tested with

| Component | Version |
|-----------|---------|
| Linux | Fedora 38 (Workstation), kernel 6.8.9 |
| Python | 3.11.9 |
| LibreOffice | 7.5.9.2 |
| PyYAML | ≥6.0 (`requirements.txt`) |

Other recent Linux distros with Python 3.11+ and LibreOffice 7.x should work; UNO paths differ by OS.

1. Clone this repo.
2. Fill `conf/conf.yaml`, then `applications/` and/or `experience/`, then `jobs/`.
3. Install LibreOffice (`soffice` on PATH) and Python deps: `pip install -r requirements.txt`.
4. Open the folder in Cursor; ask the agent to follow `SKILL.md`.

## Privacy / git

- Do **not** push real `conf/conf.yaml`, `experience/*`, job ads with personal notes, or full `applications/` archives to a public repo.
- Prefer a private repo, or keep personal dirs only on disk (see `.gitignore`).

## Quick smoke test

```bash
PYTHONPATH=/usr/lib/libreoffice/program python3 -c "import uno, yaml; print('ok')"
```

On Linux the UNO path is often `/usr/lib/libreoffice/program`. On macOS it differs under LibreOffice.app.
