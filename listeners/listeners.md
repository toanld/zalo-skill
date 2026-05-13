# Listeners — zca-js

> **Quan trọng:** Chỉ **1 web listener** mỗi tài khoản tại một thời điểm.  
> Mở Zalo trên trình duyệt trong khi listener đang chạy sẽ ngắt listener.  
> Luôn gọi `api.listener.start()` **sau** khi đã đăng ký tất cả listeners.

## Khởi động & dừng

```typescript
api.listener.start({ retryOnClose?: true }); // bắt đầu lắng nghe
api.listener.stop();                          // dừng

// Lấy tin nhắn/reaction cũ
api.listener.requestOldMessages(ThreadType.Group, lastMsgId?: string | null);
api.listener.requestOldReactions(ThreadType.User, lastMsgId?: string | null);
```

---

## Listener: message

Nhận tin nhắn mới từ cá nhân hoặc nhóm.

```typescript
import { ThreadType } from "zca-js";

api.listener.on("message", (message) => {
    // message.type       — ThreadType.User | ThreadType.Group
    // message.threadId   — string: id người dùng hoặc nhóm
    // message.isSelf     — boolean: true nếu do chính mình gửi
    // message.data       — TMessage (User) hoặc TGroupMessage (Group)

    // message.data.content  — string (text thuần) | TAttachmentContent | object
    // message.data.msgId    — string
    // message.data.cliMsgId — string
    // message.data.uidFrom  — string: id người gửi
    // message.data.idTo     — string: id người nhận / nhóm
    // message.data.dName    — string: tên người gửi
    // message.data.ts       — string: timestamp
    // message.data.ttl      — number: thời gian sống (ms)
    // message.data.quote    — TQuote | undefined (tin nhắn được trích dẫn)
    // message.data.mentions — TMention[] | undefined (chỉ có ở GroupMessage)
    //   TMention: { uid, pos, len, type: 0|1 }

    const isText = typeof message.data.content === "string";

    switch (message.type) {
        case ThreadType.User:
            if (!message.isSelf && isText) {
                console.log("DM từ", message.data.uidFrom, ":", message.data.content);
            }
            break;
        case ThreadType.Group:
            if (!message.isSelf && isText) {
                console.log("Nhóm", message.threadId, ":", message.data.content);
            }
            break;
    }
});
```

**Reply lại tin nhắn (với quote):**
```typescript
api.listener.on("message", (msg) => {
    if (!msg.isSelf && typeof msg.data.content === "string") {
        api.sendMessage(
            { msg: "Đã nhận!", quote: msg }, // pass trực tiếp msg object làm quote
            msg.threadId,
            msg.type
        );
    }
});
```

---

## Listener: reaction

Nhận sự kiện người dùng thả cảm xúc vào tin nhắn.

```typescript
api.listener.on("reaction", (reaction) => {
    // reaction.data     — TReaction
    // reaction.threadId — string
    // reaction.isSelf   — boolean
    // reaction.isGroup  — boolean

    // reaction.data.content.rIcon   — Reactions enum (emoji code)
    // reaction.data.content.rMsg    — [{ gMsgID, cMsgID, msgType }] (tin nhắn được react)
    // reaction.data.content.rType   — number
    // reaction.data.content.source  — number
    // reaction.data.uidFrom         — string: ai react
    // reaction.data.idTo            — string

    console.log("React:", reaction.data.content.rIcon, "bởi", reaction.data.uidFrom);
});
```

---

## Listener: undo

Nhận sự kiện thu hồi tin nhắn.

```typescript
api.listener.on("undo", (undo) => {
    // undo.data     — TUndo
    // undo.threadId — string
    // undo.isSelf   — boolean
    // undo.isGroup  — boolean

    // undo.data.content.globalMsgId — number
    // undo.data.content.cliMsgId    — number
    // undo.data.content.deleteMsg   — number
    // undo.data.uidFrom             — string: ai thu hồi

    console.log("Tin nhắn bị thu hồi bởi", undo.data.uidFrom);
});
```

---

## Listener: group_event

Nhận các sự kiện trong nhóm (thành viên vào/ra, đổi tên, ghim tin, v.v.)

```typescript
import { GroupEventType } from "zca-js";

api.listener.on("group_event", (data) => {
    // data.type     — GroupEventType
    // data.threadId — string: id nhóm
    // data.isSelf   — boolean
    // data.act      — string

    switch (data.type) {

        // --- Thành viên ---
        case GroupEventType.JOIN:
            // data.data — TGroupEventBase
            // data.data.updateMembers: [{ id, dName, avatar, type }]
            console.log("Thành viên mới:", data.data.updateMembers);
            break;

        case GroupEventType.LEAVE:
            // data.data — TGroupEventBase
            console.log("Thành viên rời nhóm:", data.data.updateMembers);
            break;

        case GroupEventType.REMOVE_MEMBER:
            // data.data — TGroupEventBase
            console.log("Thành viên bị xóa:", data.data.updateMembers);
            break;

        case GroupEventType.JOIN_REQUEST:
            // data.data — TGroupEventJoinRequest
            // data.data.uids: string[]   (danh sách người xin vào)
            // data.data.totalPending: number
            // data.data.groupId: string
            // CHÚ Ý: thành viên thường KHÔNG nhận event này, chỉ admin nhận
            console.log("Yêu cầu vào nhóm:", data.data.uids);
            break;

        case GroupEventType.BLOCK_MEMBER:
            // data.data — TGroupEventBase
            break;

        // --- Admin ---
        case GroupEventType.ADD_ADMIN:
            // data.data — TGroupEventBase
            // data.data.updateMembers: người được thăng
            break;

        case GroupEventType.REMOVE_ADMIN:
            // data.data — TGroupEventBase
            break;

        // --- Cài đặt nhóm ---
        case GroupEventType.UPDATE_SETTING:
            // data.data — TGroupEventBase
            // data.data.groupSetting: GroupSetting object
            break;

        case GroupEventType.UPDATE:
        case GroupEventType.UPDATE_AVATAR:
            break;

        // --- Link nhóm ---
        case GroupEventType.NEW_LINK:
            // data.data — TGroupEventBase
            // data.data.info.group_link: string
            break;

        // --- Ghim (Pin topic) ---
        case GroupEventType.NEW_PIN_TOPIC:
        case GroupEventType.UPDATE_PIN_TOPIC:
        case GroupEventType.UNPIN_TOPIC:
            // data.data — TGroupEventPinTopic
            // data.data.topic: GroupTopic
            // data.data.actorId: string
            // data.data.oldBoardVersion, boardVersion: number
            break;

        case GroupEventType.REORDER_PIN_TOPIC:
            // data.data — TGroupEventReorderPinTopic
            // data.data.topics: [{ topicId, topicType }]
            break;

        // --- Board (Note/Poll) ---
        case GroupEventType.UPDATE_BOARD:
        case GroupEventType.REMOVE_BOARD:
            // data.data — TGroupEventBoard
            // data.data.groupTopic: GroupTopic | ReminderGroup
            break;

        case GroupEventType.UPDATE_TOPIC:
        case GroupEventType.REMOVE_TOPIC:
            break;

        // --- Reminder ---
        case GroupEventType.ACCEPT_REMIND:
        case GroupEventType.REJECT_REMIND:
            // data.data — TGroupEventRemindRespond
            // data.data.topicId: string
            // data.data.updateMembers: string[]
            break;

        case GroupEventType.REMIND_TOPIC:
            // data.data — TGroupEventRemindTopic
            // data.data.msg, editorId, startTime, repeat...
            break;

        case GroupEventType.UNKNOWN:
            break;
    }
});
```

---

## Listener: friend_event

Nhận sự kiện liên quan đến bạn bè.

```typescript
import { FriendEventType } from "zca-js";

api.listener.on("friend_event", (data) => {
    // data.type     — FriendEventType
    // data.threadId — string
    // data.isSelf   — boolean

    switch (data.type) {
        case FriendEventType.ADD:        // thêm bạn thành công
        case FriendEventType.REMOVE:     // xóa bạn
        case FriendEventType.BLOCK:      // chặn
        case FriendEventType.UNBLOCK:    // bỏ chặn
        case FriendEventType.BLOCK_CALL:
        case FriendEventType.UNBLOCK_CALL:
            // data.data — string (userId)
            break;

        case FriendEventType.REQUEST:
            // data.data — { toUid, fromUid, src, message }
            console.log("Lời mời kết bạn từ:", data.data.fromUid);
            break;

        case FriendEventType.UNDO_REQUEST:
        case FriendEventType.REJECT_REQUEST:
            // data.data — { toUid, fromUid }
            break;

        case FriendEventType.SEEN_FRIEND_REQUEST:
            // data.data — string[] (danh sách uid đã xem lời mời)
            break;

        case FriendEventType.PIN_CREATE:
            // data.data — TFriendEventPinCreate
            break;

        case FriendEventType.PIN_UNPIN:
            // data.data — TFriendEventPinUnpin
            break;

        case FriendEventType.UNKNOWN:
            break;
    }
});
```
