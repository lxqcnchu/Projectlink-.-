# Tag

有兩種形式，意義不同，不可混用。

- **專長標籤**（`pl-tag`，膠囊形）：使用者可以選擇或用來篩選。被選取時加上 `is-selected` 與 `aria-pressed="true"`。`pl-tag-need` 用來顯示隊伍缺少的角色，會自動在前面加上「缺」。
- **狀態徽章**（`pl-badge`，小圓角）：唯讀，1–4 個字。`pl-badge-brand` = 已驗證／契合；`pl-badge-accent` = 需要注意（歡迎新手、截止日 ≤7 天）；`pl-badge-danger` = 已截止／錯誤。狀態正在進行中時加上 `pl-badge-dot`。
- 一張卡片最多 2 個徽章。
