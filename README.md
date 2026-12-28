<div align="center">
  <h1>🔊 TuiDocCk</h1>
  <p>
    <img src="https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Platform" />
    <img src="https://img.shields.io/badge/Core-Rust_%2B_TTS-DEA584?style=for-the-badge&logo=rust&logoColor=white" alt="Core" />
    <img src="https://img.shields.io/github/v/release/dinoking-iot/tuidocck?style=for-the-badge&label=Version&color=blue&display_name=release" alt="Version" />
    <img src="https://img.shields.io/badge/Banks-40%2B_VN_Banks_%26_Wallets-brightgreen?style=for-the-badge" alt="Banks" />
    <img src="https://img.shields.io/badge/Privacy-100%25_Offline-orange?style=for-the-badge" alt="Privacy" />
  </p>
</div>

> **EN:** A zero-cost Android QR payment voice announcer powered by a Rust core that turns any spare phone into an anti-fraud soundbox—100% offline, zero monthly fees, and supporting 40+ Vietnamese banks and e-wallets.

> **VI:** Ứng dụng biến điện thoại Android thành loa thông báo chuyển khoản 0 đồng với lõi Rust siêu nhạy—chống giả mạo âm thanh, hoạt động 100% ngoại tuyến, không phí duy trì và hỗ trợ hơn 40 ngân hàng, ví điện tử Việt Nam.

---

## 📱 Screenshots / Giao diện thực tế

<p align="center">
  <img src="./tuidocck1.png" width="300" alt="TuiDocCk Screenshot 1" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="./tuidocck2.png" width="300" alt="TuiDocCk Screenshot 2" />
</p>

---

## 📊 Technical Specs / Thông số kỹ thuật

- **Platform / Nền tảng:** Android (Phones & Spare Countertop Devices)
  
- **Core Engine / Lõi xử lý:** Native Rust Parser + Android System TTS

- **Supported Banks / Ngân hàng hỗ trợ:** 40+ Vietnamese Banks & E-Wallets (VCB, MB, Techcombank, BIDV, MoMo, ZaloPay...)

- **Network & Permissions / Quyền hạn:** Zero Internet & Zero SMS permissions (100% Offline)

- **Background Guard / Giữ chạy nền:** 4-Layer Persistence (Foreground Service + Auto-Restart + Doze Watchdog + Boot Receiver)

---

## ✨ Key Highlights / Điểm nổi bật

- **3-Layer Anti-Fraud Audio / Chống lừa đảo loa giả 3 lớp:** Speaks your custom shop passcode before or after the amount, appends the live device timestamp, and uses your chosen system voice to block pre-recorded fake payment audio. *(Đọc kèm mật mã riêng của quán trước hoặc sau số tiền, chèn giờ thực tế trên máy thu ngân và dùng giọng đọc hệ thống tùy chọn để chặn đứng chiêu trò bật file ghi âm giả.)*
  
- **Custom Chime Alerts / 5 kiểu chuông báo trước:** Includes selectable chimes (Tò te, Keng keng, Cồng cồng, Ting tong, or silent) with instant audio preview before announcing incoming money. *(Tích hợp 5 âm báo trước khi đọc tiền vào có nghe thử trực tiếp như Tò te, Keng keng, Cồng cồng, Ting tong hoặc tắt tiếng báo.)*

- **Smart Rust Parser / Lõi Rust lọc tin chuẩn xác:** Reads incoming transfers immediately while ignoring OTP codes, account numbers, promo ads, and outgoing payments, interrupting old speech when customers pay back-to-back. *(Nhận diện tức thì giao dịch tiền vào, tự loại bỏ mã OTP, số tài khoản, tin quảng cáo, tiền chi ra và tự ngắt câu cũ để đọc ngay đơn mới giờ cao điểm.)*

- **Zero-Trust Privacy / Bảo mật tài chính tuyệt đối:** Requires no Internet connection and no SMS access—all notification parsing happens strictly on your device. *(Không xin quyền Internet và không đọc SMS, toàn bộ quá trình phân tích diễn ra cục bộ trên điện thoại, đảm bảo không rò rỉ biến động số dư.)*

- **Zero Hardware Cost / Tiết kiệm 100% chi phí:** Eliminates hardware soundbox deposits, 4G SIM fees, monthly subscriptions, and per-transaction commission cuts. *(Không tốn tiền mua hay cọc loa phần cứng, không phí duy trì hàng tháng, không cước SIM 4G và không mất phần trăm chiết khấu trên từng đơn hàng.)*

---

## 🚀 Installation Guide / Hướng dẫn cài đặt

1. **Download APK / Tải gói cài đặt:** Grab `tuidocCk.apk` from the **Releases** section on the right sidebar (temporarily pause Play Protect if prompted during sideloading). *(Tải tệp `tuidocCk.apk` tại mục Releases ở cột bên phải; tạm tắt Play Protect 1 phút nếu máy hỏi khi cài tệp ngoài.)*
   
2. **Grant Listener Access / Cấp quyền nghe thông báo:** Open the app, tap Notification Access, and enable permission for **TuiDocCk**. *(Mở ứng dụng, nhấn Cấp quyền nghe thông báo và bật cho phép đối với TuiDocCk.)*
   
3. **Configure Anti-Fraud Voice / Thiết lập giọng đọc bảo mật:** Turn on amount announcements, enter your custom shop passcode, enable live timestamp reading, and pick your preferred chime and Vietnamese voice. *(Bật đọc to số tiền, nhập câu mật mã riêng của quán, bật đọc kèm giờ thực tế và chọn tiếng chuông cùng giọng đọc ưng ý.)*

4. **Lock Background Process / Khóa chạy nền bất tử:** Disable battery optimization (set to Unrestricted) and lock the app in the Recent Apps screen so Android never closes it. *(Tắt tối ưu hóa pin cho ứng dụng ở mức Không giới hạn và khóa app trong danh sách đa nhiệm để máy luôn chạy ổn định.)*

---

<div align="center">
  <a href="https://github.com/dinoking-iot/TuiDocCk/releases/latest">
    <img src="https://img.shields.io/badge/DOWNLOAD_LATEST_APK-GitHub_Releases-2ea44f?style=for-the-badge&logo=github&logoColor=white" alt="Download Latest APK" />
  </a>
</div>

---

## 🤝 Community & Feedback / Cộng đồng & Phản hồi

- **Developer / Tác giả:** dinoking
  
- **Issue Reports / Báo cáo sự cố:** Open a ticket in the **Issues** tab on GitHub to request new bank formats or share feedback from your shop. *(Tạo báo cáo tại mục Issues trên GitHub để yêu cầu thêm định dạng ngân hàng mới hoặc góp ý trải nghiệm thực tế tại quán.)*

---

*If you find this project helpful, please click **Star** at the top to support future updates! / Nếu thấy dự án hữu ích, hãy nhấn **Star** ở góc trên để ủng hộ các bản cập nhật tiếp theo!*
