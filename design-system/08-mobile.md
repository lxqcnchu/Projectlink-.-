# Responsive trên mobile

Phần lớn sinh viên sẽ mở ProjectLink từ link trong nhóm Line, tức là trên điện thoại. Vì vậy **mobile là bản thiết kế gốc**, desktop là bản mở rộng.

## Điểm ngắt

| Khoảng | Thay đổi |
|---|---|
| < 768 (`bp-md`) | 1 cột, lề 16px, thanh điều hướng dưới, CTA dính đáy |
| 768–1023 | Lưới thẻ 2 cột, header đầy đủ, ẩn thanh điều hướng dưới |
| ≥ 1024 (`bp-lg`) | Lưới thẻ 3 cột, trang chi tiết 8 + 4 cột với cột hành động dính |

## Quy tắc mobile

- **Vùng chạm ≥ 44px** (`touch-min`). Nút và ô nhập cao 48px (`control-lg`). Ô nhập dùng chữ 16px để iOS không tự phóng to.
- **Thanh điều hướng dưới**: 4 mục (比賽 · 推薦 · 訊息 · 我的), cao 56px cộng `safe-area-inset-bottom`. Mục đang chọn dùng màu `brand`; chấm đỏ số thông báo đặt trên icon Tin nhắn.
- **CTA chính dính đáy** trên trang chi tiết, nằm *trên* thanh điều hướng. Trên trang chi tiết thì ẩn thanh điều hướng để chỉ còn một thanh đáy.
- **Bộ lọc** là một hàng chip cuộn ngang. Danh sách lọc dài mở trong bottom sheet, không dùng dropdown.
- **Header** cao 56px: tiêu đề trang ở giữa, nút quay lại bên trái. Không dùng menu hamburger vì đã có thanh điều hướng dưới.
- **Thứ tự nội dung** khi gộp từ 2 cột thành 1: thông số then chốt (% phù hợp, hạn nộp, vai trò thiếu) lên đầu, mô tả dài xuống sau.
- **Chữ thu nhỏ theo thang mobile** trong mục Typography; `body` giữ nguyên 15px.
