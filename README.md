# RAI MD BOT

**A powerful, modular WhatsApp automation assistant with Telegram integration and a web dashboard.**

RAI MD BOT brings everyday automation, group administration, media utilities, AI assistance, and useful information tools together in one organized platform.

> Built for responsible automation. Use the bot only on accounts, groups, and services you own or are authorized to manage. Security utilities must be used only on systems you have permission to test.

---

## ✦ Core Features

- **WhatsApp Automation** — a broad command system for common tasks.
- **Group Management** — moderation and administration tools for authorized groups.
- **Media Utilities** — supported media search and download integrations.
- **Image Tools** — image editing and media utilities.
- **AI Assistant** — optional AI-powered chat responses.
- **Islamic Section** — Quran, Hadith, prayer information, Qibla, and Asma ul Husna.
- **Fun & Games** — jokes, memes, trivia, and interactive commands.
- **Information Tools** — weather, GitHub, WHOIS, and IP information lookups.
- **Web Dashboard** — browser-based management and broadcast controls.
- **Telegram Integration** — pairing and bot-management integration.
- **Premium System** — premium-user access and feature controls.
- **Status & Group Utilities** — configurable status and group-management features.

## ⚙️ Requirements

- Node.js and npm
- WhatsApp account supported by the project's connection library
- Telegram bot token from [@BotFather](https://t.me/BotFather), if Telegram integration is enabled
- OpenAI API key, if AI features are enabled

## 🚀 Installation

```bash
git clone <your-repository-url>
cd <project-folder>
npm install
npm start
```

Use the actual repository URL and folder name for your project.

## 🔐 Environment Configuration

Create a `.env` file in the project root and configure the values below:

| Variable | Purpose |
|---|---|
| `TELEGRAM_BOT_TOKEN` | Telegram bot token |
| `OWNER_NUMBER` | Bot owner's WhatsApp number |
| `OWNER_TELEGRAM_ID` | Owner's Telegram user ID |
| `OPENAI_API_KEY` | Optional key for AI features |
| `ADMIN_PASSWORD` | Password for the web dashboard |
| `PORT` | Dashboard port |

**Security note:** Never publish your `.env` file, API keys, session files, or dashboard password. Set a unique, strong dashboard password and rotate any credential that has been exposed.

## 🧩 Command Categories

| Category | Example commands / functions |
|---|---|
| Media | `song`, `video`, `youtube`, `instagram`, `tiktok`, `facebook` |
| Group Management | `kick`, `add`, `promote`, `demote`, `mute`, `revoke` |
| Information & Security | `weather`, `github`, `ipinfo`, `whois`, `portscan` |
| Fun | `joke`, `meme`, `dare`, `truth`, `ship`, `trivia` |
| Islamic | `quran`, `hadith`, `prayer`, `qibla`, `asmaulhusna` |
| System | `uptime`, `serverinfo`, `speedtest`, `device` |

Command availability depends on the project's implementation and configuration. Use network or security checks only for systems you own or have explicit permission to assess.

## 🌐 Web Dashboard

When the application is running, open:

```text
http://localhost:3000
```

If you change the `PORT` environment variable, use that configured port instead.

## 🛡️ Responsible Use

- Respect WhatsApp, Telegram, and third-party platform terms.
- Get permission before managing a group or accessing a system.
- Do not use automation for harassment, unsolicited bulk messaging, account abuse, or unauthorized access.
- Protect user data and avoid collecting or sharing private information without permission.

## 📄 License

MIT — see the repository's license file for details.
