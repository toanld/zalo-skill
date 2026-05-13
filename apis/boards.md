# API — Poll, Note, Reminder, Board

## Poll (Bình chọn)

### createPoll
```typescript
api.createPoll(
    options: {
        question: string;
        options: string[];
        expiredTime?: number;          // ms, 0 = không hết hạn (default: 0)
        allowMultiChoices?: boolean;   // chọn nhiều đáp án (default: false)
        allowAddNewOption?: boolean;   // thành viên thêm lựa chọn (default: false)
        hideVotePreview?: boolean;     // ẩn kết quả đến khi bỏ phiếu (default: false)
        isAnonymous?: boolean;         // poll ẩn danh (default: false)
    },
    groupId: string
): Promise<PollDetail>
// PollDetail: { poll_id, creator, question, options: PollOptions[], joined, closed,
//   allow_multi_choices, is_anonymous, created_time, expired_time, num_vote }
// PollOptions: { content, votes, voted, voters: string[], option_id }
```
```typescript
const poll = await api.createPoll({
    question: "Họp lúc mấy giờ?",
    options: ["9:00 AM", "2:00 PM", "4:00 PM"],
    allowMultiChoices: false,
    isAnonymous: true,
}, groupId);
console.log("Poll ID:", poll.poll_id);
```

### getPollDetail
```typescript
api.getPollDetail(pollId: number): Promise<PollDetail>
```

### votePoll *(mới v2)*
```typescript
api.votePoll(
    pollId: number,
    optionId: number | number[]
): Promise<{ options: PollOptions[] }>
```

### addPollOptions *(mới v2)*
Thêm lựa chọn mới vào poll (yêu cầu `allowAddNewOption: true`).
```typescript
api.addPollOptions(payload: {
    pollId: number;
    options: { voted: boolean; content: string }[];
    votedOptionIds: number[];
}): Promise<{ options: PollOptions[] }>
```

### lockPoll
Đóng poll (không cho vote thêm).
```typescript
api.lockPoll(pollId: number): Promise<"">
```

### sharePoll *(mới v2)*
```typescript
api.sharePoll(pollId: number): Promise<"">
```

---

## Note (Ghi chú nhóm)

### createNote
```typescript
api.createNote(
    options: { title: string; pinAct?: boolean },
    groupId: string
): Promise<NoteDetail>
// NoteDetail: { id, type, color, emoji, startTime, duration,
//   params: { title, extra? }, creatorId, createTime, editorId, editTime, repeat }
```

### editNote
```typescript
api.editNote(
    options: { title: string; topicId: string; pinAct?: boolean },
    groupId: string
): Promise<NoteDetail>
```

---

## Reminder (Nhắc nhở nhóm)

### createReminder
```typescript
api.createReminder(
    options: {
        title: string;
        emoji?: string;
        startTime?: number;           // timestamp ms
        repeat?: ReminderRepeatMode;  // None=0, Daily=1, Weekly=2, Monthly=3
    },
    threadId: string,
    type?: ThreadType
): Promise<ReminderUser | ReminderGroup>
```
```typescript
import { ReminderRepeatMode, ThreadType } from "zca-js";

await api.createReminder({
    title: "Họp team hàng tuần",
    emoji: "📅",
    startTime: Date.now() + 3600000,     // 1 tiếng nữa
    repeat: ReminderRepeatMode.Weekly,
}, groupId, ThreadType.Group);
```

### editReminder
```typescript
api.editReminder(
    options: { title: string; topicId: string; emoji?: string; startTime?: number; repeat?: ReminderRepeatMode },
    threadId: string,
    type?: ThreadType
): Promise<ReminderUser | ReminderGroup>
```

### getReminder
```typescript
api.getReminder(reminderId: string): Promise<ReminderGroup>
```

### getListReminder
```typescript
api.getListReminder(
    options: { page?: number; count?: number },
    threadId: string,
    type?: ThreadType
): Promise<(ReminderUser & ReminderGroup)[]>
```

### getReminderResponses
Lấy danh sách ai đã chấp nhận/từ chối nhắc nhở.
```typescript
api.getReminderResponses(reminderId: string): Promise<{
    rejectMember: string[];
    acceptMember: string[];
}>
```

### removeReminder
```typescript
api.removeReminder(
    reminderId: string,
    threadId: string,
    type?: ThreadType
): Promise<"" | number>
```

---

## Board (Bảng tổng hợp)

### getListBoard
Lấy danh sách tất cả Note + Poll + PinnedMessage trong nhóm.
```typescript
api.getListBoard(
    options: { page?: number; count?: number },  // default: page=1, count=20
    groupId: string
): Promise<{
    items: {
        boardType: BoardType;  // Note=1, PinnedMessage=2, Poll=3
        data: PollDetail | NoteDetail | PinnedMessageDetail;
    }[];
    count: number;
}>
```
```typescript
import { BoardType } from "zca-js";

const board = await api.getListBoard({ page: 1, count: 20 }, groupId);
for (const item of board.items) {
    if (item.boardType === BoardType.Poll) {
        console.log("Poll:", (item.data as PollDetail).question);
    } else if (item.boardType === BoardType.Note) {
        console.log("Note:", (item.data as NoteDetail).params.title);
    }
}
```
