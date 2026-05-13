# API — Nhóm

## Thông tin nhóm

### createGroup
```typescript
api.createGroup(options: {
    name?: string;
    members: string[];
    avatarSource?: AttachmentSource;
}): Promise<{
    groupId: string;
    sucessMembers: string[];
    errorMembers: string[];
    groupType: number;
    error_data: Record<string, unknown>;
}>
```
```typescript
const group = await api.createGroup({
    name: "Nhóm dự án Alpha",
    members: ["uid1", "uid2", "uid3"],
    avatarSource: "./group_avatar.jpg",
});
console.log("Nhóm mới:", group.groupId);
```

### getGroupInfo
Lấy thông tin chi tiết nhóm.
```typescript
api.getGroupInfo(groupId: string | string[]): Promise<{
    gridInfoMap: {
        [groupId: string]: GroupInfo & { memVerList: string[]; pendingApprove: { time, uids } }
    };
    removedsGroup: string[];
    unchangedsGroup: string[];
}>
// GroupInfo: { groupId, name, desc, type: GroupType, creatorId, version,
//   memberIds, adminIds, currentMems, setting: GroupSetting,
//   totalMember, maxMember, e2ee, createdTime, visibility, globalId }
```

### getAllGroups
```typescript
api.getAllGroups(): Promise<...>
```

### getGroupMembersInfo
Lấy thông tin chi tiết thành viên.
```typescript
api.getGroupMembersInfo(memberId: string | string[]): Promise<{
    profiles: { [memberId: string]: { displayName, zaloName, avatar, accountStatus, globalId, id } };
    unchangeds_profile: unknown[];
}>
```

### getGroupChatHistory *(mới v2)*
Lấy lịch sử tin nhắn nhóm.
```typescript
api.getGroupChatHistory(groupId: string, count?: number): Promise<{
    groupMsgs: GroupMessage[];
    more: number;
    lastActionId: string;
    lastActionIdOther: string;
}>
```

---

## Quản lý thành viên

### addUserToGroup
```typescript
api.addUserToGroup(
    memberId: string | string[],
    groupId: string
): Promise<{ errorMembers: string[]; error_data: Record<string, string[]> }>
```

### removeUserFromGroup
```typescript
api.removeUserFromGroup(
    memberId: string | string[],
    groupId: string
): Promise<{ errorMembers: string[] }>
```

### addGroupDeputy / removeGroupDeputy
Thêm/gỡ phó nhóm.
```typescript
api.addGroupDeputy(memberId: string | string[], groupId: string): Promise<"">
api.removeGroupDeputy(memberId: string | string[], groupId: string): Promise<"">
```

### changeGroupOwner
Chuyển quyền trưởng nhóm.
```typescript
api.changeGroupOwner(memberId: string, groupId: string): Promise<{ time: number }>
```

### addGroupBlockedMember / removeGroupBlockedMember
Ban/unban thành viên.
```typescript
api.addGroupBlockedMember(memberId: string | string[], groupId: string): Promise<"">
api.removeGroupBlockedMember(memberId: string | string[], groupId: string): Promise<"">
```

### getGroupBlockedMember
```typescript
api.getGroupBlockedMember(payload: object, groupId: string): Promise<...>
```

---

## Duyệt thành viên

### getPendingGroupMembers
```typescript
api.getPendingGroupMembers(groupId: string): Promise<{
    time: number;
    users: { uid: string; dpn: string; avatar: string; user_submit: null }[];
}>
```

### reviewPendingMemberRequest
Duyệt hoặc từ chối yêu cầu vào nhóm.
```typescript
api.reviewPendingMemberRequest(
    payload: { members: string | string[]; isApprove: boolean },
    groupId: string
): Promise<{ [memberId: string]: ReviewPendingMemberRequestStatus }>
// ReviewPendingMemberRequestStatus: SUCCESS=0, NOT_IN_PENDING_LIST=170,
//   ALREADY_IN_GROUP=178, INSUFFICIENT_PERMISSION=166
```
```typescript
// Chấp nhận tất cả yêu cầu vào nhóm
api.listener.on("group_event", async (data) => {
    if (data.type === GroupEventType.JOIN_REQUEST) {
        await api.reviewPendingMemberRequest(
            { members: data.data.uids, isApprove: true },
            data.threadId
        );
    }
});
```

---

## Cài đặt nhóm

### changeGroupName
```typescript
api.changeGroupName(name: string, groupId: string): Promise<{ status: number }>
```

### changeGroupAvatar
```typescript
api.changeGroupAvatar(avatarSource: AttachmentSource, groupId: string): Promise<"">
```

### updateGroupSettings
```typescript
api.updateGroupSettings(
    options: {
        blockName?: boolean;       // cấm thành viên đổi tên/ảnh nhóm
        signAdminMsg?: boolean;    // highlight tin nhắn của admin
        setTopicOnly?: boolean;    // chỉ admin được ghim
        enableMsgHistory?: boolean;// thành viên mới xem được lịch sử
        joinAppr?: boolean;        // bật duyệt thành viên mới
        lockCreatePost?: boolean;  // cấm tạo note & reminder
        lockCreatePoll?: boolean;  // cấm tạo poll
        lockSendMsg?: boolean;     // chỉ admin được nhắn
        lockViewMember?: boolean;  // cấm xem danh sách thành viên (community)
    },
    groupId: string
): Promise<"">
```
```typescript
// Bật chế độ chỉ admin nhắn tin
await api.updateGroupSettings({ lockSendMsg: true, joinAppr: true }, groupId);
```

---

## Link nhóm

### enableGroupLink
```typescript
api.enableGroupLink(groupId: string): Promise<{
    link: string;
    expiration_date: number;
    enabled: number;
}>
```

### disableGroupLink
```typescript
api.disableGroupLink(groupId: string): Promise<"">
```

### getGroupLinkDetail
```typescript
api.getGroupLinkDetail(groupId: string): Promise<{
    link?: string;
    expiration_date?: number;
    enabled: number;  // 1: bật, 0: tắt
}>
```

### getGroupLinkInfo
```typescript
api.getGroupLinkInfo(payload: { link: string; memberPage?: number }): Promise<{
    groupId, name, desc, type, creatorId, avt, adminIds, currentMems, totalMember, setting, ...
}>
```

### joinGroupLink
```typescript
api.joinGroupLink(link: string): Promise<"">
```

---

## Invite Box

### getGroupInviteBoxList
```typescript
api.getGroupInviteBoxList(payload?: {
    mpage?: number; page?: number; invPerPage?: number; mcount?: number;
}): Promise<{
    invitations: { groupInfo, inviterInfo, grCreatorInfo, expiredTs, type }[];
    total: number;
    hasMore: boolean;
}>
```

### getGroupInviteBoxInfo
```typescript
api.getGroupInviteBoxInfo(payload: {
    groupId: string; mpage?: number; mcount?: number;
}): Promise<{ groupInfo, inviterInfo, grCreatorInfo, expiredTs, type }>
```

### deleteGroupInviteBox
```typescript
api.deleteGroupInviteBox(
    groupId: string | string[],
    blockFutureInvite?: boolean
): Promise<{ delInvitaionIds: string[]; errMap: object }>
```

### joinGroupInviteBox
```typescript
api.joinGroupInviteBox(groupId: string): Promise<"">
```

---

## Rời & Giải tán

### leaveGroup
```typescript
api.leaveGroup(groupId: string): Promise<"">
```

### disperseGroup
Giải tán nhóm (chỉ trưởng nhóm).
```typescript
api.disperseGroup(groupId: string): Promise<"">
```

### upgradeGroupToCommunity *(mới v2)*
Nâng cấp nhóm thành cộng đồng.
```typescript
api.upgradeGroupToCommunity(groupId: string): Promise<"">
```
