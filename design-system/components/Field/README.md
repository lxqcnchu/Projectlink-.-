# Field

輸入框的標籤永遠在框的上方，說明文字或錯誤訊息在框的下方。placeholder 不能取代標籤。

- 結構：`.pl-field` > `label.pl-field-label` + `input.pl-input` + `p.pl-help`。
- 錯誤：在 `pl-input` 與 `pl-help` 都加上 `is-error`，並用 `aria-describedby` 連結兩者。錯誤訊息要寫成告訴使用者怎麼修正的句子，例如「請使用 .edu.tw 結尾的學校信箱」。
- 手機上：輸入框高 48px、文字 16px（避免 iOS 自動放大）。
- 只在使用者離開欄位或按下送出時檢查錯誤，輸入過程中不檢查。
