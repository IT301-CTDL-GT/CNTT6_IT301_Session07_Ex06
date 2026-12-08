# Phân tích lỗi `play_now`

## Vì sao kết quả sai?

1. Sau lần gọi đầu tiên, thứ tự liên kết đã đúng nhưng `size` thành 5. `playlist.add_first(code)` tăng `size` thêm 1; đoạn gỡ node trước đó không giảm `size`. Cần giảm `playlist.size` ngay sau khi gỡ node tìm thấy, trước khi gọi `add_first`, để hai thao tác bù trừ nhau.
2. Khi gỡ `ZM004` ở cuối danh sách, lệnh `prev.next = prev.next.next` đặt `prev.next` thành `None`, nhưng không cập nhật `tail`. Vì vậy `tail` vẫn trỏ tới node `ZM004` đã bị tách khỏi chuỗi bắt đầu từ `head`. Khi gỡ node cuối, cần gán `playlist.tail = prev` ngay sau khi nối lại các node, trước khi thêm bài lên đầu.
3. Vòng lặp chỉ kiểm tra `prev.next`, không kiểm tra `head` trực tiếp. Nếu mã cần tìm đang ở đầu, vòng lặp không gỡ node đó nhưng vẫn gọi `add_first(code)`, khiến mã bài đầu xuất hiện hai lần.
4. Với `ZM999`, vòng lặp đi tới node cuối rồi dừng khi `prev.next is None`. Mã không kiểm tra trường hợp này sau vòng lặp, nên vẫn thêm `ZM999` lên đầu và luôn trả về `True`.
5. Do `tail` vẫn trỏ tới node `ZM004` đã tách, `add_last("ZM005")` nối `ZM005` vào node đó thay vì vào node cuối còn được nối với `head`. Vì vậy, khi duyệt từ `head`, không thể tới `ZM005`.
6. Với danh sách rỗng, `playlist.head` là `None`; biến `prev` cũng là `None`. Biểu thức `prev.next` trong điều kiện `while` gây `AttributeError`.

## Thứ tự kiểm tra và xử lý

1. Nếu danh sách rỗng (`head is None`), không có node để chuyển lên đầu: trả về `False`.
2. Nếu mã bài đã ở `head`, danh sách đã đúng vị trí: không thay đổi gì và trả về `True`.
3. Duyệt các node còn lại để tìm mã bài. Nếu đi hết danh sách mà không thấy, giữ nguyên danh sách và trả về `False`.
4. Nếu tìm thấy, nối node đứng trước với node đứng sau. Nếu node vừa gỡ là `tail`, lùi `tail` về node đứng trước. Giảm `size`, thêm bài lên đầu rồi trả về `True`.

## Độ phức tạp

Thời gian chạy là **O(n)** trong trường hợp xấu nhất, vì hàm có thể phải duyệt toàn bộ danh sách để tìm mã bài. Việc cập nhật liên kết, `tail` và `size` chỉ tốn **O(1)**; phần tìm kiếm quyết định độ phức tạp tổng thể.
