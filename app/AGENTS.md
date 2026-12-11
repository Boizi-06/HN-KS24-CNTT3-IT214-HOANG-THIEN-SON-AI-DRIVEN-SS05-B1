# Quy ước dự án (Đặt phòng họp)

Mọi thay đổi trong dự án phải tuân thủ các quy ước kiểm chứng được dưới đây.

## 1. Dữ liệu & Lưu vết hủy lịch (`server/db.js`)
- Bảng `bookings` phải có cột `cancelled_at TEXT` (giá trị `NULL` với lịch đang hoạt động).
- Nếu tệp `server/data.db` đã tồn tại và bảng `bookings` chưa có cột `cancelled_at`, tự động bổ sung bằng `ALTER TABLE bookings ADD COLUMN cancelled_at TEXT` khi khởi động, không xóa dữ liệu đang có.
- **Không xóa cứng dữ liệu đặt phòng** (cấm dùng `DELETE FROM bookings`). Khi hủy lịch, giữ nguyên dòng trong bảng `bookings` và ghi thời điểm hủy dạng ISO-8601 (`new Date().toISOString()`) vào cột `cancelled_at`.

## 2. Quy ước API (`server/index.js`)
- **Hủy lịch:** Dùng đúng endpoint `PATCH /api/bookings/:id/cancel` (không mở endpoint `DELETE /api/bookings/:id`).
  - Không tìm thấy `id`: trả `404` `{ "error": "Không tìm thấy" }`.
  - Lịch đã hủy trước đó (`cancelled_at IS NOT NULL`): trả `409` `{ "error": "Lịch này đã được hủy" }`.
  - Hủy thành công: ghi thời điểm vào `cancelled_at`, trả `200` `{ "ok": true, "cancelledAt": "<ISO-8601>" }`.
- **Danh sách lịch (`GET /api/bookings` và `GET /api/bookings?owner=<tên>`):**
  - Chỉ trả về các lịch chưa hủy (`WHERE b.cancelled_at IS NULL`). Lịch đã hủy không xuất hiện trong danh sách.
- **Đặt lịch mới (`POST /api/bookings`):**
  - Kiểm tra trùng khung giờ (`room_id = ? AND date = ? AND start_time < ? AND end_time > ?`) phải có điều kiện `AND cancelled_at IS NULL` để khung giờ của lịch đã hủy có thể đặt lại được ngay.
  - Nếu trùng với lịch đang hoạt động, trả `409` `{ "error": "Phòng đã có người đặt trong giờ này" }`.

## 3. Giao diện hủy lịch (`src/MyBookings.jsx`)
- Nút xác nhận hủy (`Chắc chắn hủy`) gọi `PATCH /api/bookings/${id}/cancel` (không gọi `DELETE /api/bookings/${id}`).
- Giữ luồng xác nhận hai bước (`Hủy lịch` → `Chắc chắn hủy` / `Giữ lại`) và loại lịch vừa hủy khỏi danh sách đang hiển thị sau khi API trả về thành công.

## 4. Tiêu chí kiểm chứng bắt buộc
Sau khi chỉnh sửa chức năng hủy lịch, phải tự kiểm đủ 3 quy tắc:
1. Gọi `PATCH /api/bookings/1/cancel` → nhận `200`, chạy `npm run show:bookings` thấy dòng `id = 1` vẫn còn và `cancelled_at` có thời điểm hủy.
2. Gọi `GET /api/bookings` và `GET /api/bookings?owner=Nam` → không còn `id = 1`.
3. Gọi `POST /api/bookings` với đúng khung giờ vừa hủy (`roomId: 1, date: '2026-12-14', startTime: '09:00', endTime: '10:00'`) → nhận `201` `{ "ok": true }`, chạy `npm run show:bookings` thấy cả dòng cũ có `cancelled_at` và dòng mới có `cancelled_at: null`.
