# Phân tích và thiết kế: tổng đài Mobifone

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem hàng chờ | Lựa chọn `1` (`str`) | Danh sách `1. CGxxx \| <số>` và `Đang chờ: <n> cuộc gọi` | Hàng chờ rỗng: `Không có cuộc gọi đang chờ.` và `Đang chờ: 0 cuộc gọi` |
| 2. Có cuộc gọi đến | Lựa chọn `2` (`str`), `Số điện thoại` (`str`) | `Đã xếp CGxxx (<số>), vị trí <n>.` | Bẫy 3 (số đang chờ gọi lại): `Lỗi: Số <số> đang trong hàng chờ`<br>Bẫy 4 (thiếu/thừa chữ số, không bắt đầu bằng `0`, có ký tự không phải số, chuỗi rỗng): `Lỗi: Số điện thoại phải gồm 10 chữ số, bắt đầu bằng 0` |
| 3. Nhận cuộc gọi | Lựa chọn `3` (`str`) | `Đang nghe CGxxx (<số>).` | Bẫy 4 (nhận khi hàng trống): `Lỗi: Không có cuộc gọi đang chờ` |
| 4. Xem cuộc gọi tiếp theo | Lựa chọn `4` (`str`) | `Tiếp theo: CGxxx (<số>)` (Bẫy 2: gọi nhiều lần vẫn cùng cuộc gọi, số đang chờ không đổi) | Hàng chờ rỗng: `Không có cuộc gọi đang chờ.` |
| 5. Thoát | Lựa chọn `5` (`str`) | `Tổng đài kết thúc ca trực. Tạm biệt!` và kết thúc chương trình | — |
| Nhập menu sai | Chuỗi khác `1..5` (`str`) | — | Bẫy 4: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` (không dừng chương trình) |

## 2. Luồng chương trình

```text
Khởi tạo queue = make_queue()  (3 cuộc gọi mẫu: CG001, CG002, CG003; issued = 3)

Lặp vô hạn:
    In menu chính (1..5)
    Đọc choice = input("Chọn chức năng (1-5): ").strip()

    Nếu choice == "1":
        Lấy danh sách cuộc gọi đang chờ qua waiting(queue)
        Nếu rỗng -> in "Không có cuộc gọi đang chờ."
        Ngược lại -> in từng dòng "<stt>. <mã> | <số>"
        In "Đang chờ: <queue.size()> cuộc gọi"

    Nếu choice == "2":
        Đọc phone_text = input("Số điện thoại: ")
        Thử gọi incoming(queue, phone_text):
            - Bỏ khoảng trắng hai đầu
            - Kiểm tra đúng 10 chữ số ASCII, bắt đầu bằng '0' -> sai ném ValueError
            - Duyệt từ head kiểm tra số đã tồn tại trong hàng chờ -> trùng ném ValueError
            - Tăng queue.issued += 1, tạo mã CG{issued:03d}, enqueue(mã, số)
            - In "Đã xếp <mã> (<số>), vị trí <queue.size()>."
        Nếu bắt được ValueError -> in "Lỗi: <thông báo>"

    Nếu choice == "3":
        Thử gọi answer(queue):
            - Nếu hàng rỗng -> ném ValueError("Không có cuộc gọi đang chờ")
            - Ngược lại -> dequeue() lấy cuộc gọi đầu hàng
            - In "Đang nghe <mã> (<số>)."
        Nếu bắt được ValueError -> in "Lỗi: <thông báo>"

    Nếu choice == "4":
        Nếu queue.is_empty() -> in "Không có cuộc gọi đang chờ."
        Ngược lại -> lấy (mã, số) = queue.peek() (không lấy ra) và in "Tiếp theo: <mã> (<số>)"

    Nếu choice == "5":
        In "Tổng đài kết thúc ca trực. Tạm biệt!"
        Thoát vòng lặp

    Ngược lại:
        In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
```

## 3. Sơ đồ head, tail

Giả sử hàng chờ ban đầu có 3 cuộc gọi (`CG001`, `CG002`, `CG003`), thực hiện nhận đến khi hết rồi có cuộc gọi mới (`CG004`):

1. **Ban đầu (`size = 3`)**:
   ```text
   head -> [CG001] -> [CG002] -> [CG003] -> None
                                    ^
                                   tail
   ```

2. **Sau `answer()` lần 1 — nhận `CG001` (`size = 2`)**:
   ```text
   head -> [CG002] -> [CG003] -> None
                         ^
                        tail
   ```

3. **Sau `answer()` lần 2 — nhận `CG002` (`size = 1`)**:
   ```text
   head -> [CG003] -> None
             ^
            tail
   (head và tail cùng trỏ tới [CG003])
   ```

4. **Sau `answer()` lần 3 — nhận `CG003`, phần tử cuối cùng (`size = 0`)**:
   ```text
   head -> None
   tail -> None
   (Khi head thành None thì phải đặt tail = None để tránh trỏ treo tới nút đã lấy)
   ```

5. **Có cuộc gọi mới `CG004` (`size = 1`)**:
   ```text
   head -> [CG004] -> None
             ^
            tail
   (Vì tail đang là None, cả head và tail cùng trỏ tới nút mới [CG004])
   ```

## 4. Big-O và so với list

### Tại sao `LinkedQueue` cần cả `head` và `tail`?
- `head` trỏ vào đầu hàng đợi để `dequeue()` và `peek()` lấy/xem phần tử đầu tiên ngay lập tức trong $O(1)$ mà không cần duyệt.
- `tail` trỏ vào cuối hàng đợi để `enqueue()` gắn nút mới vào `tail.next` và cập nhật `tail` trong $O(1)$. Nếu chỉ có `head`, mỗi lần thêm cuộc gọi mới phải duyệt từ đầu đến cuối danh sách mất $O(n)$.

### Độ phức tạp Big-O của các phương thức `LinkedQueue`

| Phương thức | Độ phức tạp | Giải thích |
|---|---|---|
| `enqueue(value)` | $O(1)$ | Tạo `Node` mới và nối trực tiếp sau `tail` |
| `dequeue()` | $O(1)$ | Lấy `head.value` và dịch `head = head.next` |
| `peek()` | $O(1)$ | Đọc trực tiếp `head.value` |
| `is_empty()` | $O(1)$ | Kiểm tra `self._size == 0` |
| `size()` | $O(1)$ | Trả về biến đếm `self._size` được cập nhật sẵn |

*(Lưu ý: `incoming()` có bước kiểm tra trùng số đang chờ nên duyệt danh sách mất $O(n)$, còn riêng các thao tác hàng đợi đều là $O(1)$.)*

### Vì sao `list.pop(0)` không phù hợp khi hàng chờ dài?
- Python `list` là mảng động lưu các phần tử liên tiếp trong bộ nhớ.
- Khi gọi `list.pop(0)` để lấy cuộc gọi đầu hàng, toàn bộ $n - 1$ phần tử còn lại phía sau phải dịch sang trái 1 vị trí, tốn thời gian $O(n)$.
- Vào giờ cao điểm khi hàng chờ có hàng nghìn cuộc gọi, mỗi lần tổng đài viên nhận cuộc gọi đều phải dịch cả mảng khiến hệ thống chậm dần, trong khi `LinkedQueue.dequeue()` luôn ổn định ở $O(1)$.
