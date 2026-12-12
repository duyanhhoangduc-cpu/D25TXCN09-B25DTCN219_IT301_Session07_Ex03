# Phân tích bài dọn đơn Pharmacity
## 1. Iput / Output
| Chức năng | Input | Output|
|---|---|---|
| Xem đơn | Danh sách đơn | In từng đơn, tiền và tổng số; danh sách rỗng in "Chưa có đơn nào." |
| Nhận đơn | Mã PC + 4 số, tiền nguyên dương | Thêm đơn trạng thá MOI. Sai mã: "Mã đơn phải có dạng PC và 4 chữ số"; sai tiền: "Số tiền phải là số nguyên dương" |
| Hủy đơn | Mã đơn | Đổi mọi đơn cùng mã đang MOI sang HUY; không có đơn hờ thì báo "Không có đơn <MÃ> đang chờ" |
| Bỏ đơn hủy | Danh sách hiện có| Báo số đơn bỏ và số còn lại; thứ tự đơn MOI không đổi |
| Gộp trùng | Danh sách hiện có | Giữ đơn ầu của mỗi nhóm mã giống nhau đứng liền nhau; A, B, A vẫn giữ cả ba |
| Đảo thứ tự | Danh sách hiện có | Đảo tại chỗ; rỗng và một đơn đều không lỗi |
| Menu | Lựa chọn gười dùng | Menu phụ sai in "Lựa chọn không hợp lệ."; menu chính sai in "Lựa chọn không hợp lệ, vui lòng nhậ số từ 1 đến 5." |
## 2. Luồng chương trình

Tạo danh sách mẫu, in menu chính rồi lặp. Tùy lựa chọn thì xem, thêm, hủy hoặc mở menu dọn. Dữ liệu sai được bắt lỗi và in ra, sau đó menu vẫn chạy tiếp. Chọn 5 thì kết thúc.

## 3. Chạy tay compact

Dùng chỉ số bắt đầu từ 0. Khi gặp MOI, đổi chỗ với vị trí ghi nếu hai chỉ số khác nhau. Mỗi lần đổi chỗ tính 2 lần gán phần tử.

| Đọc | Ghi | Danh sách mã sau bước | Gán cộng dồn |
|---:|---:|---|---:|
| 0 | 0 | 1001, 1002, 1003, 1003, 1004, 1005,1005, 1005,1006 | 0 |
| 1 | 1 | như trên (đơn HUY) | 0 |
| 2 | 1 | 1001, 1003, 1002 1003, 1004, 1005, 1005, 1005, 1006  2 |
| 3 | 3 | như trên | 2 |
| 4 | 4 | như trên (đơn HUY) | 2 |
| 5 | 4 | 1001, 1003,1002, 1003, 1005,1004, 1005, 1005, 1006 | 4 |
| 6 | 5 | 1001, 1003, 1002,1003, 1005, 1005, 1004, 1005, 1006 | 6 |
| 7 | 6 | 1001, 1003, 1002, 1003, 1005,1005, 1005, 1004,1006 |8 |
| 8 | 7 | 1001, 1003, 1002, 1003, 1005, 1005, 1005,1006, 1004 |10 |
Kết quả có 7 đơn MOI, 2 đơn HUY ở cuối và 10 lần gán

## 4. remove trong vòng lặp và dồn tại chỗ
Với 9 đơn mẫu, nếu bỏ HUY theo thứ tự bằng remove thì xóa PC1002 phải dịch 7 đơn, xóa PC1004 tiếp theo dịch 4 đơn, tổng 11 lần dịch. Trường hợp xấu có n/2 đơn hủy đầu danh sách thì số dịch tăng theo bậc O(n^2).

Dồn tại chỗ đọc mỗi đơn một lần, ghi lại đơn MOI vào vị trí kế tiếp; cuối cùng cắt phần đuôi một lần. Phần duyệt là O(n), phần dịch ghi tối đa O(n). Lệnh cắt đuôi `del orders[k:]` chỉ chạy một lần sau khi dồn xong, bỏ một đoạn liên tiếp và không làm vòng lặp xóa lặp đi lặp lại nên tổng thời gian vẫn O(n)