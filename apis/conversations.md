# API — Cuộc trò chuyện

## Ghim (Pin)

### setPinnedConversations
Ghim hoặc bỏ ghim cuộc trò chuyện.
```typescript
api.setPinnedConversations(
    pinned: boolean,
    threadId: string | string[],
    type?: ThreadType
): Promise<"">
```

### getPinConversations
```typescript
api.getPinConversations(): Promise<{
    conversations: string[];
    version: number;
}>
```

---

## Ẩn (Hidden)

### setHiddenConversations
Ẩn hoặc bỏ ẩn cuộc trò chuyện.
```typescript
api.setHiddenConversations(
    hidden: boolean,
    threadId: string | string[],
    type?: ThreadType
): Promise<"">
```

### getHiddenConversations
```typescript
api.getHiddenConversations(): Promise<{
    pin: string;
    threads: { is_group: number; thread_id: string }[];
}>
```

### updateHiddenConversPin
Đổi mã PIN để mở khóa cuộc trò chuyện ẩn.
```typescript
api.updateHiddenConversPin(pin: string): Promise<"">
```

### resetHiddenConversPin
Reset mã PIN về mặc định.
```typescript
api.resetHiddenConversPin(): Promise<"">
```

---

## Lưu trữ (Archive)

### getArchivedChatList
```typescript
api.getArchivedChatList(): Promise<...>
```

### updateArchivedChatList *(mới v2)*
```typescript
api.updateArchivedChatList(
    isArchived: boolean,
    conversations: { id: string; type: ThreadType } | { id: string; type: ThreadType }[]
): Promise<{ needResync: boolean; version: number }>
```

---

## Xóa chat

### deleteChat
Xóa toàn bộ lịch sử tin nhắn trong một cuộc trò chuyện.
```typescript
api.deleteChat(
    lastMessage: {
        ownerId: string;     // userId của người gửi tin nhắn cuối
        cliMsgId: string;
        globalMsgId: string;
    },
    threadId: string,
    type?: ThreadType
): Promise<{ status: number }>
```

---

## Đánh dấu chưa đọc

### addUnreadMark
```typescript
api.addUnreadMark(threadId: string, type?: ThreadType): Promise<{
    data: { updateId: number };
    status: number;
}>
```

### removeUnreadMark
```typescript
api.removeUnreadMark(threadId: string, type?: ThreadType): Promise<{
    data: { updateId: number };
    status: number;
}>
```

### getUnreadMark
```typescript
api.getUnreadMark(): Promise<{
    data: { convsGroup: UnreadMark[]; convsUser: UnreadMark[] };
    status: number;
}>
// UnreadMark: { id, cliMsgId, fromUid, ts }
```

---

## Tắt thông báo (Mute)

### setMute
```typescript
api.setMute(
    params: {
        duration?: MuteDuration | number;  // giây, hoặc MuteDuration enum
        action?: MuteAction;
    } | undefined,
    threadId: string,
    type?: ThreadType
): Promise<"">
```
```typescript
import { MuteDuration, MuteAction } from "zca-js";

// Tắt thông báo 1 tiếng
await api.setMute({ duration: MuteDuration.ONE_HOUR }, threadId, ThreadType.Group);

// Tắt thông báo mãi mãi
await api.setMute({ duration: MuteDuration.FOREVER }, threadId);

// Bật lại thông báo
await api.setMute({ action: MuteAction.UNMUTE }, threadId);

// Tắt thông báo tùy chỉnh (5 phút = 300 giây)
await api.setMute({ duration: 300 }, threadId);
```

### getMute
```typescript
api.getMute(): Promise<{
    chatEntries: MuteEntriesInfo[];
    groupChatEntries: MuteEntriesInfo[];
}>
// MuteEntriesInfo: { id, duration, startTime, systemTime, currentTime, muteMode }
```

---

## Tự xóa tin nhắn (Auto Delete)

### updateAutoDeleteChat
Cài đặt thời gian tự xóa tin nhắn.
```typescript
api.updateAutoDeleteChat(
    ttl: ChatTTL,
    threadId: string,
    type?: ThreadType
): Promise<"">
```
```typescript
import { ChatTTL } from "zca-js";
await api.updateAutoDeleteChat(ChatTTL.SEVEN_DAYS, threadId, ThreadType.Group);
// ChatTTL: NO_DELETE=0, ONE_DAY, SEVEN_DAYS, FOURTEEN_DAYS
```

### getAutoDeleteChat
```typescript
api.getAutoDeleteChat(): Promise<...>
```

---

## Labels (Nhãn)

### getLabels
```typescript
api.getLabels(): Promise<{
    labelData: LabelData[];
    version: number;
    lastUpdateTime: number;
}>
// LabelData: { id, text, textKey, conversations: string[], color, offset, emoji, createTime }
```

### updateLabels
```typescript
api.updateLabels(payload: {
    labelData: LabelData[];
    version: number;
}): Promise<{ labelData, version, lastUpdateTime }>
```
