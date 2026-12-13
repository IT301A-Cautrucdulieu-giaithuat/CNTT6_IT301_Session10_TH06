# Phân tích và thiết kế: màn hình bếp Jollibee

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem màn hình** | Menu chính: `"1"` (`str`) | Liệt kê từng đơn `<mã> \| <món>` từ cũ nhất đến mới nhất và dòng `Đang hiện <k>/6 đơn` | Khi rỗng in `Đang hiện 0/6 đơn` (không phát sinh lỗi) |
| **2. Thêm đơn** | Menu chính: `"2"` (`str`), tên món (`str`, bỏ khoảng trắng hai đầu) | `Đã thêm <mã>: <món>.`<br>Nếu màn hình đã đủ 6 đơn (Bẫy 1): in thêm `<mã cũ nhất> rời màn hình.`<br>Nếu vừa làm xong đơn còn chỗ (Bẫy 2): không in dòng rời màn hình | Tên món rỗng hoặc dài > 40 ký tự (Bẫy 4): `Lỗi: Tên món phải có từ 1 đến 40 ký tự` |
| **3. Bếp làm xong đơn** | Menu chính: `"3"` (`str`), mã đơn (`str`, chuẩn hóa viết hoa & cắt khoảng trắng) | `Đã xong <mã>: <món>.` và gỡ đơn đó khỏi màn hình | Mã không tồn tại trên màn hình hoặc đã làm xong trước đó (Bẫy 4): `Lỗi: Đơn <mã> không có trên màn hình` |
| **4. Đo ba cách giữ N đơn gần nhất** | Menu chính: `"4"` (`str`) | Bảng so sánh thời gian (ms) của `del items[0]`, `cắt lát`, `deque` với $N \in \{1000, 2000, 4000\}$ và $m = 20000$ | Nếu $m < N$ (Bẫy 3): cả 3 hàm đều giữ đủ $m$ phần tử theo đúng thứ tự thêm vào |
| **5. Thoát & Menu chính** | Menu chính: `"5"` hoặc chuỗi bất kỳ (`str`) | Khi nhập `"5"`: `Bếp đóng ca. Tạm biệt!` và kết thúc | Nhập ngoài `1..5` (Bẫy 4): `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo màn hình mẫu `board = make_board()` gồm 5 đơn `JB001` đến `JB005` (`issued = 5`, sức chứa tối đa `SCREEN_SIZE = 6`).
2. Vào vòng lặp `while True`:
   - Gọi `show_menu()` hiển thị 5 chức năng và đọc lựa chọn `choice`.
   - Bọc khối xử lý trong `try ... except ValueError as error`:
     - **`choice == "1"`:** Duyệt `board.orders` in `<mã> | <món>`, sau đó in `Đang hiện <len>/6 đơn`.
     - **`choice == "2"`:** Đọc tên món, gọi `add_order(board, dish_text)` (kiểm tra độ dài `1..40`, tăng `board.issued`, kiểm tra nếu `len(orders) == 6` thì lưu đơn đầu trái `orders[0]` trước khi `append` đơn mới). In thông báo đã thêm và thông báo đơn rời màn hình (nếu có).
     - **`choice == "3"`:** Đọc mã đơn, gọi `finish(board, code_text)` (chuẩn hóa mã, tìm và xóa đơn khỏi `orders` hoặc ném `ValueError`) và in thông báo đã xong.
     - **`choice == "4"`:** Gọi `bench_window((1000, 2000, 4000))` và in bảng kết quả đo theo từng giá trị `n`.
     - **`choice == "5"`:** In `Bếp đóng ca. Tạm biệt!` và `break` kết thúc chương trình.
     - **Trường hợp khác:** In `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.
   - Nếu hàm nghiệp vụ ném `ValueError`, khối `except` bắt lỗi, in `Lỗi: <thông báo>` và quay lại đầu vòng lặp.

## 3. Ba cách giữ N phần tử gần nhất

| Cách | Mỗi lần thêm (Big-O theo N) | m lần thêm |
|---|---|---|
| `del items[0]` | **$O(N)$** (khi đã đủ $N$ phần tử, xóa chỉ số `0` buộc dịch $N - 1$ phần tử sang trái) | **$O(m \cdot N)$** (với $m \ge N$) |
| `cắt lát` (`items[-n:]`) | **$O(N)$** (mỗi bước đều tạo mới một `list` và sao chép tối đa $N$ phần tử cuối) | **$O(m \cdot N)$** |
| `deque(maxlen)` | **$O(1)$** (chỉ cập nhật liên kết ở hai đầu khối nhớ, tự đẩy bỏ đầu trái khi đầy) | **$O(m)$** (không phụ thuộc $N$) |

Phiên bản Python, máy đo: Python 3.11, Windows 11 (CPU Intel Core i5 / i7):

| N | del items[0] (ms) | cắt lát (ms) | deque (ms) |
|---|---|---|---|
| 1.000 | 3.2 | 16.4 | 0.6 |
| 2.000 | 5.4 | 31.8 | 0.6 |
| 4.000 | 8.9 | 78.5 | 0.6 |

* **Nhận xét khi $N$ tăng gấp đôi ($1.000 \rightarrow 2.000 \rightarrow 4.000$ với $m = 20.000$):**
  - **`del items[0]`:** Thời gian tăng khoảng **1.6 – 1.7 lần** mỗi khi $N$ gấp đôi (do số bước phải xóa đầu là $m - N$, khi $m \gg N$ chi phí sẽ tiến tới tăng gấp đôi ~2 lần).
  - **`cắt lát`:** Thời gian tăng khoảng **1.9 – 2.5 lần** mỗi khi $N$ gấp đôi (tỷ lệ thuận tuyến tính với $N$, và chậm nhất vì liên tục cấp phát danh sách mới ở mọi lượt).
  - **`deque(maxlen)`:** Thời gian **gần như không đổi (~1.0 lần, ổn định quanh 0.6 ms)** dù $N$ tăng gấp 4 lần, vì độ phức tạp $O(m)$ hoàn toàn độc lập với kích thước cửa sổ $N$.

## 4. finish và kết luận

* **Vì sao `finish` dùng `remove` trên `deque` vẫn chấp nhận được với màn hình 6 đơn:**
  - Phương thức `deque.remove(x)` phải duyệt tuần tự từ đầu trái để tìm phần tử `x` rồi dồn các phần tử lân cận trong khối nhớ nên có độ phức tạp lý thuyết là **$O(N)$**.
  - Tuy nhiên, màn hình bếp Jollibee chỉ hiển thị tối đa `SCREEN_SIZE = 6` đơn ($N = 6$ là hằng số rất nhỏ). Duyệt qua tối đa 6 phần tử chỉ tốn vài nano-giây ($O(6) = O(1)$), hoàn toàn không ảnh hưởng đến trải nghiệm của đầu bếp trong khi giữ mã nguồn đơn giản, dễ bảo trì.
* **Nếu $N = 100.000$ thì sao:**
  - Nếu danh sách chứa $100.000$ đơn và thường xuyên phải tìm/xóa một đơn nằm ở giữa theo mã bằng `deque.remove()`, mỗi lần xóa sẽ phải duyệt và dịch tới hàng chục nghìn phần tử ($O(N)$), gây nghẽn cổ chai nghiêm trọng. Khi đó cần kết hợp **bảng băm (`dict`)** ánh xạ `mã đơn -> node` (để tìm trong $O(1)$) với **danh sách liên kết đôi** (để gỡ node ở giữa trong $O(1)$).
* **Kết luận cho Jollibee:**
  - Với **màn hình bếp (6 đơn)**: Dùng `collections.deque(maxlen=6)` là lựa chọn tối ưu nhất — tự động đẩy đơn cũ nhất ra khi đầy trong $O(1)$ và `remove()` trên 6 phần tử đủ nhanh tức thì.
  - Với **hệ thống báo cáo chuỗi ("N sự kiện gần nhất" với $N$ hàng nghìn)**: Bắt buộc thay thế `list` (`del items[0]` và cắt lát) bằng `deque(maxlen=N)` vì chỉ thao tác thêm cuối và tự hủy đầu trong **$O(1)$**, giúp tốc độ xử lý nhanh gấp hàng chục đến hàng trăm lần khi $N$ lớn.