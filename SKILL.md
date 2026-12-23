---
name: e2e-runtest
description: >-
  Executes numbered E2E browser automation test scenarios (e.g. test-002-frontend.md)
  for any web application or project, archives all browser MP4 recordings into
  ~/Documents/report-web/<web-slug>/e2e-runtest/<YYYY-MM-DD>_runtest-NNN-<slug>/,
  generates bilingual Indonesian and English A4 PDF reports, moves the scenario
  markdown into the run folder as documentation, and keeps project workspaces clean.
  Use whenever the user triggers "runtest", "e2e-runtest", "jalankan test-NNN-...",
  or asks to run an automated browser test scenario and package the video recordings
  and PDF reports.
---

# E2E Runtest Automation & Archiving Skill (Global)

Reusable workflow for running numbered E2E browser automation scenarios in any project, collecting video recordings, generating bilingual A4 PDF reports (Indonesian & English), and archiving everything cleanly outside Git history.

---

## Naming Convention

| Artifact | Pattern | Example |
|---|---|---|
| Scenario file (input) | `test-NNN-<slug>.md` | `test-002-frontend.md` |
| Optional English scenario | `test-NNN-<slug>.en.md` | `test-002-frontend.en.md` |
| Output archive folder | `~/Documents/report-web/<web-slug>/e2e-runtest/<YYYY-MM-DD>_runtest-NNN-<slug>/` | `~/Documents/report-web/husnizayn-com/e2e-runtest/2026-12-21_runtest-002-frontend/` |
| Indonesian PDF report | `.../Report_NNN_e2e_<web-slug>_<slug>_ID.pdf` | `.../Report_002_e2e_husnizayn-com_frontend_ID.pdf` |
| English PDF report | `.../Report_NNN_e2e_<web-slug>_<slug>_EN.pdf` | `.../Report_002_e2e_husnizayn-com_frontend_EN.pdf` |
| Bilingual Markdown report | `.../E2E_TEST_REPORT.md` | `.../E2E_TEST_REPORT.md` |
| Video recordings | `.../recording*.mp4` | `.../recording.mp4` |

---

## Step-by-Step Procedure

### 1. Resolve Web Slug (`<web-slug>`), Run Number (`NNN`), and Scenario Slug (`<slug>`)
- Derive `<web-slug>` from the target website domain or project name in lowercase hyphenated format (e.g. `husnizayn-com`, `fulfill-system`, `sgat`).
- Set `DATE=$(date +%Y-%m-%d)`.
- If the user references a named scenario file such as `test-002-frontend.md`, parse `NNN = 002` and `slug = frontend`.
- If the user provides an unnumbered file (e.g. `test.md`) or asks to run a new test without a number:
  1. Scan existing `*_runtest-*` directories in `~/Documents/report-web/${WEB_SLUG}/e2e-runtest/` to find the highest `NNN`.
  2. Increment by 1, zero-padded to 3 digits (`001`, `002`, `003`, ...).
  3. Derive a short lowercase hyphenated `<slug>` from the test focus (e.g. `frontend`, `checkout`, `auth-flow`).
- Define `OUT_DIR="$HOME/Documents/report-web/${WEB_SLUG}/e2e-runtest/${DATE}_runtest-${NNN}-${SLUG}"`.

### 2. Run Browser Automation via `browser` Subagent
- Read the scenario markdown file completely.
- Delegate the full test flow to the `browser` subagent using `invoke_subagent` (`TypeName: "browser"`).
- Instruct the subagent to:
  - Execute every phase in order and pause immediately if login, 2FA, or CAPTCHA is required (never bypass).
  - Return a structured PASS/FAIL/SKIPPED table for every step, key created entities/URLs/IDs, and any console, network, or UI/UX observations.
- After the `browser` subagent completes, execute any backend, API, or database verification steps specified in the scenario (e.g. SQL queries, `curl` endpoint checks, or log verification).

### 3. Create Output Folder & Copy Video Recordings
```bash
mkdir -p "${OUT_DIR}"
cp "<subagent_artifact_dir>"/recording*.mp4 "${OUT_DIR}/"
```
Verify all `.mp4` files copied cleanly and are non-empty.

### 4. Generate Bilingual PDF Reports (Indonesian & English)
- Write two clean, print-ready A4 HTML files (`report_id.html` and `report_en.html`) in the conversation scratch directory using flat, high-contrast typography (no decorative gradients or AI-slop copywriting).
- Render both HTML files to PDF via headless Chrome:
  ```bash
  google-chrome --headless=new --disable-gpu --no-sandbox --no-pdf-header-footer \
    --print-to-pdf="${OUT_DIR}/Report_${NNN}_e2e_${WEB_SLUG}_${SLUG}_ID.pdf" \
    "file://<scratch_dir>/report_id.html"

  google-chrome --headless=new --disable-gpu --no-sandbox --no-pdf-header-footer \
    --print-to-pdf="${OUT_DIR}/Report_${NNN}_e2e_${WEB_SLUG}_${SLUG}_EN.pdf" \
    "file://<scratch_dir>/report_en.html"
  ```
- Also write the combined bilingual summary to `${OUT_DIR}/E2E_TEST_REPORT.md`.

### 5. Archive the Scenario Markdown into the Run Folder
Move the scenario file(s) into `${OUT_DIR}/` with the standardized name so the run folder is self-contained documentation:
```bash
mv "<workspace>/<input_scenario>.md" "${OUT_DIR}/test-${NNN}-${SLUG}.md"
# If an English scenario file exists:
# mv "<workspace>/<input_scenario>.en.md" "${OUT_DIR}/test-${NNN}-${SLUG}.en.md"
```

### 6. Ensure Project Workspace Stays Clean
- Because all outputs live in `~/Documents/report-web/`, the project Git workspace stays clean. If any temporary `runtest-*/` folder exists in `<workspace>`, ensure `runtest-*/` is in `<workspace>/.gitignore`.

### 7. Final Verification & Response
- Run `ls -lh "${OUT_DIR}/"` to confirm recordings, both PDFs, markdown report, and archived scenario file are all present.
- Present a concise bilingual (ID & EN) summary with clickable `file://` links to both PDFs and the archived scenario.
