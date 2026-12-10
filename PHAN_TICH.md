# Phân tích lỗi: ước lượng chi phí thao tác

## 1. Các tham chiếu phải dịch

| **Thao tác**   | **Tham chiếu phải dịch**                  | **Số lượng** | **Mã hiện tại**                  |
| -------------- | ----------------------------------------- | ------------ | -------------------------------- |
| `pop(0)`       | `B, C, D, E, F` dịch trái                 | **5**        | `n - i = 6` (sai, thừa 1)        |
| `pop(5)`       | Không có phần tử phía sau `F`             | **0**        | `n - i = 1` (sai, thừa 1)        |
| `insert(0, x)` | `A, B, C, D, E, F` dịch phải              | **6**        | `n - i - 1 = 5` (sai, thiếu 1)   |
| `insert(6, x)` | Chèn sau `F`, không phải dịch phần tử nào | **0**        | `n - i - 1 = -1` (sai, ra số âm) |

## 2. pop(-1)

Mã hiện tại kiểm tra -n <= i < n, nhưng sau đó tính trực tiếp n - i. Với n = 6, i = -1, mã tính:
6 - (-1) = 7
Đây là nguyên nhân báo 7 tham chiếu, dù pop(-1) lấy phần tử cuối và không cần dịch phần tử nào.

Theo quy tắc chỉ số âm của list, cần đổi chỉ số âm thành chỉ số tương ứng tính từ đầu:
i = i + n = -1 + 6 = 5
Sau đó áp dụng công thức pop(i):
6 - 5 - 1 = 0
Với pop(-n), chỉ số được chuẩn hóa thành 0; thao tác hợp lệ và phải dịch n - 1 tham chiếu. Chỉ số nhỏ hơn -n hoặc lớn hơn/equal n phải phát sinh đúng ValueError("chỉ số không hợp lệ").

## 3. insert(99, x)

Mã hiện tại chỉ kẹp trường hợp i > n thành n, nhưng công thức lại là n - i - 1. Với n = 6, i = 99, chỉ số được kẹp thành 6, rồi tính:
6 - 6 - 1 = -1
Kết quả âm là vô lý vì số tham chiếu phải dịch không thể âm. Khi chèn tại cuối list, không có phần tử cũ nào phải dịch.

Sau khi kẹp chỉ số thành 6, công thức đúng n - i cho kết quả:
6 - 6 = 0
Cần xử lý cả chỉ số âm giống list.insert:

- Nếu i < 0, quy đổi thành i + n, sau đó kẹp tối thiểu về 0.
- Nếu i > n, kẹp về n.
- Cuối cùng dùng công thức n - i.
  Ví dụ insert(-2, x) trên 6 phần tử: i = -2 + 6 = 4, số tham chiếu phải dịch là 6 - 4 = 2 (hai phần tử E, F).

## 4. queue_cost: vì sao gấp đôi; công thức đóng

Nó lấy chi phí của một lần pop(0) trên hàng ban đầu (n - 1 theo công thức đúng, nhưng mã cũ còn tính sai thành n) rồi nhân nguyên chi phí đó với k. Cách tính này giả định hàng luôn có n phần tử ở mọi lượt, trong khi sau mỗi lần phục vụ, hàng giảm đi một người. Do đó chi phí của các lượt sau nhỏ dần.

## 5. Hàng 200.000 người: pop(0) và đảo một lần rồi pop()

Cách 1: Lặp pop(0)
Tổng số tham chiếu phải dịch:

n(n-1)/2
Với n = 200.000: 19.999.900.000 tham chiếu.

- Một lần pop(0): O(n).
- Phục vụ hết n người bằng pop(0): O(n²).
  Cách 2: Đảo hàng một lần rồi dùng pop()
  Nếu đảo list một lần tại chỗ, sau đó phần tử cần phục vụ nằm ở cuối và mỗi lượt dùng pop():
- Đảo list: O(n), thực hiện khoảng n/2 lần hoán đổi.
- Mỗi pop() cuối list: O(1), không dịch tham chiếu.
- n lần pop(): O(n) tổng cộng.
  Vì vậy tổng thời gian là O(n), thay vì O(n²). Nếu quy đổi một lần hoán đổi thành hai lần ghi tham chiếu, thao tác đảo 200.000 phần tử cần khoảng 200.000 lượt ghi tham chiếu; các lần pop() cuối không cần dịch phần tử. Đây là mức tuyến tính, nhỏ hơn rất nhiều so với 19.999.900.000 lượt dịch của cách lặp pop(0).

## 6. Bộ dữ liệu thử

| **Dữ liệu**                                          | **Kết quả mong đợi** | **Sau khi sửa**                                    |
| ---------------------------------------------------- | -------------------- | -------------------------------------------------- |
| Chỉ số `-n`: `shift_cost("pop", 6, -6)`              | `5`                  | Chuẩn hóa `-6 + 6 = 0`; `6 - 0 - 1 = 5`            |
| Chỉ số insert rất âm: `shift_cost("insert", 6, -99)` | `6`                  | Kẹp chỉ số về `0`; `6 - 0 = 6`                     |
| `k` lớn hơn `n`: `queue_cost(5, 8)`                  | `10`                 | Chỉ phục vụ 5 người; tổng `4 + 3 + 2 + 1 + 0 = 10` |
