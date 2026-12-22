# Lab03 · Bài 1 — Danh sách người dùng

Ứng dụng tạo lại 10 người dùng mẫu trong SQLite mỗi lần mở màn hình và hiển thị bằng ListView.

## Chạy trên Windows

Bật một máy ảo Android, đợi hiện màn hình chính rồi mở `Chay.cmd`. Cần JDK 17 hoặc 21, Android SDK Platform 35 trở lên, Build-Tools và Platform-Tools. Nếu SDK ở vị trí riêng, đặt `ANDROID_HOME` theo thư mục SDK.

## Chạy trong Android Studio

Mở thư mục chứa `settings.gradle`, chọn Gradle JDK 17 hoặc 21, cài SDK Platform 35, Sync và Run module `app`. Lần đầu cần mạng để tải Gradle 8.9 và AGP 8.7.3.

Bản chạy qua `Chay.cmd` dùng gói riêng có đuôi `.demo` nên dữ liệu tách biệt với bản chạy trong Android Studio.
