# Monster Farm — Android Project

## Cấu trúc project
```
MonsterFarm/
├── app/
│   ├── src/main/
│   │   ├── assets/game.html      ← toàn bộ game chạy ở đây
│   │   ├── java/com/monsterfarm/MainActivity.java
│   │   ├── res/
│   │   │   ├── mipmap-*/ic_launcher.png
│   │   │   └── values/{strings,styles}.xml
│   │   └── AndroidManifest.xml
│   └── build.gradle
├── build.gradle
├── settings.gradle
└── gradle.properties
```

## Cách build APK (3 bước)

### Bước 1 — Mở Android Studio
- Tải Android Studio: https://developer.android.com/studio
- File → Open → chọn thư mục `MonsterFarm`
- Đợi Gradle sync xong (~2-3 phút lần đầu)

### Bước 2 — Build APK
```
Build → Build Bundle(s) / APK(s) → Build APK(s)
```
APK xuất ra: `app/build/outputs/apk/debug/app-debug.apk`

### Bước 3 — Cài lên điện thoại
**Cách 1:** Kéo file APK vào điện thoại qua USB, mở file manager → cài đặt
(Bật "Cài từ nguồn không xác định" trong Settings → Security)

**Cách 2:** Dùng ADB:
```bash
adb install app/build/outputs/apk/debug/app-debug.apk
```

**Cách 3:** Run trực tiếp trên máy ảo/điện thoại thật từ Android Studio:
Nhấn nút ▶ Run

## Yêu cầu
- Android Studio Hedgehog (2023.1.1) trở lên
- Android SDK API 34
- Java 8+
- Android 5.0+ (minSdk 21)

## Thay đổi game
Toàn bộ logic game nằm trong file:
`app/src/main/assets/game.html`

Chỉnh sửa file này rồi rebuild APK là xong — không cần đụng Java code.
