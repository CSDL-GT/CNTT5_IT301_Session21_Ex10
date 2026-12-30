# Phân tích và thiết kế: ghép hai phòng vừa đúng ngân sách cho đoàn

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
| --- | --- | --- | --- |
| `sort_rooms` | `rooms`: `list[tuple[str, int]]` | `list[tuple[str, int]]` mới xếp tăng dần theo `(giá, mã phòng)` | Không sửa `rooms`; rỗng -> `[]`; 1 phòng -> bản sao 1 phần tử |
| `find_pair` | `sorted_rooms`: `list[tuple[str, int]]`, `budget`: `int` | `((lo, hi), steps)` với `lo < hi` | Rỗng/1 phòng/không khớp: `(None, steps)` với `steps <= max(0, n - 1)` |
| `pair_rooms` | `rooms`: `list[tuple[str, int]]`, `budget`: `int` | `str`: `"Ngân sách <b>: <mã1> (<giá1>) + <mã2> (<giá2>), <k> bước"` | Không khớp / rỗng / 1 phòng: `"Ngân sách <b>: không ghép được, <k> bước"` |
| `pair_many` | `rooms`: `list[tuple[str, int]]`, `budgets`: `list[int]` / iterable | `list[str]` theo đúng thứ tự `budgets` | `budgets` rỗng -> `[]`; `rooms` rỗng -> mỗi ngân sách `0 bước` |

## 2. Giải thuật find_pair và lưu đồ

* **B1:** Khởi tạo `lo = 0`, `hi = len(sorted_rooms) - 1`, `steps = 0`.
* **B2:** Nếu `lo >= hi`, chuyển sang **B6**.
* **B3:** Tính `total = sorted_rooms[lo][1] + sorted_rooms[hi][1]`, tăng `steps += 1`.
* **B4:** Nếu `total == budget`, trả về `((lo, hi), steps)`.
* **B5:** Nếu `total > budget`, giảm `hi -= 1`; ngược lại (`total < budget`), tăng `lo += 1`. Quay lại **B2**.
* **B6:** Trả về `(None, steps)`.

```text
[Bắt đầu] -> lo=0, hi=len-1, steps=0
     |
     v
<lo < hi?> --Không--> [Trả (None, steps)]
     | Có
     v
total = giá[lo] + giá[hi]; steps += 1
     |
     v
<total == budget?> --Có--> [Trả ((lo, hi), steps)]
     | Không
     v
<total > budget?> --Có--> hi -= 1 --+
     | Không                          |
     v                                |
  lo += 1 ----------------------------+
     |
     +-----> Quay lại <lo < hi?>
```

## 3. Chạy tay ngân sách 1310

`sorted_rooms = [("P102", 450), ("P305", 520), ("P204", 610), ("P101", 700), ("P407", 780), ("P306", 890), ("P203", 950)]`, `budget = 1310`:

| Bước | lo | hi | Tổng | So với ngân sách | Dịch |
| --- | --- | --- | --- | --- | --- |
| 1 | 0 | 6 | 1400 | `> 1310` | `hi -= 1` (còn 5) |
| 2 | 0 | 5 | 1340 | `> 1310` | `hi -= 1` (còn 4) |
| 3 | 0 | 4 | 1230 | `< 1310` | `lo += 1` (còn 1) |
| 4 | 1 | 4 | 1300 | `< 1310` | `lo += 1` (còn 2) |
| 5 | 2 | 4 | 1390 | `> 1310` | `hi -= 1` (còn 3) |
| 6 | 2 | 3 | 1310 | `== 1310` | Dừng, trả `((2, 3), 6)` |

## 4. Vì sao bỏ được một đầu; ví dụ chưa xếp cho kết quả sai

* Khi `sorted_rooms[lo][1] + sorted_rooms[hi][1] > budget`, mọi phòng ở chỉ số `i` với `lo <= i < hi` đều có giá `>= sorted_rooms[lo][1]`, nên `sorted_rooms[i][1] + sorted_rooms[hi][1] >= total > budget`. Do đó phòng ở `hi` không thể ghép với bất kỳ phòng nào còn lại và bị loại.
* Câu phụ thuộc vào tính đã xếp: *"mọi phòng ở chỉ số `i` với `lo <= i < hi` đều có giá `>= sorted_rooms[lo][1]`"*.
* **Ví dụ chưa xếp sai:** `rooms = [("A", 900), ("B", 300), ("C", 600)]`, `budget = 900`: `lo=0, hi=2` tổng `1500 > 900` -> `hi=1` (`300`), tổng `1200 > 900` -> `hi=0` dừng -> báo không ghép được dù `("B", 300) + ("C", 600) = 900`.

## 5. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
| --- | --- | --- |
| `rooms=[], budget=1400` | `Ngân sách 1400: không ghép được, 0 bước` | Khớp |
| `rooms=[("P501", 700)], budget=1400` | `Ngân sách 1400: không ghép được, 0 bước` | Khớp |
| `rooms=[("P501", 700), ("P502", 700)], budget=1400` | `Ngân sách 1400: P501 (700) + P502 (700), 1 bước` | Khớp |
| `rooms=kịch bản, budgets=[1310, 1400, 1040, 2000]` | 4 dòng đúng như kịch bản | Khớp |
| `find_pair(rooms_chưa_xếp, 900)` | Có thể bỏ sót cặp hợp lệ | Khớp (chứng minh bẫy 1) |
| `rooms=kịch bản`, kiểm tra `rooms[0]` sau gọi | `('P101', 700)` | Khớp |

## 6. Độ phức tạp

* `pair_many` với $n$ phòng và $q$ ngân sách:
  * **Thời gian:** $O(n \log n + q \cdot n)$ (xếp bản sao một lần $O(n \log n)$, mỗi truy vấn hai con trỏ $O(n)$).
  * **Không gian phụ:** $O(n)$ cho bản sao `sorted_rooms` (ngoài danh sách kết quả $O(q)$).
* **So sánh:**
  * Xếp lại trong từng yêu cầu: $O(q \cdot n \log n)$, chậm hơn khi $q$ lớn.
  * Vét cạn hai vòng lặp: $O(q \cdot n^2)$, không đáp ứng 20.000 phòng × 100 ngân sách.