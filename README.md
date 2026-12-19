## Hi, I'm Volodymyr 👋

9th-grade student in Mannheim. Most of my time goes into one question: how do you get an AI coding agent to work for hours without babysitting it? My answer so far is a set of Claude Code plugins, and Autopilot is the main one.

**Now** — shipping **GesetzPortal**, then starting an **emulator from scratch**  
**Code** — Python (advanced) · Kotlin, PowerShell, HTML/CSS/JavaScript (basics)  
**Tools** — Git & GitHub · AI tools and local models · Linux, Windows and macOS setup  
**Speak** — Deutsch · English · Українська · Русский  
**Site** — [vobank.github.io/vobank-site](https://vobank.github.io/vobank-site)  
**Bluesky** — [@vobank.bsky.social](https://bsky.app/profile/vobank.bsky.social)  
**YouTube** — [@vobankdev](https://www.youtube.com/@vobankdev)

### Claude Code plugins

| Project | What it does |
|---|---|
| **[claude-code-autopilot](https://github.com/Vobank/claude-code-autopilot)** | The one I spend most of my time on. Claude plans the architecture first, builds in small verified steps, runs your tests and an independent reviewer, and keeps going until you stop it, instead of saying "Done!" after twenty minutes. |
| **[claude-code-hooks](https://github.com/Vobank/claude-code-hooks)** | Tiny, tested hooks you can copy in 30 seconds: one bash file each. `guard.sh` refuses `rm -rf ~`, force pushes and `curl … \| sh`; `keep-going.sh` keeps Claude working until your TODO list is done. |
| **[autopilot-arena](https://github.com/Vobank/autopilot-arena)** | Every benchmark run of Autopilot, published raw: failed runs, token costs and all. Where it doesn't help, you'll see that too. |
| **[fresh-web](https://github.com/Vobank/fresh-web)** | Lets Claude Code search and read the current web without API keys, and cite what it found. |
| **[claude-arms](https://github.com/Vobank/claude-arms)** | Hands and eyes for Claude Code on Windows, inside Windows Sandbox or a VM instead of your real desktop. |
| **[vobank-wake](https://github.com/Vobank/vobank-wake)** | Wakes your PC from anywhere so Claude Code can keep working: Wake-on-LAN relay, sleep and check-in mode, remote desktop over Tailscale only. |
| **[claude-hands](https://github.com/Vobank/claude-hands)** | Browser extension: one click moves a task from any web chat to Claude Code, and the report comes back. |

**Autopilot in 67 seconds:**

https://github.com/user-attachments/assets/1572c118-cd64-4423-b9dd-48fb04c12352

### Other things I've built

- **[postdate](https://github.com/Vobank/postdate)** — write a message now, send it later: email, Telegram, Discord, Slack or a webhook, from your own computer or from Cloudflare.
- **[TextFixer](https://github.com/Vobank/TextFixer)** — fixes what you're typing with one hotkey, plus iPhone-style autocorrect in any Windows app. 49 languages.
- **[Ulvar](https://github.com/Vobank/Ulvar)** — a local AI assistant for Windows, like a desktop Claude app that never leaves your machine. 300+ PC-control skills, encrypted chats (a learning project, not audited).
- **[photo](https://github.com/Vobank/photo)** — a local image generation and editing studio for NVIDIA RTX cards.
- **[SafeVault](https://github.com/Vobank/SafeVault)** — encrypts files and notes with a master password (AES-256-GCM, scrypt). Fully offline. A learning project, not audited.

### Coming soon

- **GesetzPortal** — German federal law in one place: read it, search it, ask questions about it.
- **An emulator, from scratch.** I'll document the whole thing as I go.

### How I work

Most of my code is written by Claude Code. My part is the rest: I decide what to build and what it has to do, try it on my own PC, read the reviews and send the work back when it is wrong. The whole split for Autopilot is in [How this was built](https://github.com/Vobank/claude-code-autopilot/blob/main/docs/how-it-was-built.md). Questions and issues are welcome in any of my repos.
