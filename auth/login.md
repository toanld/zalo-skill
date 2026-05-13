# Đăng nhập — zca-js

## Đăng nhập bằng Cookie

**Lấy thông tin từ trình duyệt:**
1. Đăng nhập https://chat.zalo.me/ → mở DevTools (`F12`) → Console
2. `imei`: chạy `localStorage.getItem('z_uuid')` hoặc `localStorage.getItem('sh_z_uuid')`
3. `userAgent`: chạy `navigator.userAgent`
4. Cookie: dùng [ZaloDataExtractor](https://github.com/JustKemForFun/ZaloDataExtractor/) hoặc [J2TEAM Cookies](https://chromewebstore.google.com/detail/j2team-cookies/okpidcojinmlaakglciglbpcpajaibco)

```typescript
import { Zalo } from "zca-js";
import fs from "fs";

const zalo = new Zalo({
    selfListen: false,   // lắng nghe tin nhắn của chính mình (default: false)
    checkUpdate: true,   // kiểm tra bản cập nhật (default: true)
    logging: true,       // bật log mặc định (default: true)
});

const cookie = JSON.parse(fs.readFileSync("./cookie.json", "utf-8"));

const api = await zalo.login({
    cookie,
    imei: "your_imei_here",
    userAgent: "your_user_agent_here",
});

api.listener.start();
```

---

## Đăng nhập bằng QR Code

```typescript
import { Zalo } from "zca-js";

const api = await new Zalo().loginQR();
api.listener.start();
```

### QR với callback (tùy chỉnh xử lý từng bước)

```typescript
import { Zalo, LoginQRCallbackEventType } from "zca-js";
import fs from "fs";

const api = await new Zalo().loginQR(undefined, async (event) => {
    switch (event.type) {
        case LoginQRCallbackEventType.QRCodeGenerated:
            // event.data: { code, image (base64), options, token }
            // event.actions: { saveToFile(path?), retry(), abort() }
            await event.actions.saveToFile("./qr.png");
            console.log("Quét QR tại ./qr.png");
            break;

        case LoginQRCallbackEventType.QRCodeExpired:
            // event.actions: { retry(), abort() }
            event.actions.retry(); // tạo QR mới
            break;

        case LoginQRCallbackEventType.QRCodeScanned:
            // event.data: { avatar, display_name }
            console.log("Đã quét bởi:", event.data.display_name);
            break;

        case LoginQRCallbackEventType.QRCodeDeclined:
            // event.data: { code }
            console.log("QR bị từ chối");
            break;

        case LoginQRCallbackEventType.GotLoginInfo:
            // event.data: { cookie, imei, userAgent }
            // Lưu lại để đăng nhập lần sau bằng cookie
            fs.writeFileSync("./cookie.json", JSON.stringify(event.data.cookie));
            fs.writeFileSync("./login_info.json", JSON.stringify({
                imei: event.data.imei,
                userAgent: event.data.userAgent,
            }));
            break;
    }
});
```

---

## Đăng nhập nhiều tài khoản

```typescript
import { Zalo } from "zca-js";
import fs from "fs";

const zalo = new Zalo();

const api1 = await zalo.login({
    cookie: JSON.parse(fs.readFileSync("./cookie1.json", "utf-8")),
    imei: "imei_1",
    userAgent: "user_agent_1",
});

const api2 = await zalo.login({
    cookie: JSON.parse(fs.readFileSync("./cookie2.json", "utf-8")),
    imei: "imei_2",
    userAgent: "user_agent_2",
});

// Mỗi api hoạt động hoàn toàn độc lập
api1.listener.on("message", (msg) => { /* xử lý tài khoản 1 */ });
api2.listener.on("message", (msg) => { /* xử lý tài khoản 2 */ });

api1.listener.start();
api2.listener.start();
```

---

## Gửi ảnh/GIF bằng file path (v2+)

Từ v2.0.0, `sharp` không còn là dependency mặc định. Cần cung cấp `imageMetadataGetter` nếu muốn gửi ảnh qua đường dẫn file (không cần nếu chỉ dùng URL).

```bash
bun add sharp   # hoặc npm install sharp
```

```typescript
import { Zalo } from "zca-js";
import sharp from "sharp";
import fs from "node:fs";

async function imageMetadataGetter(filePath: string) {
    const data = await fs.promises.readFile(filePath);
    const metadata = await sharp(data).metadata();
    return {
        height: metadata.height,
        width: metadata.width,
        size: metadata.size || data.length,
    };
}

const zalo = new Zalo({ imageMetadataGetter });
const api = await zalo.loginQR();
```

---

## Sử dụng Proxy

Xem tài liệu chính thức: https://zca-js.tdung.com/vi/auth/using-proxy.html
