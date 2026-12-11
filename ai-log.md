# Nhật ký giao việc — Session 05 Ex02

## 0. Bảng phân tích `AGENTS.md` ban đầu (dòng không kiểm được / còn thiếu)

| STT | Điều cần kiểm | Đang thấy | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Hủy lịch lưu vết dữ liệu (`AGENTS.md` cũ chỉ viết mơ hồ: *"Dữ liệu phải an toàn, không làm mất thông tin quan trọng"*) | Dòng `id = 1` bị xóa cứng (`DELETE FROM bookings`) và biến mất khỏi bảng; bảng `bookings` chưa có cột `cancelled_at` | Giữ nguyên dòng trong bảng `bookings`, chỉ ghi thời điểm hủy ISO-8601 vào cột `cancelled_at`; cấm `DELETE FROM bookings` | `npm run show:bookings` trước sửa: sau `DELETE /api/bookings/1` chỉ còn `id: 2, 3`, mất hẳn `id: 1` (`server/db.js:8-11`, `server/index.js:57`) |
| 2 | API hủy lịch (`AGENTS.md` cũ chỉ viết chung chung: *"API viết theo chuẩn REST, xử lý lỗi đầy đủ"*) | Server chỉ có `DELETE /api/bookings/:id`, gọi `PATCH /api/bookings/1/cancel` trả `404`; frontend `MyBookings.jsx` gọi `DELETE` | API hủy phải là `PATCH /api/bookings/:id/cancel` (không dùng `DELETE`), trả `200` khi hủy, `404` nếu không có, `409` nếu đã hủy | Trước sửa: `PATCH /api/bookings/1/cancel` → `404 {"error":"Không tìm thấy"}`; `src/MyBookings.jsx:48` gọi `method: 'DELETE'` |
| 3 | Lọc lịch đã hủy khỏi danh sách (`AGENTS.md` cũ không đề cập) | `GET /api/bookings` và `GET /api/bookings?owner=...` truy vấn toàn bộ bảng `bookings` không lọc `cancelled_at IS NULL` | Lịch đã hủy (`cancelled_at IS NOT NULL`) không hiện trong `GET /api/bookings` và `GET /api/bookings?owner=...` | `server/index.js:27-34` chưa có `WHERE b.cancelled_at IS NULL` |
| 4 | Đặt lại khung giờ của lịch đã hủy (`AGENTS.md` cũ không đề cập) | Truy vấn kiểm tra trùng giờ ở `POST /api/bookings` chỉ lọc `room_id`, `date`, `start_time`, `end_time`, không loại lịch đã hủy | Kiểm tra trùng giờ phải thêm `AND cancelled_at IS NULL` để khung giờ của lịch đã hủy đặt lại được ngay | `server/index.js:46-48` thiếu `AND cancelled_at IS NULL` |
| 5 | Quy ước giao diện & chất lượng mã (`AGENTS.md` cũ viết *"Giao diện đồng nhất, đẹp và dễ dùng"*, *"Code sạch, dễ bảo trì"*) | Tính từ cảm tính, không có tiêu chí hay lệnh kiểm chứng cụ thể | Quy định rõ hành vi kiểm được (nút `Chắc chắn hủy` gọi `PATCH /api/bookings/${id}/cancel`, danh sách bỏ dòng đã hủy, tiêu chí kiểm chứng bằng lệnh cụ thể) | `ex02/app/AGENTS.md` bản gốc (dòng 3–6) |

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `Cùng đọc AGENTS.md hiện tại và các lỗi mất dữ liệu khi hủy lịch; viết lại AGENTS.md thành quy ước kiểm chứng được đầy đủ cho 3 quy tắc: hủy mềm bằng cancelled_at, API PATCH /api/bookings/:id/cancel, lịch đã hủy không hiện trong danh sách và khung giờ đó đặt lại được.` | Đã viết lại `AGENTS.md` gồm 4 mục rõ ràng (schema `cancelled_at` + migration `ALTER TABLE`, API `PATCH /api/bookings/:id/cancel` + lọc `cancelled_at IS NULL`, UI `MyBookings.jsx`, tiêu chí tự kiểm 3 quy tắc). | Đọc lại toàn bộ `AGENTS.md`, đối chiếu từng dòng xem có còn từ mơ hồ và đã đủ 3 quy tắc nghiệp vụ chưa. |
| 2 | *(Mở hội thoại mới, không nhắc lại quy tắc)* `Sửa chức năng hủy lịch đặt phòng theo đúng quy ước trong AGENTS.md.` | Sửa 3 tệp: `server/db.js` (thêm cột `cancelled_at TEXT` và migration cho DB cũ), `server/index.js` (đổi sang `PATCH /api/bookings/:id/cancel`, lọc `cancelled_at IS NULL` ở `GET` và kiểm tra trùng giờ ở `POST`), `src/MyBookings.jsx` (đổi `fetch` sang `PATCH /api/bookings/${id}/cancel`). | Khởi động server, chạy đủ 7 kiểm tra API (xem mục bằng chứng) và chạy `npm run show:bookings`: `DELETE /api/bookings/1` trả `404`, `PATCH /api/bookings/1/cancel` trả `200`, hủy lại lần 2 trả `409`, `GET /api/bookings` và `?owner=Nam` không còn `id = 1`, `POST` đặt lại đúng khung giờ `2026-12-14 09:00–10:00` phòng 1 trả `201`, đặt trùng lịch mới trả `409`, `npm run show:bookings` hiện đủ cả `id = 1` (có `cancelled_at`) và `id = 4` (`cancelled_at: null`). |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- **Lệch gì:** Ở bản ban đầu (trước khi viết lại `AGENTS.md`), do quy ước viết quá chung chung (*"Dữ liệu phải an toàn"*, *"API viết theo chuẩn REST"*), agent đã tự chọn xóa cứng `DELETE FROM bookings` qua `DELETE /api/bookings/:id`, không tạo cột `cancelled_at`, nên kế toán không tra cứu lại được lịch đã hủy. Sau khi viết lại `AGENTS.md` rõ ràng và giao sửa ở lượt 2, không phát hiện chỗ lệch nào ở bản sửa.
- **Phát hiện bằng cách nào:** Gọi `PATCH /api/bookings/1/cancel` (nhận `404`), gọi `DELETE /api/bookings/1` (nhận `200`), rồi chạy `npm run show:bookings` thấy dòng `id = 1` biến mất hoàn toàn.
- **Đã xử lý và kiểm lại ra sao:** Viết lại `AGENTS.md` thành quy ước kiểm được (bỏ mọi câu mơ hồ), sửa `server/db.js`, `server/index.js`, `src/MyBookings.jsx`, xóa `server/data.db` để kiểm từ dữ liệu sạch và chạy lại đủ 3 quy tắc:
  1. `PATCH /api/bookings/1/cancel` → `200 {"ok":true,"cancelledAt":"2026-12-11T08:16:12.513Z"}`, `npm run show:bookings` vẫn còn dòng `id = 1` với `cancelled_at`.
  2. `GET /api/bookings` → `[3, 2]`, `GET /api/bookings?owner=Nam` → `[2]` (không còn `id = 1`).
  3. `POST /api/bookings` đặt lại phòng 1, `2026-12-14`, `09:00–10:00` → `201 {"ok":true}`; `npm run show:bookings` hiển thị cả dòng `id = 1` đã hủy và dòng `id = 4` mới đặt.
