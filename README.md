# S05 Bài 02 — Quy ước chung chung làm mất dữ liệu

## 1. Hiện trạng trước khi sửa
- Khi hủy lịch trên ứng dụng `ex02/app`, frontend (`src/MyBookings.jsx`) gọi `DELETE /api/bookings/:id` và backend (`server/index.js`) chạy `DELETE FROM bookings WHERE id = ?`.
- Kết quả khi chạy `npm run show:bookings` sau khi hủy lịch `id = 1` (`Họp nhóm tuần`): dòng `id = 1` biến mất hoàn toàn khỏi bảng `bookings`, kế toán không thể tra cứu lại lịch sử ai đã đặt rồi hủy.

## 2. Bảng rà soát `AGENTS.md` ban đầu

`AGENTS.md` ban đầu chỉ có 4 dòng chung chung:
- *"Giao diện đồng nhất, đẹp và dễ dùng."*
- *"Dữ liệu phải an toàn, không làm mất thông tin quan trọng."*
- *"API viết theo chuẩn REST, xử lý lỗi đầy đủ."*
- *"Code sạch, dễ bảo trì."*

| STT | Điều cần kiểm | Đang thấy | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Hủy lịch (bảo toàn dữ liệu) | `AGENTS.md` chỉ ghi chung chung *"Dữ liệu phải an toàn, không làm mất thông tin quan trọng"*; code dùng `DELETE FROM bookings WHERE id = ?` nên dòng biến mất khỏi bảng | Không được dùng `DELETE`; bảng `bookings` có cột `cancelled_at TEXT`, khi hủy chỉ cập nhật `cancelled_at` bằng thời điểm hủy để giữ lại dòng cho kế toán tra cứu | `npm run show:bookings` (`id=1` còn trong bảng với `cancelled_at` khác `null`) |
| 2 | API hủy lịch | `AGENTS.md` chỉ ghi *"API viết theo chuẩn REST, xử lý lỗi đầy đủ"*; code đang dùng `DELETE /api/bookings/:id` | Endpoint hủy lịch phải là `PATCH /api/bookings/:id/cancel` (frontend gọi `PATCH`, chỉ hủy dòng chưa hủy và trả `404` nếu không tồn tại hoặc đã hủy) | Network request `PATCH /api/bookings/1/cancel` -> `200`, `DELETE /api/bookings/2` -> `404` |
| 3 | Danh sách & đặt lại khung giờ | `AGENTS.md` thiếu hoàn toàn quy tắc lọc lịch đã hủy và kiểm tra trùng giờ khi giữ lại dòng đã hủy | `GET /api/bookings` chỉ trả dòng `cancelled_at IS NULL` (không hiện trong "Lịch của tôi"); `POST /api/bookings` chỉ kiểm tra trùng với dòng `cancelled_at IS NULL` (đặt lại được khung giờ đã hủy) | UI "Lịch của tôi" không hiện `id=1`; đặt lại Phòng Sen `2026-12-14 09:00–10:00` thành công (`201`, tạo `id=4`) |
| 4 | Tiêu chí kiểm chứng | `AGENTS.md` ghi *"Giao diện đồng nhất, đẹp và dễ dùng"* / *"Code sạch, dễ bảo trì"* nhưng không có lệnh hay kịch bản kiểm chứng cụ thể | Phải chạy `npm run build` và kiểm tra đủ 3 kịch bản bằng dữ liệu thực qua API, giao diện và `npm run show:bookings` | `npm run build` pass + ảnh trong `evidence/` |

## 3. Kiểm chứng sau khi viết lại `AGENTS.md` và giao hội thoại mới
Sau khi viết lại [app/AGENTS.md](app/AGENTS.md) và mở hội thoại mới giao sửa chức năng hủy **mà không nhắc lại 3 quy tắc trong lời giao**, agent đã tự đọc `AGENTS.md` và sửa đúng cả 3 quy tắc:

1. **Dữ liệu sau hủy (`npm run show:bookings`)**: Dòng `id = 1` vẫn tồn tại với `cancelled_at = '2026-12-11T07:44:52.636Z'`.
2. **API hủy (`PATCH /api/bookings/:id/cancel`)**: Trả `200` khi hủy `id = 1`; trả `404` khi hủy lại hoặc gọi `DELETE`.
3. **Hiển thị & đặt lại khung giờ**: Lịch `id = 1` biến mất khỏi **Lịch của tôi**; đặt lại đúng Phòng Sen ngày `2026-12-14` `09:00–10:00` thành công (`id = 4`, `cancelled_at = null`).

## 4. Bằng chứng (`evidence/`)
- `evidence/01-lich-cua-toi-truoc-khi-huy.png`: Danh sách **Lịch của tôi** trước khi hủy (có `Họp nhóm tuần`).
- `evidence/02-lich-cua-toi-sau-khi-huy.png`: Sau khi bấm hủy `Họp nhóm tuần`, lịch không còn hiện trong **Lịch của tôi**.
- `evidence/03-dat-lai-khung-gio-da-huy.png`: Đặt lại đúng khung giờ vừa hủy (`Phòng Sen`, `2026-12-14`, `09:00–10:00`) thành công (`Đã đặt phòng`).
- `evidence/04-lich-cua-toi-sau-khi-dat-lai.png`: **Lịch của tôi** hiển thị lịch mới đặt lại (`Họp nhóm tuần (đặt lại)`), không hiện lịch đã hủy.
- `evidence/05-show-bookings-bang-chung.png`: Đối chiếu đầu ra `npm run show:bookings` trước và sau khi sửa.

## 5. Cách chạy dự án
```bash
cd app
npm install
npm run server   # Terminal 1 (API: http://localhost:5191)
npm run dev      # Terminal 2 (Web: http://localhost:5190)
npm run show:bookings
```
