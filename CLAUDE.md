# inVITE — 開發規範

## 平台限定：僅支援手機版

本專案**只針對手機瀏覽器設計與開發**，不做桌面版與平板版的版面。

### 目標裝置
- iOS Safari（iOS 16 以上）
- Android Chrome（近兩個主要版本）
- 直向（portrait）為主，不特別支援橫向

### 版面尺寸
- 設計基準寬度：**390px**（iPhone 14/15）
- 必須正常顯示的寬度範圍：**360px – 440px**
- 內容容器最大寬度：`max-width: 440px`，置中
- 桌面瀏覽器開啟時：維持手機寬度置中顯示（兩側留白），**不另做桌面排版**

### 必要設定
```html
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
```
- 使用 `env(safe-area-inset-*)` 處理瀏海與底部 Home 指示條
- 高度用 `100dvh`，不要用 `100vh`（避免 iOS 網址列造成跳動）
- 輸入框字體至少 `16px`，避免 iOS 自動放大

### 互動規則
- 所有可點擊元素觸控範圍至少 **44 × 44px**
- 不依賴 `:hover` 呈現資訊或功能
- 主要操作按鈕放在畫面下半部，方便單手操作
- 避免橫向捲動；只有特定元件（如圖片輪播）可以橫向滑動

### 不做的事
- 不寫 `@media (min-width: 768px)` 等桌面 / 平板斷點
- 不做滑鼠專屬互動（右鍵選單、拖曳、hover 提示）
- 不針對大螢幕最佳化圖片或排版

### 測試
每次改動 UI 後，至少在以下寬度檢查：
- 360px（小型 Android）
- 390px（iPhone 標準尺寸）
- 402px（iPhone 16 Pro）
- 440px（iPhone 16 Pro Max）

可用瀏覽器開發者工具的裝置模擬模式測試，上線前須在實機確認一次。
