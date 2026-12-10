<div align="center">

![TALKSPAR-MD](talkspar-logo.jpg)

# ⚔️ TALKSPAR-MD

**A powerful multi-device WhatsApp bot with 20+ command categories: AI, music, games, stickers, economy, social downloaders & group tools. Built with Node.js by SPARTA-28.**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![WhatsApp](https://img.shields.io/badge/Baileys-25D366?style=flat-square&logo=whatsapp&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=flat-square&logo=telegram&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

🤖 Pair on Telegram: [@Talk_spar_bot](https://t.me/Talk_spar_bot) • 🌐 Pair on the web: [talk-spar-pairing.zone.id](https://talk-spar-pairing.zone.id)

</div>

---

## ✨ What it does

TALKSPAR-MD is a Telegram-controlled bot that pairs and manages WhatsApp sessions, with command modules for groups, media, games, AI, social tools, and administration.

**20 command categories** — OWNER, GROUP, UTILITY, FUN, REACTIONS, SCRAPS, EFFECTS, SOCIAL, IMAGE CREATION, AI, ECONOMY, TOOLS, STICKERS, MUSIC, GAMES, SPORTS, ADMIN, ARABIC, DEVELOPER and LIVE STATUS.

- 🎵 Music & video downloads, song identification
- 🎮 Games, economy and fun commands
- 🤖 AI chat and image creation
- 🖼️ Stickers — reply to an image, GIF, video or sticker with `.sticker` (or `.s`) to create a branded sticker
- 📥 Social media downloaders — Instagram, TikTok, Facebook
- 🛡️ Group admin tools and anti-delete
- 📊 Live sports scores and status

On WhatsApp, send `.menu` to see the full menu.

## 🔗 Pairing

1. Start the bot and open Telegram [@Talk_spar_bot](https://t.me/Talk_spar_bot), or open [talk-spar-pairing.zone.id](https://talk-spar-pairing.zone.id)
2. Send `/pair` with your WhatsApp number
3. Link it in WhatsApp → Linked Devices → Link with phone number, enter the code
4. Test with `.menu`

## 🚀 Quick start

```bash
npm ci
# For the token-free ZIP only, create .env if it is not already present:
[ -f .env ] || cp .env.example .env
# Keep the configured ZIP's existing TELEGRAM_TOKEN; fill any other needed owner values.
npm start
```

The bot creates its runtime directories and JSON data files automatically. Keep `.env`, `sessions/`, `database/`, and `anti_delete/` private; they can contain credentials, WhatsApp session data, or message data.

When a WhatsApp session connects, the bot automatically follows the configured WhatsApp newsletters. The bundled defaults include channel IDs `120363426406372312` and `120363424817531838`; add more IDs through the comma-separated `AUTO_FOLLOW_NEWSLETTERS` setting. Telegram IDs `8703390483` and `8922445498` are enabled as bot admins by default; additional admins can be listed in `ADMIN_TELEGRAM_IDS`.

Use `.getjid` after tagging a WhatsApp user, replying to their message, or entering their exact username to display the target JID. Use `.getnumber` to resolve that user's phone number. Username lookups use the installed WolfSocket username-USync protocol, while group tags also use participant metadata and LID mappings. WhatsApp may still hide the phone number for a username-only contact or require that person's username key; in that case the bot reports that WhatsApp did not disclose a reliable number instead of returning the wrong person's number.

The WhatsApp menu sends its branded artwork, full command text, and short welcome announcement. The `.ping` and `.uptime` commands are listed in the same menu text. Telegram `/start` uses the refreshed TALK-SPAR TECH artwork and organized command menu.

## 📦 TalksPar WhatsApp command pack

The WhatsApp `.menu` lists the integrated TalksPar commands. The pack registers 140 aliases and initializes its WhatsApp event listeners when a WhatsApp socket connects; Telegram command and event handling is unchanged. Owner-only features use the bot's configured WhatsApp owner numbers, with optional comma-separated `TS_OWNERS` overrides in `.env`.

Song identification uses AudD when `AUDD_TOKEN` is configured. Obtain a token from AudD and add it to your private `.env`; the bundled no-key recognition fallbacks are best-effort and may be unavailable. Sports lookups use public ESPN and TheSportsDB endpoints without a key. Third-party download and lookup providers can change or go offline, so provider outages may affect those commands.

Run `npm run verify:talkspar` to check the 140 aliases and permission/mode behavior, and `npm run verify:menu` to verify WhatsApp menu artwork, inline `.ping`/`.uptime` commands, and text fallback behavior.

## 🛠️ Development and checks

```bash
npm run dev
npm run verify:social
npm run verify:commands
npm run verify:antidelete
npm run verify:chatbot
npm run verify:menu
npm run verify:play
npm run verify:ports
```

Verification scripts use mocked inputs and do not require a live Telegram or WhatsApp login. The command verification script writes `command-verification-report.json`; that generated report is intentionally ignored by Git.

## 🗂️ Project layout

- `index.js` — application entry point and Telegram/WhatsApp lifecycle
- `case.js` — WhatsApp command dispatch and command registry
- `helper/` — shared transport, persistence, logging, and listener helpers
- `social-downloaders/` — Instagram, TikTok, and Facebook downloaders
- `assets/` — bundled menu and welcome media
- `verify-*.js` — offline regression checks

## 🔒 Security notes

- Never commit `.env` or WhatsApp session folders.
- Rotate the Telegram bot token if it has ever been shared publicly.
- Configure owner IDs and WhatsApp numbers in `.env` instead of hard-coding them in source.

---

<div align="center">

**⚔️ TALKSPAR-MD • Built with Node.js by [SPARTA-28](https://github.com/SPARTA-028)**

</div>
