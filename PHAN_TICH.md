# Phân tích lỗi: nút Quay lại, Tiến tới

Các ngăn xếp dưới đây được ghi theo thứ tự **đáy -> đỉnh**. `Trang chủ` là trang
khởi đầu; chỉ các thao tác `back`, `forward` mới chuyển một trang hiện tại sang
ngăn đối diện.

## 1. Chạy tay kịch bản (mã hiện tại)

| Thao tác | Trang đang xem | Ngăn quay lại | Ngăn tiến tới |
|---|---|---|---|
| Khởi tạo | Trang chủ | `[]` | `[]` |
| `visit("Điện thoại")` | Điện thoại | `[Trang chủ]` | `[]` |
| `visit("iPhone 15")` | iPhone 15 | `[Trang chủ, Điện thoại]` | `[]` |
| `visit("Ốp lưng")` | Ốp lưng | `[Trang chủ, Điện thoại, iPhone 15]` | `[]` |
| `back()` | iPhone 15 | `[Trang chủ, Điện thoại]` | `[Ốp lưng]` |
| `back()` | Điện thoại | `[Trang chủ]` | `[Ốp lưng, iPhone 15]` |
| `forward()` (mã cũ) | iPhone 15 | `[Trang chủ]` | `[Ốp lưng]` |
| `back()` (mã cũ) | Trang chủ | `[]` | `[Ốp lưng, iPhone 15]` |
| `visit("Sạc dự phòng")` (mã cũ) | Sạc dự phòng | `[Trang chủ]` | `[Ốp lưng, iPhone 15]` |
| `forward()` (mã cũ) | iPhone 15 | `[Trang chủ]` | `[Ốp lưng]` |
| `back()` lần đầu trong vòng lặp cuối | Trang chủ | `[]` | `[Ốp lưng, iPhone 15]` |
| `back()` lần kế tiếp | Trang chủ | `[]` | `[Ốp lưng, iPhone 15, Trang chủ]` |

Sau `forward()` cũ, trang Điện thoại không được đưa lại vào ngăn quay lại. Vì
vậy `back()` tiếp theo lấy thẳng Trang chủ thay vì Điện thoại. Khi gọi
`back()` lần kế tiếp ở Trang chủ, mã cũ đã thêm Trang chủ vào ngăn tiến tới rồi
mới gọi `pop()` trên ngăn quay lại rỗng; `IndexError` xảy ra và ngăn tiến tới
cũng bị thay đổi dở dang.

## 2. Sửa `forward`; chạy tay lại

`forward()` phải chỉ làm gì khi ngăn tiến tới không rỗng; trước khi lấy trang
mới, đẩy trang hiện tại vào ngăn quay lại. Sau hai lần quay lại, ngăn xếp là
quay lại `[Trang chủ]`, tiến tới `[Ốp lưng, iPhone 15]`. Tiến tới cho kết quả
quay lại `[Trang chủ, Điện thoại]`, tiến tới `[Ốp lưng]`, trang hiện tại
`iPhone 15`. Quay lại tiếp theo giờ về đúng `Điện thoại`.

Chỉ sửa `forward()` vẫn chưa đủ: khi mở Sạc dự phòng, ngăn tiến tới cũ còn
`[Ốp lưng, iPhone 15]`; bấm Tiến tới sẽ tới iPhone 15, không phải trang mới.

## 3. Sửa `visit`

Sau khi lưu trang hiện tại vào ngăn quay lại và mở trang mới, `visit()` phải
gọi `clear()` trên ngăn tiến tới. Khi đó sau chuỗi thao tác trên, `visit("Sạc
dự phòng")` để ngăn quay lại `[Trang chủ, Điện thoại]`, trang hiện tại là Sạc
dự phòng và ngăn tiến tới rỗng. Bấm Tiến tới không làm gì nên vẫn ở Sạc dự
phòng, đúng yêu cầu.

## 4. Sửa `back`

Kiểm tra ngăn quay lại trước khi chuyển trạng thái. Nếu rỗng, trả về trang hiện
tại ngay, không gọi `pop()` và không thay đổi ngăn nào. Với kịch bản đã sửa,
bốn lần Quay lại sau khi mở Sạc dự phòng lần lượt đưa tới Điện thoại, Trang chủ,
Trang chủ, Trang chủ. Không còn trang để đi tiếp thì trang hiện tại được giữ
nguyên; dòng cuối in `Trang chủ`.

## 5. So sánh với hoàn tác, làm lại

| ProductBrowser | DescriptionEditor |
|---|---|
| `visit(page)`: mở trang mới; xóa lịch sử tiến tới | `write(part)`: ghi nội dung mới; theo cùng quy tắc cần xóa lịch sử làm lại |
| `back()`: trở về trang trước, lưu trang hiện tại vào ngăn tiến tới | `undo()`: hoàn tác thay đổi, lưu thao tác vào ngăn làm lại |
| `forward()`: đi lại trang kế tiếp, lưu trang hiện tại vào ngăn quay lại | `redo()`: làm lại thay đổi, lưu nội dung trở lại |

Hai lớp cùng dùng hai ngăn xếp để lưu trạng thái có thể đảo ngược: `back` tương
ứng với `undo`, `forward` tương ứng với `redo`, còn mở trang/ghi mới là thao tác
mới làm mất nhánh làm lại. `ProductBrowser` lưu các trang; `DescriptionEditor`
lưu các phần nội dung đã thay đổi. Trong mã `DescriptionEditor` ở bài liền kề,
`write()` hiện chưa xóa `redo_stack`; bảng trên mô tả hành vi tương ứng cần có
theo quy tắc xóa nhánh làm lại, không khẳng định mã đó đã thực hiện việc xóa.

## 6. Bộ dữ liệu thử

| Chuỗi thao tác | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Khởi tạo `Home`, gọi `back()` khi chưa mở trang | Trả `Home`, trạng thái không đổi | Đạt |
| `visit("A")`, gọi `forward()` khi chưa quay lại | Trả `A`, trạng thái không đổi | Đạt |
| `Home -> A -> B`, quay lại hết (`back()` ba lần), rồi tiến tới hết (`forward()` ba lần) | Lần quay lại trả `A`, `Home`, `Home`; tiến tới trả `A`, `B`, `B` | Đạt |
| `Home -> A -> B`, `back()` về `A`, `visit("X")`, `forward()`, rồi `back()` | Tiến tới vẫn ở `X`; quay lại về `A` | Đạt |

## 7. Độ phức tạp

Với list Python làm ngăn xếp, `append()` và `pop()` ở cuối list có thời gian
O(1) trung bình (amortized). `back()` và `forward()` là O(1) trung bình; khi
ngăn tương ứng rỗng, kiểm tra và trả về cũng O(1). `visit()` cần
`_forward.clear()`, mất O(f) với f là số trang trong ngăn tiến tới, nên tổng
thời gian O(f) (tệ nhất O(n)); nếu ngăn tiến tới rỗng thì phần còn lại là O(1).
