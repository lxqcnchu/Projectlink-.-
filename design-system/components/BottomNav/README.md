# BottomNav

Thanh điều hướng chính trên mobile (dưới 768px) sau khi đăng nhập. Từ 768px trở lên, các mục này chuyển lên header.

- 4 mục cố định: 比賽 · 推薦 · 訊息 · 我的. Icon outline 24px kèm nhãn 11px. Mục đang chọn dùng màu `brand`, chữ 600, có `aria-current="page"`.
- Số thông báo: badge `danger` trên icon 訊息, chỉ khi có lời mời hoặc đơn ứng tuyển chưa xử lý; hơn 9 thì hiện "9+".
- Trên trang chi tiết, thanh này được thay bằng thanh CTA dính đáy (`pl-stickycta`), để chỉ có một thanh ở đáy màn hình.
