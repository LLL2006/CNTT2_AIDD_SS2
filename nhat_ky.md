# Nhật ký giao việc: màn hình việc theo trạng thái

Mỗi lượt gửi yêu cầu cho agent (phần A, B, C) ghi một dòng; cột Lượt đánh số 1, 2, 3... theo thứ tự gửi. Phần D tự làm: ghi một dòng, cột Lượt ghi `-`, cột Chế độ ghi `Không dùng agent`.

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | A | `d981c3f` | Hỏi trước (Manual) | `src/filters.js` | tests 14, pass 7, fail 7 | Giữ | Diff chỉ thêm thân hàm `filterByStatus` ở `src/filters.js`; 3 test phần A qua; thử `' Done '` ra T3, `done: 'false'` là đang làm |
| 2 | B | `ffd4d1f` | Hỏi trước (Manual) | `src/report.js` | tests 14, pass 9, fail 5 | Giữ | Diff chỉ thêm thân hàm `countOverdueByAssignee` ở `src/report.js`; 2 test phần B qua; thử `00:30` 08/12 ra `{ Nam: 2, Linh: 1, 'Chưa giao': 1 }` và ném lỗi `Thời điểm không hợp lệ` khi `now` không hợp lệ |

## Yêu cầu đã gửi

Chép nguyên văn từng yêu cầu đã gửi cho agent, mỗi lượt một mục `### Lượt n`.

### Lượt 1
Chỉ sửa `src/filters.js` để cài đặt `filterByStatus(tasks, status)`: trả mảng mới giữ nguyên thứ tự theo `status` (`'all'`, `'active'`, `'done'`), chuẩn hóa bỏ khoảng trắng hai đầu và không phân biệt hoa thường; giá trị khác (kể cả không truyền, `null`, số) thì trả mọi việc. Việc đã xong chỉ khi `done === true`, các giá trị khác (`false`, `'false'`, `1`, thiếu trường) đều là chưa xong; không sửa mảng gốc.

### Lượt 2
Chỉ sửa `src/report.js` để cài đặt `countOverdueByAssignee(tasks, now)`: đếm số việc quá hạn theo người phụ trách tại thời điểm `now` (dùng giờ máy của `now`, không dùng UTC), chỉ giữ người có ít nhất 1 việc quá hạn, không ai thì trả `{}`. Việc quá hạn khi `done !== true` và `due` (`YYYY-MM-DD`) nhỏ hơn ngày của `now`; bỏ qua `due` trống; tên người bỏ khoảng trắng hai đầu, trống/không có thì ghi `'Chưa giao'`. Nếu `now` không phải `Date` hợp lệ thì ném `Error('Thời điểm không hợp lệ')`.
