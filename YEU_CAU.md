# Yêu cầu cho lệnh `undone`

```text
Mục tiêu: Thêm lệnh `undone <số>` vào app Todo để mở lại một việc đã đánh dấu xong, đưa về trạng thái chưa xong.

Bối cảnh: App Todo chạy bằng Node 22 trong terminal. Tệp chính là `todo.js` ở thư mục gốc, đang có ba lệnh `add`, `list`, `done`. Dữ liệu lưu trong `todos.json` cùng thư mục. Mỗi việc khi in có dạng `#<số> [ ] <tên>` hoặc `#<số> [x] <tên>`.

Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm. Không đổi tên hay đổi cách lưu của `todos.json`. Chỉ đổi đúng việc được chỉ định, các việc khác giữ nguyên. Ba lệnh cũ `add`, `list`, `done` chạy và in y như trước.

Tiêu chí hoàn thành:
- Đã thêm và xong việc #1 "Đặt phòng họp": `node todo.js undone 1` in `Đã mở lại #1: Đặt phòng họp` và thoát mã 0.
- Có việc #1 và #2 đều đã xong: sau `node todo.js undone 2`, `node todo.js list` in `#1 [x] ...` và `#2 [ ] ...` (chỉ việc #2 trở lại `[ ]`, việc #1 giữ nguyên).
- Thiếu số hoặc số không hợp lệ: `node todo.js undone` và `node todo.js undone abc` mỗi lệnh in một dòng nêu lý do, thoát mã 1 và giữ nguyên `todos.json`.
- Số không có trong danh sách: `node todo.js undone 99` in một dòng nêu lý do, thoát mã 1 và giữ nguyên `todos.json`.
- Việc chưa xong: với việc #2 đang ở trạng thái `[ ]`, `node todo.js undone 2` in một dòng nêu lý do, thoát mã 1 và giữ nguyên `todos.json`.
- Ba lệnh cũ: `node todo.js add "Đặt phòng họp"`, `node todo.js done 1`, `node todo.js list` chạy và in đúng như trước.
```
