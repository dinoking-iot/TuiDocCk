
🔊 TuiDocCk — Biến điện thoại cũ thành "Loa báo chuyển khoản" 0 đồng (Lõi Rust siêu nhẹ)

Khách quét QR là đọc tiền ngay lập tức! Không tốn tiền mua loa, không phí duy trì hàng tháng, không chiết khấu phần trăm giao dịch, không cần Internet để xử lý dữ liệu.

💸 Thực tế thị trường: Mua loa phần cứng tốn kém và rườm rà thế nào?

Hiện nay, để có một chiếc "loa ting ting" đặt tại quầy thu ngân, chủ cửa hàng thường phải đối mặt với hàng loạt chi phí ẩn và điều kiện ràng buộc từ các bên cung cấp:

• Chi phí mua / đặt cọc thiết bị: Dao động từ 300.000đ – 850.000đ/loa (như MoMo Soundbox, Tingbox, Tingee Box, VNPay Soundbox...).

• Phí duy trì & cước viễn thông: Nhiều dòng loa thu phí dịch vụ 50.000đ – 99.000đ/tháng, cộng thêm tiền duy trì SIM 4G hoặc phụ thuộc Wi-Fi quầy hàng.

• Phí chiết khấu trên từng đơn hàng: Một số thiết bị ví điện tử/cổng thanh toán thu từ 0,33% – 0,88% mỗi giao dịch thành công, hoặc giới hạn hạn mức rút tiền miễn phí về ngân hàng.

• Điều kiện "nhận loa 0đ" khắt khe: Các gói tặng loa miễn phí từ ngân hàng (Techcombank, BIDV, MB...) thường yêu cầu mở tài khoản hộ kinh doanh chuyên biệt, cam kết doanh số tối thiểu hoặc đạt từ 100 giao dịch/tháng trở lên, nếu không đạt sẽ bị thu hồi hoặc tính phí.

• Bị trói buộc hệ sinh thái: Hầu hết loa chỉ gắn chết với 1 tài khoản ngân hàng hoặc 1 ví trung gian cố định. Muốn đổi ngân hàng nhận tiền đồng nghĩa với việc phải mua loa mới.

⚡ Tại sao nên chọn TuiDocCk thay vì mua loa?

Tận dụng ngay chiếc điện thoại Android đang dùng (hoặc một máy Android cũ kết nối loa Bluetooth mini), TuiDocCk giải quyết triệt để mọi nhược điểm trên:

Tiêu chí so sánh	Loa thông báo phần cứng	TuiDocCk (v3.8)

Chi phí thiết bị	300.000đ – 850.000đ (hoặc cọc)	0 đồng (Cài là chạy)

Phí duy trì / Phí giao dịch	50k–99k/tháng hoặc 0,33%–0,88%/đơn	0 đồng trọn đời — Không chiết khấu

Điều kiện sử dụng	Cần đạt KPI giao dịch, mở tài khoản định danh	Không điều kiện — Không cần đăng ký

Hỗ trợ ngân hàng & ví	Thường cố định 1 ngân hàng / 1 ví	40+ Ngân hàng & Ví VN cùng lúc (VCB, MB, Tech, BIDV, MoMo, ZaloPay...)

Bảo mật & Quyền riêng tư	Dữ liệu đi qua server bên thứ ba / cổng trung gian	Không quyền Internet — Không đọc SMS — 100% Offline trên máy

Tốc độ xử lý	Phụ thuộc mạng server đẩy về loa	Lõi Rust (NDK) phân tích tức thì ngay khi thông báo vừa nảy


🛡️ Điểm "ăn tiền" của kiến trúc TuiDocCk

1. Tuyệt đối an toàn tài chính (Zero-Trust Architecture):
   
	• App không xin quyền Internet và không xin quyền đọc SMS. Toàn bộ quá trình bóc tách tin nhắn diễn ra cục bộ trên điện thoại, cam kết không có dữ liệu biến động số dư nào bị gửi ra ngoài.

2. Lõi phân tích viết bằng Rust cực kỳ thông minh:
   
	• Đạt 21/21 bài test thực tế với các tin nhắn ngân hàng phức tạp nhất.

	• Không đọc nhầm: Tự động loại bỏ mã OTP, số tài khoản, năm trong ngày tháng, tin rác khuyến mãi, quảng cáo hạn mức tín dụng và hóa đơn nhắc nợ chưa thanh toán.

	• Chỉ đọc tiền khách trả (THU VÀO): Mặc định bỏ qua tiền chi ra, giao dịch tra cứu số dư hay lệnh tự động nạp ví của chính chủ quán (có công tắc bật đọc tiền CHI nếu cần).

	• Ngắt lời thông minh: Khách chuyển khoản liên tiếp giờ cao điểm? App tự ngắt câu cũ để đọc ngay giao dịch mới nhất không độ trễ.

3. Danh mục động banks.json dễ mở rộng:
   
	• Nhận diện sẵn hơn 40 ngân hàng và ví điện tử phổ biến tại Việt Nam. Ngay cả với app ngân hàng mới chưa có trong danh sách, cơ chế fallback vẫn bắt chuẩn xác dựa trên ký hiệu tiền tệ (VND/₫) và ngữ cảnh giao dịch.

4. Bất tử dưới nền Android:
    
	• Trang bị 4 lớp giữ tiến trình (Foreground Service, tự khởi động lại khi bị vuốt khỏi Recent, Watchdog đánh thức mỗi 4 phút xuyên qua chế độ Doze, và tự chạy lại sau khi khởi động nguồn).

🚀 Cài đặt nhanh trong 60 giây

1. Tải file tuidocCk.apk (v3.8) tại mục Releases. (Tạm tắt Play Protect 1 phút khi cài file APK ngoài, sau đó bật lại bình thường).
 
   https://github.com/dinoking-iot/TuiDocCk/releases/tag/tuidocCK3.8
   
2. Mở app \(\rightarrow \) Bấm Cấp quyền nghe thông báo và gạt bật cho TuiDocCk.
   
3. Bật công tắc Đọc to số tiền, chỉnh tốc độ giọng đọc tiếng Việt và bấm Nghe thử.
 
4. Bấm "Tắt tối ưu pin cho app" ngay trên màn hình chính (chọn Không giới hạn) và khóa app trong danh sách đa nhiệm để máy không tự tắt app khi chạy nền.

🛠️ Dành cho Developer (Build from Source)

Dự án sử dụng kiến trúc lai Kotlin + Rust (JNI) cho hiệu năng tối đa và kích thước file cài đặt siêu gọn:

```bash
# 1. Biên dịch lõi Rust sang thư viện .so (aarch64 & armv7)
bash build_rust.sh
```

# 2. Đóng gói và ký file APK Release
```bash
bash build_all.sh
```
Yêu cầu môi trường: JDK 17, Android SDK 33, NDK r25c, Rust toolchain (aarch64-linux-android, armv7-linux-androideabi), Gradle 7.6.1.
