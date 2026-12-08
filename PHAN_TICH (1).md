# Phân tích lỗi: tính năng "Phát ngay"

## 1. Vì sao số bài thành 5 sau lần gọi đầu? Thiếu dòng lệnh nào?

Ban đầu danh sách có 4 node và `size = 4`. Khi tìm thấy `ZM003`, mã cũ chỉ nối `prev.next` sang node kế tiếp để gỡ node `ZM003`, nhưng không giảm `size`. Sau đó `playlist.add_first(code)` tạo một node mới và tăng `size` thêm 1. Vì vậy `size` thành 5 dù số node thực tế vẫn là 4.

Nếu làm theo cách gỡ rồi thêm lại bằng `add_first`, cần thêm `playlist.size -= 1` ngay sau khi gỡ node thành công và trước khi gọi `playlist.add_first(code)`. Cách sửa bên dưới chuyển chính node tìm được lên đầu nên không thay đổi `size`.

## 2. Lần gọi thứ hai: tail trỏ tới node nào sau khi gỡ? Lệnh cần thêm

Khi `ZM004` đang ở cuối, mã cũ gỡ nó khỏi liên kết bằng `prev.next = prev.next.next`, nhưng không cập nhật `tail`. Do đó `tail` vẫn trỏ tới node `ZM004` vừa bị tách khỏi danh sách. Cần cập nhật `playlist.tail = prev` ngay khi xác định node cần gỡ chính là `playlist.tail`, trước khi chuyển node đó lên đầu.

## 3. Lần gọi thứ ba: vì sao có hai bài ZM004?

Vòng `while` bắt đầu kiểm tra từ `prev.next`, không kiểm tra chính node `head`. Khi `ZM004` đã ở đầu, vòng lặp không nhận ra trường hợp này. Mã cũ tiếp tục gọi `add_first("ZM004")`, tạo thêm một node mới có cùng mã, nên danh sách xuất hiện hai bài `ZM004`. Cần kiểm tra `playlist.head.value == code` trước vòng lặp và trả về `True` ngay.

## 4. Lần gọi với ZM999: vì sao bài vẫn được thêm và hàm trả True?

Khi không tìm thấy mã, vòng `while` đi đến node cuối rồi kết thúc vì `prev.next is None`. Mã cũ không có nhánh xử lý "không tìm thấy", vẫn gọi `add_first(code)` và luôn `return True`. Cần trả về `False` ngay sau khi duyệt hết danh sách mà không tìm thấy node; không được thay đổi danh sách.

## 5. Vì sao ZM005 không xuất hiện?

Sau khi gỡ node cuối `ZM004`, `tail` vẫn trỏ tới node `ZM004` đã bị tách khỏi chuỗi bắt đầu từ `head`. Khi `add_last("ZM005")` chạy, nó nối `ZM005` vào `tail.next` của node bị tách, không nối vào node cuối có thể đi tới từ `head`. Vì vậy duyệt từ `head` không thấy `ZM005`. Phải cập nhật `tail` về node đứng trước (`prev`) khi gỡ node cuối.

## 6. Vì sao danh sách rỗng báo AttributeError?

Khi danh sách rỗng, `playlist.head` là `None`. Mã cũ gán `prev = playlist.head`, sau đó truy cập `prev.next`. Vì `prev` là `None`, thao tác đọc thuộc tính `next` gây `AttributeError`. Cần kiểm tra `playlist.head is None` trước khi truy cập `next` và trả về `False`.

## 7. Các trường hợp play_now phải kiểm tra và giá trị trả về

| Trường hợp | Việc cần làm | Trả về |
|---|---|---|
| Danh sách rỗng | Không có node để tìm; giữ nguyên danh sách | `False` |
| Bài đã ở đầu | Không cần thay đổi liên kết | `True` |
| Bài ở giữa | Nối node trước với node sau, chuyển node tìm được lên đầu; `tail` không đổi | `True` |
| Bài ở cuối | Nối node trước với `None`, cập nhật `tail` về node trước, chuyển node tìm được lên đầu | `True` |
| Không có bài | Duyệt hết danh sách, giữ nguyên danh sách | `False` |

## 8. Big-O thời gian của play_now và lý do

Độ phức tạp thời gian là **O(n)** với `n` là số node trong danh sách. Trong trường hợp xấu nhất, hàm phải duyệt qua toàn bộ danh sách để tìm `code` hoặc kết luận không có bài đó. Các thao tác cập nhật `next`, `head`, `tail` sau khi tìm thấy node đều là O(1).
