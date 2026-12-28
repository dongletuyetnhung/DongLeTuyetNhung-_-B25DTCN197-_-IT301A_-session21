# PHÂN TÍCH LỖI: BÁO CÁO SỐ ĐƠN THEO KHUNG GIỜ GHN

## 1. List `times` do mã hiện tại trả về

`load_times` cũ thực hiện `kho_a + kho_b`, nên nhận được:

```python
['07:05', '07:40', '08:00', '09:15', '10:00', '07:30', '08:00', '08:45', '10:00', '11:20']
```

Cặp liền kề đầu tiên vi phạm thứ tự tăng dần là `'10:00'` và `'07:30'` (phần tử thứ 5 và thứ 6): `10:00 > 07:30`.

## 2. `bisect_left(times, "08:00")` trước và sau khi sắp xếp

- Trên list chưa sắp xếp: kết quả Python là `6`.
- Trên list đã sắp xếp: kết quả là `3`.

Trong dữ liệu thật chỉ có 3 đơn trước 08:00. Kết quả `6` trên list chưa sắp xếp không phải số đơn trước 08:00. Tìm kiếm nhị phân chỉ bảo đảm tìm vị trí chèn đúng khi list đã tăng dần; với dữ liệu lộn xộn, các bước chia đôi loại bỏ nhầm vùng và kết quả không còn ý nghĩa thống kê.

## 3. Vì sao chỉ có một kho thì thứ tự đúng?

Mỗi list đầu vào đã được cam kết xếp tăng dần. Khi chỉ có một kho, hàm trả lại list đó nên thứ tự vẫn tăng dần. Khi có hai kho, phép nối đặt toàn bộ kho B sau kho A, không xen các phần tử theo thứ tự thời gian, nên list kết quả có thể không còn tăng dần.

## 4. Sau khi sửa `load_times`, lỗi đếm biên còn lại

Sau khi gộp và sắp xếp, list là:

```python
['07:05', '07:30', '07:40', '08:00', '08:00', '08:45', '09:15', '10:00', '10:00', '11:20']
```

Nếu vẫn dùng `bisect_right(times, end) - bisect_left(times, start)`, các đơn đúng giờ kết thúc bị tính vào khung trước. Ví dụ 08:00 được tính trong cả `[07:00, 08:00)` và `[08:00, 10:00]` theo cách tính cũ, làm tổng bị đếm trùng.

| Giá trị | `bisect_left` | `bisect_right` |
|---|---:|---:|
| `08:00` | 3 | 5 |
| `10:00` | 7 | 9 |
| `12:00` | 10 | 10 |

## 5. Chọn hàm bisect theo quy ước biên

Với `[start, end)`, lấy số phần tử nhỏ hơn `end` trừ số phần tử nhỏ hơn `start`, do đó dùng `bisect_left(times, end) - bisect_left(times, start)`. Cách này gồm mọi đơn đúng `start` và loại mọi đơn đúng `end`.

Nếu đổi thành `[start, end]`, cần gồm cả đơn đúng `end`, nên dùng `bisect_right(times, end) - bisect_left(times, start)`.

## 6. `sorted` và thuật toán `merge`

Gọi tổng số phần tử là `N = n + m`.

- `sorted(kho_a + kho_b)` sắp xếp toàn bộ `N` phần tử, độ phức tạp thời gian `O(N log N)`; tạo list kết quả mới.
- Vì hai list đã tăng dần, có thể dùng `merge` kiểu hai con trỏ: mỗi lần lấy phần tử nhỏ hơn ở đầu một list, sau đó nối phần còn lại. Thời gian `O(n + m)`, nhanh hơn về mặt tiệm cận; bộ nhớ list kết quả `O(n + m)`.

## 7. Độ phức tạp `count_in_window`

Hai lần tìm kiếm nhị phân, mỗi lần `O(log n)`, nên tổng thời gian là `O(log n)`. Hàm không duyệt từng đơn.

## 8. Năm bộ dữ liệu thử

| Trường hợp | Dữ liệu / khung | Kết quả mong đợi | Kết quả thực tế sau sửa |
|---|---|---|---|
| Khung rỗng | `times=['07:00','08:00','10:00']`, `[08:00, 08:00)` | `0` | `0` |
| Khung sai | `times=['08:00','10:00']`, start `10:00`, end `08:00` | `Khung giờ không hợp lệ: 10:00 - 08:00` | `Khung giờ không hợp lệ: 10:00 - 08:00` |
| List rỗng | `times=[]`, `[07:00, 12:00)` | `0` | `0` |
| Hai khung liền nhau phủ buổi | `times=['07:30','08:00','09:00','10:00']`; `[07:00,08:00)` và `[08:00,12:00)` | `1` và `3`; tổng `4` bằng độ dài list | `1` và `3`; tổng `4` |
| Giờ trùng đúng biên | `times=['08:00','08:00','10:00','10:00']`; ba khung `[07:00,08:00)`, `[08:00,10:00)`, `[10:00,12:00)` | `0`, `2`, `2`; tổng `4` | `0`, `2`, `2`; tổng `4` |

Các kết quả thực tế được xác nhận bằng `pytest -q`.

## 9. Kết luận

Sửa `load_times` để tạo list tăng dần và dùng `bisect_left` cho cả hai biên của khung `[start, end)`. Nhờ đó giờ biên không bị tính hai lần và tổng các khung liền nhau phủ toàn bộ buổi bằng tổng số đơn.
