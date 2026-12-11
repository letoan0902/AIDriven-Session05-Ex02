# Nhật ký giao việc — Ex02

Họ tên: Lê Toàn · Lớp: AIDD · Ngày: 2026-12-11

> Ghi chú: bài thiết kế để giao cho agent trong Antigravity qua hai hội thoại. Môi trường này không chạy được GUI Antigravity, nên tôi tự sửa theo đúng quy trình (viết lại quy ước kiểm được → sửa chức năng → kiểm ba nguồn) và ghi lại trung thực các lệnh, kết quả thật.

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | "Viết lại AGENTS.md: mỗi quy ước phải nói rõ *phải là gì* và *kiểm bằng lệnh/kết quả nào*. Quy tắc hủy lịch: không xóa dòng, ghi `cancelled_at`; API là `PATCH /api/bookings/:id/cancel`; lịch đã hủy không hiện và khung giờ đặt lại được." | AGENTS.md mới, mỗi dòng kèm cách kiểm (`show:bookings`, `curl`, POST lại khung giờ). | Đọc lại AGENTS.md: mỗi quy tắc đều có một lệnh kiểm cụ thể. |
| 2 | (hội thoại mới, KHÔNG nhắc lại quy tắc) "Sửa chức năng hủy lịch cho đúng quy ước trong AGENTS.md." | Đổi `DELETE` thành `PATCH /:id/cancel` ghi `cancelled_at`; `GET /api/bookings` và kiểm trùng giờ lọc `cancelled_at IS NULL`; thêm cột `cancelled_at`; frontend gọi PATCH. | Ba nguồn: `npm run show:bookings` (dòng #1 còn, có cancelled_at); thao tác web (ảnh 01→02, lịch hủy biến khỏi danh sách); POST lại khung giờ đã hủy → 201 (dòng #4). |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: quy ước cũ "dữ liệu phải an toàn" quá chung, không chặn được việc hủy = `DELETE` xóa cứng. Đây là gốc rễ của phàn nàn "ai đặt rồi hủy không tra lại được".
- Phát hiện bằng cách nào: `npm run show:bookings` sau khi hủy — ở bản cũ dòng biến mất hẳn; không có cột `cancelled_at` để tra.
- Đã xử lý và kiểm lại ra sao: viết lại AGENTS.md thành quy ước kiểm được, rồi sửa chức năng hủy sang xóa mềm. Kiểm lại đủ ba quy tắc: (1) `show:bookings` thấy dòng #1 còn với `cancelled_at` có giá trị; (2) API là `PATCH .../cancel`; (3) màn "Lịch của tôi" không còn lịch đã hủy và `POST` lại đúng khung giờ đó trả 201 (sinh dòng #4). Chi tiết lệnh và kết quả ở `evidence/ket-qua.md`.
