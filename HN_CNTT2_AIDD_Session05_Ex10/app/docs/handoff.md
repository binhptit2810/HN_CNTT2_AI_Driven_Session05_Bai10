# Tài liệu bàn giao (`docs/handoff.md`) — 2 việc còn lại từ `docs/chat-log.md`

## 1. Trạng thái hiện tại của dự án

- **Cơ sở mã nguồn:** Dự án `app/` dựng từ `starter-booking-app` (Node HTTP + `node:sqlite` ở cổng `5191`, React + Vite ở cổng `5190`).
- **Chiến lược tổ chức hội thoại đang áp dụng:** **Cách A — 1 việc = 1 hội thoại mới = 1 commit độc lập** (kiểm trực tiếp trên web rồi mới commit riêng từng việc).
- **Việc đã hoàn thành và đã commit riêng (KHÔNG làm lại, KHÔNG đụng lại mã nguồn):**
  - **Việc 1 (`feat(my-bookings): add case-insensitive title search with empty message`, commit `ec63986`):** Đã thêm ô tìm kiếm theo nội dung cuộc họp trên màn **Lịch của tôi** (`src/MyBookings.jsx`, `src/styles.css`), lọc ngay khi gõ, không phân biệt hoa/thường tiếng Việt có dấu, hiển thị đúng `Không tìm thấy lịch phù hợp` khi không khớp từ khóa. Đã kiểm thử thực tế trên trình duyệt và xác nhận không ảnh hưởng `Đổi giờ`, `Hủy lịch`, màn `Phòng họp` hay `Đặt phòng`.
- **Các việc còn lại cần mở hội thoại mới riêng cho từng việc:** **Việc 2** và **Việc 3** (hai việc này độc lập nhau, có thể thực hiện theo bất kỳ thứ tự nào nhưng bắt buộc **mỗi việc 1 hội thoại mới, kiểm xong và commit riêng**).

---

## 2. Việc 2 (Chưa làm) — Hiện số lịch của mỗi phòng theo ngày chọn được ở màn "Phòng họp"

### 2.1. Yêu cầu đã chốt (bao gồm yêu cầu còn hiệu lực của chị Linh)
1. Trên màn **Phòng họp** (`src/Rooms.jsx`), bổ sung bộ chọn ngày (`<input type="date">`).
2. **(Yêu cầu chị Linh — còn hiệu lực):** Ngày mặc định khi mở màn là **`14/12/2026`** (`2026-12-14`).
3. Mỗi thẻ phòng hiển thị số lịch đặt của phòng đó trong ngày đang chọn (ví dụ `1 lịch trong ngày` / `0 lịch trong ngày`).
4. **(Yêu cầu chị Linh — còn hiệu lực):** **Lịch đã hủy (`cancelled_at IS NOT NULL`) không được đếm.**
5. Số lịch phải tính từ dữ liệu SQLite thật qua API, không hardcode.
6. Giữ nguyên nút `Đặt phòng này` trên mỗi thẻ phòng (bấm ở phòng nào thì chuyển sang màn đặt phòng với phòng đó được chọn sẵn).

### 2.2. Phạm vi tệp & hợp đồng API dự kiến
- **Được phép sửa:** `server/index.js`, `src/Rooms.jsx`, `src/styles.css`.
- **KHÔNG được sửa:** `server/db.js`, `src/MyBookings.jsx`, `src/BookingForm.jsx`, `src/main.jsx`, `package.json`.
- **Gợi ý hợp đồng API (`GET /api/rooms`):**
  - Hỗ trợ query `?date=YYYY-MM-DD` (nếu thiếu tham số `date`, vẫn trả đầy đủ `{ id, name, capacity }` tương thích ngược cho `BookingForm.jsx`, hoặc mặc định đếm theo ngày `2026-12-14` nếu muốn).
  - Khi có `date`, trả về từng phòng gồm `{ id, name, capacity, bookingCount }` với `bookingCount` tính bằng:
    ```sql
    SELECT r.id, r.name, r.capacity,
           COUNT(b.id) AS bookingCount
    FROM rooms r
    LEFT JOIN bookings b
      ON b.room_id = r.id
     AND b.date = ?
     AND b.cancelled_at IS NULL
    GROUP BY r.id
    ORDER BY r.id ASC
    ```
  - Validate định dạng `date` (`YYYY-MM-DD`); nếu không hợp lệ trả `400` bằng tiếng Việt.

### 2.3. Lời giao sẵn sàng dùng ở hội thoại mới cho Việc 2
```text
Đọc `docs/handoff.md` (mục Việc 2) và chỉ thực hiện Việc 2 trên dự án `app`: hiển thị số lịch đặt của mỗi phòng theo một ngày chọn được trên màn "Phòng họp".

Phạm vi & yêu cầu đã chốt:
- Chỉ sửa `server/index.js`, `src/Rooms.jsx`, `src/styles.css`. Không sửa `server/db.js`, `src/MyBookings.jsx`, `src/BookingForm.jsx`, `src/main.jsx`, không cài thêm thư viện ngoài.
- Backend (`GET /api/rooms`): hỗ trợ thêm `?date=YYYY-MM-DD` trả kèm `bookingCount` cho từng phòng (chỉ đếm các bản ghi `cancelled_at IS NULL`; vẫn giữ tương thích khi `BookingForm.jsx` gọi `/api/rooms` không tham số).
- Frontend (`src/Rooms.jsx`): thêm ô chọn ngày `<input type="date">` với ngày mặc định `2026-12-14` (`14/12/2026`). Khi đổi ngày, gọi lại `GET /api/rooms?date=<ngày>` và hiển thị số lịch tương ứng trên mỗi thẻ phòng.
- Giữ nguyên tên phòng, sức chứa từ API và nút `Đặt phòng này` chọn sẵn đúng phòng.

Kiểm tra đầu ra:
- Chạy `npm run build` thành công.
- Không tự `git commit` (người giao sẽ kiểm trực tiếp trên web rồi commit riêng cho Việc 2).
```

### 2.4. Danh mục tự kiểm trước khi commit Việc 2
- [ ] Mở màn **Phòng họp**: ô chọn ngày hiển thị mặc định `14/12/2026` (`2026-12-14`).
- [ ] Với dữ liệu seed ban đầu ở ngày `14/12/2026`: **Phòng Sen** = `1`, **Phòng Trúc** = `1`, **Phòng Mai** = `0`.
- [ ] Đổi ngày sang `15/12/2026`: **Phòng Sen** = `0`, **Phòng Trúc** = `0`, **Phòng Mai** = `1`.
- [ ] Sang **Lịch của tôi** hủy lịch `Họp nhóm tuần` (`14/12/2026`, Phòng Sen), quay lại **Phòng họp** chọn `14/12/2026`: **Phòng Sen** giảm về `0` (xác nhận lịch đã hủy không được đếm).
- [ ] Bấm `Đặt phòng này` ở từng phòng vẫn mở đúng form chọn sẵn phòng đó; **Lịch của tôi** (ô tìm kiếm của Việc 1) vẫn hoạt động bình thường.
- [ ] `git diff` chỉ có `server/index.js`, `src/Rooms.jsx`, `src/styles.css` → commit riêng với thông điệp gợi ý: `feat(rooms): show non-cancelled booking count by selected date`.

---

## 3. Việc 3 (Chưa làm) — Đổi tiêu đề màn "Đặt phòng" thành "Đặt phòng mới"

### 3.1. Yêu cầu đã chốt
1. Đổi tiêu đề `<h1>` của màn Đặt phòng từ `'Đặt phòng họp'` thành **`'Đặt phòng mới'`**.
2. Giữ nguyên hành vi form đặt phòng (`BookingForm.jsx`) và toàn bộ 2 màn còn lại.

### 3.2. Phạm vi tệp
- **Được phép sửa:** Chỉ `src/main.jsx` (cập nhật `TITLES.book: 'Đặt phòng mới'`).
- **KHÔNG được sửa:** `src/BookingForm.jsx`, `src/Rooms.jsx`, `src/MyBookings.jsx`, `src/styles.css`, `server/`.

### 3.3. Lời giao sẵn sàng dùng ở hội thoại mới cho Việc 3
```text
Đọc `docs/handoff.md` (mục Việc 3) và chỉ thực hiện Việc 3 trên dự án `app`: đổi tiêu đề màn "Đặt phòng" thành "Đặt phòng mới".

Phạm vi & yêu cầu đã chốt:
- Chỉ sửa `src/main.jsx`: đổi `TITLES.book` từ `'Đặt phòng họp'` thành `'Đặt phòng mới'`.
- Không sửa nhãn nút điều hướng, không sửa `BookingForm.jsx`, `Rooms.jsx`, `MyBookings.jsx`, `styles.css` hay `server/`.

Kiểm tra đầu ra:
- Chạy `npm run build` thành công.
- Không tự `git commit` (người giao sẽ mở web kiểm `<h1>` của màn Đặt phòng hiển thị đúng `Đặt phòng mới` và đặt thử 1 phòng rồi commit riêng cho Việc 3).
```

### 3.4. Danh mục tự kiểm trước khi commit Việc 3
- [ ] Bấm tab **Đặt phòng** (hoặc bấm `Đặt phòng này` từ màn **Phòng họp**): tiêu đề `<h1>` hiển thị đúng **`Đặt phòng mới`**.
- [ ] Tiêu đề hai màn còn lại vẫn đúng (`Phòng họp`, `Lịch của tôi`).
- [ ] Thử đặt một lịch mới trên form vẫn lưu thành công (`Đã đặt phòng`).
- [ ] `git diff` chỉ thay đổi đúng 1 dòng ở `src/main.jsx` → commit riêng với thông điệp gợi ý: `chore(booking): rename booking screen title to Dat phong moi`.
