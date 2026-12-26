# 🔊 TuiDocCk — Biến điện thoại cũ thành "Loa báo chuyển khoản" 0 đồng & Chống lừa đảo (Lõi Rust)

> Khách quét QR là đọc tiền ngay lập tức! Không tốn tiền mua loa, không phí duy trì hàng tháng, không chiết khấu phần trăm giao dịch, tích hợp mật mã giọng đọc chống khách bật loa giả, hoạt động 100% Offline bằng lõi Rust.

---

🚨 Cảnh báo chiêu trò lừa đảo mới: Khách mang loa giả đến quán!

---

Gần đây xuất hiện thủ đoạn tinh vi nhắm vào các cửa hàng đông khách: kẻ gian không chuyển tiền thật mà giấu sẵn loa mini hoặc bật file ghi âm tiếng "Đã nhận thanh toán..." trên điện thoại cá nhân đúng lúc đưa màn hình bill giả cho thu ngân. Giữa lúc quán ồn ào, chủ quán nghe tiếng "ting ting" quen thuộc nên chủ quan giao hàng và mất trắng.

---

TuiDocCk giải quyết triệt để chiêu trò này bằng bộ 3 lớp xác thực âm thanh độc quyền:

---

• 🗣️ Lời đọc thêm cá nhân hóa (Mật mã của riêng quán): Cho phép chủ quán tự nhập câu chào/mật khẩu bất kỳ (ví dụ: "Chào sếp", "Quán Cô Ba xác nhận"...) và tùy chọn đọc TRƯỚC hoặc SAU số tiền. Kẻ gian không thể biết trước câu mật mã của quán để làm giả âm thanh.

• ⏰ Đọc kèm giờ thực tế trên máy thu ngân: Tự động chèn mốc thời gian thực tế lúc máy nhận thông báo (không lấy giờ trong nội dung tin nhắn để tránh bị lợi dụng tin nhắn cũ).

	• Ví dụ thực tế: "Lọt mương té ao, đã nhận 50.000 đồng, vào lúc 21 giờ 34 phút."
	
	• Ví dụ thực tế: "Alibaba, đã nhận 50.000 đồng, vào lúc 22 giờ 34 phút."
	
	• Ví dụ thực tế: "Chào sếp, đã nhận 50.000 đồng, vào lúc 21 giờ 34 phút."
	 
	• Ví dụ thực tế: "A con ma, đã nhận 50.000 đồng, vào lúc 22 giờ 34 phút."
	 
	• Ví dụ thực tế: "Quỷ sứ, đã nhận 50.000 đồng, vào lúc 23 giờ 34 phút."
	 
	• Ví dụ thực tế: "Trời đánh thánh đâm, đã nhận 50.000 đồng, vào lúc 23 giờ 35 phút."
	
	
• 🎙️ Tùy chọn đa dạng giọng đọc tiếng Việt: Cho phép chọn trực tiếp các bộ giọng đọc (Nam/Nữ, giọng vùng miền) có sẵn trên hệ thống Android để âm thanh phát ra mang đặc trưng riêng của thiết bị tại quầy.

---

Tính năng mới:

---

- Spinner “Tiếng báo trước khi đọc tiền vào” với 5 lựa chọn:

- Không dùng tiếng báo

- Tò te (kèn 2 tông)

- Keng keng (chuông cao)

- Cồng cồng (trống thấp)

- Ting tong (chuông đôi)

- Chọn tiếng nào là phát thử ngay tiếng đó.

- Khi có tiền VÀO (+), app phát tiếng báo trước, xong rồi đọc “Đã nhận … đồng”.

---
  
💸 Thực tế thị trường: Mua loa phần cứng tốn kém và rườm rà thế nào?

Để sở hữu một chiếc "loa ting ting" thông thường đặt tại quầy, chủ cửa hàng thường phải chịu nhiều chi phí ẩn và điều kiện ràng buộc:

• Chi phí mua / đặt cọc thiết bị: Dao động từ 300.000đ – 850.000đ/loa (MoMo Soundbox, Tingbox, Tingee Box, VNPay Soundbox...).

• Phí duy trì & cước viễn thông: Nhiều dòng loa thu phí dịch vụ 50.000đ – 99.000đ/tháng, tốn thêm tiền SIM 4G hoặc phụ thuộc Wi-Fi.

• Phí chiết khấu trên từng đơn hàng: Một số thiết bị ví điện tử thu từ 0,33% – 0,88% mỗi giao dịch thành công.

• Điều kiện "nhận loa 0đ" khắt khe: Các gói tặng loa miễn phí từ ngân hàng thường yêu cầu mở tài khoản hộ kinh doanh chuyên biệt, cam kết doanh số hoặc đạt từ 100 giao dịch/tháng trở lên, nếu không đạt sẽ bị thu hồi hoặc tính phí.

• Bị trói buộc 1 tài khoản: Hầu hết loa chỉ gắn chết với 1 ngân hàng hoặc 1 ví cố định.

---

⚡ Tại sao nên chọn TuiDocCk thay vì mua loa?

Tận dụng ngay chiếc điện thoại Android đang dùng (hoặc một máy Android cũ kết nối loa Bluetooth tại quầy), TuiDocCk khắc phục toàn bộ nhược điểm trên:

|Tiêu chí so sánh			|Loa thông báo phần cứng						|TuiDocCk (Lõi Rust)
| :--- 						| :---:											|---: 
|Chi phí thiết bị			|300.000đ – 850.000đ (hoặc cọc)					|0 đồng (Cài là chạy)
|Phí duy trì / Chiết khấu	|50k–99k/tháng hoặc 0,33%–0,88%/đơn				|0 đồng trọn đời — Không chiết khấu
|Chống lừa đảo loa giả		|❌ Dễ bị làm giả tiếng đọc mặc định			|✅ Tự đặt mật khẩu đọc + Giờ thực tế + Chọn giọng
|Điều kiện sử dụng			|Cần đạt KPI giao dịch, đăng ký hồ sơ			|Không điều kiện — Không cần đăng ký
|Hỗ trợ ngân hàng & ví		|Thường cố định 1 ngân hàng / 1 ví				|40+ Ngân hàng & Ví VN cùng lúc (VCB, MB, Tech, BIDV, MoMo, ZaloPay...)
|Bảo mật & Quyền riêng tư	|Dữ liệu đi qua server trung gian				|Không quyền Internet — Không đọc SMS — 100% Offline trên máy

---

🛡️ Điểm "ăn tiền" của kiến trúc TuiDocCk

1. Tuyệt đối an toàn tài chính (Zero-Trust Architecture):
   
	• App không xin quyền Internet và không xin quyền đọc SMS. Toàn bộ quá trình bóc tách tin nhắn diễn ra cục bộ trên điện thoại, cam kết không có dữ liệu biến động số dư nào bị gửi ra ngoài.

2. Lõi phân tích viết bằng Rust cực kỳ thông minh:
   
	• Đạt 24/24 bài test thực tế với các mẫu thông báo ngân hàng phức tạp nhất.

	• Không đọc nhầm: Tự động loại bỏ mã OTP, số tài khoản, năm trong ngày tháng, tin rác khuyến mãi, quảng cáo hạn mức tín dụng và hóa đơn nhắc nợ chưa thanh toán.

	• Chỉ đọc tiền khách trả (THU VÀO): Mặc định bỏ qua tiền chi ra, giao dịch tra cứu số dư hay lệnh tự động nạp ví của chính chủ quán (có công tắc bật đọc tiền CHI nếu cần).
	
	• Ngắt lời thông minh: Khách chuyển khoản liên tiếp giờ cao điểm? App tự ngắt câu cũ để đọc ngay giao dịch mới nhất không độ trễ.

3. Danh mục động banks.json dễ mở rộng:
   
	• Nhận diện sẵn hơn 40 ngân hàng và ví điện tử phổ biến tại Việt Nam. Ngay cả với app ngân hàng mới chưa có trong danh sách, cơ chế fallback vẫn bắt chuẩn xác dựa trên ký hiệu tiền tệ (VND/₫) và ngữ cảnh giao dịch.

4. Bất tử dưới nền Android:
   
	• Trang bị 4 lớp giữ tiến trình (Foreground Service, tự khởi động lại khi bị vuốt khỏi Recent, Watchdog đánh thức mỗi 4 phút xuyên qua chế độ Doze, và tự chạy lại sau khi khởi động nguồn).

---

🚀 Cài đặt & Thiết lập chống lừa đảo trong 60 giây

---

1. Tải file tuidocCk.apk tại mục Releases. (Tạm tắt Play Protect 1 phút khi cài file APK ngoài, sau đó bật lại bình thường).

   https://github.com/dinoking-iot/TuiDocCk/releases/tag/tuidocCK3.13.21
   
2. Mở app \(\rightarrow \) Bấm Cấp quyền nghe thông báo và gạt bật cho TuiDocCk.
   
3. Bật công tắc Đọc to số tiền, chỉnh tốc độ giọng đọc (mặc định 1,0x).
   
4. Tại mục Lời đọc thêm, giờ nhận & giọng đọc:
   
	• Bật Đọc kèm lời tự nhập và gõ cụm từ riêng của quán (ví dụ: "Chào sếp"), chọn Đọc TRƯỚC hoặc Đọc SAU số tiền.

	• Bật Đọc kèm giờ thực tế của máy và chọn Giọng đọc tiếng Việt ưng ý.

5. Bấm "Tắt tối ưu pin cho app" (chọn Không giới hạn) và khóa app trong danh sách đa nhiệm để máy không tự tắt app khi chạy nền.

![Mô tả ảnh](tuidocck1.png)
![Mô tả ảnh](tuidocck2.png)
