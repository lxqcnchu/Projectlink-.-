# Spacing và layout

Mọi khoảng cách là bội số của 4px. Khoảng cách thể hiện quan hệ: phần tử càng liên quan thì càng gần nhau. Đây là cách nhóm thông tin thay cho việc vẽ thêm khung.

## Thang khoảng cách

| Token | Giá trị | Quan hệ |
|---|---|---|
| `space-1` | 4 | Icon ↔ chữ của nó |
| `space-2` | 8 | Các tag cạnh nhau; nhãn ↔ ô nhập |
| `space-3` | 12 | Các dòng trong cùng một thẻ |
| `space-4` | 16 | Padding thẻ (mobile), gap lưới, lề trang mobile |
| `space-5` | 24 | Padding thẻ (desktop), gutter |
| `space-6` | 32 | Tiêu đề khối ↔ nội dung khối |
| `space-7` | 48 | Khối ↔ khối trong ứng dụng |
| `space-8` | 64 | Section ↔ section (tablet) |
| `space-9` | 96 | Section ↔ section trang công khai (desktop) |

Quy tắc nhanh: khoảng cách **bên trong** một nhóm luôn nhỏ hơn khoảng cách **giữa** các nhóm ít nhất một bậc.

## Lưới

| Màn hình | Cột | Gutter | Lề | Container |
|---|---|---|---|---|
| < 768 | 4 | 16 | 16 | 100% |
| 768–1023 | 8 | 24 | 32 | 100% |
| ≥ 1024 | 12 | 24 | auto | `container` 1120 |

## Bố cục trang

- **Trang công khai** (trang chủ, Cách hoạt động): một cột nội dung, xen kẽ khối chữ rộng `measure` với khối lưới thẻ. Hero căn trái, không căn giữa. Chữ căn trái dễ đọc hơn và tránh cảm giác template.
- **Danh sách** (Cuộc thi, Gợi ý): bộ lọc nằm trên cùng thành một hàng chip cuộn ngang, không dùng sidebar. Lưới thẻ 1 / 2 / 3 cột theo breakpoint.
- **Trang chi tiết** (cuộc thi, đội): desktop chia 8 + 4 cột. Bên trái là nội dung; bên phải là cột hành động dính (sticky) chứa CTA chính và các thông số then chốt. Mobile gộp lại thành 1 cột, CTA chuyển xuống thanh dính đáy.
- **Form** (onboarding, đăng tin): 1 cột, rộng tối đa `measure`, mỗi bước một màn hình.
