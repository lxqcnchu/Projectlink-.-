# Card và hộp nội dung

Thẻ là đơn vị chính của sản phẩm: một cuộc thi, một đội, một người. Thẻ được thiết kế như một **phiếu thông tin** có thứ tự đọc cố định, không phải một ô trang trí.

## Giải phẫu thẻ

```
┌──────────────────────────────────────┐  surface · viền 1px line · radius-lg
│ label (ink-muted)            badge   │  ← ngữ cảnh: ban tổ chức / trạng thái
│ h3 Tiêu đề                           │  ← điều người dùng tìm
│ small metadata · metadata            │  ← hạn nộp, giờ/tuần
│ [tag] [tag] [tag]                    │  ← vai trò thiếu / kỹ năng
│ ──────────────────────────────────── │  line, chỉ khi có footer
│ thông tin phụ              hành động │  ← số đội, avatar | nút phụ
└──────────────────────────────────────┘
```

- Padding `space-4` (mobile) / `space-5` (desktop). Khoảng cách giữa các dòng là `space-3`.
- **Cả thẻ bấm được** khi nó chỉ dẫn đến một nơi. Khi đó không đặt thêm nút "Xem" bên trong. Nếu thẻ có hai hành động khác nhau, thẻ không bấm được và dùng nút riêng.
- **Độ cao các thẻ trong cùng một lưới bằng nhau.** Footer luôn dính đáy thẻ. Tiêu đề tối đa 2 dòng, mô tả tối đa 2 dòng, cắt bằng dấu "…".

## Các loại hộp

| Hộp | Giao diện | Dùng cho |
|---|---|---|
| Thẻ | `surface`, viền `line`, `radius-lg` | Cuộc thi, đội, hồ sơ |
| Khối chìm | `surface-sunken`, không viền, `radius-md` | Nhóm thông số trong thẻ hoặc trang (giờ/tuần, mục tiêu), khu bộ lọc |
| Khối lý do | `brand-soft`, chữ `brand-text`, `radius-md` | "Vì sao bạn phù hợp", chỉ dùng cho nội dung gợi ý |
| Thông báo | `accent-soft` hoặc `danger-soft`, icon + 1 câu | Hạn chót gần, lỗi |

Không dùng thẻ lồng trong thẻ. Bên trong một thẻ, nhóm nội dung bằng khối chìm hoặc bằng khoảng cách.
