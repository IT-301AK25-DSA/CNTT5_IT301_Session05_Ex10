# Phân tích và thiết kế: hàng chờ đơn ở bếp trung tâm

> Bài làm dùng **hàng chờ vòng (circular queue)** trên vùng lưu trữ cố định `_data = [None] * capacity`, thêm ba thuộc tính `_capacity`, `_head`, `_size`. Đã kiểm chứng: `python hang_cho_vong.py` in đúng kịch bản, `pytest -q` xanh **8/8 test**, 200.000 thao tác chạy khoảng **54 ms**.

## 1. Input / Output

| Thao tác | Đầu vào | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `KitchenQueue(capacity)` | `capacity`: số nguyên dương | Đối tượng có `_data = [None] * capacity`, `_head = 0`, `_size = 0` | `0`, `-3`, `2.5`, `"3"`, `True` → `ValueError("Sức chứa phải là số nguyên dương")` |
| `enqueue(code)` | `code`: bất kỳ | `True`; số đơn tăng 1, đơn nằm cuối hàng | Hàng đầy → `False`; `_data` và `_size` giữ nguyên |
| `dequeue()` | — | Mã đơn đầu hàng; ô vừa lấy được đặt lại `None` | Hàng rỗng → `None` |
| `peek()` | — | Mã đơn đầu hàng, không thay đổi hàng | Hàng rỗng → `None` |
| `size()` | — | Số đơn đang chờ, `int` trong `0..capacity` | — (không có bẫy) |
| `is_full()` | — | `True` khi `size() == capacity` | — (không có bẫy) |
| `to_list()` | — | `list` các đơn theo thứ tự đầu → cuối hàng | Hàng rỗng → `[]` |

Lưu ý: kiểm tra bằng `type(capacity) is not int` nên `True`/`False` (kiểu `bool`) cũng bị từ chối, dù `isinstance(True, int)` là `True`.

## 2. Thông tin cần lưu thêm; vùng lưu trữ qua từng bước của bẫy 2

Cần lưu thêm ba thông tin:

- `_capacity`: sức chứa cố định (số ô của `_data`), dùng để tính modulo.
- `_head`: **chỉ số ô đang chứa đơn đầu hàng**.
- `_size`: **số đơn đang chờ**.

Không cần lưu `_tail` riêng: ô ghi đơn mới luôn suy ra được từ `_head` và `_size`. Càng ít trạng thái càng khó lệch giữa hai con trỏ.

Bẫy 2 — hàng 3 chỗ đã đầy, lấy 2 đơn rồi thêm 2 đơn mới:

| Bước | `_data` | Đầu hàng (ô, đơn) | Số đơn |
|---|---|---|---|
| Khởi tạo | `[None, None, None]` | 0 (—) | 0 |
| `enqueue("A")` | `['A', None, None]` | 0 (A) | 1 |
| `enqueue("B")` | `['A', 'B', None]` | 0 (A) | 2 |
| `enqueue("C")` | `['A', 'B', 'C']` | 0 (A) | 3 (đầy) |
| `dequeue()` → A | `[None, 'B', 'C']` | 1 (B) | 2 |
| `dequeue()` → B | `[None, None, 'C']` | 2 (C) | 1 |
| `enqueue("D")` | `['D', None, 'C']` | 2 (C) | 2 |
| `enqueue("E")` | `['D', 'E', 'C']` | 2 (C) | 3 (đầy) |

Đơn mới **dùng lại chỗ trống ở đầu vùng** (ô 0 rồi ô 1) thay vì đẩy cả hàng sang trái. Đọc từ đầu hàng `_head = 2` rồi quay vòng: `to_list() == ['C', 'D', 'E']` — đơn cũ C vẫn trước, đơn mới D, E theo sau.

## 3. Công thức ô ghi và ô đầu hàng

Với hàng đang có `_size` đơn bắt đầu ở `_head`:

- **Ô ghi đơn mới (cuối hàng):** `tail = (_head + _size) % _capacity`
- **Ô của đơn đứng đầu:** `_head`; đơn thứ `k` (0-based, tính từ đầu hàng) nằm ở `(_head + k) % _capacity`
- **Sau khi lấy một đơn:** `_head = (_head + 1) % _capacity`, `_size -= 1`, ô vừa lấy gán `None`

**Cách "quay về đầu vùng":** dùng phép chia lấy dư `% _capacity`. Khi `_head + _size` chạm `_capacity`, modulo đưa chỉ số về `0`; khi `_head` đang ở ô cuối, `_head + 1` thành `capacity` → `% capacity` = `0`. Nhờ vậy không cần câu `if` nào, và chỉ số luôn nằm trong `[0, capacity-1]`.

Bất biến của hàng: `0 <= _size <= _capacity`; các ô đang dùng là `_head, (_head+1) % cap, ..., (_head+_size-1) % cap`; mọi ô còn lại là `None`; khi đầy, ô ghi trùng `_head`.

### Nếu sau này được cấp thêm bộ nhớ (tự mở rộng)

Khi `_size == _capacity` mà vẫn muốn nhận thêm, cấp vùng mới gấp đôi rồi chép **theo thứ tự hàng**, không chép nguyên khối mảng cũ:

```python
new_data = [None] * (2 * self._capacity)
for k in range(self._size):
    new_data[k] = self._data[(self._head + k) % self._capacity]
self._data = new_data
self._capacity *= 2
self._head = 0
```

Ví dụ: `_data = ['D', 'E', 'C']`, `_head = 2`, `_size = 3`, mở rộng lên 6 → chép lần lượt C, D, E vào ô 0, 1, 2 → `['C', 'D', 'E', None, None, None]`, `_head = 0`. Nếu chép thẳng `data[0:capacity]` thì thứ tự thành D, E, C — sai. Chi phí chép O(size), nhưng vì nhân đôi dung lượng nên chi phí khấu trừ trung bình của `enqueue` vẫn O(1).

## 4. So với list và `pop(0)`

- `pop(0)` lấy ô 0 rồi **dồn toàn bộ phần tử còn lại sang trái**: hàng `k` đơn phải dịch `k - 1` tham chiếu → O(k) mỗi lần lấy.
- Hàng 50 chỗ, lấy 200.000 đơn: mỗi lần dịch tối đa 49 tham chiếu → `200.000 × 49 ≈ 9,8 triệu` tham chiếu (kịch bản chạy thử giữ khoảng 40 đơn nên thực tế ~8 triệu). Tổng là O(n·capacity) — đúng kiểu "thiết bị chậm dần khi hàng dài".
- Hàng chờ vòng: **0 tham chiếu phải dịch**; mỗi thao tác chỉ tốn vài phép cộng/mod → 200.000 thao tác đo được khoảng **54 ms**, O(n).
- Bộ nhớ: list co giãn, `append` có thể khiến Python cấp thêm vùng nhớ; hàng vòng cấp đúng `capacity` ô một lần và không bao giờ cấp thêm.

| Tiêu chí | list + `pop(0)` | Hàng chờ vòng |
|---|---|---|
| Thời gian một lần `dequeue` | O(k) | O(1) |
| Tổng 200.000 lần lấy (hàng ~50) | ~9,8 triệu tham chiếu dịch | 0 |
| Bộ nhớ | Co giãn, có thể vượt capacity | Cố định đúng capacity |
| Thứ tự đơn | Đúng | Đúng |

## 5. Bộ dữ liệu thử

Kết quả mong đợi được tính tay trước khi chạy; cột cuối là kết quả chạy thật của bài làm.

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| **Bẫy 1:** `Q(2)`; `enqueue` A, B, C; `dequeue` 3 lần; `peek`; `to_list` | `[True, True, False]`; lấy được `A`, `B`, rồi `None`; `peek → None`; `[]` | Đúng: `[True, True, False]`, `A, B, None, None`, `[]` |
| **Bẫy 2:** `Q(3)` thêm A, B, C; `dequeue` 2 lần; thêm D, E; `to_list`; `is_full` | `['C', 'D', 'E']`; `True`; `_head = 2` | Đúng: `['C', 'D', 'E']`, `True`, `_head = 2` |
| **Bẫy 3:** `Q(1)` lặp 5 lần: `enqueue(k)`; `enqueue(99)`; `dequeue()` | Mỗi vòng: `True`, `False`, rồi trả đúng `k` | Đúng cả 5 vòng |
| **Bẫy 4:** `Q(3)` thêm A rồi `dequeue`; kiểm tra mọi ô `_data` | `all(x is None for x in _data) == True` | Đúng: `True` |
| **Bẫy 5:** `Q(50)` 200.000 lượt thêm, cứ `size > 40` thì lấy; `to_list`; thời gian | 40 đơn cuối `199960..199999`, đầu hàng `GF199960`, dưới 1 giây | Đúng: 199.960 đơn đã nấu, 40 đơn chờ, `GF199960`, ~54 ms |
| **Capacity sai:** `0`, `-3`, `2.5`, `"3"`, `True` | `ValueError("Sức chứa phải là số nguyên dương")` | Đúng cả 5 giá trị |
| **Quay vòng nhiều:** `Q(3)` lặp 10.000 cặp `enqueue`/`dequeue` | Hàng luôn rỗng sau mỗi cặp: `size() == 0`, `to_list() == []` | Đúng: `0`, `[]` |

## 6. Độ phức tạp

| Thao tác | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `KitchenQueue(capacity)` | O(capacity) — tạo mảng `None` | O(capacity) |
| `enqueue(code)` | O(1) — một phép gán + modulo | O(1) |
| `dequeue()` | O(1) — đọc, gán `None`, tiến `_head` | O(1) |
| `peek()` | O(1) | O(1) |
| `size()`, `is_full()` | O(1) | O(1) |
| `to_list()` | O(size) — duyệt đúng các đơn đang chờ | O(size) cho list trả về |

Tổng bộ nhớ của hàng là **O(capacity)**, cố định suốt vòng đời đối tượng, không bao giờ cấp thêm. So với `list + pop(0)` (O(k) mỗi lần lấy, bộ nhớ co giãn), hàng chờ vòng giữ mọi thao tác chính ở O(1) đúng như yêu cầu nghiệp vụ.
