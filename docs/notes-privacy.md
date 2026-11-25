# Keeping Notes Private: Local Apps, Encryption, and Offline Workflows

Your notes are often your most personal writing — journals, book drafts, study notes, ideas you are not ready to share. This section shows you how to keep them on your devices, encrypted, and offline.

## Step 1: Choose a local-first notes app

Pick an app that stores your notes in folders and files on your computer, not in the vendor's cloud.

| App | Platform | Why it fits | Cost |
|-----|----------|-------------|------|
| **Obsidian** | Windows, Mac, Linux, iOS, Android | Your notes are plain Markdown files in a folder you choose. No account required. Local by default; sync is optional and off by default. | Free for personal use |
| **Logseq** | Windows, Mac, Linux, iOS, Android | Local-first, Markdown and Org-mode files, privacy-focused, no tracking. | Free, open source |
| **Joplin** | Windows, Mac, Linux, iOS, Android | Notes stored locally; end-to-end encrypted sync optional (you choose where). | Free, open source |
| **Standard Notes** | Windows, Mac, Linux, iOS, Android | End-to-end encrypted; works offline; local apps available. | Free tier; paid for advanced features |
| **CherryTree** | Windows, Linux | Hierarchical notes, optional password encryption per node or whole file. | Free, open source |
| **Trilium Notes** | Windows, Mac, Linux | Self-hostable, local-first, hierarchical notes with encryption options. | Free, open source |

**Beginner pick:** Start with **Obsidian**. Install it, choose "Create new vault," and save the vault folder on your computer — not in OneDrive, iCloud, Dropbox, or Google Drive.

## Step 2: Work offline

1. Open the app's settings.
2. Find "Sync," "Cloud sync," "Publish," "Obsidian Sync," or similar.
3. Make sure it is **off** or **disconnected**.
4. Create and edit notes while disconnected from Wi-Fi to confirm everything works offline.
5. On mobile, deny the app network permission if your operating system lets you.

## Step 3: Encrypt your notes folder

Even local files can be read by anyone who sits at your unlocked computer or steals it. Encrypt the folder where your notes live.

### Option A: Encrypted container with VeraCrypt (recommended for beginners)

VeraCrypt creates a single encrypted file (a "container") that acts like a drive. You unlock it with a password, put your notes inside, then lock it again.

1. Download VeraCrypt from veracrypt.fr (official site only).
2. Install and open VeraCrypt.
3. Click **Create Volume** → **Create an encrypted file container** → **Standard VeraCrypt volume**.
4. Choose a file location and name, for example `MyNotes.hc`, stored in your Documents folder.
5. Choose encryption and hash algorithms (the defaults, AES and SHA-512, are fine).
6. Set the container size. Start small (1–2 GB); you can make a bigger one later.
7. Choose a strong password. **Write it on paper and store it safely.** If you lose it, your notes are unrecoverable.
8. Format the container.
9. In VeraCrypt, select a drive letter, click **Select File**, choose your container, then click **Mount** and enter your password.
10. Open Obsidian, create a new vault, and point it at the mounted drive.
11. When you are done writing, **dismount** the container in VeraCrypt. Your notes are now locked inside a single encrypted file.

### Option B: Encrypted folder with Cryptomator

Cryptomator encrypts individual files inside a folder and syncs-friendly, but works perfectly offline too.

1. Download Cryptomator from cryptomator.org.
2. Create a "vault" on your computer, set a password, and move your notes folder into it.
3. Work with notes through the unlocked vault; lock the vault when you step away.

## Step 4: Back up your notes locally

Encryption protects privacy; backups protect against accidents. Do both.

* Copy your VeraCrypt container (or Cryptomator vault folder) to an external USB drive weekly.
* Encrypt the USB drive itself if you carry it around (VeraCrypt can encrypt entire drives).
* Keep one backup somewhere other than your home (a trusted relative, a safe deposit box).
* Test the backup: once a month, copy the container to a test computer, mount it, and open one note.

---

## Beginner notes-privacy checklist

- [ ] I chose a local-first notes app (Obsidian, Logseq, Joplin, or similar).
- [ ] My notes folder is NOT inside OneDrive, iCloud, Dropbox, or Google Drive.
- [ ] Cloud sync is turned off in the app.
- [ ] I use the app offline (tried it with Wi-Fi off).
- [ ] My notes folder is encrypted (VeraCrypt container or Cryptomator vault).
- [ ] I wrote down my encryption password on paper and stored it safely.
- [ ] I backed up the encrypted container/vault to an external drive.
- [ ] I tested restoring one note from that backup.

---

**Next:** [Keeping Files Private](files-privacy.md) — encrypted containers, archives, and permissions for all your other files.