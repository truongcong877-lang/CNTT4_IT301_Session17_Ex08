# Phân tích lỗi: chọn cách xếp

## 1. Chạy tay count_out_of_order

| k   | Cặp              | Kết quả so sánh |
| --- | ---------------- | --------------- |
| 0   | (75, 99)         | false           |
| 1   | (99, 99)         | true            |
| 2   | (99, 129)        | false           |
| 3   | (129, 149)       | false           |
| 4   | (149, prices[5]) | lỗi indexerror  |

## 2. Lỗi với giá bằng nhau

Nếu chỉ sửa phạm vi vòng lặp thành range(len(prices) - 1), với list [75, 99, 99, 129, 149], hàm sẽ đếm được 1 cặp lệch.Khi đó, choose_algorithm sẽ nhận bad = 1 và trả về gợi ý sai
Dòng gây ra lỗi: if prices[k] >= prices[k + 1]:

## 3. Lỗi với list một phần tử

với list 1 phần tử trả về "đảo list" vì nhánh if bad == len(prices) - 1: được xét trước if bad == 0: nên khớp ngay (0 == 0)

## 4. Danh sách lỗi và dữ liệu làm lộ

| Lỗi                    | Dòng                          | Dữ liệu làm lộ |
| ---------------------- | ----------------------------- | -------------- |
| duyệt quá phạm vi      | for k in range(len(prices))   | 1              |
| tính sai cặp bằng nhau | if prices[k] >= prices[k + 1] | 1, 1           |
| sai thứ tự if          | if bad == len(prices) - 1     | 1              |

## 5. List xếp ngược

đảo tốn O(n) còn sắp xếp nổi bọt tốn n(n - 1) / 2

## 6. Chi phí đo trước

count_out_of_order tốn n - 1 phép so sánh (O(n)), list rỗng tốn 0

## 7. Một cặp lệch mà vẫn tốn nhiều

List ví dụ: [10, 20, 30, 40, 50, 5]
Số phép so sánh Insertion sort: 4 phần tử giữa tốn 4 phép + phần tử cuối (5) so với 5 phần tử trước tốn 5 phép = 9 phép so sánh

## 8. Bộ dữ liệu thử

| Dữ liệu                       | Kết quả mong đợi | Kết quả sau khi sửa |
| ----------------------------- | ---------------- | ------------------- |
| []                            | 0                | 0                   |
| [120]                         | 0                | 0                   |
| [99, 99]                      | 0                | 0                   |
| [199, 99]                     | 1                | 1                   |
| [75, 99, 99, 129, 149]        | 0                | 0                   |
| [259, 99, 389, 149, 459, 129] | 3                | 3                   |
