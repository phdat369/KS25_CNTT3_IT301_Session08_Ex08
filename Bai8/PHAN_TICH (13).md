# Phân tích lỗi: nút "Bài trước" và "Bài tiếp theo"

## 1. current ở đâu sau play_first() và next_song()? prev_song() hiện tại dời theo liên kết nào?



Sau play_first(), current trỏ đến Node ZM001 vì play_first() gán self.current = self.head

Sau next_song(), current trỏ đến Node ZM002 vì phương thức này di chuyển theo liên kết next

Tuy nhiên, prev_song() hiện tại cũng sử dụng self.current.next, nên nó tiếp tục đi về phía sau thay vì lùi về bài trước

Vì vậy, khi đang ở ZM002 mà bấm "Bài trước", chương trình lại chuyển sang ZM003

## 2. Dòng lệnh cần sửa trong prev_song

self.current = self.current.prev

## 3. Lần bấm "Bài trước" thứ hai: current thành gì? Vì sao AttributeError?

Khi thực hiện:

self.current = self.current.next

Do ZM003 là Node cuối cùng nên ZM003.next = None.

Vì vậy, sau phép gán:

self.current = None

Tiếp theo, chương trình thực hiện:

return "Đang phát: " + self.current.value

Lúc này current là None, không có thuộc tính value, nên Python báo lỗi:

AttributeError: 'NoneType' object has no attribute 'value'

## 4. Vì sao phải kiểm tra biên trước khi dời current?

Phải kiểm tra biên trước khi di chuyển để đảm bảo current không bị mất liên kết với bài đang phát

Nếu đang ở bài cuối mà vẫn di chuyển theo next, current sẽ trở thành None

Tương tự, nếu đang ở bài đầu mà di chuyển theo prev, current cũng sẽ trở thành None

Khi gặp trường hợp không thể di chuyển, chương trình phải giữ nguyên current và trả về thông báo tương ứng

Vì vậy, phải kiểm tra điều kiện trước, nếu còn Node tiếp theo hoặc phía trước thì mới di chuyển current

## 5. Điều kiện "đang ở bài cuối", "đang ở bài đầu" chỉ dùng current

Đang ở bài cuối:

self.current.next is None

Đang ở bài đầu:

self.current.prev is None

## 6. Trình phát mới mở: current là gì? next_song() báo lỗi gì?

Khi tạo một trình phát mới:

new_player = Player()

current có giá trị None vì trong hàm khởi tạo đã gán:

self.current = None

Khi gọi next_song(), chương trình thực hiện:

self.current = self.current.next

Vì self.current đang là None, Python không thể truy cập thuộc tính next.

Do đó, chương trình báo lỗi:

AttributeError: 'NoneType' object has no attribute 'next'

Lỗi xảy ra tại dòng:

self.current = self.current.next

Cần kiểm tra current is None trước khi truy cập next hoặc prev

## 7. play_first() khi danh sách chưa có bài: hiện tại làm gì, sửa thế nào?

Hiện tại, play_first() thực hiện:

self.current = self.head
return "Đang phát: " + self.current.value

Nếu danh sách trống thì head là None, dẫn đến current cũng là None

Khi truy cập self.current.value, chương trình sẽ báo lỗi AttributeError

Cần sửa bằng cách kiểm tra danh sách trống trước khi truy cập value:

def play_first(self):
    if self.head is None:
        return "Danh sách phát đang trống"

    self.current = self.head
    return "Đang phát: " + self.current.value

## 8. Số bước mỗi lần bấm nút; nếu là danh sách liên kết đơn thì nút "Bài trước" tốn bao nhiêu?

## Bảng trạng thái (nên điền)

| Thao tác    | current trước | current sau | Thông báo trả về                          |
| ------------ | --------------- | ----------- | --------------------------------------------- |
| play_first() | None            | ZM001       | Đang phát: ZM001                            |
| next_song()  | ZM001           | ZM002       | Đang phát: ZM002                            |
| prev_song()  | ZM002           | ZM001       | Đang phát: ZM001                            |
| prev_song()  | ZM001           | ZM001       | Đã ở bài đầu, không thể lùi          |
| next_song()  | ZM001           | ZM002       | Đang phát: ZM002                            |
| next_song()  | ZM002           | ZM003       | Đang phát: ZM003                            |
| next_song()  | ZM003           | ZM003       | Đã ở bài cuối, không thể chuyển tiếp |
| next_song()  | ZM003           | ZM003       | Đã ở bài cuối, không thể chuyển tiếp |
