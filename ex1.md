# Bài 1: Đỏ đúng lý do hay sai lý do

Họ tên: Nguyễn Mạnh Hùng
Lớp: ADV-k24

Hà viết năm bản nháp test cho Task 1 của plan "tìm kiếm và lọc" (hàm `foldText(text)` trong `src/utils/text.js`, chưa có code). Các bản nháp nằm ở `todo-api/draft-tests/`. Đề và tiêu chí: `todo-api/docs/specs/search-and-filter.md` (tiêu chí 2 đến 6), Task 1 trong `todo-api/docs/plans/search-and-filter.md`.

**Chạy từng tệp** (đứng trong thư mục `todo-api`, Git Bash hoặc PowerShell):

```
node --test draft-tests/a-lowercase.test.js
node ../check.mjs red draft-tests/a-lowercase.test.js
```

Làm tương tự với `b-letter-d`, `c-real-titles`, `d-spaces`, `e-no-diacritics`.

## Phần A. Ghi kết quả trước khi sửa, rồi sửa

Cột "Trước khi sửa" ghi đúng một trong ba cụm: `Đỏ đúng lý do`, `Đỏ sai lý do`, `Xanh khi chưa có code`.
Cột "Dòng lỗi hoặc dấu hiệu" chép dòng lỗi thật (ví dụ `Cannot find module ...`) hoặc điều bạn thấy (ví dụ `pass 2` khi chưa có code).
Cột cuối trả lời câu của buổi 11: sau khi sửa, code `foldText` sai chỗ nào thì test này đỏ?

| Tệp | Trước khi sửa | Dòng lỗi hoặc dấu hiệu | Đã sửa gì | Code sai chỗ nào thì test này đỏ |
|---|---|---|---|---|
| a-lowercase | Đỏ đúng lý do | `Cannot find module '../src/utils/text'` | giữ nguyên | `foldText` không hạ chữ hoa thành chữ thường (kể cả `Đ`), không bỏ dấu tiếng Việt, hoặc truyền `''` không trả về `''` |
| b-letter-d | Đỏ sai lý do | `SyntaxError: missing ) after argument list` | Thêm dấu `)` đóng lời gọi `assert.equal(...)` ở dòng 7 | `foldText` quên đổi riêng chữ `Đ` hoa hoặc `đ` thường thành `d` (vì `normalize('NFD')` không xử lý `đ`/`Đ`), hoặc không bỏ dấu/hạ thường trên câu có chữ `đ` |
| c-real-titles | Đỏ sai lý do | `Cannot find module '../data/task.json'` | Đổi `require('../data/task.json')` thành `require('../data/tasks.json')` | `foldText` xử lý sai tên việc thật: không bỏ dấu/hạ thường (việc #1) hoặc không đổi chữ `Đ` hoa thành `d` (việc #4) |
| d-spaces | Xanh khi chưa có code | `pass 2` (do gọi nhầm `cleanTitle` từ `../src/utils/input` thay vì `foldText`) | Đổi import sang `foldText` từ `../src/utils/text`, gọi `foldText(...)` và sửa giá trị mong đợi thành `'dang nhap'` và `''` theo spec Task 1 | `foldText` không cắt khoảng trắng đầu/cuối, không gộp nhiều khoảng trắng liên tiếp ở giữa thành một dấu cách, hoặc chuỗi chỉ có khoảng trắng không trả về `''` |
| e-no-diacritics | Đỏ đúng lý do | `Cannot find module '../src/utils/text'` | Thay `console.log(result)` bằng `assert.equal(foldText('Sửa lỗi đăng nhập'), 'sua loi dang nhap')` và thay `assert.ok(...)` bằng `assert.equal(foldText('VIẾT HƯỚNG DẪN'), 'viet huong dan')` | `foldText` không bỏ dấu tiếng Việt, không đổi `đ` thành `d`, hoặc không hạ chữ hoa có dấu thành chữ thường không dấu |

Tệp nào đã đúng thì cột "Đã sửa gì" ghi `giữ nguyên`.

## Phần B. Một câu

Tệp `e-no-diacritics` đỏ đúng lý do. Vì sao vẫn phải sửa? Vì hai test bên trong chưa kiểm chứng giá trị mong đợi thật: test 1 chỉ `console.log(result)` mà không có `assert`, còn test 2 chỉ dùng `assert.ok(...)` nên chỉ cần `foldText` trả về bất kỳ chuỗi khác rỗng nào (dù vẫn còn nguyên dấu, chữ hoa hay chữ `đ`) thì test vẫn xanh và không bắt được lỗi.

## Tự kiểm trước khi nộp

- [x] Không tạo `src/utils/text.js` (bài này chỉ sửa test, code là việc của agent ở buổi sau).
- [x] Không xóa test nào trong năm tệp; không dùng `skip`, `todo`, `only`.
- [x] Đứng trong thư mục `ex1`, chạy `node check-ex1.mjs`: mọi dòng là `Đạt`.