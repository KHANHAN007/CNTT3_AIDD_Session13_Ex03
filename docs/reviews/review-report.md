# Biên bản review

Phạm vi review: Thay đổi trong `docs/change-note.md`, quy tắc trong `AGENTS.md`, API, giao diện phòng và test ở commit `efe92a6`.
Ngày review: 30/12/2026

| # | Phát hiện | Mức agent xếp | Đã kiểm bằng cách nào | Phân loại | Quyết định và lý do |
|---|---|---|---|---|---|
| 1 | Truy vấn ở `server/index.js:87` tính cả lịch đã hủy. `RoomsView.jsx:62–67` hiển thị từng khung. | Cao | Tự đặt phòng Mai 14:00–15:00 ngày 28/12/2030, hủy, đọc phòng rồi đặt lại. [Kết quả trước sửa](../../evidence/repro-before.txt) cho thấy số khung lần lượt là 1, 1, 2 thay vì 1, 0, 1. | đúng nhưng đã biết | Sửa ngay vì lễ tân báo sai giờ trống. Chỉ lấy trạng thái `booked`. [Chạy lại](../../evidence/repro-after.txt) cho kết quả 1, 0, 1. |
| 2 | Test hủy đơn và hủy chuỗi bỏ sót `bookedSlots` trong `tests/booking.api.test.js:255–343`. | Trung bình | Đọc các assertion ở bản gốc. Test kiểm trạng thái và mã 201 khi đặt lại. Reviewer hủy từ buổi thứ hai trong chuỗi ba buổi, thấy số khung 1, 1, 1 thay vì 1, 0, 0. | đã xác nhận | Bổ sung kiểm tra sau hủy đơn và đặt lại. [Test trượt](../../evidence/red.txt) trước khi sửa và [đạt](../../evidence/green.txt) sau khi sửa. |
| 3 | Ngày trống có thể khiến màn Phòng họp báo “Còn trống cả ngày” cho mọi phòng. | Trung bình | Gọi `GET /api/rooms?date=` thấy thiếu `bookedSlots`. Đối chiếu `DateField.jsx:23–26` và `RoomsView.jsx:56–63` thấy giá trị mặc định là mảng rỗng. | tùy bối cảnh | Ghi lại để kiểm tra thao tác xóa ngày trên trình duyệt. Đường lấy phòng không ngày còn phục vụ biểu mẫu đặt phòng. |
| 4 | Hủy từ buổi đã qua có thể trả `status: cancelled` cho ID vẫn đang ở trạng thái `booked`. | Trung bình | Đối chiếu `server/index.js:222–246` với test ở dòng 448–487. Reviewer dùng SQLite trong bộ nhớ, nhận ID 4 và `cancelledIds: [5]`, sau đó đọc lại ID 4 vẫn là `booked`. | đã xác nhận | Ghi nhận riêng. Giao diện dùng `cancelledIds` để cập nhật thẻ. Cần thống nhất ý nghĩa trường `status` trước khi đổi API. |

Phân loại: đã xác nhận / đúng nhưng đã biết / tùy bối cảnh / chưa kiểm / bỏ.

Reviewer nhận lời giao trong hội thoại riêng, không có lịch sử viết mã. [Git status ngay sau review](../../evidence/review-status.txt) chỉ in `## main`. Tôi tái hiện mục 1 bằng HTTP với cơ sở dữ liệu tạm từ `tests/server-helper.js`. Mỗi lần chạy bắt đầu với dữ liệu mẫu mới.
