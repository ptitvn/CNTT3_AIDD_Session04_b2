# Nhật ký Bài 3: giao yêu cầu `undone` cho agent

(Xem `../VI_DU_NHAT_KY.md` để biết mức chi tiết mong đợi.)

- Họ tên: Lê Trung Đông
- Lớp: CNTT3
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Fast
- Cài đặt hỏi trước đã bật: Có (xin duyệt từng lệnh terminal và thay đổi tệp, không bật Auto/Turbo)
- Ngày làm: 10/12/2026

## 1. Các lệnh đã chạy, kết quả đọc được

Ghi theo thứ tự thực hiện. Cột "Lệnh" chép nguyên lệnh trong dấu backtick, cột "Kết quả" chép dòng quan trọng nhất.

| Bước | Lệnh | Kết quả |
|---|---|---|
| Trước khi giao: bản lưu | `node todo.js add "Đặt phòng họp"` ; `node todo.js add "Gửi lịch demo"` ; `node todo.js done 1` ; `node todo.js list > ../ban_luu.txt` | `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo` |
| Sau khi agent xong: bộ kiểm tra | `node kiem_tra.js` | `8/8 tình huống đạt.` |
| Sau khi agent xong: chạy thật | `node todo.js undone 1` ; `node todo.js list` ; `node todo.js undone 2` | `Đã mở lại #1: Đặt phòng họp` ; `#1 [ ] Đặt phòng họp` ; lỗi `Việc #2 chưa xong.` (mã thoát 1) |
| Sau khi agent xong: bản sau | `node todo.js done 1` ; `node todo.js list > ../ban_sau.txt` | `Đã xong #1: Đặt phòng họp` |
| So sánh | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Không in gì (mã thoát 0, hai bản giống nhau) |
| Xem agent đã sửa gì | `git diff --stat` | `todo.js \| 21 ++++++++++++++++++---` (`1 file changed, 18 insertions(+), 3 deletions(-)`) |

## 2. Ba nguồn bằng chứng

| Nguồn | Em đã làm gì | Em thấy gì |
|---|---|---|
| Bộ kiểm tra (`kiem_tra.js`) | Chạy `node kiem_tra.js` trước khi giao và ngay sau khi agent báo xong | Trước khi giao đạt 5/8; ngay khi agent xong đạt 8/8 tình huống (lệnh cũ, `undone` thành công, cô lập việc khác, và đủ 4 trường hợp lỗi) |
| Diff (tệp nào bị đổi) | Chạy `git status --short`, `git diff --stat` và `git diff todo.js` | Chỉ có `M todo.js` (+18/-3 dòng): thêm `findTaskByArg`, thêm `undone`, cập nhật `commands` và chuỗi `Cách dùng`; không có tệp lạ hay dòng debug |
| Tự chạy app | Chạy `node todo.js undone 1`, `node todo.js list`, thử lỗi `node todo.js undone 2`, `node todo.js undone abc`, đưa về trạng thái cũ rồi so `../ban_luu.txt` và `../ban_sau.txt` | `undone 1` in `Đã mở lại #1: Đặt phòng họp` và đổi `#1` thành `[ ]`; `undone 2` in `Việc #2 chưa xong.` (exit 1); `undone abc` in `Số việc không hợp lệ: "abc".` (exit 1); `git diff --no-index` không in gì |

## 3. Quyết định

Mỗi chỗ đáng chú ý một dòng. Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Chỉ `todo.js` được sửa (`M todo.js`, +18/-3 dòng), không thêm tệp lạ hay dòng debug | Giữ | Đúng phạm vi ràng buộc trong `YEU_CAU.md` ("Chỉ sửa `todo.js`") |
| Tách hàm `findTaskByArg` dùng chung cho `done` và `undone`, giữ nguyên định dạng in của lệnh cũ | Giữ | Tránh lặp logic; tình huống 1 của `kiem_tra.js` và `git diff --no-index ../ban_luu.txt ../ban_sau.txt` xác nhận lệnh cũ chạy đúng như trước |
| Không thấy chỗ hỏng ở lệnh `undone` | Giữ | `node kiem_tra.js` đạt 8/8 và chạy tay `undone 1`, `undone 2`, `undone abc` đều đúng hợp đồng |

## 4. Số liệu

- Số lượt em gửi cho agent: 1
- Bộ kiểm tra ngay khi agent báo xong: 8/8
- Bộ kiểm tra sau khi em xử lý: 8/8
- Agent có sửa tệp nào ngoài `todo.js` không: Không
