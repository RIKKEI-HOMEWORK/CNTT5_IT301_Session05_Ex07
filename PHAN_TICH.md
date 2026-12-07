# Phân tích lỗi: bỏ món khỏi giỏ hàng

## 1. Chạy tay pop(0) trên ["A", "B", "C"]

Trạng thái ban đầu: `_size = 3`, `_data = ["A", "B", "C"]`.
- `index = _normalize_index(0)` -> `0`, `value = "A"`.
- Vòng dịch `for j in range(0, 2)`:
  - `j = 0`: `_data[0] = _data[1]` (`"B"`) -> `["B", "B", "C"]`, `moves = 1`
  - `j = 1`: `_data[1] = _data[2]` (`"C"`) -> `["B", "C", "C"]`, `moves = 2`

Sau vòng dịch của mã hiện tại:
- `_data = ["B", "C", "C"]`
- `_size = 3` (không giảm)

**Các bước còn thiếu so với đặc tả:**
- Giảm kích thước mảng: `self._size -= 1` (từ `3` còn `2`).
- Xóa tham chiếu thừa ở ô cuối vừa bỏ trống: `self._data[self._size] = None` (đặt `_data[2] = None`).

## 2. Vì sao "Chè" vẫn trong giỏ

Khi gọi `basket.pop()` lần đầu trên giỏ 5 món (`_size = 5`, chỉ số cuối là `4` chứa `"Chè"`), `index` chuẩn hóa thành `4`, `value = "Chè"`. Vòng lặp `range(4, 4)` không chạy (`0` lượt dịch), và mã hiện tại không giảm `self._size` cũng không gán `self._data[4] = None`. Vì `items()` đọc `[self._data[j] for j in range(self._size)]` với `_size` vẫn bằng `5`, `"Chè"` ở ô `4` vẫn nằm trong giỏ và số món vẫn là `5`.

## 3. Chạy tay remove("Trà đá") (mã hiện tại)

Trạng thái trước khi gọi `remove("Trà đá")`: `_size = 5`, `_data = ["Trà đá", "Bánh mì", "Trà đá", "Chè", "Chè"]`.

| j | `_size` | `_data` sau vòng |
|---|---|---|
| 0 | 5 | `["Bánh mì", "Trà đá", "Chè", "Chè", "Chè"]` |
| 1 | 5 | `["Bánh mì", "Trà đá", "Chè", "Chè", "Chè"]` |
| 2 | 5 | `["Bánh mì", "Chè", "Chè", "Chè", "Chè"]` |
| 3 | 5 | `["Bánh mì", "Chè", "Chè", "Chè", "Chè"]` |
| 4 | 5 | `["Bánh mì", "Chè", "Chè", "Chè", "Chè"]` |

**Vì sao vòng lặp không dừng sau lần khớp đầu:** Sau khi gọi `self.pop(j)` ở nhánh `if self._data[j] == value:`, mã hiện tại không có lệnh `return` (hoặc `break`) để thoát khỏi vòng `for` và hàm `remove`.

## 4. Hai món trùng liền nhau

Giả sử giỏ có `["Phở", "Trà", "Trà", "Chè"]` (hai ly `"Trà"` liền nhau ở chỉ số `1` và `2`), gọi `remove("Trà")`:
- Nếu `pop` đã sửa đúng nhưng `remove` không dừng sau lần khớp đầu: ở `j = 1`, `"Trà"` đầu tiên bị xóa và `"Trà"` thứ hai dồn về chỉ số `1`, trong khi vòng `for` tiếp tục chạy sang `j = 2` (bỏ qua phần tử vừa dồn lên ô `1`) và xét tiếp các phần tử sau đó.
- Nếu có thêm `"Trà"` ở chỉ số tiếp theo bị dồn đúng vào ô `j` kế tiếp, vòng lặp sẽ xóa lây thêm phần tử `"Trà"` khác thay vì chỉ xóa lần xuất hiện đầu tiên.

## 5. checks, moves; Big-O

Với giỏ có $n$ phần tử:

| Món ở | `checks` | `moves` |
|---|---|---|
| đầu | 1 | $n - 1$ |
| cuối | $n$ | 0 |
| không có | $n$ | 0 (báo `ValueError`) |

- **Big-O (trường hợp xấu nhất):** $O(n)$ (phải duyệt tối đa $n$ phần tử để tìm hoặc dịch tối đa $n - 1$ tham chiếu khi xóa ở đầu).
- **Big-O (trường hợp tốt nhất):** $O(1)$ khi xóa món ở ngay cuối cùng của giỏ có $n$ phần tử (`0` lượt dịch, sau khi chuẩn hóa chỉ số về $n - 1$; lưu ý nếu tính riêng `checks` khi món ở đầu thì chỉ 1 lượt so sánh nhưng `moves` lại là $n - 1$).

## 6. Bộ dữ liệu thử

| Trường hợp | Dữ liệu thử | Kết quả mong đợi | Sau sửa |
|---|---|---|---|
| Giỏ một món | `Basket(["A"]).pop()` | Trả `"A"`, `items() == []`, `len == 0` | Đạt |
| Pop giỏ rỗng | `Basket().pop()` | Báo `IndexError` | Đạt |
| Hai món trùng liền nhau | `Basket(["A", "B", "B", "C"]).remove("B")` | `["A", "B", "C"]`, chỉ xóa lần đầu | Đạt |
| Bỏ món không có | `Basket(["A"]).remove("X")` | Báo `ValueError("không tìm thấy món")` | Đạt |
