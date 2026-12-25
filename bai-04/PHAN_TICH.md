# Phân tích và thiết kế: bảng kê bưu phẩm Viettel Post

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | Không | Tên và số bưu phẩm | Bưu cục rỗng có 0 bưu phẩm |
| 2 | Số bưu cục, mã, giờ (str) | Đã nhận mã tại bưu cục | Sai bưu cục, sai mã, trùng mã, sai giờ, giờ sớm hơn cuối theo thứ tự |
| 3 | Không | Bảng kê và tổng số so sánh | Rỗng: 0 bưu phẩm, 0 phép so sánh; cùng giờ giữ thứ tự bưu cục |
| 4 | Hai giờ (str) | Bưu phẩm trong khoảng đóng | Sai giờ, giờ bắt đầu muộn hơn giờ kết thúc hoặc không có bưu phẩm |
| 5 | Không | Tạm biệt! | Lựa chọn khác báo không hợp lệ |

## 2. Luồng chương trình

Khởi tạo dữ liệu → In menu → Nhập lựa chọn → Gọi hàm tương ứng → In kết quả hoặc lỗi → Quay lại menu, chọn 5 thì thoát

## 3. Trộn lần lượt: giải thuật, lưu đồ, chạy tay

- B1: Khởi tạo result rỗng và total = 0
- B2: Duyệt từng bưu cục, gọi merge_two với result và danh sách bưu cục
- B3: Dùng i, j so giờ, lấy bên trái nếu nhỏ hơn hoặc bằng, tăng chỉ số và số so sánh
- B4: Khi một bên hết, nối phần còn lại của hai bên
- B5: Cộng số so sánh, tiếp tục bưu cục sau, hết thì trả kết quả

Lưu đồ: Bắt đầu → Khởi tạo → Còn bưu cục? → Có: trộn hai list → Cộng số so sánh → Quay lại kiểm tra → Không: trả kết quả → Kết thúc

| Bưu cục | Thứ tự mã VP (bỏ tiền tố VP) | So sánh lần này | Tổng |
|---|---|---:|---:|
| Cầu Giấy | 1001, 1004, 1007 | 0 | 0 |
| Hà Đông | 1001, 1002, 1004, 1005, 1007 | 4 | 4 |
| Long Biên | 1003, 1001, 1002, 1004, 1006, 1005, 1007, 1008 | 7 | 11 |

## 4. Quy định cùng giờ

Dùng <= để lấy bên trái trước khi cùng giờ, result chứa các bưu cục trước nên giữ đúng thứ tự, không sửa list đầu vào

## 5. Chi phí khi có k bưu cục

- Mỗi lần trộn chép lần lượt m, 2m, ..., km phần tử, tổng m*k*(k+1)/2
- Thời gian O(k²m), bộ nhớ phụ O(km)
- Có thể trộn từng cặp bưu cục liền nhau theo từng tầng, chi phí O(km log k) với k >= 2
- merge_two có thời gian và bộ nhớ O(n+m)
- add_parcel duyệt tìm mã trùng O(N), in_window trộn rồi lọc O(k²m)
