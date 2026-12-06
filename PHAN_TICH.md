# Phân tích và thiết kế: giá cổ phiếu SSI

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Thêm giá | Chuỗi nhập; phải chuyển được thành số nguyên trong khoảng 1.000 đến 10.000.000 | `Đã thêm phiên <số phiên>.` | `Lỗi: Giá phải là số nguyên từ 1.000 đến 10.000.000` |
| 2. Xem k phiên gần nhất | Số nguyên dương k | Danh sách k hoặc tất cả giá nếu k lớn hơn số phiên; `Trung bình <số giá lấy được> phiên: <giá>đ` | k bằng 0, âm, rỗng hoặc không phải số: `Lỗi: Số phiên phải là số nguyên dương` |
| 3. Mua/bán tốt nhất | Không nhập thêm; dùng list giá hiện tại | `Mua phiên <a>, bán phiên <b>: lãi <tiền> mỗi cổ phiếu.` | Không có lãi: `Không có cách mua bán nào có lãi.` |
| 4. Đo hiệu năng | Không nhập thêm | Ba dòng số đo tại n=50.000, 100.000, 200.000 | Không có bẫy dữ liệu; dữ liệu đo được sinh nội bộ |
| 5. Thoát | Không nhập thêm | `Lưu ý: số liệu chỉ để học, không phải khuyến nghị đầu tư. Tạm biệt!` | |

Menu nhập 1-5: lựa chọn ngoài khoảng hoặc không phải chữ số in
`Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.

## 2. Luồng chương trình

**Mã giả:**

```text
1. Tạo list prices bằng make_prices()
2. Lặp:
   a. In menu.
   b. Đọc lựa chọn.
   c. Nếu 1: đọc text, gọi add_price; bắt ValueError rồi in lỗi.
   d. Nếu 2: đọc k, kiểm tra số nguyên dương; lấy k phần tử cuối,
      tính tổng // số phần tử và in theo money().
   e. Nếu 3: duyệt best_trade(prices), in kết quả hoặc thông báo không có lãi.
   f. Nếu 4: gọi benchmark(SIZES), in bảng.
   g. Nếu 5: in lời nhắn và kết thúc vòng lặp.
   h. Lựa chọn khác: in thông báo không hợp lệ.
```

## 3. Thử mọi cặp và một lượt duyệt

| Cách | Số phép so sánh | Big-O | Ước tính 500.000 phiên |
|---|---|---|---|
| Thử mọi cặp | n(n-1)/2 cặp mua-bán ≈ 124.999.750.000 cho n=500.000 | O(n²) thời gian, O(1) bộ nhớ phụ | Không phù hợp thực tế; 500.000 phiên không thể hoàn thành trong một giây |
| Một lượt | Mỗi phiên sau phiên đầu cần một so sánh với mức thấp nhất: n-1 lượt, với một vài cập nhật min/best | O(n) thời gian, O(1) bộ nhớ phụ | Khoảng 499.999 bước duyệt; kiểm tra thực tế hoàn thành dưới 1 giây |

Chạy tay trên 10 phiên mẫu:

| Phiên | Giá | Phiên thấp nhất đến đây | Lãi tốt nhất |
|---|---|---|---|
| 1 | 97.500 | 97.500 | Không có |
| 2 | 98.200 | 97.500 | 700 |
| 3 | 96.800 | 96.800 | 700 |
| 4 | 95.400 | 95.400 | 700 |
| 5 | 99.100 | 95.400 | 3.700 |
| 6 | 101.300 | 95.400 | 5.900 |
| 7 | 100.200 | 95.400 | 5.900 |
| 8 | 102.800 | 95.400 | 7.400 |
| 9 | 101.900 | 95.400 | 7.400 |
| 10 | 103.500 | 95.400 | 8.100 |

Kết quả cuối là mua phiên 4, bán phiên 10, lãi 103.500 - 95.400 = 8.100đ.
Tại mỗi phiên sau, chương trình giữ phiên có giá thấp nhất xuất hiện trước hoặc bằng hiện tại làm ứng viên mua.

## 4. Số đo trên máy của bạn

Phiên bản Python, máy đo:

| n | best_trade (ms) | getsizeof (byte) |
|---|---|---|
| 50.000 | 5.09 | 444.376 |
| 100.000 | 10.36 (x2.03) | 800.984 (x1.80) |
| 200.000 | 22.84 (x2.21) | 1.624.056 (x2.03) |

Máy đang dùng Python 3.14; số đo trên máy Windows này được lấy bằng `benchmark(..., number=5)`.
Các lần n gấp đôi cho thấy thời gian `best_trade` tăng gần tuyến tính (khoảng 2.03 lần và 2.21 lần).
`sys.getsizeof(prices)` chỉ tính kích thước của đối tượng list và vùng lưu tham chiếu trong list;
nó không tính đầy đủ kích thước các đối tượng số nguyên mà list tham chiếu tới. Mỗi phần tử trong list là tham chiếu,
vì vậy giá trị `getsizeof` làm cơ sở so sánh bộ nhớ khung list chứ không phải tổng heap memory của cả các số.
