# Trả lời N1

Phải chọn **No, keep planning** ngay ở bước 1. `sort` gọi trên danh sách đang có sẽ đổi thứ tự danh sách gốc, khiến màn hình lịch sử không còn dữ liệu theo thứ tự ban đầu. Cần tạo mảng mới trước khi sắp xếp. So sánh `due` bằng chuỗi chỉ đúng khi cả hai hạn đều là chuỗi ngày dạng `YYYY-MM-DD`; kế hoạch chưa xử lý `due: null`.

Bước 2 cũng cần làm rõ trước khi chạy: việc đã xong phải đứng sau mọi việc chưa xong, nhưng trong từng nhóm vẫn xếp theo hạn. Kế hoạch chưa nói tới các việc cùng hạn phải giữ thứ tự cũ, việc không có hạn phải đứng sau việc có hạn trong **mỗi nhóm**, việc đã xong không có hạn, và danh sách rỗng.

Bước 3 chưa đúng với tệp phát này vì không có `package.json` hay lệnh `npm test`. Cần chạy `node kiem_tra.js` trong thư mục `N1` theo đề.
