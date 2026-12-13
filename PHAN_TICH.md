# Phân tích lỗi: chồng phiếu xuất kho cài bằng chuỗi nút

## 1. Chuỗi nút sau ba lần push; head sau lần pop đầu

```text
head -> ["PX03"] -> ["PX02"] -> ["PX01"] -> None   (_size = 3)
```

- Sau lần pop() đầu của mã cũ, head **vẫn trỏ vào "PX03"** vì pop() không dời head sang head.next và không giảm _size.
- Vì head không đổi nên lần pop() sau vẫn đọc head.value và tiếp tục trả về "PX03".

## 2. Sửa pop; thứ tự các dòng

Thêm 2 dòng sau value = self.head.value và trước return value:

```python
value = self.head.value      # 1. Đọc giá trị nút đỉnh
self.head = self.head.next   # 2. Chuyển head sang nút kế tiếp
self._size -= 1              # 3. Giảm _size
return value
```

- Nếu đổi thứ tự (chuyển head trước khi đọc value):
  - Còn ≥ 2 phiếu: trả nhầm phiếu kế tiếp ("PX02"), mất "PX03".
  - Còn 1 phiếu: head thành None nên self.head.value gây AttributeError.

## 3. Nút PX03 cũ sau khi sửa

- Sau khi dời head sang "PX02", **không còn tham chiếu nào** tới nút Node("PX03") (chỉ còn chuỗi "PX03" được trả về).
- Python sẽ **tự động giải phóng bộ nhớ** của nút đó khi số tham chiếu về 0 (garbage collection).

## 4. peek trả None

- **Sai đặc tả:** đặc tả yêu cầu chồng rỗng phải báo IndexError("ngăn xếp rỗng"); trả None khiến không phân biệt được chồng rỗng hay dữ liệu là None.
- **Tình huống gây lỗi ở quầy:** giao diện chạy "Phiếu: " + slips.peek() hoặc slips.peek().upper() khi chồng rỗng sẽ văng TypeError/AttributeError thay vì bắt IndexError để báo hết phiếu.

## 5. Big-O; vì sao cần _size

- push: O(1) | pop: O(1) | peek: O(1) | size: O(1).
- Cần _size để size() chạy trong O(1); nếu duyệt chuỗi nút để đếm mỗi lần cập nhật màn hình sẽ tốn O(n).

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Chồng 1 phiếu: push("PX01"), pop() | Trả "PX01", is_empty() == True, size() == 0 | Đạt |
| Pop chồng rỗng: SlipStack().pop() | Báo IndexError("ngăn xếp rỗng"), size() == 0 | Đạt |
| Push sau khi pop hết: push("PX01"), pop(), push("PX02"), peek(), pop() | peek() == "PX02", size() == 1, pop() trả "PX02", size() == 0 | Đạt |
| Peek 2 lần liên tiếp: push("PX01"), push("PX02"), peek(), peek() | Cả 2 lần trả "PX02", size() == 2 | Đạt |

## 7. So sánh SlipStack với ArrayStack (list, đỉnh ở cuối)

| Tiêu chí | SlipStack (chuỗi nút) | ArrayStack (list, đỉnh ở cuối) |
|---|---|---|
| Big-O | push, pop, peek, size: đều O(1) xấu nhất | peek, size, pop: O(1); push: O(1) trung bình, O(n) xấu nhất khi mở rộng mảng |
| Bộ nhớ thêm | Tốn thêm object Node (con trỏ next + header) cho từng phần tử; không cấp phát thừa dung lượng | Không tốn Node cho từng phần tử, lưu liền kề; có thể cấp phát dư dung lượng trống |
