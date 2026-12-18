# Angela Studio｜平面設計師作品集 Landing Page

平面設計師 Angela 的個人作品集單頁網站，用來介紹設計服務、展示精選作品，並引導潛在客戶聯繫委託。

## 網站功能

- **導覽列**：固定在頁面頂端（sticky），帶毛玻璃效果，可快速跳到「作品」與「聯繫」區塊。
- **Hero 主視覺**：檔期預約狀態、主標語、自我介紹，以及「與我聯繫」「觀看作品」兩個行動按鈕。
- **經歷數據**：6+ 年設計經驗、120+ 完成專案、40+ 合作品牌。
- **精選作品**：三件代表作品卡片，分別是品牌識別（Lumière 咖啡品牌重塑）、包裝設計（山嵐茶・節氣禮盒）、編排設計（《遠方來信》旅行誌）。
- **聯繫區塊**：邀請訪客洽詢合作。
- **淡入動畫**：區塊載入時依序淡入；系統開啟「減少動態效果」（`prefers-reduced-motion`）時會自動關閉動畫。
- **RWD 響應式設計**：在 900px 與 600px 兩個斷點調整版面，手機上也好閱讀，並避免出現水平捲軸。

## 使用技術

- **HTML5**：語意化標籤（`nav`、`section` 等），`lang="zh-Hant"`，並設定 meta description 與 viewport。
- **CSS3**（全部寫在 `index.html` 的 `<style>` 中）：
  - CSS 自訂屬性（變數）管理品牌色與漸層
  - Flexbox / Grid 版面
  - `radial-gradient` 多層漸層背景、`backdrop-filter` 毛玻璃效果
  - `@keyframes` 淡入動畫
  - `@media` 查詢實作 RWD
- **Google Fonts**：Inter 字體，中文則使用系統字體（PingFang TC、Noto Sans TC、微軟正黑體）。

不需要 JavaScript、框架或建置工具。

## 如何開啟

### 方法一：直接用瀏覽器開啟

1. 下載或 clone 這個專案：
   ```bash
   git clone https://github.com/chiahui0213/claude-lab.git
   ```
2. 在檔案總管（macOS 為 Finder）中找到 `index.html`，按兩下，或把它拖進瀏覽器視窗（Chrome、Safari、Firefox、Edge 都可以）。

macOS 也可以在終端機執行：
```bash
open index.html
```

### 方法二：用本機伺服器預覽（選用）

```bash
python3 -m http.server 8000
```
然後在瀏覽器開啟 <http://localhost:8000>。

> 字體從 Google Fonts 載入，需要網路連線；離線時會改用系統字體顯示。

## 檔案結構

```
claude-lab/
├── index.html   # 網頁本體（HTML + CSS）
└── README.md    # 專案說明
```
