# Phân tích và thiết kế: đặt cọc CellphoneS

## 1. Input / Output

| Chức năng | Input | Output khi hợp lệ | Trường hợp sai / thông báo |
|---|---|---|---|
| Xem toàn bộ | Chọn `1` ở menu phụ | Danh sách từ `head` đến `None`; `Tổng: n khách` | Lựa chọn khác `1` hoặc `2`: `Lựa chọn không hợp lệ.` |
| Xem một trang | Chọn `2`, nhập vị trí bắt đầu từ 1 | In tối đa 3 dòng dạng `vị trí. mã`; bắt đầu tại `n-1` chỉ in 2 khách | `x`: `Lỗi: Vị trí phải là số nguyên`; `0` hoặc lớn hơn n: `Lỗi: Vị trí phải từ 1 đến n` |
| Khách đặt cọc | Mã khách dạng `KH` và 3 chữ số | Chuẩn hóa mã in hoa, thêm cuối và báo vị trí mới | `K12`: `Lỗi: Mã khách phải có dạng KH và 3 chữ số`; mã đã có: `Lỗi: Khách <mã> đã có trong danh sách` |
| Chèn khách ưu tiên | Mã khách, vị trí `1..n+1` | Chèn vào vị trí và in xác nhận | Kiểm tra mã trước vị trí (mã trùng và vị trí `x` vẫn báo trùng trước); vị trí `0` hoặc lớn hơn `n+1` báo `Vị trí phải từ 1 đến n+1`; không nguyên báo `Vị trí phải là số nguyên` |
| Hủy suất | Vị trí `1..n` | Xóa khách ở vị trí đó và in mã đã hủy | Danh sách rỗng: `Lỗi: Danh sách đặt cọc đang trống`; với n khách, `0` hoặc lớn hơn n báo `Vị trí phải từ 1 đến n`; không nguyên báo `Vị trí phải là số nguyên` |
| Thoát | Chọn `5` | `Đã lưu danh sách đặt cọc. Tạm biệt!` | Lựa chọn menu chính sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

Mã khách được bỏ khoảng trắng đầu/cuối và đổi thành chữ hoa trước khi kiểm tra. Ví dụ ` kh106 ` trở thành `KH106`. Mỗi thao tác không hợp lệ chỉ in lỗi, sau đó chương trình tiếp tục menu.

## 2. Luồng chương trình

```text
Khởi tạo danh sách mẫu KH101..KH105
Lặp:
    In menu chính, đọc lựa chọn
    Nếu xem danh sách:
        In menu phụ
        Nếu xem toàn bộ: in to_text và count
        Nếu xem trang: đọc vị trí, gọi page, in từng khách
        Nếu lựa chọn phụ sai: in thông báo không hợp lệ
    Nếu đặt cọc: đọc mã, kiểm tra mã/trùng, thêm cuối
    Nếu ưu tiên: đọc mã và vị trí, kiểm tra mã trước, rồi chèn
    Nếu hủy: đọc vị trí, kiểm tra danh sách và phạm vi, xóa node
    Nếu thoát: in lời chào và kết thúc
    Nếu lựa chọn chính sai: in thông báo không hợp lệ
```

Hàm nghiệp vụ chỉ thao tác với danh sách liên kết và trả dữ liệu hoặc ném `ValueError`; việc nhập/xuất được thực hiện ở `main.py`.

## 3. Sơ đồ con trỏ khi chèn, hủy

Ký hiệu `X` là node mới, `D` là node bị xóa. Các mũi tên là liên kết `next`.

**Chèn vào vị trí 1** (danh sách không rỗng):

```text
Trước: head -> A -> B -> None                 tail -> B
Tạo:   X.next = A
Sau:   head -> X -> A -> B -> None            tail -> B
```

Nếu danh sách rỗng, `X.next = None`, sau đó cả `head` và `tail` cùng trỏ `X`.

**Chèn vào giữa**, ví dụ sau `A`:

```text
Trước: head -> A -> B -> None                 tail -> B
Đổi:   X.next = A.next; A.next = X
Sau:   head -> A -> X -> B -> None            tail -> B
```

**Chèn vị trí n + 1** (sau tail):

```text
Trước: head -> A -> B -> None                 tail -> B
Đổi:   B.next = X; tail = X
Sau:   head -> A -> B -> X -> None            tail -> X
```

**Hủy vị trí n** (n > 1):

```text
Trước: head -> A -> B -> C -> None            tail -> C
Đổi:   B.next = C.next (None); tail = B
Sau:   head -> A -> B -> None                 tail -> B
```

Nếu hủy node duy nhất thì cả `head` và `tail` được đặt thành `None`. Khi hủy đầu danh sách có nhiều node, `head` được chuyển tới `head.next`.

## 4. Số node đi qua và Big-O

| Phương thức | Số node đi qua (vị trí k, đếm từ 1) | Big-O |
|---|---|---|
| `get(index)` | Tối đa `index + 1` node; trường hợp xấu nhất n | O(n) |
| `insert_at(index, value)` | Chèn đầu: 0 node cũ; chèn vị trí k > 1: tối đa k - 1 node để tới node đứng trước | O(n) |
| `remove_at(index)` | Xóa đầu: 0 node trước; xóa vị trí k > 1: tối đa k - 1 node để tới node đứng trước | O(n) |
| `page(start)` | Tối đa `start - 1` node để tới đầu trang, sau đó tối đa 3 node để đọc | O(n) |

Với chèn tại index bằng n, `insert_at` đi đến tail rồi nối node mới. Việc giữ `tail` giúp `add_last` chỉ cần cập nhật một liên kết và `tail`, không phải duyệt danh sách.

## 5. So với list Python

Chèn ở vị trí 1 của danh sách liên kết đơn cần tạo node mới và đổi `head` (O(1)); nếu danh sách rỗng thì cập nhật thêm `tail`. Với Python `list`, chèn ở đầu thường phải dịch chuyển toàn bộ n phần tử sang phải (O(n)). Ngược lại, truy cập theo chỉ số trong Python `list` là O(1), còn `get` trong danh sách liên kết phải đi qua các node từ `head`, tối đa O(n).
