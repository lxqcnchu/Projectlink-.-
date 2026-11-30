# Trạng thái tương tác

Mỗi trạng thái trả lời một câu hỏi của người dùng: *"Cái này bấm được không?"* (hover), *"Mình đang ở đâu?"* (focus, selected), *"Nó có nhận chưa?"* (active, loading), *"Sao không làm được?"* (disabled, error).

| Trạng thái | Nút primary | Nút secondary | Thẻ bấm được | Ô nhập |
|---|---|---|---|---|
| Mặc định | nền `brand` | viền `line-strong` | viền `line` | viền `line-strong` |
| Hover | nền `brand-hover` | nền `surface-sunken` | viền `line-strong` + `shadow-raise` | viền `ink-muted` |
| Active (nhấn) | `brand-hover`, dịch 1px xuống | nền `line` | bỏ bóng | — |
| Focus bàn phím | vòng `focus` 2px, cách 2px | như primary | như primary, trên toàn thẻ | viền `brand` + vòng 3px `brand-soft` |
| Selected | — | nền `brand-soft`, viền `brand`, chữ `brand-text` | viền 2px `brand` | — |
| Disabled | nền `line`, chữ `ink-subtle` | chữ `ink-subtle` | độ mờ 0.5, không bấm | nền `surface-sunken` |
| Loading | giữ nguyên chiều rộng, chữ thay bằng 「處理中…」 + chỉ báo xoay 16px | như primary | khung xương (skeleton) `surface-sunken` | — |
| Error | — | — | — | viền `danger`, dòng lỗi `danger` `small` bên dưới |

## Chuyển động

- **Chỉ đổi màu, viền và bóng**, thời gian 120ms, `ease-out`. Không phóng to, không nảy.
- Bottom sheet và hộp thoại trượt/hiện trong 200ms.
- Khi `prefers-reduced-motion: reduce`, mọi chuyển động thành 0ms.
- Không có animation khi tải trang, khi cuộn hay animation trang trí.

## Phản hồi sau hành động

- Ứng tuyển, mời, chấp nhận: hiện toast 1 dòng ở đáy (mobile) hoặc góc dưới trái (desktop) trong 4 giây, có nút 「復原」(Hoàn tác) khi hành động hoàn tác được.
- Không dùng hộp thoại xác nhận cho hành động hoàn tác được. Chỉ hỏi lại khi rời đội hoặc báo cáo.
