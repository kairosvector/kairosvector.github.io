# Kairos Vector Web — AI 專案營運維運與交接手冊 (HANDOFF.md)

> **致所有接管本專案的 AI Agent**：  
> 本手冊為 `kairosVector_web` 之最高維運準則與單一事實來源（SSOT）。任何新 Session 啟動時，**必須優先完整通讀本文件**，嚴守安全紅線、指令規範與回報風格。

---

## 1. 專案核心使命、技術棧與資料架構

### 1.1 核心使命
**Kairos Vector Studio 官方網站與玩家工具中樞**，承載四大核心業務：
1. **核心 App 官網與合規頁**：推廣 Android 應用程式 **GeoSim**（GPS 定位與路線模擬）與 **PikieWalker**（Health Connect 步數模擬），並提供符合 Google Play 審查規範的 `/privacy`、`/terms`。
2. **台灣活動巡航地圖**：提供 Pikmin Bloom 聯名活動即時地圖與 7 天冷卻追蹤（**全家便利商店台北市 663 店** `/events/familymart-pikmin/`、**CoCo 都可 356 店** `/events/coco-pikmin/`），支援一鍵直飛 GeoSim。
3. **GeoSim 每周精選專欄 & 純點地圖庫**：收錄每週精選明信片巡航路線 (`/geosim/weekly-featured/`) 與全球 360 處純點座標庫 (`/geosim/spot-map/`)，並提供 Android App WebView 無痕內嵌模式 (`?embed=true`) 與 JS Bridge 整合。
4. **互動式教學與攻略知識庫**：
   - 20 步語音互動精靈（**虛擬大師 × Pikmin Bloom × GeoSim 雙開攻略**）：`/wizard/`
   - 深度圖文教學專欄：`/tips/[slug]`（目前共 13 篇：GeoSim 9 篇 + PikieWalker 4 篇）

### 1.2 技術棧 (Tech Stack)
- **前端框架**：**Astro 7.2**（Static Site Generation / SSG，Node.js `>=22.12.0`），搭配 `@astrojs/sitemap` 與 Vanilla CSS 雙主題設計系統（Cyber Dark 預設 / Electric Prism）。
- **自動化與資料處理**：**Python 3.12**（`tools/`、`scratch/`；含 `edge_tts` 語音生成、`selenium` 無頭驗證、`urllib` 串接 GAS API）。
- **主要生產託管**：**Cloudflare Pages**（專案名 `kairosvector`，正式網域 `https://kairosvector.pages.dev/`）。
- **備援託管與版控**：**GitHub Pages**（透過 `.github/workflows/deploy.yml` 僅於 `kairosvector/kairosvector.github.io` 建置發布）；Git `origin` 已配置雙重 Push URL（同時推送至私有主庫 `kevycheng/kairosVector_web` 與公開備援庫 `kairosvector/kairosvector.github.io`）。

### 1.3 核心目錄與資料架構
```text
kairosVector_web/
├── AGENTS.md                         # AI 接管總綱與操作協議
├── docs/
│   ├── HANDOFF.md                    # 本交接手冊（最高維運準則）
│   ├── GEOSIM_ANDROID_SPEC.md        # App ↔ Web 整合、meta.json、JS Bridge 規格
│   ├── WEEKLY_RELEASE_SOP.md         # 每週精選專欄發布與社群文案 SOP
│   ├── website_architecture.md       # 網站路由與視覺架構文件
│   └── social/                       # 各期 Threads 推廣文案 (threads_issue-06~15.md)
├── app/
│   ├── public/
│   │   ├── events/                   # 公開靜態 JSON/CSV 活動資料（與 src/data 同步）
│   │   ├── images/                   # 產品圖示 (geosim-icon.png)、明信片、教學圖
│   │   └── wizard/                   # 20 步互動精靈 (index.html, 00~19.jpg, audio/00~19.mp3)
│   └── src/
│       ├── data/
│       │   ├── products.json         # GeoSim / PikieWalker 產品定義
│       │   ├── tips.json             # 13 篇教學文章資料庫
│       │   ├── locations.json        # 16 期每週精選 + 360 處純點地圖庫
│       │   ├── fm_taipei_stores.json # 全家台北市門市主檔 (663 店)
│       │   ├── fm_patrol_state.json  # 全家自動巡檢已處理時間戳與緩衝狀態
│       │   ├── fm_hot_routes*.json   # 全家熱門巡航路線 (prod / staging / all)
│       │   └── coco_stores*.json     # CoCo 都可門市主檔 (356 店) 與同步狀態
│       └── pages/                    # Astro 路由頁面
├── tools/
│   ├── patrol_manager.py             # 全家 / CoCo 群眾回報自動巡檢與發布引擎
│   ├── execute_weekly_update.py      # 每週精選一鍵建置、部署與推送腳本
│   └── weekly_pipeline.py            # 每週專欄資料管線
├── scratch/
│   └── build_wizard.py               # /wizard/ 互動教學精靈產生器（單一 DOM + 20 步座標 SSOT）
└── 客服案例/
    └── README_客服規範手冊.md         # 品牌語氣、Health Connect / Pro 跨裝置 / 評價回覆 SOP
```

---

## 2. 不可違背的安全紅線與業務邏輯規則

### 2.1 全家 / CoCo 門市自動巡檢 (`tools/patrol_manager.py`)
| 情境 | 自動化權限 | 強制規則 / 安全閥值 |
| :--- | :--- | :--- |
| **座標微調 $\le 500\text{ m}$** | ✅ 可自動更新並發布 | 視為現場 GPS 精度校正，允許自動套用、同步 `app/src/data/` 與 `app/public/events/`、建置並部署。 |
| **座標偏移 $> 500\text{ m}$** | 🛑 **嚴禁自動套用** | 必須攔截為「異常待確認項目」，記錄於 state 並呈報負責人手動核准（防誤填他區/他店座標）。 |
| **歇業門市下架** | ⚠️ 達門檻才自動觸發 | 須符合 **累積滿 5 筆** 或 **最舊待審回報超過 1 小時（3600 秒）** 才自動下架並遞增批次號（Batch ID）；單筆未達門檻不得強制下架，除非負責人明確指示。 |
| **現場問題關鍵字導流** | ✅ 自動轉入歇業緩衝 | 備註含 `無全家`、`沒有`、`找不到`、`撤櫃`、`已關`、`拆除`、`空屋`、`不存在` 時自動進入歇業緩衝佇列。 |
| **每日定時巡檢排程** | 🛑 **已關閉（手動觸發）** | 負責人於 `2026-12-01` 明確關閉自動排程。**禁止自行重啟排程**，僅在負責人要求時手動執行。 |

### 2.2 每週精選專欄與關聯資料 (`geosim-data`)
- **正式版與預覽版分離**：`/geosim/weekly-featured/latest` 對應 `published`，`/staging` 對應 `staging`；App 透過 `meta.json` 與 `meta-staging.json` 偵測更新。
- **App 內嵌模式強制約束**：所有在 `?embed=true` 下產生的期數切換與導覽連結，必須保留 `?embed=true` 參數，避免跳脫 Android WebView 原生視圖；座標傳送統一走 `window.AndroidGeoSim.setCoordinate(lat, lng, name)`。
- **禁止私自 Promote 跨專案 Production**：若涉及外部 `geosim-data` 書籤庫，**絕不手動將 staging 晉升至 production**（僅由既定排程執行）。

### 2.3 互動教學精靈 (`/wizard/`) 維護規則
- **三大核心心法不可更動**：(1) 虛擬機內執行遊戲、(2) 真機裡執行 GPS 程式（GeoSim）、(3) 用完後務必使用懸浮鈕點選「關機」關閉虛擬機。
- **單一真相來源**：修改 `/wizard/` 頁面或 20 步紅框座標時，**務必修改 `scratch/build_wizard.py` 並重新執行產生**（會同時寫入 `D:\google_shared\wizard\index.html` 與 `app/public/wizard/index.html`），切勿只手動編輯編譯後的 `app/dist/`。

### 2.4 客服與對外回覆紅線
- 遵循 `客服案例/README_客服規範手冊.md`：親切誠懇、不打官腔、結尾署名 `Kairos Vector Studio`。
- **Google Play 評價回覆嚴格限制在 350 字元以內**，務必實測字數後再提供給負責人貼上。

---

## 3. 常用維運指令速查 (Runbook)

### 3.1 本地啟動與預覽
```powershell
# 進入前端專案啟動開發伺服器 (預設 localhost:4321)
cd app; npm run dev

# 建置後本地預覽正式靜態輸出
cd app; npm run build; npm run preview
```

### 3.2 測試與驗證
```powershell
# 驗證 Astro 全站靜態建置與 sitemap 生成（應於 ~2 秒內完成，零錯誤）
npm --prefix app run build

# 驗證 Cloudflare Pages 線上站點與 /wizard/ 靜態資源狀態
powershell -Command "(Invoke-WebRequest -Uri 'https://kairosvector.pages.dev/wizard/' -UseBasicParsing).StatusCode"

# 使用 Python + Selenium 無頭瀏覽器驗證 DOM、Console 零報錯與紅框像素鎖定
python -c "from selenium import webdriver; print('Selenium ready')"
```

### 3.3 業務維運與打包
```powershell
# 1. 手動執行全家 / CoCo 群眾回報巡檢（依安全閥值自動校準、編譯與部署）
python tools/patrol_manager.py

# 2. 重新編譯 /wizard/ 互動教學精靈（同步輸出至 google_shared 與 app/public/wizard）
python scratch/build_wizard.py

# 3. 打包 Astro 正式靜態站點 (輸出至 app/dist/)
cd app; npm run build
```

### 3.4 部署與 Git 雙遠端同步
```powershell
# 部署至 Cloudflare Pages 主生產環境（務必於 app/ 目錄呼叫 npx wrangler）
cd app; npx wrangler pages deploy dist --project-name=kairosvector --branch=main --commit-dirty=true

# 同步推送至 GitHub 雙遠端 (origin 已綁定 kevycheng + kairosvector.github.io)
git add <本次明確異動的檔案>
git commit -m "<type>(<scope>): <簡短說明>"
git push origin main
```

---

## 4. 當前系統最新狀態 (截至 2026-12-01)

### 4.1 線上服務現況
- **主生產環境**：`https://kairosvector.pages.dev/`（運作正常，Astro 建置共 42+ 靜態頁面）。
- **分支狀態**：僅單一主分支 `main`（無進行中的 feature branch）。
- **全家台北市活動地圖**：**663 店**（Batch #29，已累計自動校準 47 次、自動路線 1 筆；自動巡檢排程已關閉）。
- **CoCo 都可活動地圖**：**356 店**（Batch #42）。
- **GeoSim 每周精選專欄**：共 **16 期**（第 1～15 期 + 龍貓特別企劃）+ **360 處**純點地圖庫。
  - **正式版 (Published / Latest)**：`issue-14`（咖啡店巡航特輯）
  - **預覽版 (Staging)**：`issue-15`（皮卡丘 / 寶可夢巡航特輯，commit `bc44755`）
  - 已上線歷期快捷切換器 (Issue Navigator) 與 `?embed=true` 導覽鎖定（commit `4a0e5a7`）。
- **互動教學精靈 (`/wizard/`)**：已部署至 `https://kairosvector.pages.dev/wizard/`，已完成 20 步語音檔、單一 DOM 自適應重構、圖片像素硬鎖定、20 組人工校準座標永久寫死，以及 GeoSim 宣傳三件套（置底懸浮膠囊、Step 17 呼吸微光 + 下載藥丸、Step 19 攻略達成推薦彈窗）。

### 4.2 待決策與待清理項目
1. **2 間超過 500m 安全線之園區型全家門市（安全攔截中，待負責人核准）**：
   - `台北松指部店`（松山區民權東路四段 121 號）：回報營區福利社座標 `25.06314, 121.56083`（偏移 **515m**）。
   - `台北台大楓林店`（大安區羅斯福路四段 1 號）：回報女九餐廳實際座標 `25.01968, 121.53922`（偏移 **633m**，原為正門座標）。
2. **工作區未納管資產決策**：
   - `app/public/wizard/`（已部署上線但尚未 `git commit`，建議確認後納入版控以免跨機遺失）。
   - `docs/social/threads_issue-11~15.md`、`tools/` 輔助腳本、`客服案例/` 目前為 untracked；`app/src/data/fm_patrol_state.json` 與 `tools/weekly_pipeline.py` 有未提交微調，需視需要整理提交或加入 `.gitignore`。

---

## 5. 歷史踩雷教訓與相容性注意事項

1. **Windows Console (`cp950`) 編碼地雷**：
   - PowerShell 執行 `python -c "..."` 若夾雜中文、Emoji（如 `✅`、`🎉`、`✕`）或雙引號/括號跳脫，極易拋出 `UnicodeEncodeError` 或 PowerShell `ParserError`。
   - **鐵律**：凡含中文或複雜邏輯的 Python 操作，一律寫成獨立 `.py` 檔案（UTF-8）再執行；除錯列印善用 `ascii()`；讀取帶 BOM JSON 使用 `encoding="utf-8-sig"`。
2. **Wrangler CLI 執行路徑坑**：
   - 本機全域未安裝 `wrangler`，安裝於 `app/node_modules`（`wrangler ^4.141.0`）。務必先 `cd app` 再執行 `npx wrangler pages deploy dist --project-name=kairosvector --branch=main --commit-dirty=true`。
3. **GitHub Actions 私有庫空間限制**：
   - `.github/workflows/deploy.yml` 刻意加上 `if: github.repository == 'kairosvector/kairosvector.github.io'`，避免於個人私有庫消耗 500MB Actions 額度，**切勿移除此條件**。
4. **`/wizard/` 雙 DOM 重疊與紅框跑位坑**：
   - 早期將桌機與手機分成兩組 DOM 導致電腦版出現兩張重疊圖片遮擋畫面 → **已重構為單一 DOM (`#stageImage` + `#focusBox`)**，切勿再複製重複元素。
   - 早期紅框以容器百分比定位，導致桌機與手機縮放後跑位 → **已改為鎖定 `img.offsetWidth / offsetHeight / offsetLeft / offsetTop` 並掛載 `ResizeObserver`**。
   - 使用者在瀏覽器「🎯 調框」只存在個人 `localStorage`，不會同步給他人 → 必須點「📦 匯出全部點位」交由 AI 寫死回 `scratch/build_wizard.py` 再重新編譯部署。
5. **群眾回報異常樣態（全家巡檢）**：
   - 曾出現玩家誤填台中座標至台北門市（`台北開封店`）、複製貼上他店座標（`三合店`、`北護店`誤貼`榮岩店`），以及選錯表單類別將歇業寫在「現場問題」裡 → 500m 安全距離與關鍵字語意導流不可弱化。
6. **Android 跨廠牌相容性常見客服地雷**：
   - **Samsung One UI + PikieWalker**：並非系統封鎖，而是 `Health Connect` 預設將 Samsung Health / 硬體感測器排在第 1 順位，會吃掉 PikieWalker 寫入的步數 → 引導至 `資料來源與優先順序` 將 PikieWalker 移至第 1 名（實測可把負評翻轉成 5 星）。
   - **Android 12 + 虛擬大師**：系統預設隱藏開發人員選項（需點版本號碼 7 次解鎖）；若誤選 32-bit 虛擬機 ROM，會直接隱藏 64-bit 的 Pikmin Bloom 導致找不到 App。
   - **GeoSim 影響 Google 地圖導航疑慮**：屬於全機模擬正常運作的證明，停止模擬並重開 GPS 即可秒恢復，無永久影響。

---

## 6. 溝通風格守則 (Communication Style)

1. **語言**：一律使用 **繁體中文 (Traditional Chinese)**（對外外語客服如法文/英文評價回覆除外，並附中文對照）。
2. **格式**：**極簡要點、手機好讀**（負責人常以手機閱覽），善用條列、粗體關鍵字與簡短表格，避免冗長廢話。
3. **靜默原則**：巡檢或檢查無異動時，以一行簡潔狀態回報即可，不打擾使用者。
4. **安全優先**：涉及刪除門市、突破 500m 距離閥值、變更正式版推播或不可逆操作，一律先停下呈報重點與風險，獲核准後再執行。
