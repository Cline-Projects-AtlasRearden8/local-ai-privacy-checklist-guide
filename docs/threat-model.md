# Threat Modeling for Beginners: What Are You Protecting Against?

"Private" does not mean the same thing to everyone. A threat model is just a plain-English answer to three questions:

1. What am I protecting?
2. Who might try to see it?
3. What happens if they do?

This section helps you answer those questions without jargon, then pick a protection level that fits your life.

## Common threats, explained plainly

| Threat | What it means | How likely for most beginners |
|--------|---------------|-------------------------------|
| **Cloud snooping** | A company you sync with (Google, Dropbox, Notion, etc.) can technically read your files because they live on the company's servers. | High, if you use cloud sync |
| **Model training** | An AI provider uses your chats to train future models, or human reviewers read them. | High, if you use cloud AI |
| **Device theft or loss** | Your laptop, phone, or USB drive is stolen or left behind. | Medium |
| **Nosy family or coworkers** | Someone opens your laptop and reads your open notes or chats. | Medium, depends on your household |
| **Malware** | A malicious program reads your files or records your screen. | Low to medium |
| **Legal demands** | A subpoena or court order forces a company to hand over your data. | Low for most people, but real for some |

None of these require you to be a "target." Cloud snooping and model training happen by default to millions of ordinary users. That is why this guide exists.

## Three protection levels

Pick the level that matches your situation. You can start at Level 1 and move up later.

### Level 1: Everyday privacy
*Good for: general notes, book drafts, personal journals*

* Use local-first apps that store files on your computer.
* Turn off cloud sync and AI training opt-outs where available.
* Use a login password on your computer.
* Lock your screen when you walk away.

### Level 2: Strong privacy
*Good for: manuscript drafts, client-adjacent notes, sensitive finances*

* Everything in Level 1, plus:
* Encrypt your notes folder and file archive (see [Keeping Notes Private](notes-privacy.md) and [Keeping Files Private](files-privacy.md)).
* Run LLMs locally instead of in the cloud (see [Keeping Local LLM Chats Private](local-llm-chats.md)).
* Back up to an encrypted external drive you control.

### Level 3: Maximum practical privacy
*Good for: high-sensitivity writing, sources, personal safety situations*

* Everything in Level 2, plus:
* Keep encrypted backups off-site (a trusted person's home or a safe deposit box).
* Use an air-gapped computer (never connected to the internet) for your most sensitive writing.
* Use full-disk encryption on your laptop (BitLocker on Windows, FileVault on macOS, LUKS on Linux).

## A realistic beginner threat model (example)

Meet Maya. Maya is writing a memoir and keeps notes about her family. She is not famous, and nobody is targeting her specifically.

Maya's threat model:

* **What:** memoir notes and family stories in Obsidian.
* **Who:** her cloud-sync provider (could scan files), a laptop thief, her curious teen who borrows her laptop.
* **What happens if they read it:** embarrassment, spoiled surprises, family tension.

Maya chooses Level 2: she keeps Obsidian in a local-only vault, encrypts the vault folder with Cryptomator, turns off all cloud sync, runs her LLM locally with Ollama, and backs up weekly to an encrypted USB drive she keeps in a drawer. That is more than enough for her situation.

---

## Beginner threat-model checklist

- [ ] I wrote down what I want to keep private.
- [ ] I listed who might see it (companies, thieves, family, malware).
- [ ] I picked a protection level: Level 1 / Level 2 / Level 3.
- [ ] If I chose Level 2 or 3, I set up encryption for notes and files.
- [ ] If I chose Level 3, I considered full-disk encryption and off-site backups.
- [ ] I will review this list every six months, or after a big life change.

---

**Next:** [Keeping Notes Private](notes-privacy.md) — apps, encryption, and offline workflows for your notes.