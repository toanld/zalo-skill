# zalo-zca

> Agent skill for building Zalo bots using [zca-js](https://github.com/RFS-ADRENO/zca-js) — the unofficial Zalo API for JavaScript/TypeScript.

## Install skill

```bash
npx skills add toanld/zalo-skill
```

Or install manually by copying the `zalo-zca/` folder into your agent's skills directory.

## What this skill does

Gives your AI agent (Claude Code, Cursor, Windsurf, etc.) full knowledge of the **zca-js v2.1.2 API** — 140+ methods covering:

| Module | Coverage |
|--------|----------|
| 🔐 Auth | Cookie login, QR login, multi-account, proxy |
| 📨 Messaging | Send text, images, files, stickers, reactions |
| 👥 Groups | Create, manage members, group events |
| 👤 Friends | Add, block, search users |
| 💬 Conversations | Pin, mute, hide, delete threads |
| 📋 Boards | Polls, notes, reminders |
| 🤖 Auto Reply | Quick messages, keyword triggers |
| 🛍️ Catalog | Product listings |
| 🎨 Stickers | Sticker packs and sending |

## Quick example

```typescript
import { Zalo } from "zca-js";

const api = await new Zalo({ selfListen: false }).loginQR();

api.listener.on("message", (msg) => {
    if (!msg.isSelf && typeof msg.data.content === "string") {
        api.sendMessage(msg.data.content, msg.threadId, msg.type);
    }
});

api.listener.start();
```

## Skill structure

```
zalo-zca/
├── SKILL.md                  # Entry point
├── auth/login.md             # Login methods
├── listeners/listeners.md    # Event listeners
├── models/enums.md           # Enums & types
└── apis/
    ├── messaging.md
    ├── friends.md
    ├── groups.md
    ├── account.md
    ├── conversations.md
    ├── boards.md
    ├── autoreply.md
    ├── catalog.md
    └── stickers.md
```

## ⚠️ Disclaimer

This skill is based on an **unofficial API**. Use at your own risk — Zalo may ban accounts that use automated bots.
