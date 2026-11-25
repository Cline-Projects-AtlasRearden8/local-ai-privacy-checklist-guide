# Keeping Files Private: Encryption, Archives, and Local Backups

This section covers everything that is not a note or an LLM chat: manuscripts, PDFs, spreadsheets, photos, bookkeeping files, and anything else you want to keep private and offline.

## Step 1: Store files where you control them

Keep private files in folders on your computer or an external drive — not in OneDrive, iCloud, Dropbox, Google Drive, or Box. If a folder says "syncing" or shows a cloud icon, your files are on someone else's server.

To check on Windows: look for green checkmarks or blue cloud icons in File Explorer.  
To check on Mac: look for cloud icons next to files in Finder.  
To check on Linux: make sure your folder is not inside a synced Dropbox or Nextcloud folder unless you configured it yourself.

## Step 2: Encrypt files and folders

Choose one method below. You do not need all of them.

### Method A: Encrypted container (VeraCrypt) — best for many files

VeraCrypt creates one encrypted file that acts like an extra drive. Mount it with your password, work with your files, then dismount.

1. Install VeraCrypt from veracrypt.fr.
2. **Create Volume** → **encrypted file container** → **Standard**.
3. Pick a file name like `PrivateFiles.hc` and a size (start with 5–10 GB).
4. Use default encryption (AES) and hash (SHA-512).
5. Set a strong password. Write it on paper.
6. Format the container, then mount it.
7. Copy your private files into the mounted drive.
8. **Dismount** when finished. The files now exist only inside the encrypted container.

### Method B: Encrypted archive (7-Zip) — best for sending or storing a few files

7-Zip can create password-protected, encrypted ZIP or 7z archives.

1. Install 7-Zip (7-zip.org on Windows; p7zip on Linux; Keka on Mac).
2. Right-click the files you want to protect → **7-Zip** → **Add to archive**.
3. Choose archive format **7z**.
4. Enter a strong password under **Encryption**.
5. Select encryption method **AES-256**.
6. Click **OK**.
7. **Delete the original unencrypted files** after confirming the archive opens.
8. To open: right-click the archive → **7-Zip** → **Extract here**, enter the password.

### Method C: Modern file encryption (age) — best for command-line users

`age` is a small, modern, open-source encryption tool.

1. Install age (age-encryption.org; available via package managers on Mac and Linux, and Windows installers exist).
2. Encrypt a file: `age -r age1...recipient... secret.pdf > secret.pdf.age` — or use a passphrase: `age -p secret.pdf > secret.pdf.age`.
3. Decrypt: `age -d -i key.txt secret.pdf.age > secret.pdf` (passphrase: `age -d secret.pdf.age > secret.pdf`).
4. Delete the unencrypted original after confirming decryption works.

## Step 3: File permissions (who can open what)

On your own computer, use your operating system's built-in protections:

* **Windows:** Right-click a folder → **Properties** → **Security** → limit access to your user account. Turn on **BitLocker** for full-disk encryption on Windows Pro (or use device encryption on Windows Home).
* **Mac:** Turn on **FileVault** (System Settings → Privacy & Security) so everything on your drive is encrypted by default. Use a strong login password.
* **Linux:** Use **LUKS** full-disk encryption during install. Set restrictive folder permissions: `chmod 700 ~/PrivateFiles`.

Full-disk encryption means: if your laptop is stolen, the thief cannot read your files without your login password.

## Step 4: Secure deletion (when you no longer need a file)

Deleting a file normally does not erase it — it just marks the space as reusable. For truly sensitive files:

* **Windows:** Use Eraser or the `sdelete` tool from Microsoft.
* **Mac:** Use `srm` (secure remove) or erase free space in Disk Utility.
* **Linux:** Use `shred -u filename` or `wipe`.

For everyday files, ordinary deletion plus an encrypted drive is enough.

## Step 5: Back up locally

Follow the 3-2-1 rule adapted for privacy:

* **3** copies: original + two backups.
* **2** media: your computer and an external USB drive.
* **1** off-site: trusted relative's home, safe deposit box, or a second encrypted drive stored elsewhere.

**Encrypt backups before they leave your computer.** An unencrypted backup on a USB drive you lose is a privacy disaster. Test every backup: restore one file and open it.

---

## Beginner files-privacy checklist

- [ ] My private files are stored locally, not in a cloud-sync folder.
- [ ] I encrypted my file archive (VeraCrypt container, 7-Zip archive, or age-encrypted file).
- [ ] I tested opening the encrypted archive/container.
- [ ] I deleted unencrypted originals after confirming the encrypted copy works.
- [ ] My computer uses full-disk encryption (BitLocker, FileVault, or LUKS).
- [ ] I backed up encrypted files to an external USB drive.
- [ ] I tested restoring one file from that backup.
- [ ] I have a secure-deletion tool for sensitive files I no longer need.

---

**Next:** [Keeping Local LLM Chats Private](local-llm-chats.md) — running AI models offline so your conversations stay on your computer.