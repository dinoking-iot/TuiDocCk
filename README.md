<div align="center">
<h1>🔊 TuiDocCk</h1>
<p>
<img src="https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Platform" />
<img src="https://img.shields.io/badge/Core-Rust_JNI-DEA584?style=for-the-badge&logo=rust&logoColor=white" alt="Core" />
<img src="https://img.shields.io/github/v/release/dinoking-iot/TuiDocCk?style=for-the-badge&label=Version&color=blue&display_name=release" alt="Version" />
<img src="https://+img.shields.io/badge/Privacy-No_SMS_%2B_Sanitized_Logs-brightgreen?style=for-the-badge" alt="Privacy" />
<img src="https://+img.shields.io/badge/Tests-32_Rust_Tests-orange?style=for-the-badge" alt="Tests" />
</p>
</div>

> EN: An Android app that listens to bank and e-wallet notifications, parses incoming/outgoing amounts with a Rust core, and reads transfers aloud via Vietnamese TTS without SMS permissions.

> VI: Ứng dụng Android chỉ nghe thông báo ngân hàng/ví điện tử, phân tích giao dịch bằng lõi Rust và đọc to số tiền qua TTS tiếng Việt, không dùng quyền SMS.

---

## 📱 Screenshots / Giao diện thực tế

<p align="center">
<img src="./1.png" width="300" alt="TuiDocCk Screenshot 1" />

<img src="./2.png" width="300" alt="TuiDocCk Screenshot 2" />
<img src="./3.png" width="300" alt="TuiDocCk Screenshot 3" />

</p>

---

## 📊 Technical Specs / Thông số kỹ thuật

• Release / Bản phát hành:(versionCode, `tuidocCk.apk`)

• Core Engine / Lõi phân tích: Rust (`bankmsg`, JNI `.so`, 32 unit tests)

• Bank Catalog / Danh mục động: `assets/banks.json` (40+ ngân hàng & ví điện tử VN)

• Retention & Logs / Lưu trữ & Nhật ký: Giữ 7 ngày (tối đa 200 tin/nhóm), log vận hành 24 giờ, ẩn dữ liệu nhạy cảm

---

## ✨ Key Highlights / Điểm nổi bật

• Rust Offline Parser / Phân tích lõi Rust: Compiles to `.so` via NDK and extracts amounts, direction (in/out/balance), and bank names offline with 32 tests. (Biên dịch `.so` qua NDK, trích xuất số tiền, hướng vào/ra/số dư và tên ngân hàng ngoại tuyến, đạt 32 test.)

• Smart In/Out Filtering / Lọc hướng giao dịch: Defaults to reading incoming transfers (`+`) aloud; outgoing (`−`) is off by default, and balance/promos/OTP/reminders are skipped. (Mặc định chỉ đọc tiền THU VÀO; CHI tắt mặc định, bỏ qua số dư, quảng cáo, OTP và nhắc nợ.)

• Voice & Alert Sounds / Giọng đọc & Tiếng báo: Vietnamese TTS voice picker with instant rotation preview plus 7 offline alert sounds before incoming reads. (Chọn giọng TTS tiếng Việt phát thử ngay và 7 tiếng báo ngoại tuyến trước tiền THU.)

• Privacy & Diagnostics / Bảo mật & Chẩn đoán: Masks card/account/ID/IMEI/phone numbers before logging, keeps 7-day history, and copies 24-hour operational logs. (Ẩn số thẻ, STK, CCCD, IMEI, SĐT trước khi lưu; giữ nhật ký 7 ngày và sao chép log vận hành 24 giờ.)

• Multi-Layer Background / Chạy nền bền bỉ: Foreground `KeepAliveService`, 4-minute `WatchdogReceiver` (`setAndAllowWhileIdle`), listener rebind, and `BootReceiver`. (Duy trì nền với foreground service, watchdog 4 phút chạy trong Doze, tự kết nối lại listener và tự chạy sau reboot.)

---

## 🚀 Installation Guide / Hướng dẫn cài đặt

1. Download Package / Tải gói cài đặt: Temporarily pause Play Protect if needed, then download `tuidocCk.apk` from Releases on the right sidebar. (Tạm tắt Play Protect nếu cần khi cài, sau đó tải `tuidocCk.apk` ở mục Releases phía cột bên phải.)

2. Grant Permissions / Cấp quyền: Enable Notification Listener access for TuiDocCk (no SMS permission required; `INTERNET` only checks GitHub releases). (Bật quyền nghe thông báo cho TuiDocCk; không cần quyền SMS, `INTERNET` chỉ dùng kiểm tra bản mới trên GitHub.)

3. Battery & Voice Setup / Cấu hình pin & giọng: Disable battery optimization, lock the app in Recents/autostart, and pick a Vietnamese TTS voice to test. (Tắt tối ưu pin, khóa nền/tự khởi động và chọn giọng tiếng Việt để nghe thử.)

---

<div align="center">
<a href="https://github.com/dinoking-iot/TuiDocCk/releases/latest">
<img src="https://img.shields.io/badge/DOWNLOAD_LATEST_APK-GitHub_Releases-2ea44f?style=for-the-badge&logo=github&logoColor=white" alt="Download Latest APK" />
</a>
</div>

---

🤝 Community & Feedback / Cộng đồng & Phản hồi

• Developer / Tác giả: dinoking

• Issue Reports / Báo cáo sự cố: Export logs or copy the 24-hour operational log from the app and share with the community at facebook.com/biglinuxviet. (Xuất nhật ký hoặc sao chép log vận hành 24 giờ trong app để gửi nhóm hỗ trợ trên Facebook.)

---

If you find this project helpful, please click Star at the top to support future updates! / Nếu thấy dự án hữu ích, hãy nhấn Star ở góc trên để ủng hộ các bản cập nhật tiếp theo!
