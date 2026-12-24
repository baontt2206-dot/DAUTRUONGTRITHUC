# 🎓 BỘ TRÒ CHƠI ÔN TẬP CUỐI HỌC KÌ I – KHOA HỌC TỰ NHIÊN 9

Bộ công cụ tương tác phục vụ ôn tập cuối học kì I môn **Khoa học tự nhiên lớp 9 (Chương trình GDPT 2018)**, bao gồm 4 chuyên đề trọng tâm:
1. **Khúc xạ ánh sáng và Phản xạ toàn phần**
2. **Định luật Ohm, Công thức tính điện trở và Công suất tiêu thụ**
3. **Hiện tượng cảm ứng điện từ và Dòng điện xoay chiều**
4. **Tính chất chung của kim loại và Dãy hoạt động hóa học của kim loại**

Bộ sản phẩm gồm 2 ứng dụng chạy trực tiếp trên trình duyệt web:
- `dau-truong-tri-thuc-khtn9.html`: **Gameshow sân khấu truyền hình** dùng để tổ chức thi đấu đồng đội trên Tivi/Máy chiếu lớp học (chạy **100% Offline**).
- `chinh-phuc-vu-tru-khtn9-3d.html`: **Vũ trụ kiến thức 3D** dùng cho học sinh tự ôn luyện cá nhân hóa hoặc giáo viên hướng dẫn theo chuyên đề (tự động chuyển sang chế độ 3D Offline nếu mất mạng).

---

## 1. HƯỚNG DẪN CÀI ĐẶT & CHẠY CHƯƠNG TRÌNH

### Bước 1: Tạo file chạy
1. Tạo một thư mục trên máy tính, ví dụ: `OnTap_KHTN9_HK1`.
2. Lưu 2 file HTML vào cùng thư mục:
   - `dau-truong-tri-thuc-khtn9.html`
   - `chinh-phuc-vu-tru-khtn9-3d.html`
   - `README.md` (file hướng dẫn này)

### Bước 2: Mở trò chơi
- Nhấp đúp chuột vào file `.html` để mở bằng trình duyệt **Google Chrome**, **Microsoft Edge** hoặc **Cốc Cốc**.
- Nhấn phím **`F11`** (hoặc `Fn + F11`) để bật chế độ **Toàn màn hình** khi trình chiếu lên Tivi/Máy chiếu.
- Kiểm tra loa máy tính/Tivi (nhấp chuột vào màn hình 1 lần để trình duyệt kích hoạt hệ thống âm thanh).

---

## 2. HƯỚNG DẪN TỔ CHỨC GAMESHOW “ĐẤU TRƯỜNG TRI THỨC” (TRÊN LỚP)

### A. Công tác chuẩn bị trước giờ chơi
- **Chia đội**: Chia lớp thành **2, 3 hoặc 4 đội** (mỗi đội 6–10 học sinh, cử 1 đội trưởng đại diện báo đáp án). Học sinh **không cần sử dụng điện thoại**.
- **Dụng cụ hỗ trợ cho học sinh**:
  - Mỗi đội có **giấy nháp / bảng con + bút lông** (để tính nhanh bài tập Ohm, công suất, khối lượng kim loại ở Vòng 2, 3, 4).
  - Cờ hiệu hoặc chuông tay (hoặc giơ tay nhanh) để giành quyền trả lời ở **Vòng 3**.
- **Thiết lập trên màn hình**:
  1. Chọn số lượng đội (`2 Đội chơi`, `3 Đội chơi`, `4 Đội chơi`).
  2. Nhập tên các đội (ví dụ: *Đội Quang Học*, *Đội Điện Năng*... hoặc tên tổ).
  3. Nhấn **`🚀 BẮT ĐẦU ĐẤU TRƯỜNG`**.

---

### B. Kịch bản điều hành 4 vòng đấu (Gợi ý cho 1 tiết 45 phút)

| Vòng chơi | Thời lượng dự kiến | Cơ chế & Luật tính điểm | Vai trò của Giáo viên |
| :--- | :---: | :--- | :--- |
| **Vòng 1: Khởi động thần tốc**<br>*(12 câu • 15 giây/câu)* | **8–10 phút** | Các đội trả lời luân phiên từng câu trắc nghiệm.<br>• Đúng: **+10 điểm**<br>• Sai: **0 điểm** | Đọc nhanh câu hỏi hoặc để đội tự đọc trên Tivi, click đáp án đội chọn. |
| **Vòng 2: Giải mã kiến thức**<br>*(8 ô bí mật • 25 giây/câu)* | **12–15 phút** | Đội giữ lượt chọn 1 ô số (gồm câu Đúng/Sai, Trả lời ngắn, Nhận diện hình vẽ SVG).<br>• Đúng: **+20 điểm**<br>• Sai: **0 điểm** | Khuyến khích đội sử dụng **3 quyền trợ giúp**.<br>Với câu trả lời ngắn: có thể gõ vào ô đáp án hoặc cho đội trả lời miệng rồi GV bấm **`✅ Xác nhận ĐÚNG`** / **`❌ Xác nhận SAI`**. |
| **Vòng 3: Thử thách vận dụng**<br>*(6 câu • 40 giây/câu)* | **10–12 phút** | Bài toán tính toán & tình huống thực tế. Các đội cùng giải nháp, đội nào xong trước **bấm chuông/giơ tay giành quyền trả lời**.<br>• Đúng: **+30 điểm**<br>• Sai: **-10 điểm** | Khi có đội giành quyền, GV bấm chọn tên đội ở thanh **`🔔 Đội giành quyền trả lời`** (hoặc bấm trực tiếp lên thẻ đội ở bảng điểm). Nếu đội đó trả lời sai, GV có thể cho đội khác giành quyền rồi mới bấm **`👁️ Chốt & Hiện đáp án`**. |
| **Vòng 4: Chinh phục đỉnh cao**<br>*(4 câu • 45 giây/câu)* | **8–10 phút** | Câu hỏi vận dụng cao. Trước khi mở câu hỏi, đội đang giữ lượt chọn mức **đặt cược: 20 / 40 / 60 điểm**.<br>• Đúng: **+ toàn bộ điểm cược**<br>• Sai: **- 50% điểm cược** | Cho đội hội ý chọn mức cược, bấm vào chip điểm cược rồi nhấn **`🔓 MỞ CÂU HỎI`**. |

#### Luật sử dụng 3 Quyền trợ giúp (Mỗi đội dùng tối đa 1 lần/trận)
1. **`🎯 50:50 / Gợi ý`**:
   - Với câu trắc nghiệm 4 lựa chọn: tự động loại bỏ 2 phương án sai.
   - Với câu trả lời ngắn / Đúng-Sai: hiển thị **Gợi ý vàng** (công thức hoặc từ khóa).
2. **`📣 Hội ý lớp (+15s)`**: Cộng thêm **15 giây** để cả đội hoặc cổ động viên hỗ trợ.
3. **`⭐ Ngôi sao hi vọng (x2)`**: Kích hoạt *trước khi trả lời*. Nếu đúng được **nhân đôi (x2) số điểm** câu đó; nếu sai bị trừ nửa số điểm gốc của câu hỏi.

---

### C. Hướng dẫn sử dụng Bảng Điều Khiển Giáo Viên (`🎛️ ĐIỀU KHIỂN GIÁO VIÊN`)
Bảng điều khiển nằm ở cột bên phải màn hình (có thể ẩn/hiện bằng nút **`🎛️ Bảng Giáo Viên`** ở góc trên):
- **Chọn lượt đội**: Bấm vào tên đội ở mục *Lượt đội đang chọn* hoặc click trực tiếp vào **thẻ đội trên bảng điểm** để chuyển lượt bất kì lúc nào.
- **Quản lí đồng hồ**:
  - **`⏸️ Tạm dừng`** / **`▶️ Tiếp tục`**: Dừng đồng hồ khi cần giảng giải hoặc ổn định trật tự lớp.
  - **`⏱️ +10 giây`**: Thêm thời gian cho các câu tính toán khó.
- **Bảo mật đáp án**: Đáp án và lời giải chi tiết **luôn bị ẩn** cho đến khi học sinh chốt đáp án hoặc giáo viên bấm **`👁️ Chốt & Hiện đáp án`**.
- **Chấm nhanh & Điều chỉnh điểm**:
  - Dùng **`✅ Xác nhận ĐÚNG`** / **`❌ Xác nhận SAI`** khi học sinh trả lời miệng.
  - Dùng các nút **`+10`**, **`+5`**, **`-10`** để thưởng điểm thái độ/kỉ luật hoặc trừ điểm phạm quy.
- **Chuyển vòng nhanh**: Dùng các nút **`V1`**, **`V2`**, **`V3`**, **`V4`**, **`🏆 Tổng kết`** nếu muốn rút ngắn thời gian hoặc nhảy thẳng tới phần trao giải có pháo hoa.

---

## 3. HƯỚNG DẪN SỬ DỤNG “VŨ TRỤ KIẾN THỨC 3D” (ÔN LUYỆN CÁ NHÂN / NHÓM NHỎ)

Ứng dụng `chinh-phuc-vu-tru-khtn9-3d.html` giúp học sinh tự học tại nhà hoặc tại phòng tin học theo lộ trình cá nhân hóa:

### A. Điều khiển không gian 3D
- **Xoay vũ trụ**: Giữ chuột trái và kéo.
- **Phóng to / Thu nhỏ**: Lăn con lăn chuột.
- **Chọn hành tinh**: Nhấp trực tiếp vào hành tinh đang quay trên quỹ đạo 3D hoặc chọn nhanh ở thanh **Dock phía dưới màn hình**:
  - 🪐 **Hành tinh Lumia**: Khúc xạ ánh sáng & Phản xạ toàn phần
  - 🪐 **Hành tinh Voltara**: Định luật Ohm, Điện trở & Công suất
  - 🪐 **Hành tinh Magnetis**: Cảm ứng điện từ & Dòng điện xoay chiều
  - 🪐 **Hành tinh Ferron**: Tính chất chung của kim loại & Dãy hoạt động

### B. Quy trình chinh phục từng hành tinh
1. **Bước 1 – Xem Kho tri thức & Công thức**: Đọc các thẻ ghi nhớ trọng tâm và công thức cần nhớ trước khi làm bài.
2. **Bước 2 – Chọn cấp độ thử thách**:
   - *Cấp 1 – Củng cố nền tảng* (+30 XP)
   - *Cấp 2 – Làm chủ kiến thức* (+50 XP)
   - *Cấp 3 – Chinh phục vận dụng* (+80 XP)
3. **Bước 3 – Xem Tổng kết & Sửa lỗi**:
   - Hệ thống tự động thống kê số câu đúng, nội dung còn sai kèm giải thích chi tiết.
   - Bấm **`🚀 Nâng độ khó lên Cấp ...`** nếu đạt yêu cầu, hoặc bấm **`🔁 Luyện lại ... câu chưa thành thạo`** để làm lại ngay các câu đã sai.
4. **Hồ sơ phi hành gia (`📊 Hồ sơ & Luyện lại`)**: Theo dõi % hoàn thành từng chuyên đề, bộ sưu tập **4 Huy hiệu**, **Điểm kinh nghiệm (XP)** và **Năng lượng tàu**. Tiến độ được tự động lưu trên trình duyệt (`localStorage`).

---

## 4. XỬ LÝ SỰ CỐ NHANH (TROUBLESHOOTING)

- **Không nghe thấy âm thanh ở Gameshow**:
  - Kiểm tra nút góc trên phải đang hiển thị `🔊 Âm thanh: BẬT`.
  - Trình duyệt web chặn tự phát âm thanh trước khi có tương tác; chỉ cần click chuột 1 lần vào bất kì nút nào (như chọn số đội) là âm thanh sẽ hoạt động bình thường.
- **Mở file Vũ trụ 3D khi lớp học không có Internet**:
  - Không cần lo lắng! Nếu không tải được thư viện Three.js từ Internet, chương trình sẽ tự động chuyển sang **Chế độ 3D Offline** (dựng hình chiếu 3D bằng HTML5 Canvas) với đầy đủ thao tác xoay, thu phóng và chọn hành tinh.
- **Muốn chơi lại từ đầu**:
  - Ở Gameshow: Tại màn hình tổng kết bấm **`🔄 Tổ chức lượt thi mới`** (hoặc nhấn `F5` để tải lại trang).
  - Ở Vũ trụ 3D: Bấm **`🔄 Đặt lại tiến độ`** ở góc dưới bên phải để xóa dữ liệu cũ trong trình duyệt.
