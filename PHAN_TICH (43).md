# Phân tích và thiết kế: lọc sản phẩm theo giá Nguyễn Kim

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
| --- | --- | --- | --- |
| 1\. Xem danh mục | Không có (chọn 1) | Danh sách k. mã \| tên \| giá và Có <n> sản phẩm | Danh mục rỗng: Có 0 sản phẩm |
| 2.1. Lọc trong khoảng \[từ, đến\] | low_text, high_text (str số nguyên 0..200.000.000, có thể có dấu .) | Các sản phẩm có low <= giá <= high (tính cả 2 đầu) và Có <n> sản phẩm | low > high: Lỗi: Khoảng giá không hợp lệ: <từ> - <đến>; không có SP: Có 0 sản phẩm; sai giá: Lỗi: Giá phải là số nguyên từ 0 đến 200000000 |
| 2.2. Lọc dưới mức giá | price_text (str) | Các sản phẩm có giá < price và Có <n> sản phẩm | Không có SP: Có 0 sản phẩm; sai giá: Lỗi: Giá phải là số nguyên từ 0 đến 200000000 |
| 2.3. Lọc từ mức giá trở lên | price_text (str) | Các sản phẩm có giá >= price và Có <n> sản phẩm | Không có SP: Có 0 sản phẩm; sai giá: Lỗi: Giá phải là số nguyên từ 0 đến 200000000 |
| 2.4. Quay lại | Chọn 4 | Quay về menu chính | Nhập ngoài 1-4: Lỗi: Lựa chọn lọc phải từ 1 đến 4 |
| 3\. Gợi ý theo ngân sách | budget_text (str) | Vừa túi tiền nhất: ... (giá <= budget đắt nhất) và Rẻ nhất vượt ngân sách: ... (giá > budget rẻ nhất) | Không có ở bên nào in không có ở dòng đó; danh mục rỗng: cả hai là không có; sai giá: Lỗi: Giá phải là số nguyên từ 0 đến 200000000 |
| 4\. Thêm sản phẩm | price_text (str), code (str NK + 4 chữ số), name (str 1..40 ký tự) | Đã thêm <mã> ở vị trí <i> (i tính từ 1), chèn đúng thứ tự (giá, mã) | Sai giá: Lỗi: Giá phải là số nguyên từ 0 đến 200000000; sai mã: Lỗi: Mã sản phẩm phải có dạng NK và 4 chữ số; trùng mã: Lỗi: Mã sản phẩm đã có: <mã>; sai tên: Lỗi: Tên sản phẩm phải có từ 1 đến 40 ký tự |
| 5\. Thoát | Chọn 5 | Danh mục có <n> sản phẩm. Tạm biệt! | Lựa chọn menu chính ngoài 1-5: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |

## 2. Luồng chương trình và menu phụ

1. Khởi tạo catalog = make_catalog() và tập mã codes = {item\[1\] for item in catalog}.
2. Vòng lặp chính:
   * In menu chính (show_menu()), đọc lựa chọn choice = input("Chọn chức năng (1-5): ").strip().
   * Nếu choice == "1": gọi show_rows(catalog).
   * Nếu choice == "2": gọi filter_menu(catalog).
     * In menu phụ (1–4), đọc sub.
     * sub == "1": đọc Giá từ, Giá đến, gọi check_price, rồi show_rows(in_range(catalog, low, high)).
     * sub == "2": đọc Mức giá, gọi check_price, rồi show_rows(below(catalog, price)).
     * sub == "3": đọc Mức giá, gọi check_price, rồi show_rows(at_least(catalog, price)).
     * sub == "4": quay lại menu chính.
     * Khác: in Lỗi: Lựa chọn lọc phải từ 1 đến 4.
   * Nếu choice == "3": đọc Ngân sách, gọi check_price, rồi suggest(catalog, budget) và in 2 dòng gợi ý.
   * Nếu choice == "4": đọc Giá, Mã sản phẩm, Tên sản phẩm, gọi add_product(...) và in Đã thêm <mã> ở vị trí <pos + 1>.
   * Nếu choice == "5": in Danh mục có <n> sản phẩm. Tạm biệt! và thoát vòng lặp.
   * Khác: in Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5..
   * Mọi ValueError từ các hàm kiểm tra/nghiệp vụ đều được bắt và in ra dạng Lỗi: <thông báo>, không làm dừng chương trình.

## 3. Mốc tìm cho bisect; bảng vị trí trên dữ liệu mẫu

* Mỗi phần tử trong catalog có dạng (giá, mã, tên).
* Trong Python, khi so sánh hai tuple, Python so từ trái sang phải; nếu phần tử đầu bằng nhau, **tuple ngắn hơn luôn đứng trước tuple dài hơn**. Vì vậy, (giá,) (1 phần tử) luôn nhỏ hơn mọi (giá, mã, tên) (3 phần tử) có cùng giá, nên bisect_left(catalog, (giá,)) luôn trả về **chỉ số của sản phẩm đầu tiên có giá >= giá**.

Các mốc dùng cho từng truy vấn:

* in_range(catalog, low, high): left = bisect_left(catalog, (low,)), right = bisect_left(catalog, (high + 1,)), lấy catalog\[left:right\].
* below(catalog, price): catalog\[:bisect_left(catalog, (price,))\].
* at_least(catalog, price): catalog\[bisect_left(catalog, (price,)):\].
* suggest(catalog, budget): pos = bisect_left(catalog, (budget + 1,)); vừa túi tiền nhất là catalog\[pos - 1\] (nếu pos > 0), rẻ nhất vượt ngân sách là catalog\[pos\] (nếu pos < len(catalog)).

Bảng vị trí trên make_catalog() (8 phần tử, chỉ số 0..7):

| Mốc giá | Giá trị tuple | bisect_left(catalog, (mốc,)) | Ý nghĩa trên dữ liệu mẫu |
| ---: | --- | ---: | --- |
| 3.990.000 | (3990000,) | 1 | Đứng ngay trước NK1002 (3.990.000đ) |
| 4.000.000 | (4000000,) | 3 | Đứng sau NK1005 (3.990.000đ), trước NK1001 (6.490.000đ) |
| 8.990.000 | (8990000,) | 4 | Đứng ngay trước NK1004 (8.990.000đ) |
| 9.000.000 | (9000000,) | 6 | Đứng sau NK1008 (8.990.000đ), trước NK1003 (12.990.000đ) |

## 4. Mốc "giá đến + 1"

* Vì giá là số nguyên, mọi sản phẩm có giá <= high đều thỏa giá < high + 1.
* Do đó bisect_left(catalog, (high + 1,)) trả về đúng vị trí đầu tiên có giá > high, nên lát cắt catalog\[left:right\] bao trọn tất cả sản phẩm có giá đúng bằng high.
* **bisect_right(catalog, (high,)) sai** vì tuple ngắn (high,) **nhỏ hơn** mọi tuple 3 phần tử (high, mã, tên). Kết quả bisect_right(catalog, (high,)) vẫn dừng ngay **trước** nhóm sản phẩm có giá bằng high, dẫn đến bỏ sót toàn bộ sản phẩm đúng bằng high.

## 5. Big-O

Với n là số sản phẩm trong danh mục, k là số sản phẩm nằm trong kết quả lọc:

* Tìm biên bằng bisect_left: **O(log n)**.
* suggest: chỉ gọi 1 lần bisect_left và truy cập chỉ số trực tiếp → **O(log n)**.
* in_range, below, at_least: tìm biên **O(log n)** + cắt lát tạo list mới **O(k)** → **O(log n + k)**.
* add_product: kiểm tra mã trùng trong set **O(1)**, tìm vị trí chèn bằng bisect_left **O(log n)**, chèn vào list bằng catalog.insert(pos, item) phải dịch chuyển tối đa n phần tử → **O(n)**.
