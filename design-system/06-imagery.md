# Hình ảnh và cách bố trí

Trong MVP, hình ảnh là **bằng chứng**, không phải trang trí. Sản phẩm vẫn đủ đẹp khi không có ảnh nào.

## Loại hình được phép

| Loại | Quy cách | Ghi chú |
|---|---|---|
| Avatar người dùng | Tròn, 32 / 40 / 64px | Mặc định là chữ cái đầu (1 chữ Hán hoặc 2 chữ Latin) trên `brand-soft`, chữ `brand-text`. Ảnh thật là tùy chọn. |
| Avatar chồng (thành viên đội) | 28px, chồng −8px, viền 2px `surface` | Tối đa 4 avatar, sau đó hiện "+N" |
| Logo ban tổ chức | Vuông 40px, `radius-sm`, nền `surface`, viền `line` | Không có logo thì hiện chữ đầu tên ban tổ chức |
| Ảnh chụp màn hình sản phẩm | Trong khung `radius-lg`, viền `line` | Dùng cho trang "Cách hoạt động", tỉ lệ 4:3 hoặc 9:16 (mobile) |
| Ảnh thật trong khuôn viên trường | 3:2, chỉ trên trang chủ, tối đa 1 ảnh | Sinh viên đang làm việc cùng nhau, ánh sáng tự nhiên, không tạo dáng. Chưa có ảnh thật thì bỏ hẳn, không dùng ảnh stock. |

## Icon

- Bộ icon nét (outline) 1.75px, lưới 24px, đầu bo tròn, ví dụ Lucide hoặc Tabler. Chỉ dùng một bộ.
- Icon chỉ đi kèm chữ (trừ thanh điều hướng dưới và nút đóng). Màu giống màu chữ đi cùng.
- Kích thước 16px trong dòng chữ `small`/`body`, 20px trong nút, 24px trong điều hướng.

## Bố trí

- Ảnh không bao giờ nằm sau chữ. Ảnh và chữ đặt cạnh nhau (desktop) hoặc xếp chồng (mobile).
- Mọi ảnh có `alt` mô tả. Ảnh trang trí thuần túy thì không được dùng.
