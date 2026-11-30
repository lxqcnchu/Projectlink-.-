# Typography

Chữ là công cụ chính để phân cấp. Màu và khung chỉ hỗ trợ. Hệ thống dùng hai họ chữ với vai trò tách bạch.

| Họ chữ | Token | Dùng cho | Lý do |
|---|---|---|---|
| Inter + Noto Sans TC | `--font-sans` | Toàn bộ giao diện ứng dụng | Inter có chữ số rõ, hỗ trợ tabular numbers cho %, ngày, giờ. Noto Sans TC lo phần chữ Hán, cùng độ đậm và độ cao chữ. |
| Noto Serif TC | `--font-display` | `display-xl`, `display` trên trang công khai | Một nét serif cho tiêu đề lớn tạo giọng "biên tập", tách ProjectLink khỏi các template SaaS sans-serif. Không dùng trong ứng dụng sau đăng nhập. |

## Thang chữ

| Style | Desktop | Mobile | Dùng cho |
|---|---|---|---|
| `display-xl` | 48/56 · 600 | 34/42 | Tiêu đề hero, chỉ 1 lần trên trang chủ |
| `display` | 36/44 · 600 | 28/36 | Tiêu đề section trang công khai |
| `h1` | 28/36 · 600 | 24/32 | Tiêu đề trang ứng dụng |
| `h2` | 22/30 · 600 | 20/28 | Tiêu đề khối |
| `h3` | 17/26 · 600 | 17/26 | Tiêu đề thẻ |
| `body-lg` | 17/28 · 400 | 16/26 | Đoạn mở đầu |
| `body` | 15/24 · 400 | 15/24 | Nội dung mặc định |
| `body-strong` | 15/24 · 600 | 15/24 | Nhãn nút, nhấn mạnh |
| `small` | 13/20 · 400 | 13/20 | Metadata, helper |
| `label` | 12/16 · 600 | 12/16 | Nhãn nhóm, badge |
| `metric` | 24/28 · 600 | 22/26 | Con số % phù hợp |

## Quy tắc

- **Chỉ hai độ đậm: 400 và 600.** Phân cấp đến từ kích thước và màu (`ink` so với `ink-muted`), không từ 700/800.
- **Line-height 1.6 cho đoạn văn** vì chữ Hán cần nhiều khoảng thở hơn chữ Latin. Tiêu đề có line-height chặt hơn (1.15–1.3).
- **Mỗi khối tối đa ba cấp chữ**: tiêu đề, nội dung, metadata. Nếu cần cấp thứ tư thì nên tách khối.
- **Độ rộng dòng tối đa `measure` (640px)** cho đoạn văn và form.
- **Con số luôn dùng `tabular-nums`**: %, ngày, giờ/tuần, số đội. Nhờ vậy các thẻ xếp chồng nhau thẳng cột.
- **Không viết hoa toàn bộ và không dùng chữ nghiêng** cho tiếng Trung. Nhấn mạnh bằng 600.
- **Chữ phụ dùng `ink-muted`, không dùng `ink-subtle`.** `ink-subtle` chỉ dành cho placeholder và trạng thái disabled.
