# AI Log - Ex08

## Bối cảnh
- Đọc `docs/incident.md`: Phòng Sen thứ Hai 29/03/2027 có hai nhóm cùng đến lúc 09:00. Minh đặt lịch lặp ngày 29/03 trước; sau đó Hà đặt lịch lặp hằng tuần từ 22/03 và web không hỏi gì.
- `npm test` xanh (27/27). `node scripts/find-overlaps.js` ban đầu trả `0 overlapping pair(s)`.

## Bước 1 - Tái hiện trên API (mô phỏng đúng thao tác web)
Dùng DB tạm (`%TEMP%\repro-overlap.db`), chạy server thật và gọi API theo đúng thứ tự trong lời kể:

1. POST `/api/bookings` (Minh, lặp tuần, roomId=1 Phòng Sen, 2027-03-29 09:00-10:00, weeks=4)
   - Kết quả: **201**, tạo 4 ngày: 2027-03-29, 2027-04-05, 2027-04-12, 2027-04-19.
2. POST `/api/bookings` (Hà, lặp tuần, roomId=1, 2027-03-22 09:00-10:00, weeks=4)
   - Kết quả: **201**, tạo 4 ngày: 2027-03-22, 2027-03-29, 2027-04-05, 2027-04-12 (**không hỏi, không báo trùng**).

Dữ liệu thực tế trong DB cho thấy các cặp trùng (cùng phòng Sen, cùng giờ 09:00-10:00, booked):
- 2027-03-29: Minh (id 4) + Hà (id 9)
- 2027-04-05: Minh (id 5) + Hà (id 10)
- 2027-04-12: Minh (id 6) + Hà (id 11)

## Bước 2 - Xác nhận bằng script rà dữ liệu
Chạy `node scripts/find-overlaps.js` với DB tái hiện (`DB_PATH=%TEMP%\repro-overlap.db`):
- Kết quả: **3 overlapping pair(s)** (đúng 3 ngày trùng ở trên).

## Bước 3 - Đổi thứ tự để thu hẹp chỗ nghi
Thử đảo thứ tự (đặt lịch lặp trước, lịch lẻ sau) trên DB tạm mới:
- A) Minh đặt lặp tuần từ 2027-03-29, 4 tuần, room Sen 09:00-10:00 -> 201 tạo 4 buổi.
- B) Hà đặt lịch lẻ 2027-03-29 09:00-10:00 -> **409** `Phòng đã có người đặt trong giờ này` (bị chặn đúng).

Kết luận thu hẹp: nhánh kiểm tra trùng cho **đặt đơn lẻ** hoạt động đúng; lỗi nằm ở nhánh **đặt lặp tuần** (`repeatWeekly`) khi kiểm tra xung đột.

## Bước 4 - Nguyên nhân gốc
Trong `server/index.js`, nhánh lặp tuần kiểm tra xung đột bằng:
```js
if (clashStmt.get(roomId, date, endTime, startTime)) { ... }
```
Biến `date` là ngày bắt đầu cố định, trong khi vòng lặp đang duyệt `candidateDate`. Vì vậy mọi tuần đều được kiểm tra chống lại **ngày bắt đầu** thay vì ngày thực tế của tuần đó.
- Trường hợp incident: ngày bắt đầu của Hà (2027-03-22) trống => cả 4 tuần bị coi là trống => tạo hết, dù 3 tuần sau trùng lịch Minh.
- Trường hợp đảo chiều (lặp trước, lẻ sau): nhánh đơn lẻ kiểm tra đúng ngày nên vẫn chặn được.

## Bước 5 - Test trượt (trước khi sửa)
Thêm test API `reports partial conflicts when a weekly series overlaps some existing booked weeks (incident repro)` trong `tests/booking.api.test.js`:
- Minh đặt lặp từ 2027-03-29 (4 tuần) -> 201.
- Hà đặt lặp từ 2027-03-22 (4 tuần, cùng phòng/giờ) -> **kỳ vọng** 409 `partialConflict` với `conflictDates` = 3 ngày trùng và `availableDates` = [2027-03-22]; không được tạo bản ghi cho Hà.
- Chạy test: **FAIL** (nhận 201, kỳ vọng 409) — xác nhận tái hiện đúng bug.

## Bước 6 - Sửa (tối thiểu, đúng nguyên nhân)
Đổi kiểm tra trùng trong nhánh lặp tuần từ ngày bắt đầu cố định sang ngày ứng viên từng tuần:

- Trước: `clashStmt.get(roomId, date, endTime, startTime)`  (`date` = ngày bắt đầu)
- Sau:   `clashStmt.get(roomId, candidateDate, endTime, startTime)`

File: `server/index.js` (vòng lặp kiểm tra `candidateDates`).

## Bước 7 - Kết quả sau sửa
- Test mới (tái hiện incident) chuyển từ FAIL -> PASS.
- Toàn bộ test: `npm test` -> **28/28 pass** (thêm 1 test tái hiện).
- Tái hiện lại đúng 2 bước incident trên DB tạm sau khi sửa:
  - B1 (Minh lặp từ 2027-03-29, 4 tuần): 201 tạo 4 buổi.
  - B2 (Hà lặp từ 2027-03-22, 4 tuần, cùng phòng/giờ): **409 partialConflict**, conflictDates=`[2027-03-29, 2027-04-05, 2027-04-12]`, availableDates=`[2027-03-22]` (web sẽ hỏi trước khi đặt các tuần còn lại). Không tạo bản ghi nào cho Hà cho đến khi xác nhận.
- `node scripts/find-overlaps.js` (DB mặc định `server/data.db`): **0 overlapping pair(s)**.

## Bước 8 - Rà dữ liệu đã bị ảnh hưởng & lưu ý cho lễ tân
- Bản sửa **ngăn chặn tạo mới** các cặp trùng (đặc biệt nhánh lặp tuần). Bản sửa **không tự xóa/sửa** các lịch đã bị trùng sẵn trong dữ liệu (đúng quy tắc "Không tự xóa lịch của người dùng").
- Vì vậy các cặp trùng đã tồn tại (nếu có) vẫn còn trong DB cho đến khi được xử lý thủ công.
- Cách rà: chạy `node scripts/find-overlaps.js` (trỏ `DB_PATH` tới DB thật nếu không dùng `server/data.db`). Script chỉ đọc, không đổi dữ liệu.
- Ghi chú cho lễ tân (trao đổi khi phát hiện cặp trùng):
  1. "Hệ thống vừa được vá lỗi kiểm tra trùng lịch lặp tuần. Các lịch đã đặt trước đó không bị hệ thống tự xóa/đổi."
  2. "Khi chạy kiểm tra, nếu thấy cặp trùng (cùng phòng, cùng ngày, giờ chồng nhau), vui lòng liên hệ hai nhóm để thống nhất đổi giờ hoặc đổi phòng cho **một** trong hai lịch."
  3. "Sau khi hai bên chốt, lễ tân tự hủy/đặt lại lịch theo thỏa thuận (không xóa âm thầm). Sau đó chạy lại `node scripts/find-overlaps.js` để xác nhận còn 0 cặp trùng."
  4. "Từ giờ, nếu đặt lịch lặp mà có tuần bị trùng, web sẽ hỏi trước và chỉ đặt các tuần còn trống khi bạn xác nhận."
