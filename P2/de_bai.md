## P2. Đếm phần tử khớp trên trang danh mục mây tre

- Mức: Phân tích (nâng cao, bắt buộc khi được giao)
- Mức AI: AI-0
- Kiến thức: bộ chọn thẻ, lớp, toàn cục, nhóm, hậu duệ, con trực tiếp (Lesson 03)

**Bối cảnh.** Hợp tác xã mây tre Nan Vàng muốn tô nổi các nhãn "Bán chạy", "Giảm giá" trên thẻ sản phẩm. Nhãn cùng lớp `tag` còn xuất hiện ở khung "Hàng mới về" và ở chân trang, hai chỗ đó phải giữ nguyên. Bạn phụ trách trang thử vài bộ chọn, mỗi lần lại tô nhầm chỗ khác.

**Yêu cầu.** Đọc `danh-muc.html`, chưa mở trình duyệt:

1. Dự đoán số phần tử khớp với từng bộ chọn: `*`, `p`, `.tag`, `tag`, `main .tag`, `article .tag`, `ul li`, `ul > li`, `nav a`, `nav, a`, `section p`, `section > p`, `h1, h2, h3`.
2. Tự kiểm: với mỗi bộ chọn (trừ `*`), thêm tạm vào `css/style.css` một quy tắc tô nền `#ffff00` rồi đếm phần tử đổi nền, dùng thêm thẻ Elements để xem phần tử lồng nhau; với `*`, đếm thẻ mở trong mã, kể cả các thẻ trong `head`. Xóa quy tắc tạm trước khi nộp.
3. Giải thích ba cặp có số khác nhau hoặc bằng nhau bất ngờ: `.tag` và `tag`; `ul li` và `ul > li`; `section p` và `section > p`.
4. Chọn bộ chọn tô đúng các nhãn trên thẻ sản phẩm; nói vì sao `main .tag` chưa đúng.

Tệp phát: `P2.zip` (link sẽ gắn trên LMS).

**Đầu vào.** `danh-muc.html`, `css/style.css`.

**Đầu ra.** `tra_loi.md` với bảng dưới (dòng 1 là mẫu) và câu trả lời ý 3, 4.

| Bộ chọn | Dự đoán | Đếm được | Lý do nếu lệch |
|---|---|---|---|
| `nav a` | 3 | 3 | |
| ... | ... | ... | ... |
