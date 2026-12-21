# S06-B04 [Khá] Nút chính và nút phụ dùng lại được cho Tiệm In Mực Tím

- Mức độ: Khá (FAIR) · Thời gian dự kiến: 25 phút · Mức AI: AI-0 (tự làm, không nhờ AI viết mã, không nhờ AI tìm lỗi)
- Kiến thức: hai lớp trên một phần tử, độ ưu tiên so từng cột, thứ tự viết (Session 06 Lesson 03); bổ sung của bài: `border`

Tệp phát: `S06_B04.zip`, giải nén rồi mở thư mục `S06_B04/bai_04` (link tải gắn trên LMS)

## 1. Bối cảnh

Trang của Tiệm In Mực Tím có bốn nút ở hai nơi: hai nút trong khối tiêu đề lớn (nền tím) và hai nút trong mục Liên hệ (nền trang). Chị chủ tiệm muốn sau này tự thêm nút mà không phải viết thêm CSS. Vì vậy nút phải là một thành phần dùng lại được: lớp gốc `btn` giữ phần chung, lớp biến thể giữ phần riêng. Tiệm, nhân vật, câu chữ đều là hư cấu.

## 2. Bạn nhận được

- `starter/`: dự án đã có `index.html` đủ nội dung; mỗi nút là liên kết `a` mang hai lớp (`btn btn-primary` hoặc `btn btn-secondary`); `css/style.css` đã có quy tắc màu, phông và khối tiêu đề lớn (`.hero`, `.hero-title`, `.hero-subtitle`). Chưa có quy tắc nào cho nút.
- `ban_giao_thiet_ke/thiet_ke.md`: bản thiết kế. `noi_dung.txt`: chữ của trang.
- `kiem_tra.py`: script tự kiểm.

## 3. Việc cần làm

1. Đọc dòng Btn, Btn / Primary, Btn / Secondary ở mục 3 của `thiet_ke.md`.
2. Viết quy tắc `.btn` (phần chung của mọi nút) trước.
3. Viết tiếp `.btn-primary`, rồi `.btn-secondary` (phần riêng: viền, màu chữ, nền).
4. Không thêm quy tắc nào khác cho nút (không viết quy tắc theo vùng như `.hero a`).
5. Mở trang ở chế độ thiết bị 390 px: bốn nút ở hai nơi phải giống hệt nhau theo từng biến thể.

**Thuộc tính mới của bài: viền.** `border` gồm ba phần: độ dày (px), kiểu nét (bài này dùng `solid`: nét liền), màu. Ví dụ `border: 2px solid #4b2a75;`. Thiếu kiểu nét thì **không có viền nào được vẽ**.

**Độ ưu tiên khi một phần tử mang hai lớp.** `.btn` và `.btn-primary` cùng có 1 ở cột lớp: ngang nhau, quy tắc viết sau thắng nếu hai quy tắc cùng đặt một thuộc tính. Viết phần chung trước là quy ước để đọc mã dễ.

Lưu ý: không dùng `margin`, `width`, `display`, `!important`, bộ chọn theo `id`, CSS nội tuyến.

## 4. Kết quả mong đợi

Nút chính vàng chữ tím than, nút phụ trắng viền tím; ở 390 px mỗi cặp nút nằm trên một dòng. Ngăn Styles của nút "Xem đường đi" liệt kê `.btn` và `.btn-secondary`. Tương phản: chữ nút chính khoảng 10,32 : 1; chữ nút phụ khoảng 11,13 : 1. Script báo mọi mục đạt.

Ở điện thoại (390 px):

![Kết quả mong đợi, 390 px](mau/ket_qua_390.png)

## 5. Tự kiểm trước khi nộp

Cách chạy script: (1) VS Code, File > Open Folder, chọn thư mục `bai_04`; (2) Terminal > New Terminal; (3) gõ lệnh dưới rồi Enter. Windows báo không có `python` thì thử `py`, macOS thử `python3`.

```text
python kiem_tra.py 5
```

- Script báo mọi mục đạt (script chỉ ra quy tắc nào thắng ở từng nút).
- Chọn nút "Xem đường đi", ngăn Styles: các quy tắc áp vào nút và khai báo nào bị gạch ngang.

Lỗi thường gặp:

- Thêm `.hero a { color: #ffffff; }`: quy tắc này có 1 lớp và 1 thẻ, thắng `.btn-secondary`, nút phụ thành chữ trắng trên nền trắng.
- `border: 2px #4b2a75;`: thiếu kiểu nét, nút phụ mất viền.
- Thêm `!important` để thắng; gộp kiểu nút chính vào `.btn` rồi để `.btn-secondary` đè lại.

## 6. Nộp bài

Đẩy thư mục bài lên kho GitHub tên `[Tên lớp]_IT104_S06_B04` (ví dụ `CNTT1_IT104_S06_B04`). Gốc kho là các tệp trong `starter`: `index.html`, `css/style.css`, `images/quay-in.png`. Dán link kho vào ô nộp bài trên LMS. Mở kho công khai hoặc cấp quyền xem cho giảng viên.
