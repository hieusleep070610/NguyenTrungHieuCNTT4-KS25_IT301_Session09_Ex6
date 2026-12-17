# Phân tích lỗi: hàng chờ đóng gói cài bằng chuỗi nút

## 1. Chuỗi nút sau ba lần enqueue (mã hiện tại)

Lần 1: TK101(head/tail) -> None
Lần 2: TK101(head) -> TK102 -> None
Lần 3: TK101(head) -> TK103 -> None

Vẫn còn dòng self.tail.next = node tức lần 3 ghi đè lên lần 2

## 2. Sửa enqueue; vì sao peek lộ lỗi; sửa peek
Cách sửa là cập nhật tail mới : self.tail = node 

Peek lỗi vì đang lấy giá trị ở cuối thay vì đầu

Sửa self.tail.value thành self.head.value

## 3. Hàng rỗng rồi thêm 2 đơn

| Bước | head | tail | Chuỗi nút |
|---|---|---|---|
|Ban đầu |TK101 |TK103 |3 |
|1 |TK102 |TK103 |2 |
|2 |TK103 |TK103 |1 |
|3 |None|TK103 |0 |

## 4. Sửa dequeue; tail is None
def dequeue(self):
    if self.head is None:
        raise IndexError("hàng đợi rỗng")

    value = self.head.value
    self.head = self.head.next

    if self.head is None:
        self.tail = None

    self._size -= 1
    return value

## 5. Big-O; nếu không có tail
enqueue() : độ phức tạp là O(1) . Thêm node mới vào cuối

dequeue() : độ phức tạp là O(1) . lấy node head

peek() : độ phức tạp là O(1) . Lấy node head nhưng không thay đổi danh sách
## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
|TK101(head) -> TK103 -> None |cập nhật lại tail sau khi thêm |TK101(head) ->TK102 -> TK103 -> None |
|Rỗng nhưng vẫn tail vẫn còn |tail = None |Rỗng |
