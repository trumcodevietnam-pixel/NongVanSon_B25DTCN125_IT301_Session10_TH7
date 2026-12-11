# PHÂN TÍCH LỖI HÀNG CHỜ TỔNG ĐÀI TIKI

## 1. Chạy tay kịch bản với mã hiện tại

Mã cũ dùng `append()` để thêm cả yêu cầu thường và yêu cầu gấp, đồng thời dùng `pop()` để lấy phần tử bên phải.

| Thao tác | waiting (trái → phải) | Kết quả |
|---|---|---|
| Khởi tạo | [] | |
| add("YC01") | [YC01] | |
| add("YC02") | [YC01, YC02] | |
| add("YC03") | [YC01, YC02, YC03] | |
| add_urgent("GAP1") | [YC01, YC02, YC03, GAP1] | |
| serve() | [YC01, YC02, YC03] | GAP1 |
| serve() | [YC01, YC02] | YC03 |
| serve() | [YC01] | YC02 |
| add("YC04") | [YC01, YC04] | |
| serve() | [YC01] | YC04 |
| serve() | [] | YC01 |
| serve() | [] | IndexError |

Hàng chờ đang hoạt động như **Stack (ngăn xếp, LIFO)** vì thêm bằng `append()` và lấy bằng `pop()` ở cùng một đầu.

## 2. Vì sao GAP1 vẫn được phục vụ đầu tiên?

GAP1 được thêm sau cùng bằng `append()`, nên nó nằm ở bên phải deque. `serve()` dùng `pop()` lấy phần tử bên phải, vì vậy GAP1 được phục vụ đầu tiên chỉ do nó được thêm sau cùng, không phải vì hệ thống ưu tiên yêu cầu gấp.

Nếu thêm một yêu cầu thường YC04 sau GAP1, YC04 cũng nằm ở bên phải và sẽ được phục vụ trước GAP1. Điều này sai đặc tả.

## 3. Sửa serve() và add_urgent()

- `add(code)` dùng `append(code)`: yêu cầu thường vào cuối hàng.
- `add_urgent(code)` dùng `appendleft(code)`: yêu cầu gấp vào đầu hàng.
- `serve()` dùng `popleft()`: lấy yêu cầu ở đầu hàng.

Nếu thêm G1 rồi thêm G2, G2 nằm trước G1 nên G2 được phục vụ trước. Điều này đúng đặc tả: nhiều yêu cầu gấp thì yêu cầu đến sau đứng trước.

## 4. Xử lý khi hàng rỗng

Trước khi gọi `popleft()`, cần kiểm tra `self.waiting`. Nếu hàng rỗng thì trả về `None`.

Không thêm `None` vào `recent`, vì `None` không phải mã của một yêu cầu đã được phục vụ. Danh sách gần nhất chỉ lưu những yêu cầu thực sự được phục vụ.

## 5. deque(maxlen=3) và recent_list()

`recent` dùng `deque(maxlen=3)` và `appendleft(code)`. Mã mới nhất được thêm bên trái. Khi deque đã có đủ 3 mã, thêm mã mới sẽ tự loại mã cũ nhất ở bên phải.

Nếu đổi sang `append(code)`, thứ tự bên trong deque sẽ là cũ nhất trước, mới nhất sau. Khi đó `recent_list()` cần trả về `list(reversed(self.recent))` để vẫn hiển thị mới nhất trước.

## 6. Bốn bộ dữ liệu thử

| Trường hợp | Thao tác | Kết quả mong đợi |
|---|---|---|
| Hàng rỗng | Tạo desk mới, gọi serve() | `None`; recent_list() là `[]` |
| Chỉ có yêu cầu gấp | add_urgent("G1"), add_urgent("G2"), serve() hai lần | `G2, G1`; gần nhất `[G1, G2]` |
| Phục vụ 5 lượt | add("A"), add("B"), add("C"), add("D"), add("E"), serve() 5 lần | `A, B, C, D, E`; gần nhất `[E, D, C]` |
| Xen kẽ thêm và phục vụ | add("A"), add("B"), serve(), add_urgent("G1"), add("C"), serve(), serve(), serve() | `A, G1, B, C`; gần nhất `[C, B, G1]` |

## 7. Độ phức tạp Big-O

| Phương thức | Độ phức tạp | Giải thích |
|---|---|---|
| `add(code)` | O(1) | `append()` thêm ở cuối deque |
| `add_urgent(code)` | O(1) | `appendleft()` thêm ở đầu deque |
| `serve()` | O(1) | Kiểm tra rỗng và `popleft()` lấy ở đầu deque |
| `recent_list()` | O(1) | Sao chép tối đa 3 phần tử; maxlen cố định bằng 3 |

