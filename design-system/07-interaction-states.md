# 互動狀態

每一種狀態都在回答使用者的一個問題：*「這個能點嗎？」*（hover）、*「我現在在哪裡？」*（focus、selected）、*「它收到了嗎？」*（active、loading）、*「為什麼不能用？」*（disabled、error）。

| 狀態 | Primary 按鈕 | Secondary 按鈕 | 可點擊卡片 | 輸入框 |
|---|---|---|---|---|
| 預設 | `brand` 底 | `line-strong` 邊框 | `line` 邊框 | `line-strong` 邊框 |
| Hover | `brand-hover` 底 | `surface-sunken` 底 | `line-strong` 邊框 + `shadow-raise` | `ink-muted` 邊框 |
| Active（按下） | `brand-hover`，下移 1px | `line` 底 | 移除陰影 | — |
| 鍵盤 Focus | 2px `focus` 外框，間隔 2px | 同 primary | 同 primary，套在整張卡片 | `brand` 邊框 + 3px `brand-soft` 外圈 |
| Selected | — | `brand-soft` 底、`brand` 邊框、`brand-text` 文字 | 2px `brand` 邊框 | — |
| Disabled | `line` 底、`ink-subtle` 文字 | `ink-subtle` 文字 | 透明度 0.5，不可點擊 | `surface-sunken` 底 |
| Loading | 保持原寬度，文字換成「處理中…」+ 16px 轉圈 | 同 primary | `surface-sunken` 骨架畫面 | — |
| Error | — | — | — | `danger` 邊框，下方一行 `danger` 的 `small` 錯誤訊息 |

## 動態

- **只改變顏色、邊框與陰影**，時間 120ms、`ease-out`。不放大、不彈跳。
- 底部面板（bottom sheet）與對話框以 200ms 滑入或出現。
- 當 `prefers-reduced-motion: reduce` 時，所有動態變為 0ms。
- 頁面載入、捲動時都沒有動畫，也沒有裝飾性動畫。

## 動作後的回饋

- 申請、邀請、接受之後，在底部（手機）或左下角（桌機）顯示一行提示訊息 4 秒；可復原的動作附上「復原」按鈕。
- 可復原的動作不跳確認對話框，只有退出隊伍與檢舉時才再次確認。
