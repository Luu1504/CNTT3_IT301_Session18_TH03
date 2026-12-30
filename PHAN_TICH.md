# Phân tích và thiết kế: lịch suất chiếu CGV

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem lịch theo tiêu chí | Tiêu chí 1, 2 hoặc 3 (chuỗi) | In 6 suất đã xếp theo dạng STT. Mã \| Giờ \| PPhòng \| Phim \| Ghế ghế (không sửa lịch gốc) | Nhập ngoài 1, 2, 3 báo Lỗi: Tiêu chí phải là 1, 2 hoặc 3; cùng ghế thì giờ tăng rồi phòng tăng; cùng giờ thì phòng tăng |
| 2. Đặt vé | Mã suất, số vé (chuỗi) | Trừ số ghế trống của suất tương ứng và in Đã đặt vé suất <mã>, còn <n> ghế | Mã không có báo Lỗi: Không có suất <mã>; suất 0 ghế báo Lỗi: Suất <mã> đã hết vé; số vé không hợp lệ hoặc vượt ghế trống báo Lỗi: Số vé phải từ 1 đến <ghế trống> |
| 3. Xem suất còn vé | Không nhập | In các suất có số ghế trống > 0, xếp theo tiêu chí 1 (giờ tăng, cùng giờ phòng tăng) | Suất vừa bị đặt về 0 ghế sẽ không còn xuất hiện trong danh sách |
| 4. Thoát | Không nhập | In Tạm biệt! và thoát chương trình | Nhập menu chính khác 1-4 báo Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4. |

## 2. Luồng chương trình
1. Khởi tạo danh sách suất chiếu mẫu từ make_shows().
2. Vòng lặp chính: in menu 4 chức năng, đọc lựa chọn từ bàn phím.
3. Chọn 1: in menu phụ 3 tiêu chí, đọc tiêu chí. Gọi sort_shows(shows, criterion) trong try-except: thành công thì gọi show_rows(rows), lỗi ValueError thì in Lỗi: <thông báo>.
4. Chọn 2: đọc mã suất, số vé. Gọi book(shows, code, seats_text) trong try-except: thành công in Đã đặt vé suất <mã>, còn <n> ghế, lỗi ValueError in Lỗi: <thông báo>.
5. Chọn 3: gọi still_open(shows) rồi in bằng show_rows().
6. Chọn 4: in Tạm biệt! và thoát vòng lặp.
7. Lựa chọn khác: in Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.

## 3. Khóa tuple của ba tiêu chí, chạy tay tiêu chí 2

Với mỗi suất s = [mã, phim, giờ, phòng, ghế trống] (s[0] mã, s[1] phim, s[2] giờ, s[3] phòng, s[4] ghế trống):
- Tiêu chí 1 (giờ chiếu): khóa (s[2], s[3]) — giờ tăng dần, cùng giờ phòng tăng dần.
- Tiêu chí 2 (ghế trống): khóa (-s[4], s[2], s[3]) — đổi dấu số ghế để số ghế lớn hơn có giá trị âm nhỏ hơn nên đứng trước (giảm dần), cùng ghế giờ tăng dần, cùng giờ phòng tăng dần.
- Tiêu chí 3 (tên phim): khóa (s[1], s[2]) — tên phim A-Z tăng dần, cùng phim giờ tăng dần.

Python so sánh hai tuple theo thứ tự từ điển: so phần tử đầu tiên trước; nếu khác nhau thì kết luận ngay; nếu bằng nhau thì chuyển sang so phần tử tiếp theo cho đến khi tìm được phần tử khác nhau.

Chạy tay tiêu chí 2 trên 6 suất mẫu (khóa (-s[4], s[2], s[3])):
- S01 (Lật Mặt 8, 19:30, P3, 42 ghế) -> khóa (-42, 19:30, 3)
- S02 (Doraemon, 09:15, P1, 120 ghế) -> khóa (-120, 09:15, 1)
- S03 (Lật Mặt 8, 09:15, P2, 42 ghế) -> khóa (-42, 09:15, 2)
- S04 (Mai, 21:50, P1, 0 ghế) -> khóa (0, 21:50, 1)
- S05 (Doraemon, 14:00, P2, 80 ghế) -> khóa (-80, 14:00, 2)
- S06 (Mai, 19:30, P1, 42 ghế) -> khóa (-42, 19:30, 1)

Thứ tự kết quả sau khi xếp tăng dần theo khóa:
1. S02 (-120, 09:15, 1)
2. S05 (-80, 14:00, 2)
3. S03 (-42, 09:15, 2)
4. S06 (-42, 19:30, 1)
5. S01 (-42, 19:30, 3)
6. S04 (0, 21:50, 1)

## 4. Vì sao reverse=True sai
Khi dùng khóa (s[4], s[2], s[3]) kèm reverse=True, Python đảo ngược toàn bộ chiều so sánh cho cả 3 thành phần trong tuple (ghế trống giảm, giờ cũng giảm, phòng cũng giảm).
Ở nhóm 3 suất cùng 42 ghế trống (S03, S06, S01), kết quả sai cụ thể sẽ là:
- S01 (42, 19:30, 3) đứng trước
- S06 (42, 19:30, 1) đứng giữa
- S03 (42, 09:15, 2) đứng cuối
Tức là giờ muộn 19:30 bị đẩy lên trước 09:15 và phòng 3 lên trước phòng 1, trái ngược hoàn toàn yêu cầu đề bài.

## 5. Big-O, sorted và list.sort()
- Big-O của sort_shows là O(n log n) thời gian (thuật toán Timsort của Python) và O(n) bộ nhớ phụ do trả về list mới.
- Hàm sorted(iterable, key=...) tạo và trả về một list mới đã sắp xếp, không làm thay đổi dữ liệu gốc shows.
- Phương thức list.sort() sắp xếp trực tiếp tại chỗ (in-place) làm thay đổi list gốc và trả về None.