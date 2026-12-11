# Bằng chứng — Ex02: hủy lịch không được làm mất dữ liệu

Môi trường: Node v26, app chạy ở http://localhost:5190 (web) + :5191 (API). Ảnh UI: `01_truoc_2_lich.jpg`, `02_sau_huy_con_1_lich.jpg`.

## Bảng kiểm (đọc AGENTS.md cũ — toàn câu chung chung, không kiểm được)

| STT | Điều cần kiểm | Đang thấy (bản cũ) | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Hủy lịch | Dòng biến mất khỏi bảng (DELETE xóa cứng) | Còn dòng, có `cancelled_at` | `show:bookings` (mục dưới) |
| 2 | API hủy | `DELETE /api/bookings/:id` | `PATCH /api/bookings/:id/cancel` | `server/index.js`; `curl -X PATCH .../1/cancel` → 200 |
| 3 | Lịch đã hủy | Không chắc có ẩn/đếm đúng không | Không hiện ở "Lịch của tôi"; khung giờ đó đặt lại được | Ảnh 02 (chỉ còn 1 lịch); POST lại khung giờ đã hủy → 201 (dòng #4) |

AGENTS.md cũ ghi "Dữ liệu phải an toàn, không làm mất thông tin quan trọng" — không nói hủy là xóa mềm hay xóa cứng, không có cách kiểm, nên agent đã làm DELETE xóa cứng mà vẫn "đúng quy ước". Đã viết lại AGENTS.md thành quy ước kiểm được (xem `AGENTS.md`).

## show:bookings — TRƯỚC khi sửa (schema cũ, không có cột cancelled_at)

```
id  room_id  owner  title             date         start  end     (không có cột cancelled_at)
1   1        Nam    Họp nhóm tuần     2026-12-14   09:00  10:00
2   3        Nam    Demo cho khách    2026-12-15   14:00  15:30
3   2        Hà     Phỏng vấn         2026-12-14   13:30  14:30
```
Bản cũ: bấm "Hủy lịch" gọi `DELETE` → dòng bị xóa hẳn khỏi bảng, kế toán không tra lại được.

## show:bookings — SAU khi sửa, sau khi hủy lịch #1 trên web

```
id  room_id  owner  title             date         start  end     cancelled_at
1   1        Nam    Họp nhóm tuần     2026-12-14   09:00  10:00   2026-12-11T02:46:21.681Z   <- vẫn còn, có cancelled_at
2   3        Nam    Demo cho khách    2026-12-15   14:00  15:30   null
3   2        Hà     Phỏng vấn         2026-12-14   13:30  14:30   null
```
→ Quy tắc 1 đạt: hủy KHÔNG xóa dòng, chỉ ghi `cancelled_at`. Ảnh 02: màn "Lịch của tôi" sau khi hủy chỉ còn "Demo cho khách" → quy tắc "lịch đã hủy không hiện" đạt.

## Đặt lại khung giờ vừa hủy (Phòng Sen, 2026-12-14, 09:00–10:00)

`POST /api/bookings` đúng khung giờ của lịch #1 (đã hủy) → `201 {ok:true}`, sinh dòng mới #4:

```
4   1        Nam    Họp nhóm tuần (đặt lại)   2026-12-14   09:00  10:00   null
```
→ Quy tắc 3 đạt: khung giờ của lịch đã hủy đặt lại được (kiểm trùng giờ chỉ xét `cancelled_at IS NULL`).
