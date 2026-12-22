# Kết quả đối chiếu và sửa lỗi quy ước — S05 Bài 04

## 1. Bảng đối chiếu màn hình "Lịch của tôi" với file quy ước

| STT | Điều cần kiểm | Đang thấy | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Dạng ngày | `2026-12-14` (`YYYY-MM-DD`) | `Thứ Hai, 14/12` (Thứ tiếng Việt, `DD/MM`) | [before-fix.png](evidence/before-fix.png), `src/MyBookings.jsx` |
| 2 | Dạng giờ | `09:00 - 10:00` (dấu gạch nối `-` có khoảng trắng) | `09:00–10:00` (dấu en-dash `–` không khoảng trắng) | [before-fix.png](evidence/before-fix.png), `src/MyBookings.jsx` |
| 3 | Xác nhận hủy lịch | Dùng hộp thoại trình duyệt `window.confirm('Bạn có muốn hủy lịch này?')` | Xác nhận ngay trên thẻ bằng nút `"Chắc chắn hủy"`, không dùng `confirm()` | `src/MyBookings.jsx`, [after-confirm.png](evidence/after-confirm.png) |
| 4 | Màu chính & bo góc nút | Màu `#b3121b`, nút bo góc `8px` | Màu chính `#b3121b`, nút bo góc `8px` (Đạt) | `src/styles.css`, [before-fix.png](evidence/before-fix.png) |
| 5 | Hiển thị danh sách | Dạng thẻ (`<article className="booking-card">`) | Danh sách hiển thị bằng thẻ, không dùng bảng (Đạt) | `src/MyBookings.jsx`, [before-fix.png](evidence/before-fix.png) |

## 2. Nguyên nhân ở file quy ước `.agents/rules/conventions.md`

- **Hiện trạng ban đầu:** File `.agents/rules/conventions.md` chỉ có nội dung Markdown thuần, không có YAML frontmatter khai báo `trigger`.
- **Nguyên nhân:** Theo tài liệu Rules của Antigravity, các rule trong `.agents/rules/*.md` muốn tự động có mặt trong mọi hội thoại mà không cần nhắc phải khai báo `trigger: always_on` trong YAML frontmatter ở đầu file. Khi thiếu `trigger: always_on`, Antigravity không tự động nạp toàn bộ nội dung rule vào ngữ cảnh hội thoại mới, dẫn đến việc agent không biết các quy ước giao diện của nhóm khi dựng màn hình "Lịch của tôi".
- **Cách sửa:** Thêm YAML frontmatter vào đầu `.agents/rules/conventions.md`:
  ```yaml
  ---
  trigger: always_on
  ---
  ```

## 3. Kiểm chứng sau khi sửa

- Đã cập nhật `.agents/rules/conventions.md` với `trigger: always_on` để mọi hội thoại mới mở trong dự án tự động nhận được toàn bộ 4 quy ước giao diện.
- Đã cập nhật `src/MyBookings.jsx`:
  - Thêm hàm `formatBookingDate` chuyển `YYYY-MM-DD` sang dạng `"Thứ Hai, 14/12"`.
  - Đổi định dạng giờ sang `{booking.startTime}–{booking.endTime}` (`09:00–10:00`).
  - Loại bỏ `window.confirm()`, thay bằng trạng thái `confirmingId` hiển thị nút `"Chắc chắn hủy"` và `"Không"` ngay trên thẻ đặt phòng.
- Đã chạy `npm run build` (thành công) và chụp ảnh kiểm chứng thực tế tại `evidence/after-fix.png` và `evidence/after-confirm.png`.
