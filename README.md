# e2e-runtest

`e2e-runtest` is an Agent Skill for executing numbered end-to-end browser automation test scenarios against any web application, archiving browser MP4 video recordings, and producing bilingual Indonesian and English A4 PDF reports outside your Git repository.

Teams running browser-based QA through an AI coding agent often end up with scattered screenshots, untracked video files inside the project tree, and inconsistent test notes that have to be rewritten before sharing with stakeholders. This skill fixes that by enforcing a single repeatable procedure: run the scenario in a real browser, verify backend or API state if requested, collect every recording into a dated folder under `~/Documents/report-web/`, generate print-ready Indonesian and English PDFs plus a combined Markdown report, and move the executed scenario file into the run archive so the project working tree stays clean.

## Repository Contents

```text
e2e-runtest/
├── SKILL.md     # Full agent instructions, naming rules, and execution steps
└── README.md    # Installation and usage documentation
```

`SKILL.md` contains the complete workflow definition that an agent loads when the skill is triggered. There are no runtime dependencies or build steps inside this repository.

## Prerequisites

Before running `e2e-runtest`, confirm your environment has the following tools available:

1. An AI coding agent that supports Agent Skills and provides a `browser` subagent capable of navigating web pages, interacting with UI elements, and saving `.mp4` recordings in its artifact directory (for example, Google Antigravity).
2. Google Chrome (`google-chrome`) or Chromium available on your `PATH` for headless A4 PDF rendering via `--print-to-pdf`.
3. Write access to `~/Documents/report-web/` on your local machine.
4. Optional CLI tools (`curl`, `psql`, `mysql`, or project-specific test commands) if your test scenarios include post-browser backend, API, or database verification checks.

## Installation

### Install via `skills` CLI

Install directly from GitHub with one command:

```bash
npx skills add husnizayyin/e2e-runtest
```

### Manual Installation

Clone the repository into your agent's global skills directory (for Antigravity, `~/.gemini/config/skills/`):

```bash
git clone https://github.com/husnizayyin/e2e-runtest.git ~/.gemini/config/skills/e2e-runtest
```

After cloning, verify that `~/.gemini/config/skills/e2e-runtest/SKILL.md` exists. Your agent will discover the skill automatically on the next session.

## Writing a Scenario File

`e2e-runtest` works best when you store test plans as numbered Markdown files inside your project workspace before running them. Follow this naming pattern:

- Primary scenario file: `test-NNN-<slug>.md` (for example, `test-002-frontend.md` or `test-005-checkout-flow.md`).
- Optional English counterpart: `test-NNN-<slug>.en.md` (for example, `test-002-frontend.en.md`).

If you pass an unnumbered file such as `test.md`, or describe a test directly in chat without a file, the skill scans existing `*_runtest-*` directories under `~/Documents/report-web/<web-slug>/e2e-runtest/`, finds the highest run number, increments it by one, zero-pads it to three digits (`001`, `002`, `003`), and derives a lowercase hyphenated slug from the test focus.

A practical scenario file lists the target URL, test phases in order, expected UI states, and any post-browser checks. Here is a minimal example:

```markdown
# Test 003: Contact Form Submission

Target: https://staging.example.com/contact

## Phase 1: Validation
1. Open /contact.
2. Submit an empty form and confirm validation errors appear for name, email, and message.

## Phase 2: Successful Submit
1. Fill name "QA Bot", email "qa@example.com", and message "Staging smoke test".
2. Click Send and verify the confirmation banner appears.

## Phase 3: Backend Verification
1. Query the contact_messages table or call GET /api/admin/messages to confirm the new entry exists.
```

## How to Trigger and Use

You can trigger the skill in English or Indonesian whenever you want to run a scenario and package its artifacts.

Basic trigger with an existing numbered scenario file:

```text
Run e2e-runtest for test-002-frontend.md against husnizayn.com.
```

Indonesian trigger matching the built-in description keywords:

```text
Jalankan test-002-frontend.md untuk husnizayn-com dan buatkan laporan PDF ID dan EN.
```

Unnumbered or ad-hoc browser run where the skill auto-assigns the next run number:

```text
Use e2e-runtest to test the login, dashboard load, and profile update flow on http://localhost:3000 for project my-saas-app.
```

Targeted run with backend verification:

```text
Execute e2e-runtest using test-004-checkout.md on staging.shop.example. After the browser finishes, verify the created order ID via curl against /api/orders.
```

## Step-by-Step Workflow

When triggered, the agent executes seven ordered steps defined in `SKILL.md`.

### Step 1: Resolve Web Slug, Run Number, and Scenario Slug

The agent normalizes the target site or project name into a lowercase hyphenated `<web-slug>` (such as `husnizayn-com`, `fulfill-system`, or `sgat`) and sets `DATE` to the local date (`YYYY-MM-DD`). If the input filename already contains a number and slug (for example, `test-002-frontend.md`), those values are parsed directly (`NNN = 002`, `SLUG = frontend`). Otherwise, the agent inspects `~/Documents/report-web/<web-slug>/e2e-runtest/` to compute the next three-digit sequence number.

All artifacts for the run are written to:

```text
~/Documents/report-web/<web-slug>/e2e-runtest/<YYYY-MM-DD>_runtest-<NNN>-<slug>/
```

### Step 2: Browser Automation via the `browser` Subagent

The main agent reads the scenario file in full and delegates browser execution to the `browser` subagent using `invoke_subagent` (`TypeName: "browser"`). The subagent runs each phase sequentially and returns:

- A structured `PASS`, `FAIL`, or `SKIPPED` status table covering every step.
- Key entities created or observed during the run (URLs, order IDs, user IDs, toast messages).
- Console errors, failed network requests, and UI or UX defects noticed while interacting with the page.

If the target application requires login, two-factor authentication, or a CAPTCHA challenge, the subagent pauses immediately and asks you to complete that step in the browser pane. It never attempts to bypass authentication gates or anti-bot checks.

Once the browser session finishes, the main agent runs any backend, API, or database verification steps included in the scenario, such as `curl` checks, SQL queries, or server log inspection.

### Step 3: Archive Browser Video Recordings

The agent creates the target output directory and copies all `recording*.mp4` files from the browser subagent's artifact directory into it:

```bash
mkdir -p "${OUT_DIR}"
cp "<subagent_artifact_dir>"/recording*.mp4 "${OUT_DIR}/"
```

Every copied `.mp4` file is checked to confirm it is non-empty before proceeding.

### Step 4: Generate Bilingual A4 PDF and Markdown Reports

The agent writes two print-ready A4 HTML files (`report_id.html` and `report_en.html`) inside the conversation scratch directory using flat, high-contrast typography without decorative gradients. Both HTML files are converted to PDF with headless Chrome:

```bash
google-chrome --headless=new --disable-gpu --no-sandbox --no-pdf-header-footer \
  --print-to-pdf="${OUT_DIR}/Report_${NNN}_e2e_${WEB_SLUG}_${SLUG}_ID.pdf" \
  "file://<scratch_dir>/report_id.html"

google-chrome --headless=new --disable-gpu --no-sandbox --no-pdf-header-footer \
  --print-to-pdf="${OUT_DIR}/Report_${NNN}_e2e_${WEB_SLUG}_${SLUG}_EN.pdf" \
  "file://<scratch_dir>/report_en.html"
```

In addition to the two PDFs, the agent writes a combined bilingual summary to `${OUT_DIR}/E2E_TEST_REPORT.md` so results can be searched or diffed as plain text.

### Step 5: Archive the Scenario File

After the run completes, the agent moves the scenario Markdown file (and optional `.en.md` file) out of the project workspace and into the archive folder with standardized naming:

```bash
mv "<workspace>/<input_scenario>.md" "${OUT_DIR}/test-${NNN}-${SLUG}.md"
```

Keeping the exact test script beside the recordings and PDFs makes every archive folder self-contained when revisiting a test weeks later.

### Step 6: Keep the Project Workspace Clean

Because recordings, PDFs, and archived scenarios live under `~/Documents/report-web/`, nothing bloats your project Git history. If a temporary `runtest-*/` directory exists in the workspace, the skill checks that `runtest-*/` is listed in `<workspace>/.gitignore`.

### Step 7: Final Verification and Summary

Before responding, the agent runs `ls -lh "${OUT_DIR}/"` to confirm that the `.mp4` recordings, both PDFs, `E2E_TEST_REPORT.md`, and the archived scenario file are present and non-empty. It then returns a concise Indonesian and English summary with clickable `file://` links to the generated files.

## Output Structure and Naming Conventions

A completed run for `husnizayn-com` executing `test-002-frontend.md` on `2026-12-21` produces the following directory layout:

```text
~/Documents/report-web/
└── husnizayn-com/
    └── e2e-runtest/
        └── 2026-12-21_runtest-002-frontend/
            ├── E2E_TEST_REPORT.md
            ├── Report_002_e2e_husnizayn-com_frontend_EN.pdf
            ├── Report_002_e2e_husnizayn-com_frontend_ID.pdf
            ├── recording.mp4
            ├── test-002-frontend.md
            └── test-002-frontend.en.md   # Only present if an English scenario existed
```

| Artifact | Pattern | Example |
|---|---|---|
| Input scenario | `test-NNN-<slug>.md` | `test-002-frontend.md` |
| Optional English scenario | `test-NNN-<slug>.en.md` | `test-002-frontend.en.md` |
| Output folder | `~/Documents/report-web/<web-slug>/e2e-runtest/<YYYY-MM-DD>_runtest-NNN-<slug>/` | `~/Documents/report-web/husnizayn-com/e2e-runtest/2026-12-21_runtest-002-frontend/` |
| Indonesian PDF | `Report_NNN_e2e_<web-slug>_<slug>_ID.pdf` | `Report_002_e2e_husnizayn-com_frontend_ID.pdf` |
| English PDF | `Report_NNN_e2e_<web-slug>_<slug>_EN.pdf` | `Report_002_e2e_husnizayn-com_frontend_EN.pdf` |
| Combined Markdown report | `E2E_TEST_REPORT.md` | `E2E_TEST_REPORT.md` |
| Video recordings | `recording*.mp4` | `recording.mp4` |

## Safety Boundaries and Known Limitations

- The `browser` subagent pauses on login screens, 2FA prompts, payment pages, and CAPTCHA gates. You must complete those steps manually before the subagent resumes.
- If `google-chrome` is not installed on the machine (or is installed under a different binary name such as `chromium` or `chromium-browser`), PDF generation will fail unless you update the command in `SKILL.md` or install Chrome.
- Moving the input scenario file into `${OUT_DIR}/` removes it from the project workspace. If you want a reusable regression suite checked into Git, keep your master copy in a dedicated folder and pass a copy or instruct the agent to copy (`cp`) instead of move (`mv`) during Step 5.
- Test accounts and staging environments should be used whenever a scenario creates, modifies, or deletes application records.

## Customizing the Skill

You can fork or edit `SKILL.md` directly to match your team's setup:

- Change the base archive path from `~/Documents/report-web/` to a shared cloud-synced folder (such as Google Drive or Nextcloud) if QA reports need automatic team access.
- Replace `google-chrome` with `chromium` or `playwright` PDF export if your Linux or macOS machine uses a different browser binary.
- Adjust the report languages in Step 4 if your team only needs English PDFs or requires another second language instead of Indonesian.
- Keep scenario files in Git by editing Step 5 from `mv` to `cp` so the archive still gets a snapshot while the repository retains the original test specification.
