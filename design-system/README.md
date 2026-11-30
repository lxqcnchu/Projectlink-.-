# ProjectLink

ProjectLink giúp sinh viên tìm đồng đội thật, đáng tin và có trách nhiệm cho một cuộc thi cụ thể. Giao diện phải gợi cảm giác của một **công cụ đáng tin**: bình tĩnh, rõ ràng, có chủ đích. Nó không phải một mạng xã hội ồn ào hay một trang landing "startup" bóng bẩy.

Hệ thống này là hướng thiết kế cho MVP (web, ưu tiên mobile, giao diện tiếng Trung phồn thể).

## Năm nguyên tắc

1. **Thông tin trước, trang trí sau.** Người dùng đến để quyết định "có nên vào đội này không". Hạn nộp, vai trò còn thiếu, số giờ/tuần và % phù hợp luôn là thứ được nhìn thấy đầu tiên.
2. **Một màu, một ý nghĩa.** `brand` (xanh ProjectLink) là màu của hành động và lựa chọn. `accent` (vàng nghệ) là màu của sự chú ý. Không màu nào được dùng chỉ để "cho đẹp".
3. **Viền thay cho bóng.** Thẻ nằm trên nền giấy ấm (`canvas`) với viền 1px (`line`). Bóng đổ chỉ xuất hiện khi có tương tác (hover) hoặc khi có lớp phủ.
4. **Mỗi màn hình một CTA chính.** Chỉ một nút `brand` trên mỗi khung nhìn. Mọi hành động khác là nút phụ hoặc link.
5. **Tin cậy hiện ra bằng chi tiết thật.** Không dùng ảnh minh họa người 3D, không dùng emoji, không dùng huy hiệu giả. Chỉ dùng tên trường đã xác minh, điểm đánh giá thật và số liệu thật.

## Cách dùng hệ thống

- **Màu**: token ngữ nghĩa với hai theme sáng/tối. Theme sáng là chuẩn. Chữ trên nền `brand` luôn là `on-brand`; chữ trên `brand-soft` là `brand-text`; chữ trên `accent-soft` là `accent-text`.
- **Chữ**: `Inter` cho Latin và chữ số, `Noto Sans TC` cho chữ Hán (cùng một stack `--font-sans`). `Noto Serif TC` (`--font-display`) chỉ dùng cho tiêu đề lớn trên trang công khai. Cả ba font tải từ Google Fonts.
- **Khoảng cách**: thang 4px (`space-1`…`space-9`). **Bo góc**: 3 mức cùng một mức pill.
- **Thành phần**: các class `pl-*` nằm trong `components/bundle.css`, mỗi thành phần có hướng dẫn riêng.
- **Logo**: chưa có logo. Tạm dùng chữ "ProjectLink" bằng `--font-sans` 600, kèm dấu hai chấm nối (xem *Nền và chi tiết trang trí*).

Các mục tiếp theo đi lần lượt qua: typography, spacing và layout, nút và CTA, card, nền và trang trí, hình ảnh, trạng thái tương tác, và mobile.

## Những điều không làm

Gradient tím–xanh, glassmorphism, blob 3D, ảnh minh họa người kiểu stock, thẻ có viền trái màu, emoji trong giao diện, animation trang trí, nhiều hơn một nút chính trên một màn hình, chữ xám dưới 4.5:1.
