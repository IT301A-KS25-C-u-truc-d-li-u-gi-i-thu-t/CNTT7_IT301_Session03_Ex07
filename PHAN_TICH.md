Phân tích lỗi: số dư tiết kiệm online
1. Chạy tay balance_after(10000000, 6, 3)
Tầng (years)	Giá trị trả về	Lãi được tính trên
1	10600000	10000000
2	11200000	10000000
3	11800000	10000000


Năm 1 vẫn đúng vì số dư đầu năm bằng số tiền gửi ban đầu. Từ năm 2, code vẫn tính lãi cố định 600000 đồng nên sai lãi kép.
2. Phần ghép đúng
balance = balance_after(principal, rate, years - 1)
return balance + balance * rate // 100
Năm 1: 10000000 + 600000 = 10600000.

Năm 2: 10600000 + 636000 = 11236000.

Năm 3: 11236000 + 674160 = 11910160.
3. years = 0 và cơ sở đúng
Code cũ gọi tiếp balance_after(principal, rate, -1), rồi -2, -3,... không gặp điều kiện years == 1 nên bị RecursionError.
if years == 0:
    return principal
4. Chạy tay history(10000000, 6, 2)
- Tầng 0 trả về [10000000].
- Tầng 1 thêm 10600000 vào list nhưng trả về None vì append không trả về list.
- Tầng 2 gọi append trên None nên gây AttributeError.
5. history sau khi sửa; số lời gọi
def history(principal, rate, years):
    if years == 0:
        return [principal]
    lst = history(principal, rate, years - 1)
    balance = lst[-1]
    lst.append(balance + balance * rate // 100)
    return lst
Bản sửa không gọi balance_after mà lấy số dư cuối list để tính năm tiếp theo. Có n lời gọi đệ quy, hay n+1 lần thực thi history nếu tính cả lời gọi ban đầu. Thời gian O(n), bộ nhớ O(n).

Nếu gọi balance_after ở mỗi tầng, có n lời gọi trực tiếp và tổng n(n+3)/2 lần thực thi balance_after (tính cả tầng 0 của mỗi lần). Thời gian O(n²).
6. Làm tròn từng năm và làm tròn ở cuối
Số tiền	Lãi suất	Số năm	Làm tròn từng năm	Làm tròn ở cuối
999	7%	2	1142	1143


Năm 1: 999 + 999 * 7 // 100 = 1068.

Năm 2: 1068 + 1068 * 7 // 100 = 1142.

Nếu làm tròn ở cuối: 999 * 1072 // 1002 = 1143.

Phải làm tròn từng năm vì ngân hàng chỉ cộng phần lãi nguyên đồng vào số dư để tái tục năm sau.