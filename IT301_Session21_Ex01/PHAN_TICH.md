# Phân tích lỗi: ghép hai dịch vụ dùng hết voucher

## 1. Chạy tay mã hiện tại (voucher 730)

| i | j | prices[i] + prices[j] | pairs | Việc xảy ra |
|---|---|---|---|---|
| 0 | 0 | 150 + 150 = 300 | 1 | Không bằng 730 |
| 0 | 1 | 150 + 320 = 470 | 2 | Không bằng 730 |
| 0 | 2 | 150 + 480 = 630 | 3 | Không bằng 730 |
| 0 | 3 | 150 + 250 = 400 | 4 | Không bằng 730 |
| 0 | 4 | 150 + 600 = 750 | 5 | Không bằng 730 |
| 0 | 5 | 150 + 410 = 560 | 6 | Không bằng 730 |

Hàm kết thúc ở dòng return None, pairs (nằm trong vòng lặp for i) vì mới xong dịch vụ đầu tiên không khớp đã thoát hàm luôn.

## 2. Lỗi báo "không có" quá sớm
- Dòng return None, pairs bị thụt vào trong vòng for i làm hàm báo không có ngay sau dịch vụ đầu tiên.
- Lỗi trái với bước B4 của giải thuật (phải thử hết mọi cặp rồi mới kết luận không có).
- Lệnh return None, pairs phải thụt lề ra ngoài, ngang hàng với vòng for i.

## 3. Lỗi ghép một dịch vụ với chính nó
- Dòng for j in range(i, len(prices)): bắt đầu từ i nên ghép luôn dịch vụ với chính nó.
- Lỗi trái với bước B2 của giải thuật (chỉ lấy các dịch vụ đứng sau, tức từ i + 1).
- Voucher 730 không lộ lỗi này vì dịch vụ 0 có giá 150 (150 + 150 = 300 khác 730) và hàm thoát sớm ngay sau i = 0.

## 4. Chạy tay sau khi sửa (voucher 960)
Trên [150, 320, 480, 250, 600, 410]:
- i = 0 xét 5 cặp (j = 1..5): tổng 470, 630, 400, 750, 560.
- i = 1 xét 4 cặp (j = 2..5): tổng 800, 570, 920, 730.
- i = 2 xét 3 cặp (j = 3..5): tổng 730, 1080, 890.
- i = 3 xét 2 cặp (j = 4..5): tổng 850, 660.
- i = 4 xét 1 cặp (j = 5): tổng 1010.
- Tổng cộng xét 15 cặp (5 + 4 + 3 + 2 + 1), không có cặp nào bằng 960 nên trả về (None, 15).

## 5. Số cặp nhiều nhất với 40 dịch vụ
- Công thức theo n dịch vụ: n * (n - 1) // 2.
- Với 40 dịch vụ, hàm xét nhiều nhất 40 * 39 // 2 = 780 cặp.

## 6. List rỗng, một dịch vụ, hai dịch vụ cùng giá
- Với list rỗng, mã hiện tại không vào vòng for i nên bỏ qua luôn dòng return None, pairs nằm bên trong, làm hàm trả về None và gây lỗi TypeError khi giải nén combo, pairs.
- Sau khi sửa:
  - find_combo([], 500) trả về (None, 0).
  - find_combo([480], 960) trả về (None, 0).
  - find_combo([480, 480], 960) trả về ((0, 1), 1).

## 7. Độ phức tạp
- Thời gian: O(n^2) (tối đa xét n(n - 1) / 2 cặp).
- Bộ nhớ phụ: O(1) (chỉ dùng các biến đơn pairs, i, j).

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| List rỗng: find_combo([], 500) | (None, 0) | (None, 0) |
| Một dịch vụ: find_combo([480], 960) | (None, 0) | (None, 0) |
| Cặp cuối list: find_combo(PRICES, 1010) | ((4, 5), 15) | ((4, 5), 15) |
| Hai lần một giá: find_combo(PRICES, 300) | (None, 15) | (None, 15) |
| Không có cặp: find_combo(PRICES, 2000) | (None, 15) | (None, 15) |
