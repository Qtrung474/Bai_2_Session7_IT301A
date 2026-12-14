# Phân tích và thiết kế: dọn đơn Pharmacity

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | Không cần nhập | In từng đơn kèm số thứ tự và dòng Tổng: <n> đơn | Danh sách rỗng in: Chưa có đơn nào. |
| 2 | Mã đơn (str), số tiền (str -> int) | Đã nhận đơn <MÃ> (<tiền>). (thêm vào cuối với trạng thái MOI) | Lỗi: Mã đơn phải có dạng PC và 4 chữ số / Lỗi: Số tiền phải là số nguyên dương (danh sách giữ nguyên) |
| 3 | Mã đơn (str) | Đã hủy <k> đơn. (đổi mọi đơn mã đó đang MOI sang HUY) | Mã không có hoặc đã hủy in: Lỗi: Không có đơn <MÃ> đang chờ |
| 4 (3 thao tác) | Thao tác 1-3 (str) | 1: Đã bỏ <k> đơn hủy. Còn <n> đơn.; 2: Đã gộp <k> đơn trùng. Còn <n> đơn.; 3: Đã đảo thứ tự danh sách. | Danh sách rỗng hoặc 1 đơn không báo lỗi; gộp chỉ gộp đơn liền nhau (A, B, A giữ nguyên); thao tác sai in: Lựa chọn không hợp lệ. |
| Menu chính | Lựa chọn 1-5 (str) | Chạy đúng chức năng; chọn 5 in Đã chốt danh sách đơn. Tạm biệt! rồi dừng | Nhập sai (chữ, số ngoài 1-5, Enter trống) in: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. rồi hỏi lại |

## 2. Luồng chương trình

1. Khởi tạo danh sách 9 đơn mẫu bằng make_orders().
2. Chạy vòng lặp while True:
   - In menu chính 1-5 và đọc lựa chọn của người dùng.
   - Chọn 1: gọi show_orders() in danh sách đơn và tổng số đơn.
   - Chọn 2: nhập mã và số tiền, gọi add_order(). Nếu sai báo ValueError thì in "Lỗi: <thông báo>".
   - Chọn 3: nhập mã, gọi cancel_order() để đổi tất cả đơn MOI cùng mã sang HUY; không có thì in "Lỗi: Không có đơn <MÃ> đang chờ".
   - Chọn 4: hiện menu phụ (1 bỏ đơn hủy, 2 gộp đơn trùng liền nhau, 3 đảo thứ tự) rồi gọi drop_cancelled(), merge_duplicates() hoặc reverse_in_place() tương ứng.
   - Chọn 5: in lời chào rồi break thoát chương trình.
   - Nhập khác 1-5: báo lựa chọn không hợp lệ và quay lại menu.

## 3. Chạy tay compact

Danh sách mẫu ban đầu (9 đơn): `[PC1001(M), PC1002(H), PC1003(M), PC1003(M), PC1004(H), PC1005(M), PC1005(M), PC1005(M), PC1006(M)]`.
Quy ước mỗi lần hoán đổi `orders[write]` với `orders[read]` (khi `read != write`) tính là 2 lần gán phần tử vào list:

| Chỉ số đọc | Chỉ số ghi | Danh sách mã sau bước | Số lần gán |
|---|---|---|---|
| 0 | 0 → 1 | PC1001, PC1002, PC1003, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006 | 0 |
| 1 | 1 | PC1001, PC1002, PC1003, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006 | 0 |
| 2 | 1 → 2 | PC1001, PC1003, PC1002, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006 | 2 |
| 3 | 2 → 3 | PC1001, PC1003, PC1003, PC1002, PC1004, PC1005, PC1005, PC1005, PC1006 | 4 |
| 4 | 3 | PC1001, PC1003, PC1003, PC1002, PC1004, PC1005, PC1005, PC1005, PC1006 | 4 |
| 5 | 3 → 4 | PC1001, PC1003, PC1003, PC1005, PC1004, PC1002, PC1005, PC1005, PC1006 | 6 |
| 6 | 4 → 5 | PC1001, PC1003, PC1003, PC1005, PC1005, PC1002, PC1004, PC1005, PC1006 | 8 |
| 7 | 5 → 6 | PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1004, PC1002, PC1006 | 10 |
| 8 | 6 → 7 | PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1006, PC1002, PC1004 | 12 |

Kết thúc: giữ được 7 đơn "MOI" đúng thứ tự ở đầu, 2 đơn "HUY" (PC1002, PC1004) ở cuối, tổng cộng 12 lần gán phần tử vào list.

## 4. remove trong vòng lặp và dồn tại chỗ

| Cách | Số phần tử bị dịch | Big-O |
|---|---|---|
| remove trong vòng lặp | Mỗi lần gọi remove phải dịch toàn bộ phần sau sang trái (tối đa n phần tử); với n/2 đơn hủy thì tổng số lần dịch khoảng n^2 / 4 (200.000 đơn có 100.000 đơn hủy phải dịch khoảng 10 tỷ lần) | O(n^2) |
| Dồn tại chỗ | Duyệt một lượt, mỗi đơn "MOI" tối đa hoán đổi 1 lần (2 lần gán), tổng số thao tác tối đa 2n | O(n) |

Vì sao `del orders[k:]` ở cuối chỉ chạy một lần là chấp nhận được: sau khi `compact` đã dồn toàn bộ đơn "HUY" ra phần đuôi từ chỉ số `k` trở đi, lệnh `del orders[k:]` chỉ cắt bỏ phần đuôi một lần duy nhất chứ không phải dịch phần tử nào phía sau lên trước (vì sau vị trí `k` đều là phần bị xóa). Việc cắt đuôi này chỉ tốn thời gian tỉ lệ với số phần tử bị bỏ (tối đa O(n)), ghép với một lượt dồn O(n) thì tổng thời gian vẫn là O(n), nên xử lý 200.000 đơn rất nhanh.
