# Field

Ô nhập có nhãn luôn nằm trên ô, helper text hoặc lỗi nằm dưới ô. Placeholder không bao giờ thay thế cho nhãn.

- Cấu trúc: `.pl-field` > `label.pl-field-label` + `input.pl-input` + `p.pl-help`.
- Lỗi: thêm `is-error` cho cả `pl-input` và `pl-help`, nối hai phần bằng `aria-describedby`. Lỗi viết thành câu hướng dẫn cách sửa, ví dụ 「請使用 .edu.tw 結尾的學校信箱」.
- Trên mobile: ô cao 48px, chữ 16px (để iOS không tự phóng to).
- Chỉ kiểm tra lỗi khi người dùng rời khỏi ô hoặc bấm gửi, không kiểm tra trong lúc đang gõ.
