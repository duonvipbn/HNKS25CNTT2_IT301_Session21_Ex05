# Phân tích lỗi: máy gom đơn đứng yên khi tra mã tuyến

## 1. Chạy tay `find_route(routes, "TD-11")`, giới hạn 5 vòng

List có chỉ số `0..5`: `BT-02`, `Q1-01`, `Q1-07`, `Q3-02`, `TD-05`, `TD-11`.
Độ dài đoạn là `hi - lo + 1`.

| Vòng | lo | hi | mid | routes[mid] | Quyết định | Độ dài đoạn sau vòng |
|---|---:|---:|---:|---|---|---:|
| 1 | 0 | 5 | 2 | Q1-07 | nhỏ hơn TD-11, đặt `lo = mid` thành 2 | 4 |
| 2 | 2 | 5 | 3 | Q3-02 | nhỏ hơn TD-11, đặt `lo = mid` thành 3 | 3 |
| 3 | 3 | 5 | 4 | TD-05 | nhỏ hơn TD-11, đặt `lo = mid` thành 4 | 2 |
| 4 | 4 | 5 | 4 | TD-05 | nhỏ hơn TD-11, `lo` vẫn là 4 | 2 |
| 5 | 4 | 5 | 4 | TD-05 | nhỏ hơn TD-11, `lo` vẫn là 4 | 2 |

Sau vòng 3 đoạn còn hai phần tử; `mid` làm tròn xuống luôn là `lo`. Đoạn không ngắn đi nữa.

## 2. Câu hỏi soát lỗi trả lời "không"

Không: “Sau mỗi vòng chưa tìm thấy, đoạn có ngắn đi ít nhất một phần tử không?”. Điều này bắt đầu từ vòng 4, tại lệnh `lo = mid` (dòng nhánh `routes[mid] < route`). `routes[mid]` đã biết nhỏ hơn mã cần tìm nên phải loại cả `mid`: `lo = mid + 1`.

## 3. Lỗi thứ hai (chỉ sửa lỗi thứ nhất, tra `AA-00`)

Giả sử chỉ đổi nhánh nhỏ hơn thành `lo = mid + 1`, còn nhánh lớn hơn vẫn là `hi = mid`. Với `AA-00`, lần theo mã cũ cho kết quả:

| Vòng | lo | hi | mid | routes[mid] | Quyết định | Độ dài đoạn sau vòng |
|---|---:|---:|---:|---|---|---:|
| 1 | 0 | 5 | 2 | Q1-07 | lớn hơn AA-00, `hi = mid` thành 2 | 3 |
| 2 | 0 | 2 | 1 | Q1-01 | lớn hơn AA-00, `hi = mid` thành 1 | 2 |
| 3 | 0 | 1 | 0 | BT-02 | lớn hơn AA-00, `hi = mid` thành 0 | 1 |
| 4 | 0 | 0 | 0 | BT-02 | lớn hơn AA-00, `hi` vẫn là 0 | 1 |
| 5 | 0 | 0 | 0 | BT-02 | lớn hơn AA-00, `hi` vẫn là 0 | 1 |

Hàm không dừng. Lỗi thứ hai là `hi = mid`; vì `routes[mid]` đã lớn hơn mã cần tìm, phải bỏ `mid` bằng `hi = mid - 1`.

## 4. Vì sao `Q1-07`, `BT-02`, `Q1-01` không bị treo

`Q1-07` trùng ngay ở vị trí giữa. Khi tìm `BT-02` và `Q1-01`, các lần cập nhật biên chưa gặp trạng thái một phần tử mà giá trị ở giữa nằm sai phía; chúng lần lượt tìm được trước khi có cơ hội lặp lại cùng `lo`, `hi`. Hai lỗi ở các nhánh biên vì thế bị che khuất bởi những trường hợp kiểm tra này.

## 5. Vì sao hàm sau khi sửa luôn dừng

Trong mỗi vòng chưa tìm thấy, `mid` nằm trong `[lo, hi]`. Nếu `routes[mid] < route`, phần tử `mid` và mọi phần tử bên trái không thể là đáp án, nên `lo = mid + 1`. Nếu `routes[mid] > route`, phần tử `mid` và mọi phần tử bên phải không thể là đáp án, nên `hi = mid - 1`. Trong cả hai trường hợp, ít nhất phần tử `mid` bị loại; độ dài `hi - lo + 1` giảm ít nhất 1. Độ dài là số nguyên không âm; cuối cùng `lo > hi` và vòng lặp kết thúc.

## 6. Số vòng nhiều nhất với 500 tuyến

Nhiều nhất 9 vòng: sau `t` lần chia đôi, số phần tử còn lại không vượt quá `ceil(500 / 2^t)`. Với 9 lần, `2^9 = 512` lớn hơn 500 nên đoạn đã rỗng hoặc đã tìm thấy; 8 lần chia đôi chưa đủ bảo đảm cho mọi trường hợp. Tương đương cận `ceil(log2(500 + 1)) = 9`.

## 7. Độ phức tạp

- Thời gian: `O(log n)` với `n = len(routes)`, do mỗi vòng loại ít nhất một nửa đoạn còn lại.
- Bộ nhớ phụ: `O(1)`, chỉ dùng các biến `lo`, `hi`, `mid`.

## 8. Bộ dữ liệu thử

Các trường hợp dưới đây đã chạy bằng `find_route` sau khi sửa:

| Bộ / dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| List rỗng: `find_route([], "Q1-01")` | `None` | `None` |
| Một tuyến, mã nhỏ hơn: `find_route(["Q1-01"], "AA-00")` | `None` | `None` |
| Một tuyến, mã lớn hơn: `find_route(["Q1-01"], "ZZ-99")` | `None` | `None` |
| Hai tuyến, tìm tuyến đầu: `find_route(["Q1-01", "Q1-07"], "Q1-01")` | `0` | `0` |
| Hai tuyến, tìm tuyến cuối: `find_route(["Q1-01", "Q1-07"], "Q1-07")` | `1` | `1` |
| Tuyến đầu: `find_route(routes, "BT-02")` | `0` | `0` |
| Tuyến cuối: `find_route(routes, "TD-11")` | `5` | `5` |
| Mã không có trong list: `find_route(routes, "Q2-04")` | `None` | `None` |
