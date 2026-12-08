# Phân tích lỗi: danh sách phát Zing MP3

## 1. Danh sách sau từng lệnh add_last (mã hiện tại)

| Sau lệnh | Các node từ head | tail đang trỏ tới |
|---|---|---|
| `add_last("ZM001")` | `head -> ZM001 -> None` | `ZM001` |
| `add_last("ZM002")` | `head -> ZM001 -> ZM002 -> None` | `ZM001` (quên dời `tail`) |
| `add_last("ZM003")` | `head -> ZM001 -> ZM003 -> None` | `ZM001` |

Sau lệnh thứ hai `add_last("ZM002")`, `tail` vẫn đang trỏ tới **`ZM001`**.

## 2. Vì sao ZM002 biến mất?

Vì `tail` không được dời sang `ZM002`, khi gọi `add_last("ZM003")`, lệnh `self.tail.next = node` thực chất gán `ZM001.next = ZM003`, ghi đè mất liên kết cũ tới `ZM002`. Node `ZM002` **không còn** node hay biến nào trỏ tới nữa nên biến mất khỏi danh sách.

## 3. Dòng lệnh cần thêm trong add_last, và thêm ở nhánh nào

Cần thêm dòng `self.tail = node` ở nhánh **`else:`** (sau `self.tail.next = node`) để `tail` luôn cập nhật sang node cuối vừa thêm:

```python
        else:
            self.tail.next = node
            self.tail = node
```

## 4. head và tail của morning sau add_first("ZM010")

Sau `morning.add_first("ZM010")` trên mã hiện tại:
- `morning.head` trỏ tới node `"ZM010"`.
- `morning.tail` vẫn là **`None`**.

## 5. Vì sao self.tail.next = node báo AttributeError?

Khi gọi tiếp `morning.add_last("ZM011")`, kiểm tra `if self.head is None:` cho kết quả `False` (vì `head` đang là `"ZM010"`), nên hàm đi vào nhánh `else:` và chạy `self.tail.next = node`. Lúc này `self.tail` vẫn là `None`, mà `None` không có thuộc tính `.next`, nên Python báo `AttributeError: 'NoneType' object has no attribute 'next'`.

## 6. add_first cần làm thêm gì khi danh sách đang rỗng?

Khi danh sách đang rỗng (`self.tail is None`), node mới vừa là phần tử đầu vừa là phần tử cuối, nên `add_first` phải cập nhật thêm `self.tail = node`:

```python
        if self.tail is None:
            self.tail = node
```

## 7. Vì sao số bài là 3? Phương thức nào quên tăng size?

Người dùng thêm 4 bài (3 lần `add_last` + 1 lần `add_first`), nhưng chỉ `add_last` có `self.size += 1`, còn **`add_first` quên tăng `self.size += 1`**, nên `size` chỉ dừng ở `3`.

## 8. Sau khi sửa, hai thao tác còn là O(1) không? Vì sao?

**Có.** Cả `add_first` và `add_last` sau khi sửa đều là **`O(1)`**, vì mỗi phương thức chỉ thực hiện một số lượng cố định phép tạo node, kiểm tra điều kiện và gán trực tiếp con trỏ `head`, `tail`, `tail.next`, hoàn toàn không duyệt danh sách nên thời gian chạy không phụ thuộc vào số bài hiện có.
