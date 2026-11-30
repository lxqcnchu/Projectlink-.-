# Button

Nút cho mọi hành động. Primary chỉ dùng một lần trên mỗi khung nhìn, cho việc màn hình đó tồn tại để làm.

- Class: `pl-btn` + một biến thể `pl-btn-primary` | `pl-btn-secondary` | `pl-btn-ghost` | `pl-btn-danger`; kích thước `pl-btn-sm` | (mặc định 40px) | `pl-btn-lg`; `pl-btn-block` để rộng toàn khung (CTA dính đáy trên mobile).
- Nhãn: động từ đi trước, tối đa 6 chữ Hán, không dấu chấm than.
- Loading: giữ nguyên chiều rộng, thêm `<span class="pl-spin">` và đổi nhãn thành 「處理中…」, đặt `aria-busy="true"`.
- Disabled: dùng thuộc tính `disabled`. Nếu nút không dùng được vì thiếu dữ liệu, ghi lý do bằng helper text gần đó, đừng chỉ làm mờ nút.
- Người dùng tự cung cấp: icon (bộ outline 20px), `href` khi nút là link.
