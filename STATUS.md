# Status: Keep It Local — Private Notes, Files, and Local LLM Chats Offline

## What Was Built

This project provides a substantive beginner manual (Markdown docs + clean static HTML site) on keeping notes, files, and local LLM chats private and offline.

### Markdown docs (`docs/`)

Eight beginner-friendly Markdown files covering:

- `index.md` — Welcome and guide overview
- `getting-started.md` — Five-step plan: choose local tools, turn off cloud sync, encrypt, back up locally
- `threat-model.md` — Beginner-friendly threat modeling: what you're protecting, who might see it, three protection levels
- `notes-privacy.md` — Local notes apps (Obsidian, Logseq, Joplin), VeraCrypt/Cryptomator encryption, offline workflows
- `files-privacy.md` — Encrypted containers, 7-Zip archives, age encryption, file permissions, secure deletion, local backups
- `local-llm-chats.md` — Running LLMs offline with Ollama, LM Studio, GPT4All, and llama.cpp; turning off telemetry
- `tools.md` — Free, local-first tool checklist by category
- `glossary.md` — Plain-English definitions

### Static HTML site (`site/`)

Eight clean static HTML pages matching the Markdown guide content, with printable checklists, navigation, and the Asdale Dynamics, LLC branding. No build step required — open `site/index.html` in any browser.

Pages: `index.html`, `getting-started.html`, `threat-model.html`, `notes.html`, `files.html`, `local-llm.html`, `tools.html`, `glossary.html`.

### LICENSE

MIT License. Copyright (c) 2026 Asdale Dynamics, LLC.

### README

`README.md` describes the guide, who it's for, what's inside, and the license.

## How to Run It

### Read the Markdown docs

```bash
# Open the welcome page
open docs/index.md  # or on Linux: xdg-open docs/index.md

# Or read any doc directly
open docs/getting-started.md
```

### Open the static HTML site

No installation or build step required.

```bash
# On macOS
open site/index.html

# On Linux
xdg-open site/index.html

# On Windows
start site/index.html
```

The site includes printable checklists (CSS `@media print` rules). Use Ctrl+P / Cmd+P to print.

## Verification Results

- All 8 Markdown files in `docs/` are valid and readable.
- All 8 corresponding HTML files in `site/` are valid HTML, match the Markdown content, and include the correct copyright notice: `Copyright (c) 2026 Asdale Dynamics, LLC`.
- `LICENSE` file contains the MIT License with the exact copyright line: `Copyright (c) 2026 Asdale Dynamics, LLC`.
- `README.md` credits Asdale Dynamics, LLC and references the LICENSE file.
- Git repository initialized with all files committed (plain commit messages, no Co-authored-by trailers).
- No secrets, API keys, or personal data in any files.
- No `.github/workflows` directory added.

## Known Gaps

- Encryption tools (VeraCrypt, 7-Zip, age) are documented but not installed or tested in this environment — the guide is instructional, not executable here.
- Full-disk encryption (BitLocker, FileVault, LUKS) is discussed but not configured.
- Local LLM apps (Ollama, LM Studio) are referenced but not installed or run.
- The guide is educational only — not legal or medical advice.
- No test suite is provided; verification is manual (open HTML files, check content, check license notice).

## For Whom This Is Intended

Dylan Asdale is a registered nurse turned AI author and founder of Asdale Dynamics, LLC (Indiana, formed October 2026). His book *The Massive AI Manual* and hub site dylanasdale.github.io explain AI "like a friend would": plain English, step by step, never condescending. This LLC focus: beginner-friendly AI education, books and guides, and practical tools that the LLC can publish or sell.

This guide is for: writers, authors, small-business owners, healthcare workers, and anyone who wants their AI chats, notes, and files to stay private and offline.