# Enums & Models — zca-js v2.1.2

## Core Enums

### ThreadType
```typescript
import { ThreadType } from "zca-js";
ThreadType.User  = 0   // chat cá nhân
ThreadType.Group = 1   // chat nhóm
```

### DestType
```typescript
import { DestType } from "zca-js";
DestType.Group = 1
DestType.User  = 3
DestType.Page  = 5
```

### Gender
```typescript
import { Gender } from "zca-js";
Gender.Male   = 0
Gender.Female = 1
```

### AvatarSize
```typescript
import { AvatarSize } from "zca-js";
AvatarSize.Small = 120
AvatarSize.Large = 240
```

---

## Tin nhắn

### TextStyle (dùng trong `sendMessage` styles)
```typescript
import { TextStyle } from "zca-js";
TextStyle.Bold          = "b"
TextStyle.Italic        = "i"
TextStyle.Underline     = "u"
TextStyle.StrikeThrough = "s"
TextStyle.Red           = "c_db342e"
TextStyle.Orange        = "c_f27806"
TextStyle.Yellow        = "c_f7b503"
TextStyle.Green         = "c_15a85f"
TextStyle.Small         = "f_13"
TextStyle.Big           = "f_18"
TextStyle.UnorderedList = "lst_1"
TextStyle.OrderedList   = "lst_2"
TextStyle.Indent        = "ind_$"  // kèm indentSize?: number
```

### Urgency
```typescript
import { Urgency } from "zca-js";
Urgency.Default   = 0
Urgency.Important = 1
Urgency.Urgent    = 2
```

### Reactions (dùng trong `addReaction`)
```typescript
import { Reactions } from "zca-js";
Reactions.HEART        = "/-heart"
Reactions.LIKE         = "/-strong"
Reactions.HAHA         = ":>"
Reactions.WOW          = ":o"
Reactions.CRY          = ":-(("
Reactions.ANGRY        = ":-h"
Reactions.KISS         = ":-*"
Reactions.TEARS_OF_JOY = ":')"
Reactions.SHIT         = "/-shit"
Reactions.ROSE         = "/-rose"
Reactions.BROKEN_HEART = "/-break"
Reactions.DISLIKE      = "/-weak"
Reactions.LOVE         = ";xx"
Reactions.CONFUSED     = ";-/"
Reactions.WINK         = ";-)"
Reactions.FADE         = "/-fade"
Reactions.SUN          = "/-li"
Reactions.BIRTHDAY     = "/-bd"
Reactions.BOMB         = "/-bome"
Reactions.OK           = "/-ok"
Reactions.PEACE        = "/-v"
Reactions.THANKS       = "/-thanks"
Reactions.PUNCH        = "/-punch"
Reactions.SHARE        = "/-share"
Reactions.PRAY         = "_()_"
Reactions.NO           = "/-no"
Reactions.BAD          = "/-bad"
Reactions.LOVE_YOU     = "/-loveu"
Reactions.SAD          = "--b"
Reactions.VERY_SAD     = ":(("
Reactions.COOL         = "x-)"
Reactions.NERD         = "8-)"
Reactions.BIG_SMILE    = ";-d"
Reactions.SUNGLASSES   = "b-)"
Reactions.NEUTRAL      = ":--|"
Reactions.NONE         = ""
// ... và nhiều hơn nữa
```

### ReportReason
```typescript
import { ReportReason } from "zca-js";
ReportReason.Sensitive = 1
ReportReason.Annoy     = 2
ReportReason.Fraud     = 3
ReportReason.Other     = 0  // cần thêm content: string
```

---

## Nhóm

### GroupEventType
```typescript
import { GroupEventType } from "zca-js";
GroupEventType.JOIN_REQUEST      = "join_request"
GroupEventType.JOIN              = "join"
GroupEventType.LEAVE             = "leave"
GroupEventType.REMOVE_MEMBER     = "remove_member"
GroupEventType.BLOCK_MEMBER      = "block_member"
GroupEventType.UPDATE_SETTING    = "update_setting"
GroupEventType.UPDATE            = "update"
GroupEventType.NEW_LINK          = "new_link"
GroupEventType.ADD_ADMIN         = "add_admin"
GroupEventType.REMOVE_ADMIN      = "remove_admin"
GroupEventType.NEW_PIN_TOPIC     = "new_pin_topic"
GroupEventType.UPDATE_PIN_TOPIC  = "update_pin_topic"
GroupEventType.REORDER_PIN_TOPIC = "reorder_pin_topic"
GroupEventType.UPDATE_BOARD      = "update_board"
GroupEventType.REMOVE_BOARD      = "remove_board"
GroupEventType.UPDATE_TOPIC      = "update_topic"
GroupEventType.UNPIN_TOPIC       = "unpin_topic"
GroupEventType.REMOVE_TOPIC      = "remove_topic"
GroupEventType.ACCEPT_REMIND     = "accept_remind"
GroupEventType.REJECT_REMIND     = "reject_remind"
GroupEventType.REMIND_TOPIC      = "remind_topic"
GroupEventType.UPDATE_AVATAR     = "update_avatar"
GroupEventType.UNKNOWN           = "unknown"
```

### GroupType
```typescript
import { GroupType } from "zca-js";
GroupType.Group     = 1
GroupType.Community = 2
```

### BoardType
```typescript
import { BoardType } from "zca-js";
BoardType.Note           = 1
BoardType.PinnedMessage  = 2
BoardType.Poll           = 3
```

---

## Bạn bè

### FriendEventType
```typescript
import { FriendEventType } from "zca-js";
FriendEventType.ADD                  = 0
FriendEventType.REMOVE               = 1
FriendEventType.REQUEST              = 2
FriendEventType.UNDO_REQUEST         = 3
FriendEventType.REJECT_REQUEST       = 4
FriendEventType.SEEN_FRIEND_REQUEST  = 5
FriendEventType.BLOCK                = 6
FriendEventType.UNBLOCK              = 7
FriendEventType.BLOCK_CALL           = 8
FriendEventType.UNBLOCK_CALL         = 9
FriendEventType.PIN_UNPIN            = 10
FriendEventType.PIN_CREATE           = 11
FriendEventType.UNKNOWN              = 12
```

---

## Cuộc trò chuyện

### MuteDuration / MuteAction
```typescript
import { MuteDuration, MuteAction } from "zca-js";
MuteDuration.ONE_HOUR    = 3600
MuteDuration.FOUR_HOURS  = 14400
MuteDuration.FOREVER     = -1
MuteDuration.UNTIL_8AM   = "until8AM"

MuteAction.MUTE   = 1
MuteAction.UNMUTE = 3
```

### ChatTTL
```typescript
import { ChatTTL } from "zca-js";
ChatTTL.NO_DELETE     = 0
ChatTTL.ONE_DAY       = 86400000
ChatTTL.SEVEN_DAYS    = 604800000
ChatTTL.FOURTEEN_DAYS = 1209600000
```

### UpdateSettingsType
```typescript
import { UpdateSettingsType } from "zca-js";
UpdateSettingsType.ViewBirthday               = "view_birthday"
UpdateSettingsType.ShowOnlineStatus           = "show_online_status"
UpdateSettingsType.DisplaySeenStatus          = "display_seen_status"
UpdateSettingsType.ReceiveMessage             = "receive_message"
UpdateSettingsType.AcceptCall                 = "accept_stranger_call"
UpdateSettingsType.AddFriendViaPhone          = "add_friend_via_phone"
UpdateSettingsType.AddFriendViaQR             = "add_friend_via_qr"
UpdateSettingsType.AddFriendViaGroup          = "add_friend_via_group"
UpdateSettingsType.AddFriendViaContact        = "add_friend_via_contact"
UpdateSettingsType.DisplayOnRecommendFriend   = "display_on_recommend_friend"
UpdateSettingsType.ArchivedChat               = "archivedChatStatus"
UpdateSettingsType.QuickMessage               = "quickMessageStatus"
```

### UpdateLangAvailableLanguages
```typescript
import { UpdateLangAvailableLanguages } from "zca-js";
UpdateLangAvailableLanguages.VI = "VI"
UpdateLangAvailableLanguages.EN = "EN"
```

---

## Reminder / AutoReply

### ReminderRepeatMode
```typescript
import { ReminderRepeatMode } from "zca-js";
ReminderRepeatMode.None    = 0
ReminderRepeatMode.Daily   = 1
ReminderRepeatMode.Weekly  = 2
ReminderRepeatMode.Monthly = 3
```

### AutoReplyScope
```typescript
import { AutoReplyScope } from "zca-js";
AutoReplyScope.Everyone        = 0
AutoReplyScope.Stranger        = 1
AutoReplyScope.SpecificFriends = 2
AutoReplyScope.FriendsExcept   = 3
```

---

## Tài khoản / Hồ sơ

### BusinessCategory
```typescript
import { BusinessCategory } from "zca-js";
BusinessCategory.Other                 = 0
BusinessCategory.RealEstate            = 1
BusinessCategory.TechnologyAndDevices  = 2
BusinessCategory.TravelAndHospitality  = 3
BusinessCategory.EducationAndTraining  = 4
BusinessCategory.ShoppingAndRetail     = 5
BusinessCategory.CosmeticsAndBeauty    = 6
BusinessCategory.RestaurantAndCafe     = 7
BusinessCategory.AutoAndMotorbike      = 8
BusinessCategory.FashionAndApparel     = 9
BusinessCategory.FoodAndBeverage       = 10
BusinessCategory.MediaAndEntertainment = 11
BusinessCategory.InternalCommunications= 12
BusinessCategory.Transportation        = 13
BusinessCategory.Telecommunications    = 14
```

---

## Ngân hàng

### BinBankCard (dùng trong `sendBankCard`)
```typescript
import { BinBankCard } from "zca-js";
// 40+ ngân hàng Việt Nam:
BinBankCard.Vietcombank  = 970436
BinBankCard.BIDV         = 970418
BinBankCard.Agribank     = 970405
BinBankCard.VietinBank   = 970415
BinBankCard.MB_Bank      = 970422
BinBankCard.Techcombank  = 970407
BinBankCard.ACB          = 970416
BinBankCard.VPBank       = 970432
BinBankCard.Sacombank    = 970403
BinBankCard.TPBank       = 970423
BinBankCard.SHB          = 970443
BinBankCard.HDBank       = 970437
BinBankCard.MSB          = 970426
BinBankCard.OCB          = 970448
BinBankCard.LPBank       = 970449
// ... và nhiều hơn nữa
```

---

## Models (kiểu dữ liệu trả về)

### AttachmentSource
```typescript
// Cách 1: đường dẫn file (string)
const src: AttachmentSource = "/path/to/image.jpg";

// Cách 2: Buffer
const src: AttachmentSource = {
    data: Buffer,
    filename: "image.jpg",  // format: "name.ext"
    metadata: {
        totalSize: 1024,
        width?: 800,
        height?: 600,
    }
};
```

### User
```typescript
// Trả về bởi fetchAccountInfo, getUserInfo
type User = {
    userId, username, displayName, zaloName, avatar, bgavatar, cover,
    gender: Gender, dob: number, sdob: string, status: string,
    phoneNumber, isFr, isBlocked, lastActionTime, lastUpdateTime,
    isActive, isActivePC, isActiveWeb, accountStatus, globalId, ...
}
```

### GroupInfo
```typescript
// Trả về bởi getGroupInfo
type GroupInfo = {
    groupId, name, desc, type: GroupType, creatorId,
    memberIds: string[], adminIds: string[],
    currentMems: [{ id, dName, zaloName, avatar }],
    setting: GroupSetting, totalMember, maxMember,
    e2ee: number, createdTime, visibility, globalId, ...
}
```
