# API — Tin nhắn

## sendMessage

Gửi tin nhắn văn bản hoặc có đính kèm đến cá nhân hoặc nhóm.

```typescript
api.sendMessage(
    message: string | MessageContent,
    threadId: string,
    type?: ThreadType   // default: ThreadType.User
): Promise<{ message: { msgId: number } | null, attachment: { msgId: number }[] }>
```

### Ví dụ

```typescript
import { ThreadType, TextStyle, Urgency } from "zca-js";

// Text đơn giản
await api.sendMessage("Xin chào!", threadId, ThreadType.User);

// Có định dạng và mức độ khẩn
const text = "Cuộc họp 15 phút nữa!";
await api.sendMessage({
    msg: text,
    urgency: Urgency.Important,   // Default=0, Important=1, Urgent=2
    styles: [
        { start: 0, len: text.length, st: TextStyle.Bold },
        { start: 0, len: text.length, st: TextStyle.Red },
    ],
}, groupId, ThreadType.Group);

// Trả lời kèm trích dẫn (quote)
api.listener.on("message", (msg) => {
    if (!msg.isSelf) {
        api.sendMessage({ msg: "ok!", quote: msg }, msg.threadId, msg.type);
    }
});

// @mention trong nhóm
await api.sendMessage({
    msg: "Xin chào @Nam",
    mentions: [{ pos: 9, uid: "userId_of_Nam", len: 4 }],
}, groupId, ThreadType.Group);

// Gửi file đính kèm
import path from "path";
await api.sendMessage({
    msg: "",
    attachments: [path.resolve("./document.pdf")],
}, threadId, ThreadType.Group);

// Tin nhắn tự xóa sau 60 giây
await api.sendMessage({ msg: "Tin nhắn bí mật", ttl: 60000 }, threadId);
```

---

## deleteMessage

Xóa một tin nhắn.

```typescript
api.deleteMessage(
    dest: {
        data: { cliMsgId: string; msgId: string; uidFrom: string };
        threadId: string;
        type?: ThreadType;
    },
    onlyMe?: boolean   // true = chỉ xóa phía mình, false = xóa cả 2 phía (default: false)
): Promise<{ status: number }>
```

```typescript
// Xóa tin nhắn vừa nhận
api.listener.on("message", async (msg) => {
    if (typeof msg.data.content === "string" && msg.data.content === "xóa") {
        await api.deleteMessage({
            data: {
                cliMsgId: msg.data.cliMsgId,
                msgId: msg.data.msgId,
                uidFrom: msg.data.uidFrom,
            },
            threadId: msg.threadId,
            type: msg.type,
        });
    }
});
```

---

## undo

Thu hồi tin nhắn đã gửi.

```typescript
api.undo(
    payload: { msgId: string | number; cliMsgId: string | number },
    threadId: string,
    type?: ThreadType
): Promise<{ status: number }>
```

```typescript
const sent = await api.sendMessage("nhầm rồi", threadId);
if (sent.message) {
    await api.undo({ msgId: sent.message.msgId, cliMsgId: "..." }, threadId);
}
```

---

## forwardMessage

Chuyển tiếp tin nhắn đến nhiều thread.

```typescript
api.forwardMessage(
    payload: { message: string; ttl?: number },
    threadIds: string[],
    type?: ThreadType
): Promise<{
    success: { clientId: string; msgId: string }[];
    fail: { clientId: string; error_code: string }[];
}>
```

---

## sendSticker

Gửi sticker. Cần lấy sticker trước bằng `getStickers` + `getStickersDetail`.

```typescript
api.sendSticker(
    sticker: { id: number; cateId: number; type: number },
    threadId: string,
    type?: ThreadType
): Promise<{ msgId: number }>
```

```typescript
// Tìm và gửi sticker theo từ khóa
const ids = await api.getStickers("hello");          // → number[]
const [sticker] = await api.getStickersDetail(ids[0]); // → StickerDetail[]
await api.sendSticker(
    { id: sticker.id, cateId: sticker.cateId, type: sticker.type },
    threadId, ThreadType.Group
);
```

---

## sendVideo

Gửi video qua URL.

```typescript
api.sendVideo(
    options: {
        msg?: string;
        videoUrl: string;
        thumbnailUrl: string;
        duration?: number;   // ms. Ví dụ: 5.5s = 5500
        width?: number;
        height?: number;
        ttl?: number;        // tự xóa (ms), default: 0
    },
    threadId: string,
    type?: ThreadType
): Promise<{ msgId: number }>
```

---

## sendVoice

Gửi tin nhắn thoại qua URL.

```typescript
api.sendVoice(
    options: { voiceUrl: string; ttl?: number },
    threadId: string,
    type?: ThreadType
): Promise<{ msgId: string }>
```

---

## sendLink

Gửi link kèm preview.

```typescript
api.sendLink(
    options: { msg?: string; link: string; ttl?: number },
    threadId: string,
    type?: ThreadType
): Promise<{ msgId: string }>
```

```typescript
await api.sendLink({ msg: "Xem thử nhé", link: "https://example.com" }, threadId);
```

---

## sendCard

Chia sẻ danh thiếp người dùng.

```typescript
api.sendCard(
    options: { userId: string; phoneNumber?: string; ttl?: number },
    threadId: string,
    type?: ThreadType
): Promise<{ msgId: number }>
```

---

## sendBankCard

Gửi thông tin thẻ ngân hàng.

```typescript
api.sendBankCard(
    payload: {
        binBank: BinBankCard;      // xem models/enums.md
        numAccBank: string;
        nameAccBank?: string;
    },
    threadId: string,
    type?: ThreadType
): Promise<"">
```

```typescript
import { BinBankCard } from "zca-js";
await api.sendBankCard(
    { binBank: BinBankCard.Vietcombank, numAccBank: "1234567890", nameAccBank: "Nguyen Van A" },
    threadId
);
```

---

## sendReport

Báo cáo người dùng hoặc nhóm.

```typescript
api.sendReport(
    options: { reason: ReportReason.Other; content: string }
           | { reason: Exclude<ReportReason, ReportReason.Other> },
    threadId: string,
    type?: ThreadType
): Promise<{ reportId: string }>
```

```typescript
import { ReportReason } from "zca-js";
await api.sendReport({ reason: ReportReason.Fraud }, threadId);
await api.sendReport({ reason: ReportReason.Other, content: "Spam liên tục" }, threadId);
// ReportReason: Sensitive=1, Annoy=2, Fraud=3, Other=0
```

---

## uploadAttachment

Upload file đính kèm (không kèm tin nhắn).

```typescript
api.uploadAttachment(
    sources: AttachmentSource | AttachmentSource[],
    threadId: string,
    type?: ThreadType
): Promise<(ImageResponse | VideoResponse | FileResponse)[]>

// ImageResponse: { normalUrl, photoId, hdUrl, thumbUrl, width, height, fileType: "image" }
// VideoResponse: { fileUrl, fileId, checksum, fileName, fileType: "video" }
// FileResponse:  { fileUrl, fileId, checksum, fileName, fileType: "others" }
```

---

## addReaction

Thả cảm xúc vào tin nhắn.

```typescript
api.addReaction(
    icon: Reactions | { rType: number; source: number; icon: string },
    dest: {
        data: { msgId: string; cliMsgId: string };
        threadId: string;
        type: ThreadType;
    }
): Promise<{ msgIds: number[] }>
```

```typescript
import { Reactions } from "zca-js";

api.listener.on("message", (msg) => {
    api.addReaction(Reactions.LIKE, {
        data: { msgId: msg.data.msgId, cliMsgId: msg.data.cliMsgId },
        threadId: msg.threadId,
        type: msg.type,
    });
});
```

---

## sendTypingEvent / sendSeenEvent / sendDeliveredEvent

```typescript
// Gửi trạng thái đang nhập
api.sendTypingEvent(threadId: string, type?: ThreadType, destType?: DestType)
: Promise<{ status: number }>

// Đánh dấu đã xem
api.sendSeenEvent(messages: MessageParams | MessageParams[], type?: ThreadType)
: Promise<{ status: number }>

// Đánh dấu đã nhận
api.sendDeliveredEvent(isSeen: boolean, messages: MessageParams | MessageParams[], type?: ThreadType)
: Promise<"" | { status: number }>
```

---

## parseLink

Lấy metadata của một URL.

```typescript
api.parseLink(link: string): Promise<{
    data: { thumb, title, desc, src, href, media: { type, streamUrl, ... } };
    error_maps: Record<string, number>;
}>
```
