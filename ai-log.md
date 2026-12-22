# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | S05 Bài 04 - File quy ước có mà như không: Tìm vì sao quy ước trong dự án không được áp dụng, đối chiếu màn hình với file quy ước, sửa `.agents/rules/conventions.md` và cập nhật màn hình "Lịch của tôi" đúng quy ước, chụp ảnh kiểm chứng và nộp bài. | Agent đọc `.agents/rules/conventions.md`, đối chiếu tài liệu Antigravity Rules (`agy-customizations`), chỉ ra thiếu frontmatter `trigger: always_on`, đồng thời đối chiếu `src/MyBookings.jsx` và `src/styles.css` tìm ra 3 điểm lệch về định dạng ngày, định dạng giờ và xác nhận hủy lịch. | Chạy server (`node server/index.js`) và Vite (`npm run dev`), chụp ảnh trước khi sửa (`evidence/before-fix.png`) để đối chiếu từng mục trong bảng. |
| 2 | Sửa `.agents/rules/conventions.md` và cập nhật `src/MyBookings.jsx` theo đúng quy ước giao diện. | Agent thêm `trigger: always_on` vào `.agents/rules/conventions.md`; sửa `src/MyBookings.jsx` để định dạng ngày `"Thứ Hai, 14/12"`, giờ `"09:00–10:00"` và xác nhận hủy ngay trên thẻ bằng nút `"Chắc chắn hủy"` thay cho `window.confirm()`. | Chạy `npm run build` thành công, mở trình duyệt kiểm tra và chụp `evidence/after-fix.png` và `evidence/after-confirm.png`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không có chỗ lệch sau khi sửa xong; ban đầu trình duyệt Chrome DevTools MCP không kết nối được do thiếu cấu hình remote debugging trên Chrome mặc định.
- Phát hiện bằng cách nào: Thông báo lỗi kết nối Chrome DevTools MCP khi thử mở `http://localhost:5190/`.
- Đã xử lý và kiểm lại ra sao: Chạy Chrome headless với CDP (`--headless=new --remote-debugging-port=9229`) để bấm vào tab "Lịch của tôi", chụp ảnh thực tế trước và sau khi sửa (`before-fix.png`, `after-fix.png`, `after-confirm.png`) và mở ảnh kiểm tra trực tiếp.
