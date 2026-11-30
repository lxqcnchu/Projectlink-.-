# MatchScore

% phù hợp giữa một người và một đội. Thứ khiến con số này đáng tin là các lý do đi kèm, không phải bản thân con số.

- `.pl-match`: số (`metric`, tabular) + nhãn 「契合度」 + thanh 72px. Đặt góc trên phải của thẻ đội hoặc thẻ người.
- **Luôn kèm lý do** ở trang chi tiết (`ul.pl-reasons`, tối đa 3 dòng), ví dụ "你會 Python，他們正缺 Python".
- Không dùng vòng tròn tiến độ, không tô màu đỏ/xanh theo điểm. Điểm thấp thì không hiện trong gợi ý, thay vì hiện bằng màu cảnh báo.
- Làm tròn đến số nguyên. Dưới 50% thì không hiển thị.
