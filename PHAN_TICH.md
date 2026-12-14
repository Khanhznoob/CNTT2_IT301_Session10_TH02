# Phân tích và thiết kế: tổng đài Mobifone

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem hàng chờ** | `choice = "1"` (`str`) | Liệt kê từng dòng `<stt>. <mã> \| <số>` và dòng tổng kết `Đang chờ: <n> cuộc gọi`. | Nếu hàng chờ rỗng: không in dòng cuộc gọi nào, chỉ in `Đang chờ: 0 cuộc gọi`. |
| **2. Có cuộc gọi đến** | `choice = "2"` (`str`), tiếp theo nhập `phone_text` (`str`) | `Đã xếp <mã> (<số>), vị trí <vị_trí>.` (với vị trí bằng `queue.size()` sau khi thêm; mã `CGxxx` tăng dần từ `queue.issued`, không tái sử dụng mã cũ). | - **Bẫy 3** (số đang trong hàng chờ): `Lỗi: Số <số> đang trong hàng chờ`<br>- **Bẫy 4** (thiếu/thừa số, không bắt đầu bằng `0`, chứa chữ cái, rỗng): `Lỗi: Số điện thoại phải gồm 10 chữ số, bắt đầu bằng 0` |
| **3. Nhận cuộc gọi** | `choice = "3"` (`str`) | `Đang nghe <mã> (<số>).` (lấy cuộc gọi đầu hàng tại `head`). | - **Bẫy 1 & Bẫy 4** (hàng chờ trống): `Lỗi: Không có cuộc gọi đang chờ` |
| **4. Xem cuộc gọi tiếp theo** | `choice = "4"` (`str`) | `Tiếp theo: <mã> (<số>)` (xem tại `head` bằng `peek()`, không làm thay đổi kích thước hàng chờ - **Bẫy 2**). | - Khi hàng chờ trống: `Không có cuộc gọi đang chờ.` |
| **5. Thoát** | `choice = "5"` (`str`) | `Tổng đài kết thúc ca trực. Tạm biệt!` và thoát vòng lặp chương trình. | - Nhập menu ngoài `1..5` (**Bẫy 4**): `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo hàng chờ mẫu `queue = make_queue()` gồm 3 cuộc gọi (`CG001`, `CG002`, `CG003`, `issued = 3`).
2. Bắt đầu vòng lặp vô hạn `while True`:
   - Gọi `show_menu()` để hiển thị 5 lựa chọn chức năng.
   - Đọc chuỗi lựa chọn từ người dùng qua `input("Chọn chức năng (1-5): ").strip()`.
   - Phân nhánh xử lý theo lựa chọn:
     - **`"1"`**: Gọi `waiting(queue)` lấy danh sách các tuple `(code, phone)`, duyệt in từng mục kèm số thứ tự từ `1`, sau đó in `Đang chờ: {queue.size()} cuộc gọi`.
     - **`"2"`**: Đọc `phone_input`. Gọi `incoming(queue, phone_input)` trong khối `try...except ValueError`:
       - Chuẩn hóa chuỗi (`strip()`), kiểm tra độ dài 10, ký tự đầu `'0'` và toàn bộ là chữ số (`isdigit()`).
       - Duyệt từ `head` đến `tail` kiểm tra số điện thoại có trùng với cuộc gọi nào đang chờ không.
       - Tăng `queue.issued += 1`, tạo mã `CG{issued:03d}`, gọi `queue.enqueue((code, phone))` và in xác nhận kèm `queue.size()`. Nếu có `ValueError`, bắt ngoại lệ và in `Lỗi: <thông báo>`.
     - **`"3"`**: Gọi `answer(queue)` trong khối `try...except ValueError`:
       - Nếu hàng chờ rỗng, ném `ValueError("Không có cuộc gọi đang chờ")`.
       - Ngược lại gọi `queue.dequeue()`, in `Đang nghe {code} ({phone}).`. Nếu có `ValueError`, in `Lỗi: <thông báo>`.
     - **`"4"`**: Kiểm tra `queue.is_empty()`: nếu `True` in `Không có cuộc gọi đang chờ.`, ngược lại gọi `queue.peek()` và in `Tiếp theo: {code} ({phone})`.
     - **`"5"`**: In lời chào tạm biệt và dùng `break` kết thúc chương trình.
     - **Khác**: In thông báo nhập sai lựa chọn menu và quay lại bước 2.

## 3. Sơ đồ head, tail

Giả sử ban đầu hàng chờ có 2 cuộc gọi `CG001` và `CG002` (`_size = 2`, `issued = 2`):

1. **Trạng thái ban đầu (2 phần tử):**
   ```text
   head ──► [ CG001 ] ──► [ CG002 ] ──► None
                            ▲
                           tail
   ```

2. **Sau khi gọi `dequeue()` lần 1 (nhận `CG001`, còn 1 phần tử):**
   `head` dịch sang `head.next` (`CG002`), `tail` giữ nguyên tại `CG002`:
   ```text
   head ──► [ CG002 ] ──► None
              ▲
             tail
   ```

3. **Sau khi gọi `dequeue()` lần 2 (nhận `CG002` - phần tử cuối cùng, Bẫy 1):**
   `head = head.next` trở thành `None`. Vì `head is None`, bắt buộc cập nhật `tail = None` để tránh `tail` trỏ lơ lửng vào nút cũ đã bị loại bỏ:
   ```text
   head ──► None
   tail ──► None
   ```

4. **Sau khi có cuộc gọi mới `enqueue(CG003)` trên hàng đợi rỗng:**
   Vì `tail is None`, cả `head` và `tail` đều được gán trỏ cùng tới nút mới `CG003`:
   ```text
   head ──► [ CG003 ] ──► None
              ▲
             tail
   ```

## 4. Big-O và so với list

### Vì sao hàng đợi cần cả `head` và `tail`?
- Trong danh sách liên kết đơn, thao tác lấy phần tử ở đầu (`dequeue`) và xem phần tử đầu (`peek`) thực hiện trực tiếp qua con trỏ `head` trong thời gian hằng số $O(1)$.
- Nếu chỉ có `head` mà không có `tail`, mỗi lần thêm cuộc gọi mới vào cuối hàng (`enqueue`) phải duyệt tuần tự từ `head` đến nút cuối cùng, mất $O(n)$. Khi duy trì thêm con trỏ `tail` luôn trỏ vào nút cuối, thao tác gắn nút mới chỉ cần cập nhật `tail.next = new_node` và `tail = new_node` trong $O(1)$.

### Độ phức tạp thuật toán (Big-O) của các phương thức trong `LinkedQueue`

| Phương thức | Độ phức tạp thời gian | Độ phức tạp không gian phụ | Giải thích |
|---|---|---|---|
| `enqueue(value)` | $O(1)$ | $O(1)$ | Tạo 1 `Node` mới và nối trực tiếp vào `tail`. |
| `dequeue()` | $O(1)$ | $O(1)$ | Cập nhật `head = head.next` (và `tail = None` nếu rỗng), giảm `_size`. |
| `peek()` | $O(1)$ | $O(1)$ | Truy xuất trực tiếp `self.head.value`. |
| `is_empty()` | $O(1)$ | $O(1)$ | So sánh trực tiếp `self._size == 0`. |
| `size()` | $O(1)$ | $O(1)$ | Trả về biến đếm `self._size` được duy trì sẵn. |

*(Lưu ý: Hàm nghiệp vụ `incoming` có bước kiểm tra số điện thoại trùng trong hàng chờ nên mất $O(n)$ để duyệt qua các cuộc gọi đang chờ; các thao tác trên bản thân cấu trúc `LinkedQueue` đều đạt $O(1)$).*

### Vì sao `list.pop(0)` của Python không phù hợp khi hàng chờ dài?
- `list` trong Python được cài đặt dưới dạng mảng động (mảng các con trỏ liên tiếp trong bộ nhớ).
- Khi gọi `list.pop(0)` để nhận cuộc gọi đầu hàng, phần tử tại chỉ số `0` bị xóa bỏ và toàn bộ $n - 1$ phần tử phía sau phải dịch chuyển sang trái 1 vị trí để lấp chỗ trống.
- Do đó, `list.pop(0)` có độ phức tạp $O(n)$ thay vì $O(1)$. Vào giờ cao điểm khi hàng chờ dài hàng nghìn cuộc gọi, tốc độ nhận cuộc gọi sẽ chậm dần tuyến tính theo độ dài hàng đợi, trong khi `LinkedQueue.dequeue()` luôn ổn định ở mức $O(1)$ bất kể quy mô hàng chờ.