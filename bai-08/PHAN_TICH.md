# Phân tích và thiết kế: tốc độ bốc dỡ Gemadept

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem hàng chờ | Không | `<mã> \| <cont> container` | `Lỗi: Chưa có tàu nào` |
| 2. Thêm tàu | `code` (`str`), `count_text` (`str`) | `Đã thêm <mã>` | `Lỗi: Mã tàu phải có dạng GMD và 2 chữ số`; `Lỗi: Mã tàu đã có: <mã>`; `Lỗi: Số container phải là số nguyên từ 1 đến 5000` |
| 3. Chọn giải pháp | `which` (`"1"`/`"2"`) | `Đang dùng giải pháp <1/2>` | `Lỗi: Giải pháp phải là 1 hoặc 2` |
| 4. Tìm tốc độ nhỏ nhất | `hours_text` (`str`) | Chi tiết từng tàu; `Tốc độ nhỏ nhất: <s> container/giờ, tổng <h>/<T> giờ`; `Giải pháp <g>: <k> lần kiểm tra` | `Lỗi: Số giờ phải là số nguyên từ 1 đến 10000`; `Lỗi: Chưa có tàu nào`; `Lỗi: Không thể xong <n> tàu trong <T> giờ` |
| 5. Đo so sánh | Không | Bảng `n \| giải pháp 1 (ms) \| giải pháp 2 (ms) \| kiểm tra 1 \| kiểm tra 2` | Không có |
| 6. Thoát | `"6"` | `Tạm biệt!` | Menu sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.` |

## 2. Luồng chương trình
Khởi tạo `ships = make_ships()`, mặc định giải pháp 2 -> Vòng lặp `while True`: in menu, nhận lựa chọn -> rẽ nhánh 1-6 (các thao tác nhập liệu bọc `try...except ValueError` để in `Lỗi: <thông báo>`) -> chọn `6` thì in `Tạm biệt!` và `break`.

## 3. Hai giải pháp: ý tưởng, tính đơn điệu, mã giả
- Tính đơn điệu (dữ liệu mẫu: 340, 125, 610, 90, 455): `s=50 -> 35h`, `s=89 -> 21h`, `s=90 -> 20h`, `s=305 -> 8h`, `s=610 -> 5h`, `s=1000 -> 5h`. Khi `s` tăng thì `hours_needed` không tăng.
- Đoạn tìm `[1, max_count]`: nhỏ nhất là `1` container/giờ; lớn nhất là tàu lớn nhất (`610`) vì lúc đó mọi tàu đều xong trong `1` giờ, tăng thêm không giảm được giờ.
- Giải pháp 1 (`min_speed_v1`): thử `s = 1, 2, 3, ...` đến khi `hours_needed(ships, s) <= hours`.
- Giải pháp 2 (`min_speed_v2`): tìm nhị phân trên `[1, max_count]`:
  `lo=1, hi=max_count, best=hi`; khi `lo<=hi`: `mid=(lo+hi)//2`; nếu `hours_needed(ships, mid) <= hours` thì `best=mid; hi=mid-1` ngược lại `lo=mid+1`; trả `(best, checks)`.

## 4. Giải pháp 2: bất biến, chạy tay 20 giờ
- Bất biến: `best` luôn là tốc độ khả thi (`hours_needed(ships, best) <= hours`), đáp án tối ưu nằm trong `[lo, hi]` hoặc là `best`.
- Chạy tay (`hours=20`, `[1, 610]`):
  `(1,610)->mid=305(8h,ok)->best=305,hi=304` -> `mid=152(14h,ok)->best=152,hi=151` -> `mid=76(24h,sai)->lo=77` -> `mid=114(18h,ok)->best=114,hi=113` -> `mid=95(20h,ok)->best=95,hi=94` -> `mid=85(22h,sai)->lo=86` -> `mid=90(20h,ok)->best=90,hi=89` -> `mid=87(21h,sai)->lo=88` -> `mid=88(21h,sai)->lo=89` -> `mid=89(21h,sai)->lo=90`. Dừng, trả `90`, `10` lần kiểm tra.

## 5. So sánh 5 tiêu chí và số đo

| Tiêu chí | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| Tốc độ (Big-O) | Chậm: `O(M * n)` | Rất nhanh: `O(n * log M)` |
| Bộ nhớ | `O(1)` | `O(1)` |
| Độ dễ đọc | Rất dễ | Trung bình |
| Dễ bảo trì | Khó mở rộng | Tốt |
| Phù hợp bối cảnh | Chỉ dùng dữ liệu nhỏ | Tốt cho thực tế (100.000 tàu) |

Số đo: `100 | 4.5 | 0.1 | 894 | 13` ; `200 | 7.8 | 0.1 | 876 | 13` ; `400 | 17.4 | 0.2 | 941 | 12`.
Phiên bản Python, máy đo: Python 3.14, window 11

## 6. Lựa chọn
Chọn Giải pháp 2 vì cùng kết quả chính xác với giải pháp 1, bộ nhớ đều `O(1)`, nhưng nhanh hơn rất nhiều (tối đa 13 lần kiểm tra với `M <= 5000`, đáp ứng tốt 100.000 tàu trong 3 giây).
