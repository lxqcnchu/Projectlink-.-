# Nút và CTA

Nút là nơi người dùng ra quyết định, nên hệ thống nút phải có thứ bậc rõ ràng nhưng không ồn.

| Loại | Giao diện | Khi nào dùng |
|---|---|---|
| **Primary** | Nền `brand`, chữ `on-brand`, 600 | Hành động chính của màn hình. **Tối đa 1 lần trên mỗi khung nhìn.** |
| **Secondary** | Nền `surface`, viền 1px `line-strong`, chữ `ink` | Hành động thay thế ("Xem đội", "Lưu"). |
| **Ghost** | Không nền, chữ `brand` | Hành động cấp ba, link trong thẻ ("Xem tất cả"). |
| **Danger** | Viền `danger`, chữ `danger` | Báo cáo, rời đội. Không bao giờ dùng nền đặc. |

## Kích thước

- `control-lg` 48px: CTA chính, và **mọi nút trên mobile**.
- `control-md` 40px: mặc định trên desktop.
- `control-sm` 32px: nút trong thẻ trên desktop. Vùng chạm vẫn tối thiểu 44px.
- Padding ngang: 16px (sm), 20px (md), 24px (lg). Bo góc `radius-md`.

## Viết nhãn CTA

- **Động từ đi trước, nói rõ kết quả**: 「用學校信箱註冊」(Đăng ký bằng email trường), 「申請加入」(Ứng tuyển), 「發布招募」(Đăng tin tuyển). Tránh 「開始」「了解更多」 vì không cho biết điều gì sẽ xảy ra.
- Tối đa 6 chữ Hán. Không dùng dấu chấm than, không dùng emoji.
- Mũi tên → chỉ dùng khi nút đưa sang trang khác ở trang công khai, không dùng trong form.

## Vị trí CTA

- **Desktop**: CTA chính nằm trong cột hành động dính bên phải, hoặc cuối form căn phải.
- **Mobile**: CTA chính nằm trên thanh dính đáy, rộng toàn màn hình, cách mép 16px, có `safe-area-inset-bottom`.
- Nút phụ luôn đứng **trước** nút chính (bên trái, hoặc phía trên trên mobile), để nút chính luôn ở cùng một vị trí.
