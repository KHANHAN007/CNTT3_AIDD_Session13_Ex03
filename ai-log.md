# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Đọc docs/change-note.md, AGENTS.md, mã ứng dụng và các test trong ex03/app. Tìm ít nhất ba vấn đề có căn cứ về hành vi, rủi ro hồi quy hoặc khoảng trống kiểm thử. Báo từng phát hiện theo mức độ, kèm tệp và dòng, bước tái hiện, kết quả mong đợi và thực tế, ghi rõ phần chưa kiểm chứng. Chỉ đọc, không sửa hay tạo file, không commit. | Reviewer báo bốn phát hiện, có kiểm tra handler với SQLite trong bộ nhớ. | Kiểm tra git status, tự gọi HTTP và đối chiếu mã. Xem [biên bản](docs/reviews/review-report.md). |
| 2 | Trong ex03/app, chỉ sửa lỗi lịch đã hủy vẫn chiếm khung giờ. Viết test hồi quy qua HTTP kiểm tra sau hủy và sau đặt lại, chạy npm test và lưu kết quả trượt vào evidence/red.txt trước khi sửa mã. Sau đó sửa tối thiểu, chạy lại npm test và lưu kết quả vào evidence/green.txt. Không sửa lỗi khác, không commit. Báo các file đổi và kết quả. | Thêm assertion cho hủy và đặt lại. Lọc trạng thái booked trong truy vấn phòng. | Đọc diff và log. Trước sửa 26 đạt, 1 trượt. Sau sửa 27 đạt. Gọi lại API thấy số khung 1, 0, 1. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Lần viết mã trước đó kết luận đã ổn dù test thiếu kiểm tra danh sách khung giờ sau hủy.
- Phát hiện bằng cách nào: Đặt, hủy và đặt lại phòng Mai. API trả một khung sau hủy và hai khung sau đặt lại.
- Đã xử lý và kiểm lại ra sao: Giao sửa riêng truy vấn, kiểm tra test trượt trước sửa và chạy lại cùng kịch bản. Xem [trước](evidence/repro-before.txt) và [sau](evidence/repro-after.txt).

Không thấy chỗ lệch thì ghi rõ đã kiểm những gì và thấy gì.
