# API — Quick Message & Auto Reply

## Quick Message (Tin nhắn nhanh)

Quick Message là các mẫu tin nhắn gắn với từ khóa, giúp reply nhanh.

### addQuickMessage
```typescript
api.addQuickMessage(payload: {
    keyword: string;
    title: string;
    media?: AttachmentSource;
}): Promise<{
    item: QuickMessage;
    version: number;
}>
```
```typescript
await api.addQuickMessage({
    keyword: "/xin chao",
    title: "Xin chào! Tôi có thể giúp gì cho bạn?",
});
```

### updateQuickMessage
```typescript
api.updateQuickMessage(
    payload: { keyword: string; title: string; media?: AttachmentSource },
    itemId: number
): Promise<{ item: QuickMessage; version: number }>
```

### removeQuickMessage
```typescript
api.removeQuickMessage(itemIds: number | number[]): Promise<{
    itemIds: number[];
    version: number;
}>
```

### getQuickMessageList
```typescript
api.getQuickMessageList(): Promise<{
    cursor: number;
    version: number;
    items: QuickMessage[];
}>
// QuickMessage: { id, keyword, type, createdTime, lastModified,
//   message: { title, params }, media: { items: [{type, photoId, rawUrl, ...}] } | null }
```

---

## Auto Reply (Trả lời tự động)

Auto Reply tự động trả lời tin nhắn trong khoảng thời gian được cài đặt.

### createAutoReply
```typescript
api.createAutoReply(payload: {
    content: string;
    isEnable: boolean;
    startTime: number;     // timestamp ms
    endTime: number;       // timestamp ms
    scope: AutoReplyScope;
    uids?: string | string[];  // cần khi scope là SpecificFriends hoặc FriendsExcept
}): Promise<{ item: AutoReplyItem; version: number }>
```
```typescript
import { AutoReplyScope } from "zca-js";

// Bật auto reply cho tất cả trong 24 giờ tới
await api.createAutoReply({
    content: "Tôi đang bận, sẽ trả lời sau. Cảm ơn!",
    isEnable: true,
    startTime: Date.now(),
    endTime: Date.now() + 86400000,
    scope: AutoReplyScope.Everyone,
});
// AutoReplyScope: Everyone=0, Stranger=1, SpecificFriends=2, FriendsExcept=3
```

### updateAutoReply
```typescript
api.updateAutoReply(payload: {
    id: number;
    content: string;
    isEnable: boolean;
    startTime: number;
    endTime: number;
    scope: AutoReplyScope;
    uids?: string | string[];
}): Promise<{ item: AutoReplyItem; version: number }>
```

### deleteAutoReply
```typescript
api.deleteAutoReply(id: number): Promise<{ item: number; version: number }>
```

### getAutoReplyList
```typescript
api.getAutoReplyList(): Promise<...>
// Trả về danh sách AutoReplyItem:
// { id, weight, enable, content, scope, uids, startTime, endTime,
//   ownerId, recurrence, createdTime, modifiedTime }
```
