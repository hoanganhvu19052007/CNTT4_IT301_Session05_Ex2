# Phân tích và thiết kế: tiết kiệm tích lũy Techcombank

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Menu chung | Lựa chọn `1`–`5` (`str`) | Thực hiện chức năng tương ứng | Nhập khác `1`–`5` (chữ, số ngoài khoảng, rỗng): `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và hỏi lại |
| 1. Nhập tiền gửi và lãi suất | Tiền gửi (`str` → `int`, từ `1.000.000` đến `10.000.000.000`), lãi suất (`str` → `int` điểm cơ bản, từ `0` đến `20` %/năm, tối đa 2 chữ số thập phân, chấp nhận dấu `,` hoặc `.`) | Lưu tiền gửi và lãi suất; in `Đã lưu: gửi <tiền>, lãi <r.xx>%/năm.` | Tiền gửi sai định dạng hoặc ngoài `[1.000.000, 10.000.000.000]`: `Lỗi: Số tiền phải là số nguyên từ 1.000.000 đến 10.000.000.000`; lãi suất sai định dạng, quá 2 chữ số thập phân hoặc ngoài `[0, 20]`: `Lỗi: Lãi suất phải từ 0 đến 20 (%/năm), tối đa 2 chữ số thập phân` |
| 2. Số dư sau n tháng | Số tháng (`str` → `int`, từ `1` đến `600`) | In `Sau <n> tháng: <tiền>` (lãi nhập gốc mỗi tháng theo công thức `số dư * lãi suất // 120000`) | Chưa nhập ở chức năng 1: `Chưa nhập tiền gửi và lãi suất (chức năng 1).`; số tháng không phải số nguyên trong `[1, 600]`: `Lỗi: Số tháng phải là số nguyên từ 1 đến 600` |
| 3. Số tháng để đạt mục tiêu | Số tiền mục tiêu (`str` → `int`, từ `1.000.000` đến `10.000.000.000`) | In `Cần <k> tháng để đạt <tiền>.` (nếu mục tiêu `<=` tiền gửi thì `k = 0`) | Chưa nhập ở chức năng 1: `Chưa nhập tiền gửi và lãi suất (chức năng 1).`; mục tiêu sai: `Lỗi: Số tiền phải là số nguyên từ 1.000.000 đến 10.000.000.000`; lãi một tháng bằng `0` (lãi suất `0%` hoặc tiền gửi quá nhỏ): `Lỗi: Số dư không tăng, không bao giờ đạt mục tiêu`; cần quá 600 tháng: `Lỗi: Cần hơn 600 tháng để đạt mục tiêu` |
| 4. Bảng số dư cuối mỗi năm | Số năm (`str` → `int`, từ `1` đến `50`) | In từng dòng `Năm <i>: <tiền>` với `i` từ `1` đến `years` | Chưa nhập ở chức năng 1: `Chưa nhập tiền gửi và lãi suất (chức năng 1).`; số năm không phải số nguyên trong `[1, 50]`: `Lỗi: Số năm phải là số nguyên từ 1 đến 50` |
| 5. Thoát | Không có | In `Cảm ơn quý khách đã sử dụng dịch vụ Techcombank!` và kết thúc chương trình | Không có |

## 2. Luồng chương trình

1. Khởi tạo trạng thái ban đầu: `principal = None`, `rate_bp = None` (chưa có thông tin gửi tiết kiệm).
2. Lặp vô hạn (`while True`):
   - Gọi `show_menu()` để hiển thị menu 5 chức năng.
   - Đọc lựa chọn người dùng: `choice = input("Chọn chức năng (1-5): ").strip()`.
   - **Nếu chọn `1` (Nhập tiền gửi và lãi suất):**
     - Trong khối `try ... except ValueError`:
       - Đọc và kiểm tra tiền gửi bằng `parse_money(...)`.
       - Đọc và kiểm tra lãi suất bằng `parse_rate(...)`.
       - Nếu cả hai hợp lệ: gán `principal`, `rate_bp` và in `Đã lưu: gửi <money(principal)>, lãi <rate_bp / 100:.2f>%/năm.`.
       - Nếu sai (`ValueError`): in `Lỗi: <thông báo lỗi>`, giữ nguyên dữ liệu cũ (nếu có) và quay lại menu.
   - **Nếu chọn `2`, `3`, hoặc `4`:**
     - Kiểm tra nếu `principal is None` (chưa nhập thông tin ở chức năng 1): in `Chưa nhập tiền gửi và lãi suất (chức năng 1).` và quay lại menu.
     - **Chức năng `2` (Số dư sau n tháng):**
       - Đọc số tháng bằng `read_count("Số tháng: ", 1, 600, "Số tháng phải là số nguyên từ 1 đến 600")`.
       - Nếu hợp lệ: gọi `balance = balance_after(principal, rate_bp, months)` và in `Sau <months> tháng: <money(balance)>`.
       - Nếu lỗi (`ValueError`): in `Lỗi: <thông báo lỗi>`.
     - **Chức năng `3` (Số tháng để đạt mục tiêu):**
       - Đọc số tiền mục tiêu và kiểm tra bằng `parse_money(...)`.
       - Gọi `months = months_to_reach(principal, rate_bp, target)`.
       - Nếu hợp lệ: in `Cần <months> tháng để đạt <money(target)>.`.
       - Nếu lỗi (`ValueError` do nhập sai, số dư không tăng, hoặc cần hơn 600 tháng): in `Lỗi: <thông báo lỗi>`.
     - **Chức năng `4` (Bảng số dư cuối mỗi năm):**
       - Đọc số năm bằng `read_count("Số năm: ", 1, 50, "Số năm phải là số nguyên từ 1 đến 50")`.
       - Nếu hợp lệ: gọi `table = yearly_table(principal, rate_bp, years)` và duyệt in từng dòng `Năm <i>: <money(amount)>`.
       - Nếu lỗi (`ValueError`): in `Lỗi: <thông báo lỗi>`.
   - **Nếu chọn `5` (Thoát):**
     - In `Cảm ơn quý khách đã sử dụng dịch vụ Techcombank!` và thoát vòng lặp (`break`).
   - **Trường hợp khác (nhập sai menu):**
     - In `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và quay lại vòng lặp.
3. Nguyên tắc tách biệt: Các hàm tính toán trong `tiet_kiem.py` chỉ xử lý dữ liệu và ném `ValueError` khi vi phạm điều kiện, không gọi `input()` hay `print()`; mọi thao tác nhập/xuất được đặt trong `main.py`.

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| `balance_after(principal, rate_bp, months)` | `months == 0` → trả về `principal` | Tính `interest = principal * rate_bp // 120000`, gọi `balance_after(principal + interest, rate_bp, months - 1)` | Tham số `months` là số nguyên không âm, giảm đúng 1 đơn vị sau mỗi lần gọi (`months → months - 1`). Sau đúng `months` bước chắc chắn chạm `0` và dừng (kể cả khi `rate_bp == 0`). |
| `months_to_reach(principal, rate_bp, target, months=0)` | 1) `principal >= target` → trả về `months`<br>2) `interest == 0` (với `interest = principal * rate_bp // 120000`) → ném `ValueError("Số dư không tăng, không bao giờ đạt mục tiêu")`<br>3) `months >= MAX_MONTHS` (`600`) → ném `ValueError("Cần hơn 600 tháng để đạt mục tiêu")` | Gọi `months_to_reach(principal + interest, rate_bp, target, months + 1)` | Nếu đã đạt mục tiêu thì dừng ngay. Nếu lãi bằng `0` (lãi suất 0% hoặc số dư quá nhỏ) thì dừng ngay lập tức nhờ trường hợp cơ sở 2, không gọi đệ quy vô hạn. Nếu lãi `> 0`, `months` tăng đúng 1 mỗi bước nên dù chưa đạt `target` cũng chắc chắn chạm ngưỡng `MAX_MONTHS = 600` và dừng. |
| `yearly_table(principal, rate_bp, years)` | `years == 0` → trả về `[]` | Tính số dư cuối năm hiện tại `end_year = balance_after(principal, rate_bp, 12)`, trả về `[end_year] + yearly_table(end_year, rate_bp, years - 1)` | Tham số `years` là số nguyên không âm, giảm đúng 1 mỗi lần gọi (`years → years - 1`), nên sau đúng `years` bước sẽ chạm `0` và dừng. Bên trong mỗi bước, `balance_after(..., 12)` luôn dừng sau đúng 12 bước. |

## 4. Độ sâu đệ quy và giới hạn 600 tháng

- **Số tầng gọi tối đa của `months_to_reach`:**
  - Lần gọi ban đầu ứng với `months = 0`.
  - Mỗi bước đệ quy tăng `months` thêm 1: `0 → 1 → 2 → ... → 600`.
  - Tại `months = 600`, hàm chắc chắn dừng (trả về `600` nếu `principal >= target`, hoặc ném `ValueError("Cần hơn 600 tháng để đạt mục tiêu")` nếu chưa đạt).
  - Do đó, `months_to_reach` cần tối đa **601 tầng gọi** (từ `months = 0` đến `months = 600`).
- **Vì sao giới hạn 600 tháng giúp tránh `RecursionError`:**
  - Python đặt giới hạn độ sâu ngăn xếp lời gọi (call stack) mặc định là **1.000 tầng** (`sys.getrecursionlimit() == 1000`).
  - Nếu không có giới hạn `MAX_MONTHS = 600`, một mục tiêu quá lớn so với tiền gửi và lãi suất (ví dụ gửi 1 triệu, lãi 6,5%/năm, mục tiêu 10 tỷ đồng cần khoảng ~1.700 tháng) sẽ khiến hàm gọi sâu quá 1.000 tầng và bị Python ngắt đột ngột bằng lỗi `RecursionError: maximum recursion depth exceeded`.
  - Nhờ chặn ở `600` tháng (50 năm — cũng là mức thực tế cho bài toán tiết kiệm), số tầng gọi tối đa là `601`, luôn thấp hơn an toàn so với ngưỡng `1.000` (vẫn dư gần 400 khung ngăn xếp cho `main()` và các hàm gọi xung quanh), nên chương trình trả về thông báo nghiệp vụ rõ ràng thay vì crash do `RecursionError`.
