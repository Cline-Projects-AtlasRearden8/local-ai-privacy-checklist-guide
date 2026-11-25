# Keeping Local LLM Chats Private: Run AI on Your Own Computer

Cloud AI chats (the ones where you log into a website and type) are convenient, but your conversations travel to someone else's servers. Companies may store them, human reviewers may read them, and future models may be trained on them.

Local LLMs run entirely on your computer. Nothing leaves your machine. No account, no internet required after setup, no training on your data.

## Step 1: Choose a local LLM app

| App | Platform | Best for | Cost |
|-----|----------|----------|------|
| **Ollama** | Windows, Mac, Linux | Simple command-line or app-based local models; great for beginners | Free, open source |
| **LM Studio** | Windows, Mac, Linux | Graphic interface to download, manage, and chat with models | Free for personal use |
| **llama.cpp** | Windows, Mac, Linux | Advanced users; maximum performance on older hardware | Free, open source |
| **GPT4All** | Windows, Mac, Linux | Simple desktop chat app, local-only mode | Free, open source |
| **Jan** | Windows, Mac, Linux | Local-first desktop app with optional cloud connections you can turn off | Free, open source |

**Beginner pick:** Start with **Ollama** if you like simple tools, or **LM Studio** if you prefer clicking buttons.

## Step 2: Install and run a model offline

### With Ollama

1. Download Ollama from ollama.com.
2. Install it. On Mac and Windows it runs a small icon in your menu bar.
3. Open a terminal (Command Prompt, PowerShell, or Terminal) and run:

   ```
   ollama run llama3.2
   ```

   The first time, Ollama downloads the model file to your computer. After that, you can turn off Wi-Fi and it still works.
4. Type your message and press Enter. The model replies. Everything happens on your computer.
5. Type `/bye` to exit.

### With LM Studio

1. Download LM Studio from lmstudio.ai.
2. Install and open it.
3. Click the model browser (download icon), search for a model such as `Llama-3.2`, and click **Download**.
4. Click the chat icon, choose the downloaded model, and start chatting.
5. Disconnect Wi-Fi and chat again to confirm it works offline.

## Step 3: Turn off anything that phones home

Even local apps sometimes check for updates or send usage data. Turn those off:

1. Open the app's settings.
2. Turn off "telemetry," "usage data," "analytics," "crash reporting," and "check for updates automatically."
3. If the app offers cloud features (model sync, account login, remote inference), do not sign in.
4. On your computer's firewall, you can block the app from accessing the internet entirely if you want to be extra certain.

## Step 4: Keep your chats on your computer

Local LLM apps store your chat history in a folder on your machine:

* **Ollama:** chat history lives in the conversation session; use `ollama cp` or save chats manually by copying text into a local note. Ollama does not store long transcripts by default in the same way cloud apps do.
* **LM Studio:** chats are stored in a local database folder you can find in settings.

To make chats private:

* Save important chats by copying them into your encrypted notes folder (see [Keeping Notes Private](notes-privacy.md)).
* Back up the app's chat database folder with your regular local backups (see [Keeping Files Private](files-privacy.md)).
* Clear chat history in the app when you are done with a sensitive conversation.

## Step 5: Model files stay local too

Models you download (for example `llama3.2`, `mistral`, `phi`) are stored in a folder on your computer:

* Ollama: usually `~/.ollama/models`
* LM Studio: usually inside `~/Library/Application Support/LM Studio` (Mac) or `%LOCALAPPDATA%\LM Studio` (Windows)

Back up this folder if you have slow internet and want to keep models without re-downloading them. It is just files — copy it like any other backup.

---

## Beginner local-LLM checklist

- [ ] I installed a local LLM app (Ollama, LM Studio, GPT4All, or similar).
- [ ] I downloaded at least one model and it works with Wi-Fi turned off.
- [ ] I turned off telemetry, analytics, and automatic update checks.
- [ ] I did not create an account or sign into any cloud feature.
- [ ] I saved important chats into my encrypted notes folder.
- [ ] I backed up the app's chat database and model folder locally.
- [ ] I cleared chat history after sensitive conversations.

---

**Next:** [Tools Checklist](tools.md) — every tool mentioned in this guide, in one place.