# API — Tài khoản & Cài đặt

## Thông tin tài khoản

### getOwnId
Lấy userId của tài khoản đang đăng nhập. **Synchronous — không cần await.**
```typescript
api.getOwnId(): string
```
```typescript
const myId = api.getOwnId(); // không dùng await
```

### fetchAccountInfo
```typescript
api.fetchAccountInfo(): Promise<{ profile: User }>
// User: { userId, username, displayName, zaloName, avatar, bgavatar, cover,
//   gender: Gender, dob, sdob, status, phoneNumber, isFr, isBlocked,
//   lastActionTime, accountStatus, globalId, ... }
```

### getContext
Lấy session context hiện tại.
```typescript
api.getContext(): ContextSession
```

### getCookie
Lấy cookie hiện tại (để lưu lại đăng nhập sau).
```typescript
api.getCookie(): object
```

---

## Avatar

### getAvatarList
```typescript
api.getAvatarList(): Promise<...>
```

### getAvatarUrlProfile *(mới v2)*
```typescript
api.getAvatarUrlProfile(): Promise<...>
```

### getFullAvatar *(mới v2)*
```typescript
api.getFullAvatar(): Promise<...>
```

### changeAccountAvatar
```typescript
api.changeAccountAvatar(avatarSource: AttachmentSource): Promise<"">
```
```typescript
await api.changeAccountAvatar("./new_avatar.jpg");
```

### deleteAvatar
```typescript
api.deleteAvatar(photoId: string | string[]): Promise<{
    delPhotoIds: string[];
    errMap: { [key: string]: { err: number } };
}>
```

### reuseAvatar
Dùng lại ảnh avatar cũ.
```typescript
api.reuseAvatar(photoId: string): Promise<null>
```

---

## Hồ sơ

### updateProfile
```typescript
api.updateProfile(payload: {
    profile: {
        name: string;
        dob: `${string}-${string}-${string}`;  // "YYYY-MM-DD"
        gender: Gender;
    };
    biz?: {
        cate?: BusinessCategory;
        description?: string;
        address?: string;
        website?: string;
        email?: string;
    };
}): Promise<"">
```
```typescript
import { Gender } from "zca-js";
await api.updateProfile({
    profile: { name: "Nguyen Van A", dob: "1995-06-15", gender: Gender.Male }
});
```

### updateProfileBio *(mới v2)*
Cập nhật trạng thái/bio hồ sơ.
```typescript
api.updateProfileBio(status: string): Promise<"">
```

---

## Cài đặt tài khoản

### getSettings *(mới v2)*
```typescript
api.getSettings(): Promise<UserSetting>
// UserSetting: { show_online_status, display_seen_status, receive_message,
//   accept_stranger_call, add_friend_via_phone, add_friend_via_qr, ... }
```

### updateSettings
```typescript
api.updateSettings(type: UpdateSettingsType, value: number): Promise<"">
// UpdateSettingsType: xem models/enums.md
```
```typescript
import { UpdateSettingsType } from "zca-js";
await api.updateSettings(UpdateSettingsType.ShowOnlineStatus, 0); // tắt hiển thị online
```

### updateLang
```typescript
api.updateLang(language?: UpdateLangAvailableLanguages): Promise<"">
// UpdateLangAvailableLanguages.VI | .EN
```

---

## Business

### getBizAccount
```typescript
api.getBizAccount(): Promise<...>
```

### updateActiveStatus *(mới v2)*
```typescript
api.updateActiveStatus(active: boolean): Promise<{ status: boolean }>
```

---

## Tiện ích

### keepAlive
Duy trì kết nối. Gọi định kỳ mỗi 30 giây.
```typescript
api.keepAlive(): Promise<{ config_vesion: number }>
```
```typescript
setInterval(() => api.keepAlive(), 30000);
```
