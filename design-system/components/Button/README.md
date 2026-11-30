# Button

所有動作都使用按鈕。Primary 在每個可視範圍只用一次，用於這個畫面存在的目的。

- Class：`pl-btn` 加上一種樣式 `pl-btn-primary` | `pl-btn-secondary` | `pl-btn-ghost` | `pl-btn-danger`；尺寸 `pl-btn-sm` |（預設 40px）| `pl-btn-lg`；`pl-btn-block` 讓按鈕滿版（手機的底部固定 CTA）。
- 文字：動詞開頭，最多 6 個字，不加驚嘆號。
- Loading：保持原本寬度，加入 `<span class="pl-spin">` 並把文字改成「處理中…」，同時設定 `aria-busy="true"`。
- Disabled：使用 `disabled` 屬性。如果是因為資料不足而無法使用，要在旁邊用說明文字寫出原因，不要只把按鈕變灰。
- 使用者需自行提供：圖示（outline 20px）、按鈕作為連結時的 `href`。
