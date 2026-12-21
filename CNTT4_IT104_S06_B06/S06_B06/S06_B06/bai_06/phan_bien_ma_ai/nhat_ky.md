# Nhật ký giữ - sửa - loại bỏ: trang Chuyển Trọ Nhẹ

Họ tên: Trần Tuấn Anh
Lớp: CNTT4

Lưu ý kiểm chứng: các quyết định dưới đây được đối chiếu trực tiếp với mã nguồn và bảng thiết kế. Chưa có kết quả chạy script, W3C Validator hoặc kiểm tra trực tiếp trong Chrome DevTools ở môi trường này; không ghi các kết quả đó như thể đã đo được.

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `.btn btn-primary` (`index.html`, dòng 28) | Giữ | Phần chung của nút nằm ở `.btn`, phần riêng nằm ở `.btn-primary`; cấu trúc hai lớp đúng thiết kế thành phần. | HTML có cả hai lớp trên cùng phần tử; CSS có quy tắc riêng `.btn` và `.btn-primary`. |
| `.btn btn-secondary` (`index.html`, dòng 29) | Giữ | Nút phụ dùng chung lớp `.btn` và chỉ thêm một biến thể `.btn-secondary`. | HTML áp dụng hai lớp; CSS khai báo đệm, bo góc và độ đậm trong `.btn`, màu/viền trong `.btn-secondary`. |
| `.hero-title` (`css/style.css`, dòng 34 bản gốc; dòng 30 sau sửa) | Sửa | Bỏ `!important`; không cần tăng mức ưu tiên để đạt màu trắng theo thiết kế, tránh tạo xung đột khi chỉnh sửa sau này. | Quy tắc `.hero-title` trực tiếp đặt `color: #ffffff`; bản thiết kế yêu cầu trắng. |
| `.btn-primary` (`css/style.css`, dòng 46) | Sửa | Chữ trắng trên nền cam không đúng mã màu chữ được giao và có tương phản thấp; đổi đúng màu chữ trên nền cam theo thiết kế. | Bản thiết kế quy định chữ `#2b1a0b` trên nền `#f2a541`; phép tính tương phản từ hai mã màu cho kết quả khoảng 8,15:1. |
| `#lien-he a` (`css/style.css`, dòng 63 bản gốc; đã loại bỏ) | Loại bỏ | Bộ chọn ID tác động cả hai nút trong mục Liên hệ, ghi đè màu nút theo biến thể và khiến nút cùng loại khác nhau. | Độ ưu tiên của `#lien-he a` là (0,1,0,1), cao hơn `.btn-primary` và `.btn-secondary`; nó đặt màu xanh lam cho mọi liên kết bên trong mục. |
| Liên kết trong câu Liên hệ (`index.html`, dòng 52) | Sửa | Thêm lớp riêng để chỉ định dạng liên kết văn bản, không áp quy tắc lên các nút. | HTML dùng `.contact-link`; CSS chỉ chọn `.contact-link`, giữ gạch chân và dùng xanh rêu `#1f5f4a`. |
| `.quote-card` (`css/style.css`, dòng 55 bản gốc; dòng 57 sau sửa) | Giữ | Nền, viền trái, đệm, bo góc và cỡ chữ khớp bảng thiết kế. | Đối chiếu các khai báo với thiết kế: `#e6f2ed`, `5px solid #1f5f4a`, `14px 20px`, `6px`, `19px`. |
| `.hero` (`css/style.css`, dòng 26 bản gốc; dòng 24 sau sửa) | Giữ | Nền, đệm, bo góc và căn giữa đúng thông số thiết kế. | CSS khai báo `padding: 36px 20px`, `border-radius: 12px`, `text-align: center`, nền `#1f5f4a`. |

## Công cụ nào thấy vấn đề nào

| Vấn đề (tệp, dòng) | Script | Trình kiểm W3C | DevTools (Styles, Computed, tương phản, Rendered Fonts) | So với bản thiết kế ở 390 px |
|---|---|---|---|---|
| Màu chữ nút chính sai (`css/style.css`, dòng 46) | Chưa chạy; script không thay thế phép đo tương phản thực | Không phải lỗi cú pháp HTML/CSS | Chưa đo trực tiếp; mã màu trong CSS sai với bảng thiết kế | Cần mở trang ở 390 px để kiểm tra hiển thị |
| Bộ chọn `#lien-he a` ghi đè màu nút (`css/style.css`, dòng 63) | Chưa chạy | Không phát hiện xung đột xếp chồng | Chưa kiểm tra trực tiếp; theo độ ưu tiên CSS, bộ chọn ID thắng quy tắc lớp | Cần kiểm tra trực tiếp hai nút ở 390 px |
| `!important` ở `.hero-title` (`css/style.css`, dòng 34) | Chưa chạy | Không phải lỗi cú pháp | Chưa kiểm tra trực tiếp; đã loại khai báo quan trọng trong bản sửa | Cần kiểm tra trực tiếp |
| Liên kết văn bản cần định dạng riêng (`index.html`, dòng 52) | Chưa chạy | Chưa chạy Validator | Chưa kiểm tra trực tiếp | Cần xác nhận liên kết có gạch chân và không làm thay đổi kiểu nút |
| Cấu trúc HTML/CSS sau sửa | Chưa chạy | Chưa chạy Validator HTML và CSS | Rendered Fonts chưa được kiểm tra | Chưa xác nhận ở 390 px và 1280 px |

## Việc dùng AI

- Tôi đã hỏi: phân tích mã HTML/CSS do AI sinh, đối chiếu với bảng thiết kế, xác định xung đột bộ chọn và sửa các điểm sai mà không tự ý đổi thông số thiết kế.
- Đề xuất tôi giữ, và cách tôi kiểm chứng: giữ cấu trúc nút dùng hai lớp `.btn` và một lớp biến thể; đối chiếu trực tiếp HTML và các quy tắc CSS tương ứng.
- Đề xuất tôi loại, và vì sao: loại bộ chọn rộng `#lien-he a` vì nó tác động cả nút trong mục Liên hệ; thay bằng lớp `.contact-link` chỉ dành cho liên kết văn bản. Không giữ màu chữ trắng của nút chính vì bản thiết kế yêu cầu `#2b1a0b`.
- Việc còn phải làm trước khi nộp: chạy `python kiem_tra.py`; gửi HTML và CSS tới hai trình kiểm W3C; dùng Chrome DevTools kiểm Styles, Computed, tương phản của mọi nút và Rendered Fonts; kiểm tra ở 390 px và 1280 px rồi cập nhật cột bằng chứng bằng kết quả thực tế.
