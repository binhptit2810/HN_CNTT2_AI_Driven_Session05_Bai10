# HN_CNTT2 — Session 05 — Bài 10: Gỡ một hội thoại làm ba việc

## Cấu trúc thư mục nộp bài

- `app/` — Ứng dụng dựng từ `starter-booking-app`:
  - Đã thực hiện và commit riêng **Việc 1** (thêm ô tìm kiếm theo nội dung không phân biệt hoa/thường và thông báo `Không tìm thấy lịch phù hợp` ở màn **Lịch của tôi**, commit `ec63986`).
  - `app/docs/chat-log.md` — Log hội thoại gốc của Nam.
  - `app/docs/handoff.md` — Tài liệu bàn giao đầy đủ cho **Việc 2** (hiện số lịch theo ngày mặc định `14/12/2026`, không đếm lịch đã hủy) và **Việc 3** (đổi tiêu đề màn Đặt phòng thành `Đặt phòng mới`).
- `ai-log.md` — Nhật ký giao việc theo mẫu (`templates/ai-log.md`), bảng tách 3 việc, bảng so sánh 3 cách tổ chức hội thoại theo đủ 4 tiêu chí, lời giao cho từng việc và kết quả kiểm thử Việc 1.
- `evidence/` — 6 ảnh chụp bằng chứng kiểm thử Việc 1 và xác nhận không lẫn Việc 2, Việc 3.

## Lịch sử commit sạch (độc lập từng việc)
1. `chore: initialize starter-booking-app baseline and chat-log for Ex10` — Khởi tạo nền sạch từ `starter-booking-app`.
2. `feat(my-bookings): add case-insensitive title search with empty message` — Commit độc lập cho **Việc 1** (chỉ `src/MyBookings.jsx` và `src/styles.css`, có thể `git revert` riêng).
3. `docs(ex10): add handoff.md for remaining tasks, ai-log and evidence` — Bổ sung `docs/handoff.md`, `ai-log.md`, `README.md` và ảnh `evidence/`.

## Cách chạy ứng dụng

Yêu cầu Node.js >= 22.13. Mở hai cửa sổ terminal trong thư mục `app/`:

```bash
cd app
npm install
npm run server
```

Ở cửa sổ terminal thứ hai:

```bash
cd app
npm run dev
```

Mở trình duyệt tại `http://localhost:5190`.

## Danh mục bằng chứng (`evidence/`)

1. `evidence/01-lich-cua-toi-mac-dinh.png` — Màn **Lịch của tôi** hiển thị ô tìm kiếm và 2 lịch ban đầu.
2. `evidence/02-tim-kiem-khong-phan-biet-hoa-thuong-demo.png` — Gõ `demo` lọc ngay còn `Demo cho khách`.
3. `evidence/03-tim-kiem-chu-hoa-tieng-viet-HOP.png` — Gõ `  HỌP  ` lọc ngay còn `Họp nhóm tuần` (không phân biệt hoa/thường tiếng Việt có dấu, bỏ khoảng trắng thừa).
4. `evidence/04-tim-khong-thay-lich-phu-hop.png` — Gõ `khong ton tai` hiện đúng thông báo `Không tìm thấy lịch phù hợp` của chị Linh.
5. `evidence/05-xoa-tu-khoa-va-doi-gio-hoat-dong.png` — Xóa từ khóa hiện lại đủ 2 lịch và thử `Đổi giờ` thành công (`09:30–10:30`).
6. `evidence/06-kiem-tra-khong-lan-viec-2-va-3.png` — Màn **Đặt phòng** vẫn giữ tiêu đề `Đặt phòng họp`, xác nhận không lẫn Việc 2 và Việc 3 vào Việc 1.
