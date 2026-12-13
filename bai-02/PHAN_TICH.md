# Phân tích lỗi: kiểm tra dấu ngoặc trong mẫu tin nhắn

## 1. matches của mã hiện tại; viết lại

`matches("{", "]")` trả về `True` trong mã cũ: `{` thuộc nhóm dấu mở và `]` thuộc nhóm dấu đóng, nhưng hai phép kiểm tra độc lập không xác nhận chúng cùng loại. Hàm sửa kiểm tra cả cặp:

```python
def matches(open_ch, close_ch):
    return (open_ch, close_ch) in (("(", ")"), ("[", "]"), ("{", "}"))
```

## 2. Chạy tay mẫu thiếu dấu đóng

Với `Đơn (dự kiến {ngay}`, ngăn xếp ban đầu là `[]` và các ký tự không phải dấu ngoặc được bỏ qua. Đỉnh ngăn xếp nằm bên phải.

| Ký tự | Ngăn xếp sau ký tự |
|---|---|
| `(` | `['(']` |
| `{` | `['(', '{']` |
| `}` | `['(']` |

Hết chuỗi vẫn còn `(` chưa được đóng. Mã cũ trả `True` vì câu lệnh cuối là `return True`, không kiểm tra ngăn xếp.

## 3. Chạy tay mẫu đóng thừa; cách sửa

Trong `Hoàn tiền) cho đơn {ma_don}`, các ký tự trước `)` không làm thay đổi ngăn xếp. Khi gặp `)`, ngăn xếp vẫn rỗng nên dòng `top = stack.pop()` gây `IndexError: pop from empty list`. Sửa bằng cách kiểm tra `if not stack:` và trả `False` trước khi gọi `pop()`. Nhờ đó, vòng lặp kiểm tra lô có thể tiếp tục với mẫu sau.

## 4. Ba kiểu sai và ba dòng xử lý

| Kiểu sai | Dòng xử lý |
|---|---|
| Lệch cặp | `if not matches(top, ch):` (dòng 17) trả `False` nếu dấu đóng không khớp dấu mở vừa lấy ra. |
| Đóng thừa | `if not stack:` (dòng 14) trả `False` nếu không có dấu mở trước khi `pop()`. |
| Mở thừa | `return not stack` (dòng 19) trả `False` nếu hết chuỗi mà vẫn còn dấu mở. |

## 5. Số lần push, pop; Big-O

- Tối đa **n lần `push`**, khi cả n ký tự đều là dấu mở.
- Tối đa **⌊n/2⌋ lần `pop`**, vì mỗi lần `pop` cần một dấu đóng và một dấu mở đã được `push` trước đó. Ví dụ: `()` lặp ⌊n/2⌋ lần, thêm một ký tự không phải ngoặc nếu n lẻ. Hai mức tối đa không nhất thiết xảy ra trên cùng một mẫu.
- **Thời gian: O(n)** trong trường hợp xấu nhất. Hàm duyệt mỗi ký tự tối đa một lần; `append` có chi phí O(1) trung bình dồn và `pop` ở cuối danh sách có chi phí O(1).
- **Bộ nhớ phụ: O(n)** trong trường hợp xấu nhất, khi ngăn xếp chứa toàn bộ n dấu mở.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| `""` (chuỗi rỗng) | `True` | `True` |
| `"([)]"` (lệch thứ tự lồng) | `False` | `False` |
| `")("` (đóng trước khi mở) | `False` | `False` |
| `"([{x}])"` (lồng ba tầng) | `True` | `True` |
| `"([{"` (chỉ có dấu mở) | `False` | `False` |

## 7. Phản ví dụ cho cách đếm dấu ngoặc

Mẫu `([)]` có hai dấu mở và hai dấu đóng, thậm chí số lượng của từng loại cũng bằng nhau. Tuy nhiên, khi gặp `)`, dấu mở gần nhất là `[`, nên mẫu sai. Chỉ đếm không kiểm tra được thứ tự lồng nhau.
