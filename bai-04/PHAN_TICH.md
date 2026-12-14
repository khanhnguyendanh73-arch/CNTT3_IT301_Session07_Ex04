# Phân tích lỗi: lịch sử nghe nhạc

## 1. Sau bốn lệnh add_last, prev của ZM004 và của ZM002 là gì?
- Khi khởi tạo, Node đặt mặc định self.prev = None. Mã nguồn hiện tại của add_last chỉ gán liên kết chiều xuôi (self.tail.next = node) mà không hề gán con trỏ ngược .prev cho node mới.
- Do đó, sau bốn lệnh add_last:
   prev của node ZM004 là None.
   prev của node ZM002 cũng là None.
## 2. Vì sao duyệt xuôi đủ bốn bài, duyệt ngược chỉ được một bài?
- Duyệt xuôi (to_text): Bắt đầu từ self.head (ZM001) và đi theo con trỏ .next. Vì add_last đã nối đầy đủ liên kết chiều xuôi (ZM001 -> ZM002 -> ZM003 -> ZM004 -> None), hàm duyệt qua trọn vẹn cả bốn bài.
- Duyệt ngược (to_text_backward): Bắt đầu từ self.tail (ZM004) và đi lùi theo con trỏ .prev. Ngay ở node đầu tiên gặp phải (ZM004), current.prev đã là None nên vòng lặp while current is not None: dừng ngay lập tức, chỉ lấy được duy nhất bài ZM004.
## 3. Dòng lệnh cần thêm trong add_last: ở nhánh nào, trước hay sau self.tail = node, vì sao?
else:
      node.prev = self.tail
      self.tail.next = node
      self.tail = node
    - Nếu đặt sau self.tail = node, biến self.tail lúc đó đã trỏ sang chính node mới, khiến node.prev = self.tail làm node tự trỏ ngược vào chính nó thay vì trỏ về node đứng liền trước
## 4. Sau khi sửa add_last, dòng "Bài đứng trước bài cũ nhất" in ra gì? Vì sao?
- Nếu chỉ sửa xong add_last mà chưa sửa remove_first, chạy lại chương trình thì dòng "Bài đứng trước bài cũ nhất:" sẽ in ra đối tượng node ZM001 thay vì None (và khi in từ mới về cũ sau khi bỏ ZM001, danh sách vẫn hiện ZM004 -> ZM003 -> ZM002 -> ZM001 -> None).

- Sau khi sửa add_last, ZM002.prev đã trỏ tới ZM001. Khi remove_first() dời self.head sang ZM002, hàm không xóa liên kết ngược của head mới (self.head.prev = None), nên ZM002 vẫn giữ tham chiếu prev trỏ về node ZM001 đã bị gỡ khỏi lịch sử.
## 5. Lệnh cần thêm trong remove_first để head mới không còn liên kết về node đã bỏ
if self.head is not None:
    self.head.prev = None
## 6. Lịch sử một bài: sau remove_first thì head, tail là gì? Sửa thế nào?
- Với lịch sử chỉ có một bài (ZM010), cả head và tail đều trỏ tới ZM010.
- Ở mã hiện tại, sau remove_first(), self.head trở thành None, nhưng self.tail vẫn trỏ tới node ZM010 do không có lệnh cập nhật tail.
- Cách sửa: Kiểm tra nếu self.head is None sau khi dời con trỏ thì phải gán đồng thời self.tail = None
## 7. remove_first trên lịch sử trống: vì sao AttributeError? Kiểm tra gì, báo lỗi nào?
- Khi lịch sử trống, self.head là None. Lệnh remove_first() thực thi code = self.head.value, cố truy cập thuộc tính .value trên đối tượng NoneType và gây ra lỗi AttributeError: 'NoneType' object has no attribute 'value'.

- Ngay đầu phương thức remove_first(), cần kiểm tra điều kiện if self.head is None: và chủ động ném ra ngoại lệ raise IndexError
## 8. Vì sao không báo lỗi mà kết quả vẫn sai? Phát hiện loại lỗi này bằng cách nào?
- Về mặt cú pháp và kiểu dữ liệu Python, việc bỏ quên gán node.prev hay không đặt lại self.tail = None đều là các phép gán hợp lệ , không vi phạm quy tắc thực thi của trình thông dịch nên không phát sinh ngoại lệ (Exception). Đây là lỗi logic (Logic Error) làm sai lệch tính toàn vẹn của cấu trúc dữ liệu.

- Cách phát hiện:

    + Viết kiểm thử đơn vị (Unit Test) kiểm tra đầy đủ cả hai chiều duyệt (xuôi và ngược) cùng các trường hợp biên (lịch sử rỗng, lịch sử 1 bài, xóa đầu/cuối).

    + Kiểm tra tính bất biến của cấu trúc (Invariant check): đảm bảo sau mọi thao tác, head.prev is None, tail.next is None, khi size == 0 thì cả head và tail đều phải là None, và mọi cặp nút liền kề đều thỏa mãn node.next.prev is node