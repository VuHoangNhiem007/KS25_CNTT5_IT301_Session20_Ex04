# Phân tích và thiết kế: bảng kê bưu phẩm Viettel Post

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem các bưu cục | Không cần nhập thêm | Tên từng bưu cục và số bưu phẩm | Bưu cục rỗng hiển thị 0 bưu phẩm |
| 2. Nhận bưu phẩm | Số bưu cục, mã bưu phẩm, giờ nhận (chuỗi) | `Đã nhận <mã> tại bưu cục <tên>` | Sai bưu cục, sai mã, mã trùng, sai giờ hoặc giờ sớm hơn bưu phẩm cuối |
| 3. Xem bảng kê chung | Không cần nhập thêm | Danh sách bưu phẩm theo giờ tăng và tổng số phép so sánh | Danh sách rỗng thì tổng 0 bưu phẩm, 0 phép so sánh |
| 4. Xem bưu phẩm trong khung giờ | Giờ bắt đầu và giờ kết thúc (chuỗi HH:MM) | Danh sách bưu phẩm nằm trong khoảng giờ, tính cả hai đầu | `Lỗi: Giờ bắt đầu không được muộn hơn giờ kết thúc`; nếu không có kết quả thì in `Không có bưu phẩm trong khung giờ này` |
| 5. Thoát | Lựa chọn 5 | `Tạm biệt!` | Không có |

### Các trường hợp đặc biệt

- Số bưu cục phải nằm trong khoảng từ 1 đến tổng số bưu cục.
- Mã bưu phẩm phải có dạng VP và 4 chữ số.
- Mã bưu phẩm không được trùng ở bất kỳ bưu cục nào.
- Mã được chuẩn hóa thành chữ in hoa trước khi lưu.
- Giờ nhận phải có dạng HH:MM, từ 06:00 đến 21:00.
- Giờ nhận mới không được sớm hơn giờ nhận cuối cùng của bưu cục được chọn.
- Khi hai bưu phẩm cùng giờ, bưu phẩm của bưu cục đứng trước trong danh sách được ưu tiên.
- Khi trộn, không được thay đổi danh sách của các bưu cục.
- Nếu không có bưu cục hoặc tất cả bưu cục rỗng, bảng kê chung là danh sách rỗng và số phép so sánh bằng 0.
- Nếu chỉ có một bưu cục, kết quả vẫn phải là một list mới.
- Khung giờ tìm kiếm tính cả giờ bắt đầu và giờ kết thúc.

## 2. Luồng chương trình

### 2.1. Luồng chương trình chính

1. Khởi tạo dữ liệu bằng `make_offices()`.
2. Hiển thị menu chính.
3. Nhận lựa chọn từ người dùng.
4. Xử lý theo chức năng:
   - Chọn 1: Duyệt qua các bưu cục, in tên và số bưu phẩm.
   - Chọn 2: Nhập số bưu cục, mã bưu phẩm và giờ nhận; gọi `add_parcel()`.
   - Chọn 3: Gọi `merge_all()`, in bảng kê chung và tổng số phép so sánh.
   - Chọn 4: Nhập giờ bắt đầu, giờ kết thúc; gọi `in_window()` và in kết quả.
   - Chọn 5: In lời chào và kết thúc chương trình.
   - Lựa chọn khác: In thông báo lựa chọn không hợp lệ.
5. Nếu xảy ra `ValueError`, bắt lỗi và in `Lỗi: <thông báo>`.
6. Quay lại menu chính nếu chưa chọn thoát.

### 2.2. Luồng hàm add_parcel()

Thực hiện kiểm tra theo đúng thứ tự:

1. Chuyển số bưu cục thành số nguyên.
2. Kiểm tra số bưu cục từ 1 đến tổng số bưu cục.
3. Chuẩn hóa mã bưu phẩm thành chữ in hoa.
4. Kiểm tra mã có đúng dạng VP và 4 chữ số.
5. Duyệt tất cả bưu cục để kiểm tra mã đã tồn tại hay chưa.
6. Gọi `check_time()` để kiểm tra giờ nhận.
7. Lấy bưu cục được chọn.
8. Nếu bưu cục đã có bưu phẩm, so sánh giờ nhận mới với giờ cuối cùng.
9. Nếu giờ mới nhỏ hơn giờ cuối, báo lỗi.
10. Nếu hợp lệ, thêm bưu phẩm vào cuối danh sách.
11. Trả về mã bưu phẩm và tên bưu cục.

### 2.3. Luồng hàm merge_two()

1. Tạo list kết quả mới.
2. Khởi tạo hai chỉ số i, j bằng 0.
3. Khởi tạo biến đếm phép so sánh bằng 0.
4. Khi cả hai danh sách còn phần tử:
   - Tăng số phép so sánh lên 1.
   - So sánh giờ của hai phần tử hiện tại.
   - Nếu giờ bên trái nhỏ hơn hoặc bằng bên phải, lấy bên trái.
   - Ngược lại, lấy bên phải.
   - Tăng chỉ số của danh sách vừa lấy phần tử.
5. Khi một danh sách hết, thêm toàn bộ phần tử còn lại của danh sách kia.
6. Trả về list kết quả mới và số phép so sánh.

### 2.4. Luồng hàm merge_all()

1. Khởi tạo kết quả là list rỗng.
2. Khởi tạo tổng phép so sánh bằng 0.
3. Duyệt lần lượt từng bưu cục.
4. Gọi `merge_two()` để trộn kết quả hiện tại với danh sách bưu phẩm của bưu cục tiếp theo.
5. Cộng số phép so sánh của lần trộn vào tổng.
6. Sau khi duyệt hết bưu cục, trả về bảng kê chung và tổng phép so sánh.

### 2.5. Luồng hàm in_window()

1. Kiểm tra giờ bắt đầu bằng `check_time()`.
2. Kiểm tra giờ kết thúc bằng `check_time()`.
3. Nếu giờ bắt đầu muộn hơn giờ kết thúc, báo lỗi.
4. Gọi `merge_all()` để tạo bảng kê chung.
5. Duyệt bảng kê và lấy các bưu phẩm có giờ nằm trong khoảng bắt đầu đến kết thúc.
6. Trả về danh sách kết quả.

## 3. Trộn lần lượt: giải thuật, lưu đồ, chạy tay

### 3.1. Giải thuật merge_two()

Sử dụng hai con trỏ để duyệt hai danh sách đã được sắp xếp.

Ví dụ:

- Danh sách trái: `[07:10, 08:40, 10:05]`
- Danh sách phải: `[07:10, 09:00]`

So sánh hai phần tử đầu tiên:

- Nếu giờ trái nhỏ hơn hoặc bằng giờ phải, lấy phần tử trái.
- Nếu giờ trái lớn hơn giờ phải, lấy phần tử phải.
- Tiếp tục cho đến khi một danh sách hết.
- Chép các phần tử còn lại vào kết quả.

Độ phức tạp: O(n + m), với n và m là số phần tử của hai danh sách.

### 3.2. Giải thuật merge_all()

Sử dụng phương pháp trộn lần lượt từng bưu cục:

```text
result = []
total_comparisons = 0

for từng bưu cục:
    result, comparisons = merge_two(result, danh_sách_bưu_phẩm)
    total_comparisons += comparisons

return result, total_comparisons
```

### 3.3. Lưu đồ

```text
          BẮT ĐẦU
              |
              v
     result = []
     comparisons = 0
              |
              v
      Còn bưu cục tiếp theo?
          /       \
        Có         Không
        |             |
        v             v
   Lấy danh sách   Trả về result
   bưu phẩm         và comparisons
        |             |
        v             v
   merge_two()       KẾT THÚC
        |
        v
   Cộng số phép
   so sánh
        |
        v
   Quay lại kiểm tra
   bưu cục tiếp theo
```

### 3.4. Chạy tay trên dữ liệu mẫu

Dữ liệu ban đầu:

**Bưu cục 1 - Cầu Giấy**

```text
07:10 VP1001
08:40 VP1004
10:05 VP1007
```

**Bưu cục 2 - Hà Đông**

```text
07:10 VP1002
09:00 VP1005
```

**Bưu cục 3 - Long Biên**

```text
06:55 VP1003
08:40 VP1006
11:30 VP1008
```

**Lần trộn thứ nhất: Cầu Giấy**

- Bắt đầu với list rỗng.
- Trộn list rỗng với 3 bưu phẩm của Cầu Giấy.
- Không cần so sánh hai phần tử.

Kết quả:

```text
07:10 VP1001
08:40 VP1004
10:05 VP1007
```

Số phép so sánh: 0.

**Lần trộn thứ hai: Hà Đông**

Trộn kết quả Cầu Giấy với Hà Đông:

| Lần | Bên trái | Bên phải | Phần tử được lấy |
|---|---|---|---|
| 1 | 07:10 VP1001 | 07:10 VP1002 | VP1001 |
| 2 | 08:40 VP1004 | 07:10 VP1002 | VP1002 |
| 3 | 08:40 VP1004 | 09:00 VP1005 | VP1004 |
| 4 | 10:05 VP1007 | 09:00 VP1005 | VP1005 |

Sau đó chép VP1007 còn lại.

Kết quả:

```text
07:10 VP1001
07:10 VP1002
08:40 VP1004
09:00 VP1005
10:05 VP1007
```

Số phép so sánh của lần trộn: 4.

Tổng số phép so sánh: 0 + 4 = 4.

**Lần trộn thứ ba: Long Biên**

Trộn kết quả hiện tại với Long Biên:

| Lần | Bên trái | Bên phải | Phần tử được lấy |
|---|---|---|---|
| 1 | 07:10 VP1001 | 06:55 VP1003 | VP1003 |
| 2 | 07:10 VP1001 | 08:40 VP1006 | VP1001 |
| 3 | 07:10 VP1002 | 08:40 VP1006 | VP1002 |
| 4 | 08:40 VP1004 | 08:40 VP1006 | VP1004 |
| 5 | 09:00 VP1005 | 08:40 VP1006 | VP1006 |
| 6 | 09:00 VP1005 | 11:30 VP1008 | VP1005 |
| 7 | 10:05 VP1007 | 11:30 VP1008 | VP1007 |

Sau đó chép VP1008 còn lại.

Kết quả cuối cùng:

```text
06:55 VP1003
07:10 VP1001
07:10 VP1002
08:40 VP1004
08:40 VP1006
09:00 VP1005
10:05 VP1007
11:30 VP1008
```

Số phép so sánh của lần trộn: 7.

Tổng số phép so sánh: 4 + 7 = 11.

**Bảng tổng hợp:**

| Bưu cục được trộn | Số bưu phẩm sau trộn | Số phép so sánh lần này | Tổng phép so sánh |
|---|---:|---:|---:|
| Cầu Giấy | 3 | 0 | 0 |
| Hà Đông | 5 | 4 | 4 |
| Long Biên | 8 | 7 | 11 |

## 4. Quy định cùng giờ

Trong hàm `merge_two()`, sử dụng điều kiện:

```python
if left[i][0] <= right[j][0]:
```

Khi hai bưu phẩm có cùng giờ nhận, chương trình lấy phần tử bên trái trước.

Trong hàm `merge_all()`, các bưu cục được trộn lần lượt theo thứ tự ban đầu:

1. Cầu Giấy.
2. Hà Đông.
3. Long Biên.

Kết quả đã trộn từ các bưu cục trước luôn nằm bên trái khi trộn với bưu cục tiếp theo.

Do đó:

- Cầu Giấy được ưu tiên hơn Hà Đông khi cùng giờ.
- Hà Đông được ưu tiên hơn Long Biên khi cùng giờ.
- Cầu Giấy được ưu tiên hơn Long Biên khi cùng giờ.

Điều kiện `<=` kết hợp với thứ tự trộn lần lượt bảo đảm thứ tự bưu cục khi các bưu phẩm có cùng giờ nhận.

## 5. Chi phí khi có k bưu cục

Giả sử có k bưu cục, mỗi bưu cục có m bưu phẩm.

Khi trộn lần lượt:

- Lần 1: chép khoảng m phần tử.
- Lần 2: chép khoảng 2m phần tử.
- Lần 3: chép khoảng 3m phần tử.
- ...
- Lần k: chép khoảng km phần tử.

Tổng số phần tử được chép xấp xỉ:

```text
m + 2m + 3m + ... + km

= m(1 + 2 + 3 + ... + k)

= m * k(k + 1) / 2

= O(k² * m)
```

Số phép so sánh cũng có cận trên cùng bậc O(k² * m).

Với 20 bưu cục và 2.000 bưu phẩm mỗi bưu cục, tổng cộng 40.000 bưu phẩm, thuật toán vẫn xử lý bằng cách trộn các danh sách đã được sắp xếp mà không cần sắp xếp lại từ đầu.

### Cách trộn khác tốn ít chi phí hơn

Có thể sử dụng phương pháp trộn theo từng cặp bằng cây trộn hoặc chia để trị:

1. Chia các bưu cục thành những cặp.
2. Trộn từng cặp danh sách.
3. Tiếp tục trộn các kết quả theo từng cấp.
4. Lặp lại cho đến khi còn một bảng kê chung.

Cách này giảm số cấp trộn từ k lần tuần tự xuống khoảng log₂(k) cấp.

Độ phức tạp có thể đạt O(N log k), với N là tổng số bưu phẩm.

Tuy nhiên, bài tập yêu cầu trộn lần lượt từng bưu cục, nên chương trình sử dụng `merge_all()` theo đúng yêu cầu đề bài.