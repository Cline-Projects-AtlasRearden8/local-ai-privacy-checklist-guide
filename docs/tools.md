# Tools Checklist: Free, Local-First Tools for Private Notes, Files, and Chats

Every tool below is free or has a free tier, works offline by default, and does not require an account to use. None of them upload your data by default.

| Category | Tool | Platform | Cost | What it's for |
|----------|------|----------|------|---------------|
| Notes | Obsidian | Win, Mac, Linux, iOS, Android | Free for personal use | Local Markdown notes |
| Notes | Logseq | Win, Mac, Linux, iOS, Android | Free, open source | Local notes and journals |
| Notes | Joplin | Win, Mac, Linux, iOS, Android | Free, open source | Notes with optional encrypted sync |
| Notes | CherryTree | Win, Linux | Free, open source | Encrypted hierarchical notes |
| Encryption | VeraCrypt | Win, Mac, Linux | Free, open source | Encrypted containers and drives |
| Encryption | Cryptomator | Win, Mac, Linux, iOS, Android | Free (desktop open source) | Encrypted folders |
| Encryption | 7-Zip | Win | Free, open source | Password-protected archives |
| Encryption | Keka | Mac | Free, open source | Password-protected archives |
| Encryption | age | Win, Mac, Linux | Free, open source | Simple file encryption |
| Full-disk encryption | BitLocker | Win (Pro) | Built in | Encrypt entire Windows drive |
| Full-disk encryption | FileVault | Mac | Built in | Encrypt entire Mac drive |
| Full-disk encryption | LUKS | Linux | Built in | Encrypt entire Linux drive |
| Local LLM | Ollama | Win, Mac, Linux | Free, open source | Run and chat with local models |
| Local LLM | LM Studio | Win, Mac, Linux | Free for personal use | Graphic interface for local models |
| Local LLM | GPT4All | Win, Mac, Linux | Free, open source | Simple local chat app |
| Local LLM | llama.cpp | Win, Mac, Linux | Free, open source | High-performance local models |
| Backups | External USB drive | Any | Hardware cost | Local, offline backups |
| Secure delete | Eraser / SDelete | Win | Free | Securely delete sensitive files |
| Secure delete | shred / wipe | Linux | Free | Securely delete sensitive files |
| Password storage | KeePassXC | Win, Mac, Linux | Free, open source | Local password database |

### How to choose (beginner shortcut)

* **Notes:** Install Obsidian. Save your vault on your computer, not in a cloud folder. Turn sync off.
* **Encrypting lots of files:** Install VeraCrypt. Make one container, put your private files inside, lock it when you are done.
* **Encrypting a few files to move or store:** Install 7-Zip (Windows) or Keka (Mac). Make an AES-256 encrypted 7z archive with a strong password.
* **Chatting with AI offline:** Install Ollama. Run `ollama run llama3.2`. Turn Wi-Fi off and confirm it still works.
* **Backing up:** Buy an inexpensive USB drive. Copy your encrypted containers and archives to it once a month. Keep one drive away from your home.

### Tools to avoid for private local work

Unless you know exactly how to configure them, avoid these for the private parts of your workflow:

* Cloud sync folders as your primary storage (OneDrive, iCloud, Dropbox, Google Drive) — unless you encrypt files *before* putting them there.
* Cloud AI chat websites for anything you want to keep private.
* Apps that require an account just to open your own notes.

All tools listed as "free, open source" have their source code publicly available, which means anyone can verify they do not phone home.

---

**Next:** [Glossary](glossary.md) — plain-English definitions for terms used in this guide.