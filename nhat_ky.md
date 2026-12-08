# Nhật ký giao việc: màn hình việc theo trạng thái

Mỗi lượt gửi yêu cầu cho agent (phần A, B, C) ghi một dòng; cột Lượt đánh số 1, 2, 3... theo thứ tự gửi. Phần D tự làm: ghi một dòng, cột Lượt ghi `-`, cột Chế độ ghi `Không dùng agent`.

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | A | `d981c3f` | Hỏi trước (Manual) | `src/filters.js` | tests 14, pass 7, fail 7 | Giữ | Diff chỉ thêm thân hàm `filterByStatus` ở `src/filters.js`; 3 test phần A qua; thử `' Done '` ra T3, `done: 'false'` là đang làm |
| 2 | B | `ffd4d1f` | Hỏi trước (Manual) | `src/report.js` | tests 14, pass 9, fail 5 | Giữ | Diff chỉ thêm thân hàm `countOverdueByAssignee` ở `src/report.js`; 2 test phần B qua; thử `00:30` 08/12 ra `{ Nam: 2, Linh: 1, 'Chưa giao': 1 }` và ném lỗi `Thời điểm không hợp lệ` khi `now` không hợp lệ |
| 3 | C | `eb9c079` | Hỏi trước (Manual) | `src/tasks.js` | tests 14, pass 12, fail 2 | Giữ | Diff chỉ thêm thân hàm `renameTask` ở `src/tasks.js`; 3 test phần C qua; thử `'   '` và 61 ký tự ném đúng thông báo lỗi, danh sách gốc giữ nguyên |
| - | D | `e53acde` | Không dùng agent | `src/tabs.js` | tests 14, pass 14, fail 0 | Giữ | Tự viết hàm `renderTabs` trong `src/tabs.js`; cả 14 test đều qua; thử `'ACTIVE'` ra `Tất cả (6) · [Đang làm (5)] · Đã xong (1)` |

## Yêu cầu đã gửi

Chép nguyên văn từng yêu cầu đã gửi cho agent, mỗi lượt một mục `### Lượt n`.

### Lượt 1
Chỉ sửa `src/filters.js` để cài đặt `filterByStatus(tasks, status)`: trả mảng mới giữ nguyên thứ tự theo `status` (`'all'`, `'active'`, `'done'`), chuẩn hóa bỏ khoảng trắng hai đầu và không phân biệt hoa thường; giá trị khác (kể cả không truyền, `null`, số) thì trả mọi việc. Việc đã xong chỉ khi `done === true`, các giá trị khác (`false`, `'false'`, `1`, thiếu trường) đều là chưa xong; không sửa mảng gốc.

### Lượt 2
Chỉ sửa `src/report.js` để cài đặt `countOverdueByAssignee(tasks, now)`: đếm số việc quá hạn theo người phụ trách tại thời điểm `now` (dùng giờ máy của `now`, không dùng UTC), chỉ giữ người có ít nhất 1 việc quá hạn, không ai thì trả `{}`. Việc quá hạn khi `done !== true` và `due` (`YYYY-MM-DD`) nhỏ hơn ngày của `now`; bỏ qua `due` trống; tên người bỏ khoảng trắng hai đầu, trống/không có thì ghi `'Chưa giao'`. Nếu `now` không phải `Date` hợp lệ thì ném `Error('Thời điểm không hợp lệ')`.

### Lượt 3
Chỉ sửa `src/tasks.js` để cài đặt `renameTask(list, id, newTitle)`: trả mảng mới với việc có mã `id` mang tiêu đề mới đã bỏ khoảng trắng hai đầu, giữ nguyên danh sách gốc và các trường khác. Ném `Error('Tiêu đề phải là chuỗi khác rỗng')` nếu `newTitle` không phải chuỗi hoặc rỗng sau khi trim; `Error('Tiêu đề tối đa 60 ký tự')` nếu dài hơn 60 ký tự sau trim; `Error('Không có việc ' + id)` nếu không tìm thấy mã `id`.
