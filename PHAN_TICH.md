# Phân tích và thiết kế: kho sách Fahasa

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | không nhập, lấy kho sách ra xem | in từng sách có số thứ tự rồi `Tổng: <n> đầu sách, <tổng cuốn> cuốn, trị giá <tiền>` | kho rỗng: `Kho sách đang trống.` |
| 2 | mã sách; mã đã có thì hỏi thêm số lượng nhập, mã mới thì hỏi tên, giá, số lượng (chữ) | mã đã có: `Mã đã có: <tên> (tồn <n>).` rồi `Đã cộng thêm sách. Tồn mới: <n>.`; mã mới: `Đã thêm sách mới <MÃ>. Kho có <n> đầu sách.` | `Lỗi: ...`: mã trống, mã đã có trong kho, tên trống, giá không phải số nguyên dương, số lượng không phải số nguyên dương |
| 3 | mã sách, số lượng bán (chữ) | `Đã bán. <tên> còn <n> cuốn.` | `Lỗi: Mã sách <MÃ> không có trong kho`, `Lỗi: Số lượng phải là số nguyên dương`, `Lỗi: Không đủ sách: còn <n> cuốn` |
| 4 | không nhập (top 3) | `Top 3 sách tồn nhiều nhất:` rồi từng dòng có số thứ tự | kho rỗng: `Kho sách đang trống.` |
| Menu | lựa chọn (chữ) | làm chức năng vừa chọn, chọn 5 in `Đã đóng sổ kho. Hẹn gặp lại!` rồi thoát | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` rồi hỏi lại |

## 2. Luồng chương trình

- Tạo `books = make_books()`, rồi lặp: in menu, hỏi `Chọn chức năng (1-5):`.
- Bấm 1 → `show_books`, 2 → `receive_menu`, 3 → `sell_menu`, 4 → `top_menu`; bấm 5 → in `Đã đóng sổ kho. Hẹn gặp lại!` rồi dừng; bấm khác → in `Lựa chọn không hợp lệ...` rồi hỏi lại.
- `show_books`: rỗng thì in `Kho sách đang trống.`, không thì in từng sách kèm số thứ tự rồi in dòng tổng.
- `receive_menu`: hỏi mã; mã đã có thì hỏi số lượng nhập thêm, mã mới thì hỏi tên, giá, số lượng; in kết quả hoặc `Lỗi: ...`.
- `sell_menu`: hỏi mã và số lượng bán, in `Đã bán...` hoặc `Lỗi: ...`.
- `top_menu`: in `Top 3 sách tồn nhiều nhất:` rồi từng dòng có số thứ tự; kho rỗng thì in `Kho sách đang trống.`.

## 3. Top 3 và thứ tự của kho; bộ nhớ phụ

- `top_stock` không được làm đổi thứ tự của `books`, nên phải sắp xếp trên bản sao hoặc chọn từng vị trí max rồi đánh dấu.
- Tồn bằng nhau thì giữ thứ tự trong kho (sắp xếp ổn định, chỉ đổi chỗ khi thật sự lớn hơn).
- Top 3 của kho mẫu: `FB002`, `FB004`, `FB001` (FB002 và FB004 cùng 25 cuốn, FB002 đứng trước).
- Bộ nhớ phụ: sắp xếp bản sao tốn O(n); chọn max 3 lần thì gần như không tốn thêm bộ nhớ (O(1)).

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| 1. Xem kho và tổng giá trị | O(n) | đi hết kho để in và cộng |
| 2. Nhập sách | O(n) | tìm mã để coi sách đã có chưa |
| 3. Bán sách | O(n) | tìm sách theo mã |
| 4. Top 3 tồn nhiều nhất | O(n log n), hoặc O(k·n) với k=3 | sắp xếp bản sao; nếu chọn max từng lần thì k lần duyệt |
| Menu | O(1) | chỉ đọc lựa chọn rồi rẽ nhánh |
