
# Phân tích và thiết kế: lượt dùng mã khuyến mãi

## 1. Input / Output

| Hàm / phương thức | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `add_code` | `code: str`, `max_uses: int` | Chuỗi thông báo thêm mã | Mã trùng: thông báo đã tồn tại; lượt < 1: thông báo không hợp lệ |
| `use` | `customer: str`, `code: str` | Chuỗi thông báo áp dụng thành công | Mã không tồn tại; khách đã dùng; mã hết lượt |
| `remaining` | `code: str` | `int`: số lượt còn lại | Mã không tồn tại trả `-1` |

## 2. Chạy tay use của kịch bản

| Lệnh | Lượt còn lại XANH50 | Các cặp (khách, mã) đã dùng | Thông báo |
|---|---:|---|---|
| Ban đầu | 2 | `{}` | |
| KH001 dùng XANH50 | 1 | `{("KH001", "XANH50")}` | Áp dụng XANH50 cho KH001 (còn 1 lượt) |
| KH001 dùng lại XANH50 | 1 | Không đổi | KH001 đã dùng mã XANH50 |
| KH002 dùng XANH50 | 0 | `{("KH001", "XANH50"), ("KH002", "XANH50")}` | Áp dụng XANH50 cho KH002 (còn 0 lượt) |
| KH003 dùng XANH50 | 0 | Không đổi | Mã XANH50 đã hết lượt |
| KH003 dùng TET2026 | 0 | Không đổi | Mã không tồn tại: TET2026 |

## 3. Thiết kế dữ liệu, khóa tuple

- `codes`: dict lưu mã và số lượt còn lại.
- `used`: set lưu các cặp `(customer, code)`.
- Tuple dùng làm khóa vì chứa cả khách và mã, không thay đổi được và có thể lưu trong set.
- Dict và set tra cứu trung bình O(1).

## 4. Thứ tự kiểm tra

Trong `use`, kiểm tra lần lượt:
1. Mã có tồn tại không.
2. Khách đã dùng mã chưa.
3. Mã còn lượt không.

Ví dụ: KH001 đã dùng mã A và mã A hết lượt. Dùng lại A phải báo `KH001 đã dùng mã A`, không phải `Mã A đã hết lượt`.

## 5. Chi phí nếu dùng list

Nếu dùng list, mỗi lần kiểm tra phải duyệt danh sách khách đã dùng. Với 100.000 yêu cầu, số phép so sánh có thể lên đến hàng tỷ. Dùng set giúp tra cứu trung bình O(1).

## 6. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| Thêm XANH50 (2), thêm lại xanh50 (5) | Thêm thành công; báo mã đã tồn tại; còn 2 lượt | |
| Thêm SANBAY (0) | Số lượt không hợp lệ: 0 | |
| KH001 dùng XANH50 rồi dùng lại bằng chữ thường | Thành công; lần hai báo đã dùng; còn 1 lượt | |
| A có 1 lượt, KH001 dùng rồi KH002 dùng | Thành công; lần hai báo hết lượt; còn 0 | |
| KH001 dùng A rồi dùng B | Cả hai lần thành công | |
| A hết lượt, KH001 đã dùng A rồi dùng lại | KH001 đã dùng mã A | |
| 100.000 yêu cầu, 80.000 khách, mã có 60.000 lượt | 60.000 lần thành công; còn 0 lượt | |

Kịch bản riêng: A có 2 lượt; KH001 dùng A, KH002 dùng A, KH001 dùng lại A, KH003 dùng A.

Kết quả dự đoán lần lượt: thành công (còn 1), thành công (còn 0), KH001 đã dùng mã A, mã A đã hết lượt.

## 7. Độ phức tạp

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `__init__` | O(1) | O(1) |
| `add_code` | O(1) trung bình | O(1) mỗi mã mới |
| `use` | O(1) trung bình | O(1) mỗi lần thành công |
| `remaining` | O(1) trung bình | O(1) |
| Tổng dữ liệu | | O(m + k) |

Trong đó m là số mã, k là số cặp khách và mã đã sử dụng.