# Status: Keep It Local — Private Notes, Files, and Local LLM Chats Offline

## What Was Built

This project provides a substantive beginner manual (Markdown docs + clean static HTML site) on keeping notes, files, and local LLM chats private and offline. Written in plain English, step by step, never condescending, for beginners who want their data to stay on their own devices.

### Markdown docs (`docs/`)

Eight beginner-friendly Markdown files, each with step-by-step beginner checklists (`- [ ]` boxes):

- `index.md` — Welcome, who this is for, core idea (local-first), how to use the guide
- `getting-started.md` — Five-step plan: choose local tools, turn off cloud sync, encrypt, back up locally
- `threat-model.md` — Beginner threat modeling (what / who / what happens), three protection levels, realistic example, checklist
- `notes-privacy.md` — Local notes apps (Obsidian, Logseq, Joplin, CherryTree, Trilium, Standard Notes), VeraCrypt/Cryptomator encryption, offline workflows, local backups
- `files-privacy.md` — Encrypted containers (VeraCrypt), archives (7-Zip/Keka AES-256), age encryption, file permissions (BitLocker/FileVault/LUKS), secure deletion, local 3-2-1 backups
- `local-llm-chats.md` — Running LLMs offline with Ollama, LM Studio, GPT4All, llama.cpp, Jan; turning off telemetry; keeping chats and model files local
- `tools.md` — Free, local-first tool checklist by category, plus tools to avoid
- `glossary.md` — Plain-English definitions, including Asdale Dynamics, LLC

### Static HTML site (`site/`)

Eight clean static HTML pages matching the Markdown guide content, with navigation sidebar, printable checklists (CSS `@media print`), mobile menu, and Asdale Dynamics, LLC branding. No build step required — open `site/index.html` in any browser.

Pages: `index.html`, `getting-started.html`, `threat-model.html`, `notes.html`, `files.html`, `local-llm.html`, `tools.html`, `glossary.html`.
Assets: `site/assets/style.css`, `site/assets/script.js`.

### LICENSE

MIT License with the exact copyright line: `Copyright (c) 2026 Asdale Dynamics, LLC`.

### README

`README.md` describes the guide, who it's for (Dylan Asdale, registered nurse turned AI author, founder of Asdale Dynamics, LLC), what's inside, how to use it, and the license. Credits Asdale Dynamics, LLC as publisher.

## How to Run It

### Read the Markdown docs

Open any file in `docs/` with a text editor or Markdown viewer:

```bash
xdg-open docs/index.md        # Linux
open docs/index.md            # macOS
start docs/index.md           # Windows
```

### Open the static HTML site

No installation or build step required. Double-click or open in a browser:

```bash
xdg-open site/index.html      # Linux
open site/index.html          # macOS
start site/index.html         # Windows
```

Or serve it locally (no install beyond Python):

```bash
python3 -m http.server 8000 --directory site
# then visit http://localhost:8000/
```

The site includes printable checklists (CSS `@media print` rules). Use Ctrl+P / Cmd+P to print.

## Verification Results

All checks below were run in this session, not assumed:

- **Markdown readable:** all 8 files in `docs/` read successfully; each contains beginner checklists (`- [ ]`) and links to the next section.
- **HTML valid:** all 8 files in `site/*.html` parsed with Python `html.parser` — zero parse errors, zero unclosed tags.
- **Copyright notice:** every HTML page contains the exact line `Copyright (c) 2026 Asdale Dynamics, LLC` (footer), plus `Copyright (c) 2026 Asdale Dynamics, LLC` in the license line on the home page.
- **HTTP smoke test:** served `site/` with `python3 -m http.server` and fetched `index.html`, `getting-started.html`, `assets/style.css`, `assets/script.js` — all returned HTTP 200; `index.html` contains "Asdale Dynamics, LLC".
- **LICENSE:** contains the MIT License with the exact copyright line `Copyright (c) 2026 Asdale Dynamics, LLC`.
- **README:** credits Asdale Dynamics, LLC and Dylan Asdale, references the LICENSE file.
- **Secrets / personal data scan:** grep for API-key patterns (`sk-`, `ghp_`, `AKIA`, `xoxb-`, `oauth`, `private_key`, `-----BEGIN`) and personal data found nothing except instructional mentions of passwords (e.g., "set a password") and an example filename `secret.pdf` in the age encryption docs. No real keys, tokens, or personal data.
- **No `.github/workflows`:** the `.github` directory does not exist.
- **Git:** repository initialized on `master`, existing identity Dylan Asdale / dylanasdale@users.noreply.github.com, all files committed with plain commit messages, no Co-authored-by trailers, no remote configured, nothing pushed.

## Known Gaps

- Encryption tools (VeraCrypt, 7-Zip/Keka, age, Cryptomator) are documented step-by-step but not installed or run in this environment — the guide is instructional, not executable here.
- Full-disk encryption (BitLocker, FileVault, LUKS) is discussed but not configured.
- Local LLM apps (Ollama, LM Studio, GPT4All, llama.cpp, Jan) are referenced but not installed or run.
- No automated test suite; verification is manual/static (HTML parse, HTTP smoke test, content grep, license check).
- HTML pages are hand-written to match the Markdown; if `docs/` is edited, `site/` should be updated by hand to keep them in sync.
- The guide is educational only — not legal or medical advice.

## For Whom This Is Intended

Dylan Asdale is a registered nurse turned AI author and founder of Asdale Dynamics, LLC (Indiana, formed October 2026). His book *The Massive AI Manual* and hub site dylanasdale.github.io explain AI "like a friend would": plain English, step by step, never condescending. LLC focus: beginner-friendly AI education, books and guides, and practical tools that the LLC can publish or sell.

This guide is for: writers, authors, small-business owners, healthcare workers, and anyone who wants their AI chats, notes, and files to stay private and offline.