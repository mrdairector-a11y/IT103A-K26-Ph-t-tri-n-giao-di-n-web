## S2. Trang công thức "Món tủ của tôi"

- Mức: Sáng tạo (nâng cao, bắt buộc khi được giao)
- Mức AI: AI-0
- Kiến thức: ảnh, danh sách có thứ tự, bảng dữ liệu có đầu bảng và thân bảng (Lesson 03, 04)

**Bối cảnh.** Phòng bạn góp mỗi người một món nấu được bằng bếp ký túc xá để làm sổ nấu ăn chung. Công thức chép tay trước đây thiếu định lượng, bước nọ lẫn bước kia; một bạn nấu theo và hỏng cả nồi. Mỗi công thức giờ là một trang: nhìn là biết mua gì, bao nhiêu, làm theo thứ tự nào.

**Giao diện tham khảo.** Đây là một phương án đạt yêu cầu, để bạn hình dung mức độ cần làm. Không bắt làm giống: bạn tự viết nội dung và tự thiết kế; chép lại nội dung trong ảnh thì không được tính. Chấm theo ràng buộc và bảng tiêu chí.

![Giao diện tham khảo S2 ở 390 px](mau/tham_khao_390.png)

![Giao diện tham khảo S2 ở 1280 px](mau/tham_khao_1280.png)

Sơ đồ ô của bảng trong phương án tham khảo (viền và nền vàng chỉ để nhìn ô; bài nộp không có viền):

![Sơ đồ ô của bảng tham khảo S2](mau/so_do_o.png)


**Yêu cầu.** Chọn một món bạn biết nấu, tự viết nội dung, tự thiết kế trang. Trước khi viết mã, ghi dàn ý và lưới bảng nguyên liệu vào `thiet_ke.md`. Ràng buộc tối thiểu:

- Trang HTML chuẩn của môn; một `h1`, ít nhất hai mục lớn.
- Một ảnh (tự chụp, tự vẽ, hoặc `com-trung.png` trong gói) đặt trong thư mục `images`, tên tệp không dấu; có mô tả, đúng tỷ lệ, rộng không quá 374 px (màn hình 390 px trừ hai lề mặc định 8 px của `body`). Ảnh tự chụp phải thu nhỏ bằng công cụ chỉnh ảnh trước khi nộp, không để nguyên ảnh điện thoại vài nghìn pixel.
- Nguyên liệu là một bảng: hàng tên cột, ít nhất 3 hàng nguyên liệu, ít nhất 2 cột.
- Cách làm gồm ít nhất 4 bước theo trình tự; có một lưu ý an toàn không được bỏ qua.

Tệp phát: `S2.zip` (link sẽ gắn trên LMS).

**Đầu vào.** Không có mã khởi đầu. Gói tệp phát có khung `thiet_ke.md` để điền, ảnh tham khảo trong `mau/`, ảnh dùng được `tai_nguyen/com-trung.png`.

**Đầu ra.** `index.html`, `images/`, `thiet_ke.md` (dàn ý, lưới bảng, bảng tự kiểm ít nhất 4 dòng). Ví dụ một dòng tự kiểm:

| Điều cần kiểm | Công cụ | Kết quả |
|---|---|---|
| Đổi tên thư mục `images` thành `image` thì chỗ ảnh hiện chữ mô tả | Trình duyệt | Hiện đúng chữ mô tả; đã đổi lại tên thư mục |

**Cách chấm.** Theo bảng tiêu chí chấm của bài (100 điểm, năm tiêu chí; xem mục tiêu chí chấm trên trang bài tập); giảng viên chạy thêm bộ kiểm cấu trúc không công bố.
