# Study League - APK

Cách làm trên GitHub:
1. Tạo repo mới trên github.com, đưa toàn bộ các file trong thư mục này lên (giữ nguyên thư mục `.github`).
2. Vào tab **Actions** > **Build APK** > **Run workflow**.
3. Khi chạy xong (vài phút), mở lần chạy đó và tải **StudyLeague-debug-apk** trong phần Artifacts. Giải nén để lấy `app-debug.apk`.

Cấu trúc:
- `www/index.html`: toàn bộ app.
- `package.json`: thư viện Capacitor.
- `capacitor.config.json`: cấu hình app.
- `.github/workflows/build-apk.yml`: workflow build APK.
