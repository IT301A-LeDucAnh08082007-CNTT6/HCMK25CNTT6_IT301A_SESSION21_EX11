# Phân tích và thiết kế: cước theo vùng và khối lượng

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
| --- | --- | --- | --- |
| `table_error` | `limits: list[int]`, `fees: list[int]` | `None` | `"số mức cước phải nhiều hơn số ngưỡng một"` hoặc `"ngưỡng phải dương và tăng dần"` |
| `quote` | `zone: str`, `weight: int`, `tables: dict[str, tuple[list[int], list[int]]]` | `int` (cước đồng) | Chuỗi thông báo lỗi vùng, khối lượng hoặc bảng cước lỗi |
| `quote_many` | `orders: list[tuple[str, str, int]]`, `tables: dict` | `list[str]` gồm các dòng đơn hợp lệ và dòng `"Tổng cước: <tổng>"` | Đơn lỗi in `"<mã> \| lỗi: <thông báo>"` và không cộng vào tổng; `orders = []` trả `["Tổng cước: 0"]` |

## 2. Chọn `bisect_left` hay `bisect_right`

- Chọn **`bisect_left`** vì quy tắc "đến ngưỡng" bao gồm cả giá trị bằng ngưỡng: khi `weight == limits[i]`, `bisect_left` trả về `i` (đúng mức của ngưỡng đó), còn `weight == limits[i] + 1` trả về `i + 1` (mức trên). Ngược lại, `bisect_right` sẽ đẩy `weight == limits[i]` sang `i + 1`.

| Gam (liên tỉnh) | `bisect_left` | `bisect_right` | Cước đúng |
| --- | --- | --- | --- |
| 500 | 0 (`32000`) | 1 (`37000`) | 32000 |
| 501 | 1 (`37000`) | 1 (`37000`) | 37000 |
| 3000 | 3 (`52000`) | 4 (`68000`) | 52000 |
| 3001 | 4 (`68000`) | 4 (`68000`) | 68000 |

## 3. Bảng lỗi `[500, 500, 2000]`

- Với `limits = [500, 500, 2000]` và `fees = [22000, 27000, 33000, 45000]`:
  - `bisect_left(limits, 500)` trả về chỉ số `0` -> `22000`.
  - `bisect_left(limits, 700)` trả về chỉ số `2` -> `33000` (bỏ qua mức `27000` ở chỉ số `1`).
- **Lý do sai ý nghĩa:** `bisect` vẫn chạy tìm kiếm nhị phân trên mảng không giảm và trả về một chỉ số hợp lệ, nhưng ngưỡng `500` bị lặp khiến khoảng `(500, 500]` rỗng, làm mức cước `27000` không bao giờ được áp dụng và các kiện trên `500` gam bị nhảy cóc lên mức `33000`.

## 4. Thiết kế `quote` và lưu đồ

Các bước xử lý của `quote(zone, weight, tables)`:
- **B1:** Chuẩn hóa tên vùng `norm_zone = normalize(zone)`. Nếu `norm_zone` không có trong `tables`, trả về `"Vùng không hợp lệ: <norm_zone>"`.
- **B2:** Nếu `weight <= 0`, trả về `"Khối lượng không hợp lệ: <weight>"`.
- **B3:** Lấy `(limits, fees) = tables[norm_zone]`, gọi `err = table_error(limits, fees)`. Nếu `err` khác `None`, trả về `"Bảng cước lỗi (<norm_zone>): <err>"`.
- **B4:** Tính `idx = bisect_left(limits, weight)` và trả về `fees[idx]`.

```mermaid
flowchart TD
    A["Bắt đầu quote(zone, weight, tables)"] --> B["norm_zone = normalize(zone)"]
    B --> C{"norm_zone in tables?"}
    C -- "Không" --> D["Trả: Vùng không hợp lệ"]
    C -- "Có" --> E{"weight > 0?"}
    E -- "Không" --> F["Trả: Khối lượng không hợp lệ"]
    E -- "Có" --> G["err = table_error(limits, fees)"]
    G --> H{"err is None?"}
    H -- "Không" --> I["Trả: Bảng cước lỗi"]
    H -- "Có" --> J["idx = bisect_left(limits, weight)"]
    J --> K["Trả fees[idx]"]
```

## 5. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
| --- | --- | --- |
| `quote("Nội thành", 500, TABLES)` (Bẫy 1 - đúng ngưỡng) | `22000` | `22000` |
| `quote("liên tỉnh", 3001, TABLES)` (Bẫy 1 - ngưỡng + 1) | `68000` | `68000` |
| `quote(" ngoại thành ", 3000, TABLES)` (Bẫy 2 - khoảng trắng, hoa thường) | `42000` | `42000` |
| `quote("hải đảo", 800, TABLES)` (Bẫy 2 - vùng lạ) | `"Vùng không hợp lệ: hải đảo"` | `"Vùng không hợp lệ: hải đảo"` |
| `quote("nội thành", 700, broken)` với ngưỡng `[500, 500, 2000]` (Bẫy 3) | `"Bảng cước lỗi (nội thành): ngưỡng phải dương và tăng dần"` | `"Bảng cước lỗi (nội thành): ngưỡng phải dương và tăng dần"` |
| `quote("nội thành", 0, TABLES)` (Bẫy 4 - khối lượng 0) | `"Khối lượng không hợp lệ: 0"` | `"Khối lượng không hợp lệ: 0"` |
| `quote_many([], TABLES)` (Bẫy 4 - list đơn rỗng) | `["Tổng cước: 0"]` | `["Tổng cước: 0"]` |

## 6. Độ phức tạp và kiểm tra bảng một lần

- Với `m` đơn hàng và `k` ngưỡng mỗi bảng:
  - Mỗi lần gọi `quote`: `table_error` mất $O(k)$, `bisect_left` mất $O(\log k)$, nên một đơn mất $O(k)$.
  - `quote_many` cho `m` đơn mất **$O(m \cdot k)$** thời gian và **$O(m)$** bộ nhớ cho danh sách kết quả.
- **Có làm chậm không?** Với `k` nhỏ (3–5 ngưỡng), `100.000` đơn vẫn chạy dưới 2 giây. Tuy nhiên, nếu `k` lớn, kiểm tra lại bảng ở mỗi đơn là dư thừa.
- **Đề xuất:** Trong `quote_many`, có thể kiểm tra `table_error` một lần cho mỗi vùng có trong `tables` (lưu kết quả vào dict `zone_errors`), sau đó mỗi đơn chỉ tra `bisect_left` với độ phức tạp $O(\log k)$, giảm tổng thời gian xuống $O(Z \cdot k + m \log k)$ (với $Z$ là số vùng).
