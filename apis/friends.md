# API — Bạn bè

## Tìm kiếm & thông tin

### findUser
Tìm người dùng theo số điện thoại.
```typescript
api.findUser(phoneNumber: string, avatarSize?: AvatarSize): Promise<UserBasic>
// UserBasic: { uid, display_name, zalo_name, avatar, cover, gender, dob, globalId, bizPkg }
```

### findUserByUsername *(mới v2)*
Tìm người dùng theo username Zalo.
```typescript
api.findUserByUsername(username: string, avatarSize?: AvatarSize): Promise<UserBasic>
```

### getUserInfo
Lấy thông tin chi tiết một hoặc nhiều người dùng.
```typescript
api.getUserInfo(
    userId: string | string[],
    avatarSize?: AvatarSize
): Promise<{
    changed_profiles: { [userId: string]: User };
    unchanged_profiles: Record<string, unknown>;
    phonebook_version: number;
}>
```

### getMultiUsersByPhones *(mới v2)*
Lấy thông tin nhiều người dùng theo số điện thoại.
```typescript
api.getMultiUsersByPhones(
    phoneNumbers: string | string[],
    avatarSize?: AvatarSize
): Promise<{ [phoneNumber: string]: UserBasic }>
```

### getAllFriends
Lấy danh sách toàn bộ bạn bè.
```typescript
api.getAllFriends(): Promise<...>
```

### getCloseFriends *(mới v2)*
Lấy danh sách bạn thân.
```typescript
api.getCloseFriends(): Promise<...>
```

### getFriendRecommendations
Lấy danh sách gợi ý kết bạn.
```typescript
api.getFriendRecommendations(): Promise<...>
```

### getFriendBoardList
Lấy danh sách board của bạn bè.
```typescript
api.getFriendBoardList(userId: string): Promise<...>
```

### getRelatedFriendGroup
Lấy danh sách nhóm chung với bạn bè.
```typescript
api.getRelatedFriendGroup(
    friendId: string | string[]
): Promise<{ groupRelateds: { [friendId: string]: string[] } }>
```

### getFriendRequestStatus
Kiểm tra trạng thái lời mời kết bạn.
```typescript
api.getFriendRequestStatus(userId: string): Promise<...>
```

### getSentFriendRequest
Lấy danh sách lời mời kết bạn đã gửi.
```typescript
api.getSentFriendRequest(): Promise<{
    [userId: string]: {
        userId, zaloName, displayName, avatar, globalId,
        fReqInfo: { message, src, time }
    }
}>
```

### getAliasList
Lấy danh sách biệt danh đã đặt cho bạn bè.
```typescript
api.getAliasList(): Promise<{ items: { uid: string; alias: string }[] }>
```

### getFriendOnlines *(mới v2)*
Lấy danh sách bạn bè đang online.
```typescript
api.getFriendOnlines(): Promise<...>
```

---

## Kết bạn

### sendFriendRequest
```typescript
api.sendFriendRequest(msg: string, userId: string): Promise<"">
```
```typescript
await api.sendFriendRequest("Mình là A, cho mình kết bạn nhé!", "userId_here");
```

### acceptFriendRequest
```typescript
api.acceptFriendRequest(userId: string): Promise<"">
```

### rejectFriendRequest *(mới v2)*
```typescript
api.rejectFriendRequest(userId: string): Promise<"">
```

### undoFriendRequest
Hủy lời mời kết bạn đã gửi.
```typescript
api.undoFriendRequest(userId: string): Promise<"">
```

---

## Quản lý bạn bè

### removeFriend
```typescript
api.removeFriend(friendId: string): Promise<"">
```

### changeFriendAlias
Đặt biệt danh cho bạn bè.
```typescript
api.changeFriendAlias(alias: string, friendId: string): Promise<"">
```

### removeFriendAlias
Xóa biệt danh của bạn bè.
```typescript
api.removeFriendAlias(friendId: string): Promise<"">
```

### blockUser / unblockUser
```typescript
api.blockUser(userId: string): Promise<"">
api.unblockUser(userId: string): Promise<"">
```

### blockViewFeed
Chặn/bỏ chặn người dùng xem feed.
```typescript
api.blockViewFeed(isBlockFeed: boolean, userId: string): Promise<"">
```

---

## Mời vào nhóm & QR

### inviteUserToGroups
Mời người dùng vào một hoặc nhiều nhóm.
```typescript
api.inviteUserToGroups(
    userId: string,
    groupId: string | string[]
): Promise<{
    grid_message_map: {
        [groupId: string]: { error_code: number; error_message: string; data: string | null }
    }
}>
```

### getQR
Lấy QR code của người dùng.
```typescript
api.getQR(userId: string | string[]): Promise<{ [userId: string]: string }>
```

---

## Trạng thái

### lastOnline
Kiểm tra lần online cuối của người dùng.
```typescript
api.lastOnline(userId: string): Promise<...>
```

### updateActiveStatus *(mới v2)*
Bật/tắt trạng thái online.
```typescript
api.updateActiveStatus(active: boolean): Promise<{ status: boolean }>
```
