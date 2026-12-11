# Quy ước dự án (kiểm được)

Mỗi quy ước nêu rõ *phải là gì* và *kiểm bằng cách nào*, để agent và người nghiệm thu chứng minh được bằng dữ liệu, không nói chung chung.

## Hủy lịch — giữ lịch sử

- **Không xóa dòng dữ liệu khi hủy.** Hủy lịch chỉ ghi thời điểm hủy vào cột `cancelled_at`; dòng gốc vẫn còn.
  Kiểm: `npm run show:bookings` sau khi hủy — dòng vừa hủy **vẫn còn** và cột `cancelled_at` **có giá trị** (không NULL). Số dòng trong bảng không giảm.
- **API hủy là `PATCH /api/bookings/:id/cancel`.** Không dùng `DELETE` để hủy.
  Kiểm: `curl -X PATCH http://localhost:5191/api/bookings/1/cancel` trả 200; không còn route `DELETE /api/bookings/:id`.

## Hiển thị và đặt lại

- **Lịch đã hủy không hiện trong danh sách.** `GET /api/bookings` chỉ trả lịch có `cancelled_at IS NULL`.
  Kiểm: sau khi hủy lịch #1, mở màn "Lịch của tôi" (hoặc `curl http://localhost:5191/api/bookings`) không còn lịch #1.
- **Khung giờ của lịch đã hủy đặt lại được.** Kiểm trùng giờ chỉ xét lịch chưa hủy.
  Kiểm: hủy lịch #1 (Phòng Sen, 2026-12-14, 09:00–10:00) rồi `POST /api/bookings` đúng phòng/ngày/giờ đó phải trả `201`, không bị `409`.

## Chung

- Chỉ dùng mô-đun có sẵn của Node cho server (`node:http`, `node:sqlite`); không thêm gói npm cho phần server.
- Lỗi trả JSON `{error: "..."}` kèm mã HTTP đúng (400 dữ liệu sai, 404 không tìm thấy, 409 trùng giờ).
