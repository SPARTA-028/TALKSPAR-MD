# TALK-SPAR TECH — running on Pterodactyl

A Telegram-controlled WhatsApp bot. One process, one Node app — no database
server, no external service required.

## Egg settings

| Field | Value |
|---|---|
| Startup command | `node index.js` (or `npm start`) |
| Install script | `npm install --no-audit --no-fund` |
| Docker image | `ghcr.io/parkervcp/yolks:nodejs_20` (Node 20+ required) |
| Memory | 1024 MB recommended — `canvas` and `sharp` are native deps |
| Disk | 1.5 GB (deps are ~500 MB, `assets/` is 12 MB) |
| Port | the bot opens a health server on `PORT` (default `3001`) — give the server one allocation, e.g. `:3002` |

## Environment variables

Set these in the egg's *Variables*, or as a startup override. `.env` is read too,
but variables are safer: they survive a reinstall.

**Required**

```env
TELEGRAM_TOKEN=123456:ABC…          # from @BotFather
OWNER_TELEGRAM_ID=8703390483        # your Telegram numeric id, from @userinfobot
OWNER_NAME=TALK-SPAR TECH
BOT_NAME=TALK-SPAR
COMPANY=TALK-SPAR TECH
CREDITS=SPARTA28 & TALKSPAR
DEVELOPER_NAME=SPARTA28_AND_TALKSPAR
```

**WhatsApp owner numbers** (digits, no `+`):

```env
SUDO_NUMBER=2547XXXXXXXX
OWNER_WHATSAPP_NUMBER=2547XXXXXXXX
```

**Useful extras**

```env
PORT=3002
DEFAULT_PREFIX=.
TZ=Africa/Nairobi
REQUIRED_PAIR_LINK=                 # e.g. https://talk-spar-tech.vercel.app
AUTO_FOLLOW_NEWSLETTERS=
AUTO_JOIN_GROUPS=
GROQ_API_KEY=                       # only if you use .ai
```

Leave `REQUIRED_CHANNEL` / `REQUIRED_GROUP` empty unless you want a join gate
before pairing.

## First run

1. Start the server. The console prints the bot handle once Telegraf connects.
2. In Telegram, message your bot: `/start`.
3. `/pair 2547XXXXXXXX` → the bot replies with an 8-character code.
4. Phone: **WhatsApp → Linked devices → Link with phone number** → enter it.
5. Back in Telegram the session flips to connected. Send `.menu` from that
   WhatsApp to confirm the bot answers.

## Where state lives

| Path | Contents — keep private |
|---|---|
| `sessions/` | WhatsApp auth state (a paired number lives here) |
| `database/` | JSON stores: users, groups, settings, warnings |
| `anti_delete/` | cached deleted messages |
| `.env` | tokens — never commit it |

Back up `sessions/` before a reinstall, otherwise every number has to be paired
again. `reinstall` in Pterodactyl **wipes the container filesystem**; use the
backup tab, not reinstall, to move servers.

## Troubleshooting

| Symptom | Cause |
|---|---|
| `npm install` fails on `canvas` | Node version too new/old — pin the Node 20 image |
| Bot starts, Telegram silent | `TELEGRAM_TOKEN` wrong, or a second instance is polling the same token (Telegram allows only one) |
| Pairing code never appears | the number already has a linked device limit; remove an old device in WhatsApp first |
| `EADDRINUSE` on start | two servers share the allocation — give this one its own port |
| Crash loop after pairing | check `sessions/` permissions; the container user must own the folder |

## Notes

- Telegram polling means **only one process per token**. Do not run two servers
  with the same `TELEGRAM_TOKEN`.
- `AUTO_FOLLOW_NEWSLETTERS` / `AUTO_JOIN_GROUPS` run on every new session — leave
  them empty with a fresh number unless you mean it.
- The `.verify-*` scripts are maintenance checks, not needed at runtime.

## WolfSocket

The bot uses the published `wolfsocket` package, a Baileys-compatible fork. Install
it with the rest of the dependencies using `npm install`. The application keeps
its existing helper APIs and saves multi-file session credentials under each
session directory. Use Node 20.19+ (22+ recommended).
