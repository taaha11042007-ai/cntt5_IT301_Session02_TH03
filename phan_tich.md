# PHÂN TÍCH VÀ THIẾT KẾ VIETJET CHECK-IN CLI

## 1. Phân tích Input / Output

### 1.1. Chức năng 1 — Xem danh sách hành khách

| Trường hợp | Input | Output |
|---|---|---|
| Xem toàn bộ | Chọn 1 | In toàn bộ danh sách và tổng số hành khách |
| Xem k người đầu | Chọn 2, nhập k | In k hành khách đầu tiên |
| Xem k người cuối | Chọn 3, nhập k | In k hành khách cuối cùng |
| k lớn hơn số hành khách | Nhập k lớn hơn n | In toàn bộ danh sách |
| k không hợp lệ | Nhập 0, số âm hoặc chữ | Lỗi: Số hành khách phải là số nguyên dương |
| Menu phụ không hợp lệ | Nhập lựa chọn khác 1, 2, 3 | Lựa chọn không hợp lệ. |

Output khi xem toàn bộ có thêm dòng:

`Tổng: <n> hành khách`

Chức năng xem danh sách không làm thay đổi dữ liệu ban đầu.

### 1.2. Chức năng 2 — Check-in hành khách

**Input:**
- Mã đặt chỗ.
- Họ tên hành khách.
- Khối lượng hành lý ký gửi (kg).

**Output khi hợp lệ:**

`Đã check-in <mã> ở vị trí <i>/<n>.`

| Trường hợp | Output |
|---|---|
| Dữ liệu hợp lệ | Chèn hành khách đúng vị trí và thông báo vị trí |
| Mã sai định dạng | Lỗi: Mã đặt chỗ phải gồm 2 chữ cái và 3 chữ số |
| Mã đã tồn tại | Lỗi: Mã đặt chỗ <MÃ> đã check-in |
| Họ tên trống | Lỗi: Họ tên không được để trống |
| Hành lý không phải số nguyên | Lỗi: Hành lý phải là số nguyên từ 0 đến 40 kg |
| Hành lý nhỏ hơn 0 hoặc lớn hơn 40 | Lỗi: Hành lý phải là số nguyên từ 0 đến 40 kg |

Sau khi check-in thành công, danh sách vẫn được sắp xếp tăng dần theo mã đặt chỗ.

Nếu có lỗi, danh sách ban đầu không bị thay đổi.

### 1.3. Chức năng 3 — Tra cứu mã đặt chỗ

**Input:**
- Phương pháp tìm kiếm: 1 hoặc 2.
- Mã đặt chỗ cần tìm.

**Output khi tìm thấy:**

`Tìm tuần tự: <thông tin hành khách> (so sánh <s> mã).`

Hoặc:

`Tìm có dừng sớm: <thông tin hành khách> (so sánh <s> mã).`

**Output khi không tìm thấy:**

`Tìm tuần tự: không có <mã> (so sánh <s> mã).`

Hoặc:

`Tìm có dừng sớm: không có <mã> (so sánh <s> mã).`

Nếu mã sai định dạng, chương trình thông báo lỗi và tiếp tục hoạt động.

### 1.4. Chức năng 4 — Thống kê hành lý

**Input:** Danh sách hành khách hiện tại.

**Output:**
- Tổng khối lượng hành lý.
- Số hành khách có hành lý vượt 20 kg.

Ví dụ:

`Tổng hành lý: 97 kg. Vượt 20 kg: 2 hành khách.`

Chức năng không tạo danh sách phụ, chỉ sử dụng các biến tích lũy.

### 1.5. Chức năng 5 — Thoát

**Input:** Chọn 5.

**Output:**

`Đóng quầy check-in. Chúc chuyến bay tốt đẹp!`

Chương trình kết thúc vòng lặp menu.

### 1.6. Xử lý lựa chọn menu không hợp lệ

| Vị trí | Trường hợp | Thông báo |
|---|---|---|
| Menu chính | Nhập ngoài 1–5 | Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |
| Menu xem danh sách | Nhập ngoài 1–3 | Lựa chọn không hợp lệ. |
| Menu tìm kiếm | Nhập ngoài 1–2 | Lựa chọn không hợp lệ. |

---

## 2. Luồng xử lý chương trình

### 2.1. Khởi tạo

1. Gọi `make_passengers()` để tạo bản sao danh sách 6 hành khách mẫu.
2. Danh sách ban đầu đã được sắp xếp tăng dần theo mã đặt chỗ.
3. Hiển thị menu chính.
4. Nhận lựa chọn của người dùng.

### 2.2. Xử lý menu chính

- Nếu chọn 1: Gọi `view_menu()` để xem danh sách.
- Nếu chọn 2: Gọi `checkin_menu()` để thêm hành khách.
- Nếu chọn 3: Gọi `find_menu()` để tra cứu mã.
- Nếu chọn 4: Gọi `baggage_stats()` để thống kê hành lý.
- Nếu chọn 5: In thông báo đóng quầy và kết thúc.
- Nếu lựa chọn sai: In thông báo lỗi và quay lại menu chính.

### 2.3. Quy trình check-in

1. Nhập mã đặt chỗ, họ tên và hành lý.
2. Chuẩn hóa mã bằng `normalize_code()`.
3. Kiểm tra mã đã tồn tại hay chưa.
4. Kiểm tra họ tên không được để trống.
5. Kiểm tra hành lý là số nguyên từ 0 đến 40.
6. Tìm vị trí cần chèn bằng cách duyệt danh sách.
7. Dùng `insert()` để chèn hành khách.
8. Trả về vị trí mới, tính từ 1.

Nếu bất kỳ bước kiểm tra nào thất bại, phát sinh `ValueError` và không thay đổi danh sách.

### 2.4. Quy trình tìm kiếm

**Tìm tuần tự:**
1. Bắt đầu từ phần tử đầu tiên.
2. So sánh mã đặt chỗ với mã cần tìm.
3. Nếu trùng, trả về hành khách và số lần so sánh.
4. Nếu không trùng, tiếp tục đến phần tử tiếp theo.
5. Nếu duyệt hết danh sách, trả về `None`.

**Tìm có dừng sớm:**
1. Bắt đầu từ phần tử đầu tiên.
2. So sánh mã đặt chỗ với mã cần tìm.
3. Nếu trùng, trả về hành khách.
4. Nếu mã hiện tại lớn hơn mã cần tìm, dừng ngay.
5. Nếu chưa tìm thấy và mã hiện tại nhỏ hơn mã cần tìm, tiếp tục.
6. Nếu duyệt hết danh sách, trả về `None`.

---

## 3. So sánh số lần tìm kiếm

Danh sách mẫu có 6 hành khách và được sắp xếp tăng dần:

`AB123, BK207, CK310, DN452, HV518, QT609`

### 3.1. Bảng số lần so sánh

| Mã cần tìm | Tìm tuần tự | Tìm có dừng sớm | Giải thích |
|---|---:|---:|---|
| DN452 | 4 | 4 | Tìm thấy ở vị trí thứ 4 |
| CA000 | 6 | 3 | Dừng khi gặp CK310 lớn hơn CA000 |
| AA000 | 6 | 1 | Dừng ngay khi gặp AB123 lớn hơn AA000 |
| ZZ999 | 6 | 6 | Phải duyệt hết danh sách |

### 3.2. Khi nào tìm có dừng sớm có lợi?

Tìm có dừng sớm có lợi khi mã cần tìm nhỏ hơn một mã đang xét trong danh sách.

Ví dụ:
- Tìm `AA000`: chỉ cần so sánh 1 lần.
- Tìm `CA000`: chỉ cần so sánh 3 lần.

Thay vì phải duyệt hết 6 phần tử như tìm tuần tự, thuật toán có thể kết thúc ngay khi biết chắc mã không tồn tại.

### 3.3. Khi nào tìm có dừng sớm không có lợi?

Tìm có dừng sớm không tiết kiệm số bước khi:
- Mã cần tìm nằm gần cuối danh sách.
- Mã cần tìm lớn hơn tất cả mã hiện có.

Ví dụ:
- Tìm `DN452`: cả hai phương pháp đều cần 4 lần so sánh.
- Tìm `ZZ999`: cả hai phương pháp đều cần 6 lần so sánh.

### 3.4. Độ phức tạp Big-O

| Thuật toán | Trường hợp tốt nhất | Trường hợp xấu nhất |
|---|---|---|
| Tìm tuần tự | O(1) | O(n) |
| Tìm có dừng sớm | O(1) | O(n) |

Trong đó n là số lượng hành khách.

Cả hai thuật toán đều có độ phức tạp thời gian xấu nhất là O(n).

Tìm có dừng sớm không làm thay đổi độ phức tạp Big-O xấu nhất nhưng có thể giảm số lần so sánh trong nhiều trường hợp thực tế.

---

## 4. Phân tích độ phức tạp khi check-in

Khi thêm một hành khách, chương trình phải thực hiện hai công việc:

### 4.1. Tìm vị trí chèn

Duyệt danh sách từ đầu để tìm vị trí có mã lớn hơn mã mới.

- Trường hợp tốt nhất: O(1), nếu mã mới nhỏ hơn tất cả mã hiện tại.
- Trường hợp xấu nhất: O(n), nếu phải duyệt toàn bộ danh sách.

### 4.2. Chèn hành khách

Sử dụng `insert()` để chèn vào đúng vị trí.

Trong trường hợp chèn ở đầu danh sách, các phần tử phía sau phải dịch chuyển một vị trí.

- Chèn cuối: O(1) theo chi phí dịch chuyển phần tử.
- Chèn đầu hoặc giữa: O(n) trong trường hợp xấu nhất.

### 4.3. Tổng độ phức tạp

| Công việc | Độ phức tạp xấu nhất |
|---|---|
| Tìm vị trí chèn | O(n) |
| Dịch chuyển và chèn | O(n) |
| Tổng cộng | O(n) |

Vì vậy, thao tác check-in có độ phức tạp thời gian xấu nhất là O(n).

---

## 5. Phân tích bộ nhớ phụ của chức năng thống kê

Hàm `baggage_stats()` sử dụng hai biến tích lũy:

- `total_kg`: lưu tổng khối lượng hành lý.
- `over_limit`: đếm số hành khách vượt quá 20 kg.

Chương trình duyệt trực tiếp danh sách hành khách bằng một vòng lặp.

Mỗi lần duyệt:
1. Cộng khối lượng hành lý vào `total_kg`.
2. Nếu khối lượng lớn hơn 20 kg thì tăng `over_limit` lên 1.

Hàm không tạo danh sách mới, không sao chép dữ liệu và không lưu thêm một tập hợp hành khách vượt giới hạn.

Do đó:

- Độ phức tạp thời gian: O(n).
- Độ phức tạp bộ nhớ phụ: O(1).

Bộ nhớ phụ không tăng theo số lượng hành khách vì chỉ sử dụng một số biến cố định.

---

## 6. Kết luận

Chương trình Vietjet Check-in CLI đáp ứng các chức năng quản lý danh sách hành khách, check-in, tra cứu mã đặt chỗ, thống kê hành lý và thoát chương trình.

Danh sách luôn được duy trì theo thứ tự tăng dần của mã đặt chỗ.

Tìm kiếm có dừng sớm tận dụng đặc điểm danh sách đã sắp xếp để giảm số lần so sánh khi gặp mã lớn hơn mã cần tìm.

Thao tác check-in có độ phức tạp thời gian xấu nhất O(n). Chức năng thống kê hành lý có độ phức tạp thời gian O(n) và bộ nhớ phụ O(1).

Việc kiểm tra dữ liệu đầu vào giúp chương trình xử lý các trường hợp sai mà không làm thay đổi dữ liệu hợp lệ ban đầu.
