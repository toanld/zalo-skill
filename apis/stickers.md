# API — Sticker

## getStickers
Tìm sticker theo từ khóa, trả về danh sách ID.
```typescript
api.getStickers(keyword: string): Promise<number[]>
```

## getStickersDetail
Lấy thông tin chi tiết sticker theo ID.
```typescript
api.getStickersDetail(stickerIds: number | number[]): Promise<StickerDetail[]>
// StickerDetail: { id, cateId, type, text, uri, fkey, stickerUrl,
//   stickerSpriteUrl, stickerWebpUrl, totalFrames, duration, checksum, ... }
```

## searchSticker *(mới v2)*
Tìm sticker theo từ khóa, trả về thông tin cơ bản.
```typescript
api.searchSticker(keyword: string, limit?: number): Promise<StickerBasic[]>
// StickerBasic: { type, cate_id, sticker_id }
```

## getStickerCategoryDetail *(mới v2)*
Lấy tất cả sticker trong một danh mục.
```typescript
api.getStickerCategoryDetail(cateId: number): Promise<StickerDetail[]>
```

---

## Ví dụ: Tìm và gửi sticker

```typescript
import { ThreadType } from "zca-js";

// Cách 1: getStickers → getStickersDetail → sendSticker
const ids = await api.getStickers("hello");
const details = await api.getStickersDetail(ids[0]);
const sticker = details[0];
await api.sendSticker(
    { id: sticker.id, cateId: sticker.cateId, type: sticker.type },
    threadId,
    ThreadType.Group
);

// Cách 2: Trong listener — trả sticker khi nhận từ khóa
api.listener.on("message", async (msg) => {
    if (!msg.isSelf && msg.data.content === "sticker") {
        const ids = await api.getStickers("haha");
        const [sticker] = await api.getStickersDetail(ids[0]);
        await api.sendSticker(
            { id: sticker.id, cateId: sticker.cateId, type: sticker.type },
            msg.threadId, msg.type
        );
    }
});
```

Xem thêm `sendSticker` tại `apis/messaging.md`.
