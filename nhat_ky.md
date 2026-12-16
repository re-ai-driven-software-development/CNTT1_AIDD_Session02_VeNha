# Nhật ký giao việc: màn hình việc theo trạng thái

Mỗi lượt gửi yêu cầu cho agent (phần A, B, C) ghi một dòng; cột Lượt đánh số 1, 2, 3... theo thứ tự gửi. Phần D tự làm: ghi một dòng, cột Lượt ghi `-`, cột Chế độ ghi `Không dùng agent`.

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | A | f901293 | Hỏi trước (Manual) | src/filters.js | tests 14, pass 7, fail 7 | Giữ | Diff chỉ sửa thân hàm `filterByStatus` ở `src/filters.js` (+4/-1 dòng); 3 test phần A và 4 test cũ qua; thử `node -e` với `' Done '`, `undefined` và `done: 'false'` / `done: 1` đều đúng quy ước. |
| 2 | B | f9a3061 | Hỏi trước (Manual) | src/report.js | tests 14, pass 9, fail 5 | Giữ | Diff chỉ sửa `src/report.js` (+16/-1 dòng), tái sử dụng `todayLocal` từ `src/filters.js`; 2 test phần B qua; thử `node -e` lúc 07/12 09:00 ra `{ Nam: 2, 'Chưa giao': 1 }`, 08/12 00:30 có thêm Linh, ngày không hợp lệ ném lỗi `Thời điểm không hợp lệ`. |
| 3 | C | ea07ba8 | Hỏi trước (Manual) | src/tasks.js | tests 14, pass 12, fail 2 | Giữ | Diff chỉ sửa thân hàm `renameTask` ở `src/tasks.js` (+14/-1 dòng); 3 test phần C qua; thử `node -e` với chuỗi rỗng/null, >60 ký tự, mã không tồn tại (`T9`) đều ném đúng thông báo và danh sách gốc giữ nguyên. |
| - | D | 060920d | Không dùng agent | src/tabs.js | tests 14, pass 14, fail 0 | Giữ | Tự viết `renderTabs` trong `src/tabs.js` (+15/-1 dòng); toàn bộ 14/14 test qua; thử `node -e` với `'ACTIVE'`, `'  done  '`, `null` ra đúng định dạng thẻ và dấu ngoặc vuông. |

## Yêu cầu đã gửi

Chép nguyên văn từng yêu cầu đã gửi cho agent, mỗi lượt một mục `### Lượt n`.

### Lượt 1
Chỉ sửa tệp `src/filters.js` để hoàn thiện hàm `filterByStatus(tasks, status)`:
- Quy ước: một việc đã xong khi và chỉ khi `done === true`; mọi giá trị khác (`false`, không có trường `done`, `'false'`, `1`) là chưa xong. Không làm thay đổi mảng hoặc phần tử đầu vào.
- `status` bỏ khoảng trắng hai đầu, không phân biệt hoa thường (`'all'`, `'active'`, `'done'`). Giá trị khác ba giá trị trên (kể cả `undefined`, `null`, số) thì trả mọi việc, không báo lỗi.
- Luôn trả về một mảng mới, giữ đúng thứ tự ban đầu.

### Lượt 2
Chỉ sửa tệp `src/report.js` để hoàn thiện hàm `countOverdueByAssignee(tasks, now)`:
- Trả đối tượng đếm số việc quá hạn theo tên người phụ trách tại thời điểm `now`; chỉ giữ người có ít nhất 1 việc quá hạn, không ai thì trả `{}`.
- Việc quá hạn là việc chưa xong (`done !== true`) và có hạn `due` (`YYYY-MM-DD`) nhỏ hơn ngày của `now` theo giờ máy (tái sử dụng `todayLocal` từ `./filters`). Hạn đúng ngày hôm nay chưa quá hạn; hạn trống (`null`, rỗng, thiếu trường) không tính.
- Tên người phụ trách bỏ khoảng trắng hai đầu; trống hoặc không có thì ghi `'Chưa giao'`.
- Nếu `now` không phải `Date` hợp lệ thì ném `Error('Thời điểm không hợp lệ')`.

### Lượt 3
Chỉ sửa tệp `src/tasks.js` để hoàn thiện hàm `renameTask(list, id, newTitle)`:
- Trả về danh sách mới trong đó việc có mã `id` mang tiêu đề mới đã bỏ khoảng trắng hai đầu; giữ nguyên danh sách gốc và các trường khác.
- Kiểm tra dữ liệu nhập và ném `Error` với đúng thông báo:
  - `newTitle` không phải chuỗi hoặc rỗng sau khi bỏ khoảng trắng hai đầu: `Tiêu đề phải là chuỗi khác rỗng`
  - Dài hơn 60 ký tự sau khi bỏ khoảng trắng hai đầu: `Tiêu đề tối đa 60 ký tự`
  - Không có việc mang mã `id`: `Không có việc <id>` (ví dụ `Không có việc T9`)
