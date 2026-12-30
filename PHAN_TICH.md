# Phân tích lỗi: doanh thu theo khoảng ngày

## 1. Mảng cộng dồn và phép trừ hiện tại (ngày 3 đến 5)

Với `revenue = [42, 38, 51, 60, 75, 80, 47, 39, 55, 63]`:
- **Mảng cộng dồn `prefix`** (dài `11`, chỉ số `0..10`):
  `[0, 42, 80, 131, 191, 266, 346, 393, 432, 487, 550]`
- Với **"ngày 3 đến 5"**, mã hiện tại tính:
  `prefix[5] - prefix[3] = 266 - 131 = 135`
- Vì `prefix[3]` đã bao gồm tổng 3 ngày đầu (ngày 1, 2, 3), phép trừ `prefix[5] - prefix[3]` thực chất chỉ cộng `revenue[3:5]` tức là **ngày 4 và ngày 5** (`60 + 75 = 135`), **bỏ sót ngày 3** (`51`).

## 2. Đổi ngày sang vị trí

Vì ngày `d` (đếm từ 1) nằm ở chỉ số `d - 1` trong `revenue`, khoảng gồm cả hai đầu từ ngày `first_day` đến hết ngày `last_day` tương ứng với đoạn lát cắt `revenue[first_day - 1 : last_day]`:

| Trên lịch | Đoạn `revenue[lo:hi]` | Phép trừ |
|---|---|---|
| ngày 3 đến 5 | `revenue[2:5]` (`lo = 2`, `hi = 5`) | `prefix[5] - prefix[2]` (`= 266 - 80 = 186`) |
| ngày `first_day` đến `last_day` | `revenue[first_day - 1 : last_day]` (`lo = first_day - 1`, `hi = last_day`) | `prefix[last_day] - prefix[first_day - 1]` |

## 3. Khoảng một ngày

- **Vì sao mã hiện tại ra `0` với mọi khoảng một ngày?**
  Khi `first_day == last_day == d`, mã cũ tính `prefix[d] - prefix[d] == 0` với mọi `d`.
- **Sau khi sửa**, `period_total(prefix, 1, 1)` tính:
  `prefix[1] - prefix[0] = 42 - 0 = 42` (đúng bằng doanh thu ngày 1).

## 4. Không truy cập ngoài mảng

Mảng `prefix` có độ dài `n + 1` nên các chỉ số hợp lệ là từ `0` đến `n`.
Khi `1 <= first_day <= last_day <= n`:
- `0 <= first_day - 1 <= n - 1` -> chỉ số `first_day - 1` luôn nằm trong `[0, n]`.
- `1 <= last_day <= n` -> chỉ số `last_day` luôn nằm trong `[0, n]`.
-> Công thức `prefix[last_day] - prefix[first_day - 1]` **không bao giờ truy cập ngoài mảng**.
- Khi `first_day = 1`, `prefix[first_day - 1]` dùng phần tử **`prefix[0] = 0`** (phần tử mốc 0 ở đầu mảng cộng dồn).

## 5. Vì sao chậm

- **Dòng gây chậm**: dòng 18 (`prefix = build_prefix(revenue)`) đặt **bên trong** vòng lặp `for first_day, last_day in queries:` của hàm `answer_all`, nên mỗi câu hỏi lại dựng lại toàn bộ mảng cộng dồn từ đầu.
- **Số phép cộng với `20.000` ngày và `20.000` câu hỏi**:
  - **Trước khi sửa**: mỗi câu hỏi tốn `20.000` phép cộng -> tổng cộng `20.000 × 20.000 = 400.000.000` (**400 triệu** phép cộng).
  - **Sau khi sửa** (đưa `prefix = build_prefix(revenue)` ra ngoài vòng `for`): chỉ dựng mảng cộng dồn đúng 1 lần -> tổng cộng chỉ còn **`20.000` phép cộng** (kèm `20.000` phép trừ trong `period_total`), nhanh hơn hàng chục nghìn lần.

## 6. Khi dữ liệu thay đổi

Nếu doanh thu của một ngày (ví dụ ngày `k`) trong `revenue` bị sửa sau khi đã dựng `prefix`, thì các phần tử `prefix[k], prefix[k + 1], ..., prefix[n]` trở nên **lỗi thời** (vẫn giữ tổng cũ). Mọi câu hỏi có khoảng ngày chứa ngày `k` sẽ trả về **kết quả sai** nếu không dựng lại (hoặc cập nhật lại) mảng cộng dồn từ vị trí `k` trở đi.

## 7. Độ phức tạp trước và sau khi sửa

Gọi `n = len(revenue)` (số ngày) và `q = len(queries)` (số câu hỏi):
- **Trước khi sửa**:
  - Thời gian: **$O(q \cdot n)$** (vì mỗi trong `q` câu hỏi đều gọi `build_prefix` tốn $O(n)$).
  - Bộ nhớ phụ: **$O(n + q)$** (mảng `prefix` dài `n + 1` và list `lines` dài `q`).
- **Sau khi sửa**:
  - Thời gian: **$O(n + q)$** (dựng `prefix` một lần tốn $O(n)$, mỗi câu hỏi trong `q` câu trả lời trong $O(1)$).
  - Bộ nhớ phụ: **$O(n + q)$** (mảng `prefix` dài `n + 1` và list `lines` dài `q`).

## 8. Bộ dữ liệu thử

Dùng mảng mẫu `REVENUE = [42, 38, 51, 60, 75, 80, 47, 39, 55, 63]`:

| Câu hỏi | Kết quả mong đợi (cộng tay) | Kết quả sau khi sửa |
|---|---|---|
| Một ngày đầu: `(1, 1)` | `42` (`"Ngày 1 đến 1: 42 triệu đồng"`) | `"Ngày 1 đến 1: 42 triệu đồng"` (Đạt) |
| Một ngày cuối: `(10, 10)` | `63` (`"Ngày 10 đến 10: 63 triệu đồng"`) | `"Ngày 10 đến 10: 63 triệu đồng"` (Đạt) |
| Cả kỳ: `(1, 10)` | `42+38+51+60+75+80+47+39+55+63 = 550` (`"Ngày 1 đến 10: 550 triệu đồng"`) | `"Ngày 1 đến 10: 550 triệu đồng"` (Đạt) |
| Hai ngày liền nhau: `(3, 4)` | `51 + 60 = 111` (`"Ngày 3 đến 4: 111 triệu đồng"`) | `"Ngày 3 đến 4: 111 triệu đồng"` (Đạt) |
| Danh sách câu hỏi rỗng: `answer_all(REVENUE, [])` | `[]` | `[]` (Đạt) |
