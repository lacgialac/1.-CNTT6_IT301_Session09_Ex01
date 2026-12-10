# PHÂN TÍCH LỖI – BoxStack (chồng thùng hàng Tiki)

## 1. Chạy tay kịch bản với mã hiện tại

| Thao tác | `_items` sau thao tác | Giá trị trả về |
|---|---|---|
| `push("TH01")` | `["TH01"]` | — |
| `push("TH02")` | `["TH01", "TH02"]` | — |
| `push("TH03")` | `["TH01", "TH02", "TH03"]` | — |
| `peek()` | không đổi | `TH01` (`_items[0]`) |
| `pop()` | `["TH02", "TH03"]` | `TH01` (`pop(0)`) |
| `peek()` | không đổi | `TH02` |
| `pop()` | `["TH03"]` | `TH02` |
| `pop()` | `[]` | `TH03` |
| `is_empty()` | `[]` | `True` |
| `peek()` | `[]` | lỗi `list index out of range` |

Mã hiện tại coi **phần tử đầu list (`_items[0]`) là "trên cùng"**, tức thùng đặt đầu tiên (thực tế nằm ở đáy chồng).

## 2. Đỉnh ở đầu hay cuối list? Vì sao push và pop phải cùng một đầu?

Mã hiện tại: `push` dùng `append` (làm việc ở **cuối**), còn `pop`/`peek` làm việc ở **đầu** (`pop(0)`, `_items[0]`). Hai thao tác ở hai đầu khác nhau nên phần tử đặt vào đầu tiên lại là phần tử lấy ra đầu tiên: đó là hàng đợi (FIFO), không phải ngăn xếp.

LIFO đòi hỏi `push`, `pop`, `peek` cùng làm việc ở **một đầu** (đỉnh). Khi đó phần tử vào sau cùng luôn nằm ở đỉnh nên ra trước. Sau khi sửa, đỉnh đặt ở **cuối** list.

## 3. Chi phí `pop()` và Big-O

- Mã cũ: `list.pop(0)` phải **dịch n − 1 tham chiếu** sang trái cho chồng n thùng → O(n) mỗi lần.
- Lấy hết chồng: (n − 1) + (n − 2) + … + 0 = n(n − 1)/2 lần dịch → **O(n²)**. Với n = 100.000 là khoảng 5 tỉ lần dịch.
- Sau khi sửa (`list.pop()` ở cuối): không dịch gì → **O(1)** mỗi lần (O(1) khấu hao cho `push`); lấy hết chồng **O(n)**. Đo thực tế: lấy hết 100.000 thùng mất khoảng 0,01 giây (< 0,5 giây).

| | push | pop | peek | lấy hết n thùng |
|---|---|---|---|---|
| Trước | O(1) | O(n) | O(1) | O(n²) |
| Sau | O(1) | O(1) | O(1) | O(n) |

## 4. Vì sao `peek()` trên chồng rỗng báo `list index out of range`?

`peek` truy cập thẳng `self._items[0]` mà không kiểm tra; list rỗng không có phần tử index 0 nên Python tự báo `IndexError("list index out of range")`. Sửa theo đặc tả: kiểm tra trước, rồi mới trả về đỉnh:

```python
def peek(self):
    if self.is_empty():
        raise IndexError("ngăn xếp rỗng")
    return self._items[-1]
```

## 5. Các thứ tự lấy ra có thể với 3 thùng (xếp TH01, TH02, TH03 theo thứ tự đó)

Khi xếp và lấy xen kẽ, có 5 thứ tự:

| Thứ tự lấy ra | Chuỗi thao tác |
|---|---|
| TH01, TH02, TH03 | push, pop, push, pop, push, pop |
| TH01, TH03, TH02 | push, pop, push, push, pop, pop |
| TH02, TH01, TH03 | push, push, pop, pop, push, pop |
| TH02, TH03, TH01 | push, push, pop, push, pop, pop |
| TH03, TH02, TH01 | push, push, push, pop, pop, pop |

Thứ tự **TH01, TH02, TH03 xảy ra được, nhưng chỉ khi nhân viên lấy xen kẽ ngay sau mỗi lần xếp** (push, pop, push, pop, push, pop). Nếu xếp cả ba rồi mới lấy thì chỉ ra được TH03, TH02, TH01; mã cũ cho TH01, TH02, TH03 trong kịch bản này là sai. Thứ tự **không thể** có là TH03, TH01, TH02.

## 6. Bốn bộ dữ liệu thử

| Bộ | Thao tác | Kết quả mong đợi |
|---|---|---|
| Chồng rỗng | `peek()`; `pop()`; `is_empty()`; `size()` | `IndexError("ngăn xếp rỗng")` ở `peek` và `pop`; `True`; `0` |
| Chồng 1 thùng | `push("A")`; `peek()`; `pop()`; `is_empty()` | `A`; `A`; `True` |
| Push sau khi đã pop | `push("A")`; `push("B")`; `pop()`; `push("C")`; `peek()`; `pop()`; `pop()` | `B`; `C`; `C`; `A` |
| `peek` liên tiếp hai lần | `push("A")`; `push("B")`; `peek()`; `peek()`; `size()` | `B`; `B`; `2` (peek không lấy thùng ra) |

## 7. Nếu cài bằng chuỗi nút: đỉnh ở head hay tail?

Nên đặt đỉnh ở **head**. `push` = thêm node vào đầu, `pop` = bỏ node đầu, `peek` = đọc head: cả ba đều **O(1)**. Nếu đặt đỉnh ở tail, `pop` phải tìm node đứng trước tail (danh sách đơn không có con trỏ lùi) nên mất O(n) mỗi lần, tái hiện lại lỗi chậm hiện nay.

Máy quét **không phải sửa gì**: nó chỉ gọi `push`, `pop`, `peek`, `is_empty`, `size` (giao diện ngăn xếp), không phụ thuộc cách cài đặt bên trong.
