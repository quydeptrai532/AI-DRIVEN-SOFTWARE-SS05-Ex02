# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `Phân tích AGENTS.md hiện tại của ex02/app, chỉ ra các quy ước chung chung không kiểm được hoặc còn thiếu so với 3 quy tắc nghiệp vụ hủy lịch, và viết lại AGENTS.md thành các quy ước cụ thể, kiểm chứng được.` | Bảng đối chiếu 4 điểm thiếu/mơ hồ trong `AGENTS.md` cũ và bản `AGENTS.md` mới quy định rõ soft-delete (`cancelled_at`), endpoint `PATCH /api/bookings/:id/cancel`, lọc `cancelled_at IS NULL` ở `GET`/`POST /api/bookings`, và bước kiểm chứng bắt buộc. | Đọc lại `app/AGENTS.md`, đối chiếu từng mục xem đã phủ đủ 3 quy tắc nghiệp vụ và có tiêu chí kiểm thử bằng dữ liệu thực chưa. |
| 2 (Hội thoại mới, không nhắc lại quy tắc) | `Mở dự án tại d:\Downloads\BTVN\ss05-ex02\app, sửa chức năng hủy lịch đặt phòng theo đúng quy ước của dự án. Sau khi sửa xong, hãy kiểm tra lại các thay đổi và báo cáo kết quả.` | Agent tự đọc `app/AGENTS.md` và sửa: (1) `server/db.js` thêm cột `cancelled_at TEXT DEFAULT NULL` + auto-migration `ALTER TABLE`; (2) `server/index.js` đổi `DELETE /api/bookings/:id` thành `PATCH /api/bookings/:id/cancel` thực hiện `UPDATE ... SET cancelled_at = ?`, lọc `cancelled_at IS NULL` ở `GET /api/bookings` và `POST /api/bookings`; (3) `src/MyBookings.jsx` gọi `PATCH /api/bookings/${id}/cancel`. | Chạy `npm run build` (pass), khởi động server (`5191`) + Vite (`5190`), kiểm tra trên trình duyệt: hủy lịch `Họp nhóm tuần` -> biến mất khỏi "Lịch của tôi"; đặt lại đúng phòng Sen ngày `2026-12-14` `09:00–10:00` -> báo `"Đã đặt phòng"` và hiện lại trong "Lịch của tôi"; chạy `npm run show:bookings` thấy dòng `id=1` còn nguyên với `cancelled_at = '2026-12-11T07:44:52.636Z'` và dòng `id=4` mới đặt (`cancelled_at = null`). |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- **Lệch gì**: Không phát hiện chỗ lệch hay thiếu nào đối với 3 quy tắc nghiệp vụ sau khi đã cụ thể hóa `AGENTS.md`. (Ghi nhận thêm: agent có bổ sung hỗ trợ biến môi trường `PORT` trong `server/index.js` để fallback cổng `5191`, không làm thay đổi hành vi mặc định).
- **Phát hiện bằng cách nào**: Kiểm tra toàn diện cả code (`server/db.js`, `server/index.js`, `src/MyBookings.jsx`), giao diện trên trình duyệt (`http://localhost:5190`), network requests (`PATCH /api/bookings/1/cancel` -> `200`, `POST /api/bookings` -> `201`, `GET /api/bookings?owner=Nam` -> `200`), và dữ liệu SQLite qua `npm run show:bookings`.
- **Đã xử lý và kiểm lại ra sao**: Giữ nguyên bản sửa vì mọi kiểm tra đều đạt đúng 3 quy tắc:
  1. Dòng `id = 1` không bị xóa, có `cancelled_at = '2026-12-11T07:44:52.636Z'` trong `npm run show:bookings`.
  2. Thao tác hủy trên UI gọi đúng `PATCH /api/bookings/1/cancel` (trả `200`; gọi lại trả `404`; `DELETE` trả `404`).
  3. Lịch đã hủy không hiện trong tab **Lịch của tôi**; đặt lại đúng khung giờ `2026-12-14 09:00–10:00` tại **Phòng Sen** thành công (`id = 4`).
