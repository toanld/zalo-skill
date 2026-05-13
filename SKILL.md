---
name: zalo-zca
description: >
  Hỗ trợ viết code bot Zalo bằng thư viện zca-js (unofficial Zalo API cho JavaScript/TypeScript).
  Dùng skill này bất cứ khi nào người dùng đề cập đến: zca-js, zalo-zca, bot Zalo, Zalo bot, tự động hóa
  Zalo, gửi tin nhắn Zalo tự động, lắng nghe tin nhắn Zalo, quản lý nhóm Zalo qua code,
  hoặc bất kỳ tác vụ nào liên quan đến tương tác Zalo qua JavaScript/TypeScript.
  LUÔN dùng skill này khi hỏi về zca-js hoặc zalo-zca — bao gồm đầy đủ 140+ API v2.1.2.
---

# zalo-zca Skill (v2.1.2)

> ⚠️ **Unofficial API** — có thể vi phạm chính sách Zalo, tài khoản có thể bị khóa.

## Cài đặt
```bash
bun add zca-js   # hoặc npm install zca-js
```

## Tài liệu chi tiết theo nhóm

Khi người dùng hỏi về một hàm hoặc tính năng cụ thể, đọc file tương ứng:

| Chủ đề | File |
|--------|------|
| Đăng nhập (Cookie, QR, nhiều tài khoản, proxy, imageMetadataGetter) | `auth/login.md` |
| Listeners (message, reaction, undo, group_event, friend_event) | `listeners/listeners.md` |
| **Enums & Models** (ThreadType, TextStyle, Reactions, GroupEventType...) | `models/enums.md` |
| API — Tin nhắn | `apis/messaging.md` |
| API — Bạn bè | `apis/friends.md` |
| API — Nhóm | `apis/groups.md` |
| API — Tài khoản & Cài đặt | `apis/account.md` |
| API — Cuộc trò chuyện (ghim, ẩn, mute, xóa...) | `apis/conversations.md` |
| API — Poll, Note, Reminder, Board | `apis/boards.md` |
| API — Quick Message & Auto Reply | `apis/autoreply.md` |
| API — Catalog & Sản phẩm | `apis/catalog.md` |
| API — Sticker | `apis/stickers.md` |

## Ví dụ nhanh

### Echo Bot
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

### Welcome Bot
```typescript
import { Zalo, GroupEventType, ThreadType } from "zca-js";

const api = await new Zalo().loginQR();

api.listener.on("group_event", async (data) => {
    if (data.type === GroupEventType.JOIN) {
        await api.sendMessage("🎉 Chào mừng!", data.threadId, ThreadType.Group);
    }
});

api.listener.start();
```

## Quy tắc chung

- `getOwnId()` là **synchronous** — không cần `await`
- Luôn check `!message.isSelf` để tránh bot reply chính mình vô hạn
- `api.listener.start()` gọi **sau** khi đã đăng ký tất cả listeners
- Chỉ **1 listener** mỗi tài khoản — mở Zalo web sẽ ngắt listener
- `keepAlive()` nên gọi định kỳ: `setInterval(() => api.keepAlive(), 30000)`

## Nguồn
- Docs: https://zca-js.tdung.com/vi/
- GitHub: https://github.com/RFS-ADRENO/zca-js
