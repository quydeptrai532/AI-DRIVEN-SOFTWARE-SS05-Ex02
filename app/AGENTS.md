# Quy ước dự án

## 1. Dữ liệu & Soft Delete (`server/db.js`)
- Bảng `bookings` phải có cột `cancelled_at TEXT` (mặc định `NULL`); nếu file SQLite đã tồn tại mà thiếu cột này thì tự động bổ sung bằng `ALTER TABLE bookings ADD COLUMN cancelled_at TEXT`.
- Hủy lịch là soft delete: tuyệt đối **không** dùng `DELETE FROM bookings`. Khi hủy, chỉ ghi thời điểm hủy (chuỗi ISO 8601, ví dụ `new Date().toISOString()`) vào cột `cancelled_at`.
- Dòng lịch đã hủy vẫn phải tồn tại nguyên vẹn trong bảng `bookings` để bộ phận kế toán tra cứu qua `npm run show:bookings`.

## 2. API & Frontend hủy lịch (`server/index.js`, `src/MyBookings.jsx`)
- Endpoint hủy lịch là `PATCH /api/bookings/:id/cancel` (không dùng `DELETE /api/bookings/:id`).
- Chỉ cập nhật các dòng chưa hủy (`WHERE id = ? AND cancelled_at IS NULL`); nếu không có dòng nào được cập nhật (`changes === 0`), trả HTTP `404` với `{error: 'Không tìm thấy'}`. Thành công trả HTTP `200` với `{ok: true}`.
- Giao diện `src/MyBookings.jsx` phải gọi `PATCH /api/bookings/${id}/cancel` khi người dùng xác nhận hủy lịch.

## 3. Danh sách hiển thị & Đặt lại khung giờ (`server/index.js`)
- `GET /api/bookings` chỉ trả về các lịch chưa hủy (`cancelled_at IS NULL`) để lịch đã hủy không hiện trong danh sách "Lịch của tôi".
- `POST /api/bookings` khi kiểm tra trùng lịch (`clash`) chỉ xét các dòng chưa hủy (`cancelled_at IS NULL`), cho phép đặt lại đúng phòng, ngày và khung giờ của lịch đã hủy.

## 4. Kiểm chứng sau khi sửa
- Chạy `npm run build` thành công không lỗi.
- Kiểm tra trên dữ liệu thực tế:
  1. Gọi `PATCH /api/bookings/:id/cancel` -> `npm run show:bookings` vẫn còn dòng đó và có giá trị ở cột `cancelled_at`.
  2. `GET /api/bookings` không còn chứa lịch đã hủy.
  3. `POST /api/bookings` đặt lại đúng phòng, ngày, khung giờ vừa hủy trả về `201` và hiển thị trong danh sách mới.
