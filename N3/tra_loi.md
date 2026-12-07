Bài N3 – Khôi phục trạng thái Git và chỉ commit thay đổi cần thiết
1. Mục tiêu
Từ commit ban đầu, chỉ giữ lại thay đổi phục vụ yêu cầu đổi tên trường due thành dueDate. Các chỉnh sửa không liên quan và file phát sinh ngoài yêu cầu phải được loại bỏ. Thư mục data/ chứa dữ liệu cần giữ nguyên.
2. Kiểm tra trạng thái ban đầu
Chạy các lệnh:
git status --short
git diff
git ls-files
Kết quả kiểm tra cho thấy có các thay đổi sau:
- src/filters.js: có thay đổi cách truy cập trường ngày hạn.
- src/tasks.js: có thay đổi tên trường ngày hạn trong dữ liệu công việc.
- package.json: bị thêm trường version.
- src/app.js: bị thêm dòng in thông báo phiên bản.
- src/tasks.backup.js: là file mới phát sinh, không thuộc yêu cầu.
- -files: là file mới phát sinh, không thuộc yêu cầu.
- data/: là thư mục dữ liệu cần bảo toàn.
3. Phân loại thay đổi
File	Nội dung	Xử lý
src/tasks.js	Đổi thuộc tính due thành dueDate ở các công việc	Giữ lại
src/filters.js	Đổi t.due thành t.dueDate để sử dụng tên trường mới	Giữ lại
package.json	Thêm version: 1.0.1, không liên quan đến đổi tên trường	Khôi phục
src/app.js	Thêm dòng thông báo phiên bản, không liên quan đến yêu cầu	Khôi phục
src/tasks.backup.js	File sao lưu phát sinh thêm	Xóa
-files	File phát sinh thêm, không thuộc yêu cầu	Xóa
data/	Chứa dữ liệu công việc cần giữ	Giữ nguyên


4. Các lệnh đã dùng để xử lý
Khôi phục riêng các file bị sửa không liên quan:
git restore package.json src/app.js
Xóa các file phát sinh không cần thiết:
del src\tasks.backup.js
del ".\-files"
Chỉ đưa hai file đúng yêu cầu vào vùng staging:
git add src/filters.js src/tasks.js
Kiểm tra nội dung đã staging:
git diff --cached
Kết quả kiểm tra staging cho thấy chỉ có hai file:
- src/filters.js: đổi t.due thành t.dueDate.
- src/tasks.js: đổi due thành dueDate ở cả ba công việc.
Không có thay đổi nào khác được đưa vào vùng staging.
5. Nội dung thay đổi được giữ lại
Trong src/tasks.js, tên thuộc tính của từng công việc được đổi từ due sang dueDate.

Trong src/filters.js, hàm overdue được cập nhật để đọc t.dueDate thay vì t.due. Nhờ đó, phần lọc công việc quá hạn sử dụng thống nhất tên trường mới với dữ liệu trong tasks.js.
6. Commit và kiểm tra cuối
Sau khi xác nhận git diff --cached chỉ chứa hai file đúng yêu cầu, thực hiện commit:
git commit -m "Đổi tên trường ngày hạn thành dueDate"
Sau commit, chạy các lệnh kiểm tra:
git show --stat HEAD
git status --short --ignored
npm test
Các tiêu chí cần xác nhận:
- git show --stat HEAD chỉ liệt kê src/filters.js và src/tasks.js.
- git status --short --ignored chỉ hiển thị !! data/.
- npm test có # tests 4 và # pass 4.
Lưu ý: Cần chạy các lệnh kiểm tra cuối và đối chiếu kết quả thực tế trước khi nộp. Không ghi các kết quả trên là đã đạt nếu chưa chạy kiểm tra.