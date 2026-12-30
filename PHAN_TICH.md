# Phân tích lỗi: gộp lịch nhiều bến

## 1. Chạy tay mã hiện tại với ba bến

Đầu vào: schedules gồm mien_dong (05:30, 09:15, 22:00), mien_tay (06:00, 13:00), an_suong (07:00, 10:30, 23:00).
Ban đầu: result = schedules[0] = ['05:30', '09:15', '22:00'].
Vòng lặp chạy với range(1, 3 - 1) = range(1, 2), tức chỉ có một vòng k = 1:

| k | Hai list đem trộn | result sau vòng |
|---|---|---|
| 1 | ['05:30', '09:15', '22:00'] và ['06:00', '13:00'] | ['05:30', '06:00', '09:15', '13:00', '22:00'] |

Bến không bao giờ được trộn là an_suong (bến cuối cùng, ở chỉ số 2), vì cận trên của range là len(schedules) - 1 nên vòng lặp dừng trước phần tử cuối.

## 2. Các giá trị k theo số bến

Với range(1, len(schedules) - 1):

- Có 1 bến: range(1, 0) -> không có giá trị k nào (0 vòng).
- Có 2 bến: range(1, 1) -> không có giá trị k nào (0 vòng).
- Có 3 bến: range(1, 2) -> k = 1.
- Có 4 bến: range(1, 3) -> k = 1, 2.

## 3. Lỗi làm đổi lịch gốc

- Khi chỉ có 1 bến, vòng lặp không chạy nên hàm trả về chính result = schedules[0] (tức board và only cùng trỏ tới một đối tượng list duy nhất). Khi bảng điện tử gọi board.append('21:00'), list gốc only cũng bị thêm '21:00'.
- Khi có từ 2 bến trở lên (và nếu vòng lặp chạy ít nhất 1 lần, tức từ 3 bến trở lên trong mã cũ), hàm merge luôn tạo và trả về một list mới hoàn toàn, nên result được gán sang list mới và không còn trỏ vào schedules[0].

## 4. Lỗi ngày nghỉ lễ và giá trị khởi đầu đúng

- Ngày nghỉ lễ (schedules = []), dòng result = schedules[0] truy cập phần tử đầu của list rỗng nên gây lỗi IndexError: list index out of range.
- Giá trị khởi đầu đúng là result = [] và duyệt qua mọi bến trong schedules (for schedule in schedules: result = merge(result, schedule)):
  - Khi schedules rỗng: vòng lặp không chạy, trả về [] (không còn IndexError).
  - Khi có 1 bến: merge([], only) tạo ra một list mới hoàn toàn, không còn trỏ chung với only.
  - Khi có nhiều bến: mọi bến kể cả bến cuối cùng đều được trộn đủ.

## 5. Các lần gọi merge sau khi sửa

Với ba bến của kịch bản (mien_dong, mien_tay, an_suong):

1. merge([], ['05:30', '09:15', '22:00']) -> 0 phép so sánh (do list trái rỗng).
2. merge(['05:30', '09:15', '22:00'], ['06:00', '13:00']) -> 4 phép so sánh (05:30 <= 06:00, 09:15 <= 06:00, 09:15 <= 13:00, 22:00 <= 13:00).
3. merge(['05:30', '06:00', '09:15', '13:00', '22:00'], ['07:00', '10:30', '23:00']) -> 7 phép so sánh (tới khi hết 5 phần tử bên trái ở 22:00 <= 23:00).

Tổng cộng: 0 + 4 + 7 = 11 phép so sánh.

## 6. Số phép so sánh của trộn lần lượt

Khi trộn hai list có độ dài a và b, số phép so sánh nhiều nhất là a + b - 1. Với k bến, mỗi bến m chuyến:
- Lần 1 trộn [] với bến 1: 0 phép so sánh.
- Các lần thứ i (từ 2 đến k) trộn (i - 1)m phần tử với m phần tử: tối đa im - 1 phép so sánh.
- Tổng số phép so sánh nhiều nhất: m * (k * (k + 1) / 2 - 1) - (k - 1).

Tính cụ thể:
- Với k = 3, m = 50: (100 - 1) + (150 - 1) = 99 + 149 = 248 phép so sánh.
- Với k = 30, m = 50: 50 * (30 * 31 / 2 - 1) - 29 = 50 * 464 - 29 = 23.171 phép so sánh.

## 7. So với nối rồi Merge sort

- Nếu nối mọi list rồi chạy Merge sort trên N = k * m phần tử, độ phức tạp thời gian là O(N log N) = O(km log(km)).
- Trong khi đó, trộn lần lượt tốn O(k^2 * m) = O(kN).
- Cách nối rồi Merge sort tốt hơn trộn lần lượt khi số bến k lớn hơn log2(km) (ví dụ với k = 30, m = 50 tức N = 1.500, N log2 N khoảng 15.800 phép so sánh, ít hơn 23.171 của trộn lần lượt).

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| Không bến: merge_all([]) | [] | [] |
| Một bến: only = ['08:00', '20:00'], board = merge_all([only]), board.append('21:00') | board == ['08:00', '20:00', '21:00'], only == ['08:00', '20:00'] | Đúng như mong đợi |
| Hai bến: merge_all([['06:00'], ['05:00']]) | ['05:00', '06:00'] | ['05:00', '06:00'] |
| Có bến rỗng ở giữa: merge_all([['05:00'], [], ['04:00', '06:00']]) | ['04:00', '05:00', '06:00'] | ['04:00', '05:00', '06:00'] |
