# Phân tích lỗi: bộ đối chiếu của tính năng ghép hai dịch vụ

Mã cũ (đánh số dòng):

```python
 1 def brute(prices, budget):
 3     for i in range(len(prices)):
 4         for j in range(i, len(prices)):
 5             if prices[i] + prices[j] == budget:
 6                 return i, j
 7     return None
 8
 9 def is_valid(prices, budget, result):
11     return result == brute(prices, budget)
```

Sáu bộ dữ liệu: (1) `[]`, 500; (2) `[480]`, 960; (3) `[480, 480]`, 960; (4) `[150, 320, 480, 250, 600, 410]`, 730; (5) `[400, 100, 500, 200]`, 600; (6) `[100, 500, 300, 400]`, 500.

## 1. `brute` với bộ 2: `([480], 960)`

Chạy tay mã cũ: `i = 0`; vòng trong `range(0, 1)` cho `j = 0`: `prices[0] + prices[0] = 480 + 480 = 960 == 960` đúng → trả **`(0, 0)`**. Đáng lẽ phải trả **`None`**: bộ chỉ có một dịch vụ, không thể ghép hai dịch vụ.

**Dòng sai là dòng 4**: `for j in range(i, len(prices))` phải là `range(i + 1, len(prices))` để `j > i`, tức hai vị trí khác nhau. Lỗi này cũng làm bộ 3 `([480, 480], 960)` ra `(0, 0)` thay vì `(0, 1)`.

**Vì sao bản đối chiếu sai nguy hiểm hơn hàm cần kiểm tra sai:** bản đối chiếu là "thước đo" cho mọi hàm. Một hàm sai chỉ làm hỏng chính nó và bộ đối chiếu sẽ bắt được; còn thước sai thì mọi kết luận đều đáng ngờ: hàm đúng bị báo sai (nhóm suýt bỏ `find_hash`), và hàm sai trùng kiểu sai với thước còn có thể bị báo đúng và lọt vào sản phẩm. Lỗi lại khó thấy vì người ta tin thước hơn tin hàm đang thử.

## 2. Bộ 5: hai cặp đúng

`([400, 100, 500, 200], 600)`: vị trí (0, 3) có 400 + 200 = 600 và vị trí (1, 2) có 100 + 500 = 600.

- `brute` trả **(0, 3)**: duyệt theo thứ tự i = 0, j từ 0 đến 3: 800, 500, 900, 600 → tìm thấy ở j = 3.
- `find_hash` trả **(1, 2)**: j = 0 cần 200 (chưa có), lưu 400; j = 1 cần 500 (chưa có), lưu 100; j = 2 cần 100, có ở vị trí 1 → `(1, 2)`.

**Cả hai đều đúng**: mỗi cặp có tổng 600. Bài toán có nhiều đáp án đúng nên hai hàm đúng có thể trả hai cặp khác nhau.

**Dòng làm `find_hash` bị báo sai là dòng 11 của `is_valid`**: `return result == brute(prices, budget)` so **bằng** với kết quả của `brute`, nên `(1, 2) != (0, 3)` bị báo sai. Bộ 4 cũng vậy (`find_hash` trả (2, 3), `brute` trả (1, 5), cả hai đều có tổng 730). Cùng với lỗi `range` ở mục 1 (bộ 2, 3), đó là bốn bộ bị báo sai (2, 3, 4, 5) trong phản ánh. Phải kiểm tra kết quả có **hợp lệ** chứ không so bằng.

## 3. Ba điều kiện để cặp (i, j) hợp lệ

| Điều kiện | Kết quả sai bị loại (ví dụ trên `[400, 100, 500, 200]`, budget 600) |
|---|---|
| 1. Cả hai vị trí nằm trong list: `0 <= i` và `j < len(prices)` | `(1, 4)`: vị trí 4 ngoài list (list chỉ có chỉ số 0 đến 3); `(-1, 1)` trên `[300, 300]`: chỉ số âm bị Python hiểu là phần tử cuối nên dễ lọt, phải loại |
| 2. `i < j`: hai vị trí khác nhau và đúng thứ tự | `(0, 0)`: ghép một giá với chính nó; `(3, 0)`: thứ tự ngược |
| 3. Tổng `prices[i] + prices[j] == budget` | `(0, 1)`: 400 + 100 = 500 khác 600 |

Cả ba điều kiện đều cần: `(0, 3)` và `(1, 2)` thỏa cả ba, còn mỗi cặp sai ở trên chỉ thỏa hai điều kiện, ba điều kiện cùng lúc mới loại hết.

## 4. Khi không có cặp nào

`is_valid` vẫn phải gọi `brute`: chỉ `brute` mới cho biết **có tồn tại cặp nào không**. Nếu `brute` trả `None` thì đáp án đúng duy nhất là `None` (nên `result` phải là `None`); nếu `brute` trả một cặp thì `None` là sai (`is_valid(prices, 600, None)` phải là `False`). Không có `brute` thì không phân biệt được hai tình huống này.

Hàm cần kiểm tra trả `(0, 1)` cho list rỗng thì bị bắt ở **nhánh "`brute` không có cặp nào"**: `brute([], 500)` là `None`, nên `is_valid` trả `result is None`, mà `(0, 1)` không phải `None` → `False` (chạy thật: `is_valid([], 500, (0, 1))` là `False`).

## 5. `adjacent_only` sau khi sửa

Sau khi sửa, `adjacent_only` chỉ sai ở bộ 6. Nó qua được bộ 4 và bộ 5 vì ở đó **cặp đúng tình cờ nằm kề nhau**:

- Bộ 4: các tổng kề nhau 470, 800, 730: cặp (2, 3) = 480 + 250 = 730 kề nhau → trả `(2, 3)`, hợp lệ.
- Bộ 5: 500, 600: cặp (1, 2) = 100 + 500 = 600 kề nhau → trả `(1, 2)`, hợp lệ (dù khác (0, 3) của `brute`).
- Bộ 6 `([100, 500, 300, 400], 500)`: cặp đúng duy nhất là (0, 3) = 100 + 400, **không kề nhau**; các tổng kề là 600, 800, 700 nên nó trả `None` trong khi có đáp án: sai.

**Nếu bỏ bộ 6**: `adjacent_only` qua cả năm bộ còn lại, bộ đối chiếu báo "đạt mọi bộ" và **không phân biệt được** hàm sai này với `find_hash` (mình đã chạy kiểm chứng: `cross_check(adjacent_only, 5 bộ đầu)` ra `[]`). Bộ 6 là bộ duy nhất có cặp đúng đứng xa nhau, nên là bộ không thể thiếu.

## 6. Hai bộ dữ liệu bổ sung

- **Bắt hàm trả vị trí theo thứ tự ngược `(j, i)`:** `([300, 700], 1000)`. Cặp đúng duy nhất là vị trí 0 và 1; hàm trả `(1, 0)` bị loại bởi điều kiện `i < j`. Đây là bộ nhỏ nhất mà đáp án (0, 1) không thể nhầm với kiểu khác. (Mình thử hàm đổi `find_hash` thành `(j, i)`: bị bắt ở bộ này, và cũng bị bắt ở các bộ 3, 4, 5, 6 có sẵn.)
- **Bắt hàm ghép một giá với chính nó:** `([500, 300], 1000)`. Có 500 + 500 = 1000 nhưng chỉ có một dịch vụ giá 500; các cặp thật có tổng 800 nên đáp án đúng là `None`. Hàm sai trả `(0, 0)` bị loại (điều kiện `i < j` và vì `brute` không có cặp nào). Khác bộ 2 ở chỗ list có hơn một phần tử. (Hàm thử ghép với chính nó bị bắt ở bộ này, và ở bộ 2 và 3 có sẵn.)

## 7. Chi phí của bộ đối chiếu

Với m bộ, mỗi bộ n giá: mỗi bộ chạy hàm cần kiểm tra (`find_hash` và `adjacent_only` cỡ O(n)), rồi `is_valid` gọi `brute` một lần O(n²) (hai vòng lặp lồng nhau, n(n − 1)/2 cặp). Tổng **O(m · n²)**.

Bộ đối chiếu chỉ dùng **dữ liệu nhỏ** vì: (1) `brute` vét cạn O(n²) chậm khi n lớn (n = 100.000 thì khoảng 5 × 10⁹ cặp); (2) mục đích của nó là bắt **lỗi logic** trên nhiều tình huống biên dễ kiểm tra bằng tay (rỗng, một phần tử, hai phần tử trùng, cặp xa nhau, nhiều cặp đúng), chứ không phải đo tốc độ; (3) dữ liệu nhỏ thì kết quả có thể tính tay và kiểm lại, nên chính bản đối chiếu cũng được kiểm chứng.

## 8. Kết quả `cross_check` sau khi sửa

| Hàm | Các bộ sai |
|---|---|
| `find_hash` | không có (đạt mọi bộ) |
| `adjacent_only` | 6 |
| Hàm luôn trả `None` | 3, 4, 5, 6 (bộ 1 và 2 không có cặp nên `None` đúng) |
| Hàm luôn trả `(0, 1)` (mình thêm để kiểm tra) | 1, 2, 4, 5, 6 (chỉ đúng ở bộ 3) |

`brute` sau khi sửa cho sáu bộ: `None, None, (0, 1), (1, 5), (0, 3), (0, 3)`. `is_valid` còn từ chối kết quả không phải một cặp hai số nguyên (ví dụ `"ab"`, `(0,)`, `5`) thay vì để chương trình lỗi.

`python doi_chieu_ghep.py` in đúng 2 dòng của đề và `pytest -q` xanh cả 5 test.
