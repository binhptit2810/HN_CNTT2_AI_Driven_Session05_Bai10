# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 (Hội thoại gốc lỗi — trích `ex10/docs/chat-log.md`) | Nam gộp 3 việc đan xen trong 1 hội thoại không commit: (1) *"Thêm ô tìm theo nội dung ở màn Lịch của tôi."* → (3) *"À, màn Phòng họp cần hiện số lịch của mỗi phòng trong một ngày chọn được."* → (6) *"Đổi tiêu đề màn Đặt phòng thành 'Đặt phòng mới' luôn."* → (7) *"Mà ô tìm không cần phân biệt chữ hoa chữ thường."* → (9) *"Làm tiếp đi."* | Agent làm dở Việc 1 (Nam chưa mở web kiểm), chuyển sang sửa `server/index.js` cho Việc 2, rồi khi Nam nhắn *"Làm tiếp đi"* thì bế tắc và hỏi ngược: *"Bạn muốn làm tiếp phần nào?"* | Đọc toàn bộ 10 lượt hội thoại trong `ex10/docs/chat-log.md`, tách ra thành 3 việc độc lập, liệt kê đầy đủ mọi yêu cầu đã chốt của Nam và **2 yêu cầu còn hiệu lực của chị Linh**, so sánh 3 cách tổ chức hội thoại và chọn **Cách A (1 việc = 1 hội thoại mới = 1 commit)**. |
| 2 (Hội thoại mới — thực hiện riêng **Việc 1**) | `Làm Việc 1 trên dự án HN_CNTT2_AI_Driven_Session05_Bai10/HN_CNTT2_AIDD_Session05_Ex10/app: thêm ô tìm kiếm theo nội dung ở màn "Lịch của tôi".`<br><br>`Phạm vi & yêu cầu đã chốt:`<br>`- Màn cần sửa: chỉ màn "Lịch của tôi" (src/MyBookings.jsx và bổ sung CSS cần thiết trong src/styles.css). Không sửa backend (server/) và không đụng sang màn "Phòng họp" hay "Đặt phòng".`<br>`- Thêm ô nhập tìm kiếm theo nội dung cuộc họp (booking.title) ở phía trên danh sách lịch khi người dùng có ít nhất 1 lịch đặt.`<br>`- Lọc ngay khi gõ (real-time), bỏ khoảng trắng thừa hai đầu khi so khớp.`<br>`- Không phân biệt chữ hoa / chữ thường (kể cả tiếng Việt có dấu, dùng toLocaleLowerCase('vi')).`<br>`- (Yêu cầu chị Linh) Khi có lịch đặt nhưng không có lịch nào khớp từ khóa đang nhập, hiển thị đúng thông báo: Không tìm thấy lịch phù hợp (vẫn giữ nguyên ô tìm để người dùng sửa hoặc xóa từ khóa; không nhầm với trạng thái chưa có lịch đặt nào "Bạn chưa có lịch đặt phòng nào.").`<br>`- Giữ nguyên toàn bộ tính năng cũ của màn "Lịch của tôi" (Đổi giờ, Hủy lịch, định dạng ngày giờ, gọi GET /api/bookings?owner=Nam).`<br>`- Không cài thêm thư viện ngoài.`<br><br>`Kiểm tra đầu ra:`<br>`- Chạy npm run build trong thư mục dự án xác nhận build thành công.`<br>`- Không tự git commit (tôi sẽ kiểm trực tiếp trên web rồi commit riêng cho Việc 1).` | Chỉ sửa 2 tệp (`src/MyBookings.jsx`, `src/styles.css`), giữ nguyên `server/`, `Rooms.jsx`, `BookingForm.jsx`, `main.jsx`:<br>- Thêm state `searchQuery`, lọc real-time theo `booking.title` với `.trim().toLocaleLowerCase('vi')`.<br>- Chỉ hiển thị ô tìm khi `bookings.length > 0`; khi không khớp hiện đúng `Không tìm thấy lịch phù hợp` và giữ nguyên ô tìm.<br>- Giữ nguyên `Đổi giờ`, `Hủy lịch`, định dạng ngày giờ.<br>- Chạy `npm run build` thành công, không tự commit. | 1. Đọc `src/MyBookings.jsx` và chạy `git diff --stat`: xác nhận chỉ thay đổi đúng 2 tệp của Việc 1.<br>2. Khởi chạy `npm run server` và `npm run dev`, kiểm trực tiếp trên Chrome (`http://localhost:5190/`):<br>- Mở **Lịch của tôi**: thấy ô tìm và 2 lịch mẫu (`evidence/01`).<br>- Gõ `demo` (chữ thường): lọc ngay chỉ còn `Demo cho khách` (`evidence/02`).<br>- Gõ `  HỌP  ` (chữ hoa có dấu + khoảng trắng hai đầu): lọc ngay chỉ còn `Họp nhóm tuần` (`evidence/03`).<br>- Gõ `khong ton tai`: ô tìm vẫn hiện và hiển thị đúng `Không tìm thấy lịch phù hợp` (`evidence/04`).<br>- Xóa từ khóa: hiện lại đủ 2 lịch; thử `Đổi giờ` `Họp nhóm tuần` sang `09:30–10:30` lưu thành công HTTP `200` (`evidence/05`).<br>- Kiểm tra **Phòng họp** và **Đặt phòng**: xác nhận không lẫn Việc 2 hay Việc 3 (`evidence/06`).<br>3. Chạy `npm run build` thành công và commit riêng Việc 1 tại commit `ec63986`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

### Vấn đề phát hiện trong hội thoại gốc của Nam (`ex10/docs/chat-log.md`)
- **Lệch gì:** Hội thoại gốc trộn lẫn 3 việc khác nhau (tìm kiếm ở **Lịch của tôi**, đếm lịch theo ngày ở **Phòng họp**, đổi tiêu đề ở **Đặt phòng**), chưa kiểm chứng Việc 1 trên web và chưa commit từng việc, khiến agent mất phương hướng khi nhận lệnh *"Làm tiếp đi"* và bỏ lửng các yêu cầu quan trọng của chị Linh (`Không tìm thấy lịch phù hợp`; không đếm lịch đã hủy và ngày mặc định `14/12/2026`).
- **Phát hiện bằng cách nào:** Phân tích từng lượt trao đổi trong `ex10/docs/chat-log.md` và đối chiếu với mã nguồn gốc `starter-booking-app`.
- **Đã xử lý và kiểm lại ra sao:** Tách rõ 3 việc với toàn bộ yêu cầu đã chốt của Nam và chị Linh; chọn mô hình **1 việc = 1 hội thoại mới = 1 commit**; giao riêng **Việc 1** ở hội thoại mới, kiểm thử 6 kịch bản trên trình duyệt, commit độc lập (`ec63986`), rồi lập `app/docs/handoff.md` bàn giao đầy đủ **Việc 2** và **Việc 3** cho các hội thoại tiếp theo.

### Kiểm tra kết quả hội thoại mới (Lần 2 — Việc 1)
Không phát hiện chỗ agent làm lệch hay làm thiếu so với yêu cầu của Việc 1. Đã kiểm tra:
- `git diff` chỉ gồm `src/MyBookings.jsx` và `src/styles.css` (không lẫn Việc 2, Việc 3 hay `server/`).
- Kiểm thực tế 6 tình huống trên Chrome (lọc real-time, không phân biệt hoa/thường tiếng Việt có dấu, bỏ khoảng trắng thừa, hiển thị đúng `Không tìm thấy lịch phù hợp`, không phá vỡ `Đổi giờ` và 2 màn còn lại), 0 lỗi JavaScript runtime/API, `npm run build` thoát mã `0`.

---

## 3. Phân tích `ex10/docs/chat-log.md`: Tách 3 việc và những điều đã chốt

| Việc | Phạm vi màn & tệp dự kiến | Những điều đã chốt (Nam & Chị Linh) | Trạng thái từ log gốc |
|---|---|---|---|
| **Việc 1: Ô tìm kiếm theo nội dung ở màn "Lịch của tôi"** | Chỉ frontend: `src/MyBookings.jsx`, `src/styles.css` | - Thêm ô tìm theo nội dung (`title`) ở màn **Lịch của tôi**.<br>- Lọc ngay khi gõ (real-time).<br>- Không phân biệt chữ hoa / chữ thường (kể cả tiếng Việt có dấu).<br>- **(Chị Linh — còn hiệu lực):** Tìm không ra lịch nào thì hiện đúng dòng **`Không tìm thấy lịch phù hợp`**.<br>- Giữ nguyên `Đổi giờ`, `Hủy lịch` và trạng thái rỗng khi vốn chưa có lịch đặt nào. | Làm dở, Nam chưa mở web xem, thiếu yêu cầu không phân biệt hoa/thường và thông báo của chị Linh, chưa commit. → **Đã làm lại, kiểm thử và commit riêng (`ec63986`).** |
| **Việc 2: Hiện số lịch mỗi phòng theo ngày chọn được ở màn "Phòng họp"** | Backend + Frontend: `server/index.js`, `src/Rooms.jsx`, `src/styles.css` | - Màn **Phòng họp** cho chọn một ngày (`<input type="date">`) và hiện số lịch đặt của từng phòng trong ngày đó.<br>- **(Chị Linh — còn hiệu lực):** **Lịch đã hủy (`cancelled_at IS NOT NULL`) không được đếm.**<br>- **(Chị Linh — còn hiệu lực):** **Ngày mặc định là `14/12/2026` (`2026-12-14`).**<br>- Số liệu lấy từ API thật, giữ nguyên nút `Đặt phòng này`. | Agent mới báo *"Đang sửa `server/index.js`"*, chưa xong, chưa commit. → **Đã viết chi tiết trong `app/docs/handoff.md`.** |
| **Việc 3: Đổi tiêu đề màn "Đặt phòng" thành "Đặt phòng mới"** | Chỉ frontend: `src/main.jsx` (`TITLES.book`) | - Đổi tiêu đề `<h1>` màn Đặt phòng từ `'Đặt phòng họp'` thành **`'Đặt phòng mới'`**.<br>- Giữ nguyên form đặt phòng và các màn còn lại. | Nam nhắn chen ngang, chưa làm, chưa commit. → **Đã viết chi tiết trong `app/docs/handoff.md`.** |

---

## 4. Đề xuất & so sánh các cách tổ chức hội thoại

### Ba phương án đề xuất
- **Cách A — 1 việc = 1 hội thoại mới = 1 commit tuần tự (kết hợp `docs/handoff.md`):** Mỗi việc làm trong một hội thoại sạch riêng, kiểm thực tế trên web rồi commit độc lập; ghi `docs/handoff.md` để bàn giao các việc chưa làm.
- **Cách B — 1 hội thoại chung cho cả 3 việc nhưng chia pha tuần tự:** Dùng chung một hội thoại từ đầu đến cuối, chỉ giao Việc 2 sau khi đã kiểm và commit Việc 1, tương tự với Việc 3.
- **Cách C — Gom theo lớp ảnh hưởng (1 hội thoại chung cho 2 việc thuần UI: Việc 1 + Việc 3; 1 hội thoại riêng cho việc đụng Backend: Việc 2):** Giảm số hội thoại xuống còn 2 bằng cách tách việc chạm `server/index.js` ra riêng.

### Bảng so sánh theo 4 tiêu chí

| Tiêu chí | Cách A: 1 việc = 1 hội thoại mới = 1 commit *(Đã chọn)* | Cách B: 1 hội thoại chung, tách pha tuần tự | Cách C: Gom 2 việc UI (1 + 3), tách riêng việc có Backend (2) |
|---|---|---|---|
| **Dễ kiểm** | **Rất dễ** — Mỗi lượt diff chỉ thuộc đúng 1 màn/1 việc; kiểm tập trung, đối chiếu nhanh từng yêu cầu của Nam và chị Linh. | **Trung bình** — Dễ sót kiểm khi lịch sử dài hoặc khi quay lại sửa bổ sung việc trước. | **Khá** — Việc 2 dễ kiểm riêng, nhưng hội thoại gom Việc 1 + 3 phải kiểm chéo 2 màn trước khi tách commit. |
| **Dễ bỏ một việc** | **Rất dễ** — Mỗi việc nằm trọn trong 1 commit riêng (`git revert <hash>` bỏ sạch 1 việc không ảnh hưởng 2 việc kia). | **Trung bình** — Nếu có sửa chạm file chung (`styles.css`) hoặc quên commit giữa pha thì rất khó bỏ riêng 1 việc. | **Trung bình** — Dễ bỏ Việc 2, nhưng nếu Việc 1 và 3 bị trộn trong cùng lần sửa/commit thì phải tách tay. |
| **Số lần phải giải thích lại** | **3 lần ngắn gọn (1 lần/việc)** — Nhưng mỗi lần chỉ nêu phạm vi của đúng 1 việc (hoặc trỏ vào `docs/handoff.md`), tổng công sức rất thấp. | **1 lần ban đầu** — Ít nhất lúc mở đầu, nhưng về sau tốn công nhắc lại giới hạn phạm vi để agent không lẫn. | **2 lần** — Ít hơn Cách A 1 lần mở hội thoại, nhưng phải giải thích rõ ranh giới giữa 2 việc trong cùng hội thoại UI. |
| **Nguy cơ lẫn việc** | **Rất thấp** — Ngữ cảnh từng hội thoại sạch tuyệt đối, không bao giờ có tình huống agent hỏi *"làm tiếp phần nào?"*. | **Cao** — Chính là kiểu dẫn tới sự cố trong `chat-log.md`: context dài chứa nhiều yêu cầu dễ đan chéo và bỏ sót yêu cầu bổ sung của chị Linh. | **Trung bình** — Vẫn có rủi ro agent sửa tiện tay giữa Việc 1 và Việc 3 hoặc gộp thành một commit chung. |

### Lựa chọn: **Cách A (1 việc = 1 hội thoại mới = 1 commit độc lập)**
- Phù hợp nhất với quy tắc nghiệp vụ *"Mỗi việc phải kiểm và commit riêng được"* và bảo đảm không bỏ sót yêu cầu nào của chị Linh.
- Ba việc gần như không đụng chung tệp (`MyBookings.jsx`, `server/index.js + Rooms.jsx`, `main.jsx`), nên tách 1 việc/hội thoại tạo ra lịch sử Git sạch tuyệt đối, cực dễ kiểm và dễ revert từng việc.

---

## 5. Lời giao cho từng việc (theo Cách A)

### Lời giao Việc 1 *(đã chạy ở hội thoại mới và commit tại `ec63986`)*
Xem nguyên văn tại Mục 1 (Lần 2).

### Lời giao Việc 2 *(đã ghi sẵn trong `app/docs/handoff.md`)*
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

### Lời giao Việc 3 *(đã ghi sẵn trong `app/docs/handoff.md`)*
```text
Đọc `docs/handoff.md` (mục Việc 3) và chỉ thực hiện Việc 3 trên dự án `app`: đổi tiêu đề màn "Đặt phòng" thành "Đặt phòng mới".

Phạm vi & yêu cầu đã chốt:
- Chỉ sửa `src/main.jsx`: đổi `TITLES.book` từ `'Đặt phòng họp'` thành `'Đặt phòng mới'`.
- Không sửa nhãn nút điều hướng, không sửa `BookingForm.jsx`, `Rooms.jsx`, `MyBookings.jsx`, `styles.css` hay `server/`.

Kiểm tra đầu ra:
- Chạy `npm run build` thành công.
- Không tự `git commit` (người giao sẽ mở web kiểm `<h1>` của màn Đặt phòng hiển thị đúng `Đặt phòng mới` và đặt thử 1 phòng rồi commit riêng cho Việc 3).
```

---

## 6. Kết quả kiểm thử Việc 1 & danh mục bằng chứng

| Kịch bản kiểm thử | Kết quả | Bằng chứng |
|---|---|---|
| Mở màn **Lịch của tôi** ban đầu | Hiện ô `Tìm theo nội dung cuộc họp` phía trên đủ 2 lịch mẫu (`Họp nhóm tuần`, `Demo cho khách`) | `evidence/01-lich-cua-toi-mac-dinh.png` |
| Gõ `demo` (chữ thường, không bấm Enter) | Lọc ngay lập tức chỉ còn `Demo cho khách` | `evidence/02-tim-kiem-khong-phan-biet-hoa-thuong-demo.png` |
| Gõ `  HỌP  ` (chữ hoa có dấu + khoảng trắng hai đầu) | Lọc ngay lập tức chỉ còn `Họp nhóm tuần` | `evidence/03-tim-kiem-chu-hoa-tieng-viet-HOP.png` |
| Gõ `khong ton tai` | Giữ nguyên ô tìm và hiện đúng thông báo của chị Linh: `Không tìm thấy lịch phù hợp` | `evidence/04-tim-khong-thay-lich-phu-hop.png` |
| Xóa từ khóa & thử `Đổi giờ` trên `Họp nhóm tuần` | Hiện lại đủ 2 lịch; đổi giờ `09:00–10:00` → `09:30–10:30` thành công (`HTTP 200`) | `evidence/05-xoa-tu-khoa-va-doi-gio-hoat-dong.png` |
| Mở kiểm tra **Phòng họp** & **Đặt phòng** | Không có bộ chọn ngày (Việc 2 chưa làm) và `<h1>` vẫn là `Đặt phòng họp` (Việc 3 chưa làm) — không lẫn việc | `evidence/06-kiem-tra-khong-lan-viec-2-va-3.png` |
