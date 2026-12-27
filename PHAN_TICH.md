# Phân tích và thiết kế: bảng kê bưu phẩm Viettel Post

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Xem bưu cục | Chọn 1 | Từng dòng tên bưu cục và số bưu phẩm | Không có |
| Nhận bưu phẩm | Số bưu cục, mã, giờ chuỗi | `Đã nhận <mã> tại bưu cục <tên>` | Bưu cục sai, mã sai, trùng mã, giờ sai, giờ sớm hơn cuối |
| Xem bảng kê | Chọn 3 | Các dòng bảng kê và tổng số phép so sánh | Không có |
| Xem khung giờ | Giờ đầu và giờ cuối chuỗi | Bưu phẩm trong khung hoặc `Không có bưu phẩm trong khung giờ này` | Giờ sai hoặc bắt đầu muộn hơn kết thúc |
| Thoát | Chọn 5 | `Tạm biệt!` | Lựa chọn menu sai |

## 2. Luồng chương trình

Menu đọc lựa chọn và gọi hàm tương ứng. `add_parcel` kiểm tra bưu cục trước, sau đó mã, trùng mã, giờ hợp lệ, cuối cùng thứ tự giờ cuối bưu cục. `merge_all` khởi tạo kết quả rỗng và trộn lần lượt từng bưu cục. `in_window` kiểm tra hai đầu mút rồi trộn bảng kê và lọc cả hai đầu.

## 3. Trộn lần lượt: giải thuật, lưu đồ, chạy tay

Với `merge_two(left,right)`, dùng i/j và tạo list mới. Mỗi vòng so giờ hai đầu; `<=` lấy left trước. Sau đó nối phần còn lại. `merge_all` trộn kết quả hiện tại với mỗi danh sách bưu cục.

Lưu đồ:

```text
Kết quả = []
Với mỗi bưu cục:
  i=j=0
  trong khi còn hai danh sách:
    so giờ đầu
    <= lấy left, ngược lại lấy right
  nối phần còn lại
Trả kết quả và tổng phép so sánh
```

Dữ liệu mẫu: Cầu Giấy 3 vé, Hà Đông 2 vé, Long Biên 3 vé.

- Sau Cầu Giấy: `[] + Cầu Giấy`, 0 phép so sánh.
- Sau Hà Đông: thêm 4 phép so sánh, cùng giờ 07:10 lấy VP1001 trước VP1002.
- Sau Long Biên: tổng 11 phép so sánh.
- Kết quả: `VP1003, VP1001, VP1002, VP1004, VP1006, VP1005, VP1007, VP1008`.

## 4. Quy định cùng giờ

Điều kiện `left[i][0] <= right[j][0]` lấy bưu cục phía trái trước khi cùng giờ. Vì `merge_all` luôn giữ bưu cục đã trộn ở left và bưu cục mới ở right, cùng giờ luôn giữ thứ tự cũ trước bưu cục mới. Ba bưu cục bảo đảm VP1001 trước VP1002.

## 5. Chi phí khi có k bưu cục

Trộn lần lượt phải chép nhiều phần tử: nếu mỗi bên có m bưu phẩm, kết quả sau lượt t có khoảng tm phần tử. Tổng phần tử chép cỡ k²·m/2. Cách tốt hơn là chia đôi bưu cục, trộn theo cặp theo kiểu cây cân bằng, tổng cỡ k·m·log k và ít chép hơn.
