# Kairos Vector Web — AI 專案營運維運與交接手冊 (HANDOFF.md)

> **致接管本專案的 AI Agent**：  
> 本文件是 `kairosVector_web`（官方網站與玩家工具中樞）的**最高維運準則與單一事實來源（SSOT）**。任何新 Session 啟動時，請務必優先完整通讀本手冊與 [AGENTS.md](../AGENTS.md)，嚴守安全紅線、SSOT 生成器規範、部署流程與溝通風格。

---

## 0. 新 Session 接管快速檢查清單 (Onboarding Checklist)

接手本專案時，請在修改任何檔案前先依序完成：
1. 讀完本文件 (`docs/HANDOFF.md`) 與根目錄 `AGENTS.md`。
2. 執行 `git status -s` 與 `git log -n 5 --oneline`，確認工作區狀態與最新提交。
3. 確認背景排程：**全家/CoCo 每日自動巡檢已於 `2026-12-01` 關閉，嚴禁自行重啟排程**。
4. 辨識目標頁面是否有**程式碼產生器（SSOT Generator）**：
   - 修改 `/events/familymart-pikmin/*` ➔ 改 `tools/generate_fm_page.py` 再執行產生（勿只改 `.astro`）。
   - 修改 `/wizard/` ➔ 改 `scratch/build_wizard.py` 再執行產生（勿只改 `app/public/wizard/index.html`）。
5. 驗證修改必跑 `cd app; npm run build`，確認零錯誤後再部署與推送雙遠端。

---

## 1. 專案定位、技術棧與託管架構

### 1.1 專案使命
**Kairos Vector Studio 官方網站與玩家工具中樞**，承載四大網站業務：
1. **核心 App 官網與商店合規頁**：推廣 Android App **GeoSim**（GPS 定位與路線模擬）與 **PikieWalker**（Health Connect 步數模擬），並提供符合 Google Play 審查規範的 `/privacy`、`/terms`。
2. **Pikmin Bloom 台灣聯名活動巡航地圖**：
   - **全家便利商店五週年（台北市 663 店）**：`/events/familymart-pikmin/`（活動期 `2026/11/10 ~ 12/7`）
   - **CoCo 都可全台門市（356 店）**：`/events/coco-pikmin/`（活動期 `2026/11/5 ~ 11/22`，已結束保留）
3. **GeoSim 每周精選專欄 & 純點地圖庫**：
   - 收錄 **16 期**每週精選明信片巡航特輯 (`/geosim/weekly-featured/`) 與全球 **360 處**純點座標庫 (`/geosim/spot-map/`)。
   - 支援 Android App WebView 無痕內嵌模式 (`?embed=true`)、JSON 元資料端點 (`meta.json` / `meta-staging.json`) 與 JS Bridge 座標/路線直傳。
4. **互動教學精靈與攻略知識庫**：
   - 20 步語音互動精靈（虛擬大師 × Pikmin Bloom × GeoSim 雙開攻略）：`/wizard/`
   - 深度圖文教學專欄：`/tips/[slug]`（共 **13 篇**：GeoSim 9 篇 + PikieWalker 4 篇）

### 1.2 技術棧 (Tech Stack)
- **前端框架**：**Astro 7.2.4**（Static Site Generation / SSG，Node.js `>=22.12.0`），搭配 `@astrojs/sitemap` 與 Vanilla CSS 雙主題設計系統（Cyber Dark 預設 / Electric Prism / Embed 模式預設 Vibrant 淺色）。
- **自動化與資料腳本**：**Python 3.12**（`tools/`、`scratch/`；含 `urllib` 串接 GAS API、`edge_tts` 語音生成、`selenium` 無頭驗證）。
- **主要生產環境**：**Cloudflare Pages**
  - 專案名稱：`kairosvector`
  - 正式網址：`https://kairosvector.pages.dev/`
  - 本機 `wrangler` 位置：`app/node_modules`（`wrangler ^4.141.0`）
- **備援託管與 Git 雙遠端**：
  - `origin` 已綁定雙重 Push URL（單次 `git push origin main` 會同步推送兩庫）：
    1. 私有主庫：`https://github.com/kevycheng/kairosVector_web.git`
    2. 公開備援庫：`https://github.com/kairosvector/kairosvector.github.io.git`
  - `.github/workflows/deploy.yml` 僅在 `kairosvector/kairosvector.github.io` 觸發建置 GitHub Pages 備援站，**切勿移除 `if: github.repository == 'kairosvector/kairosvector.github.io'`**。

---

## 2. 完整 Web 路由與資料來源總表 (Route Map)

> 所有正式頁面皆由 `app/src/pages/` 經 Astro 靜態編譯輸出至 `app/dist/`（共 45+ 靜態路由）；`/wizard/` 則作為純靜態資產置於 `app/public/wizard/` 直接隨站部署。

| 線上路徑 (URL Path) | 頁面檔案 / 來源 | 資料來源 (Data SSOT) | 維護方式 / 注意事項 |
| :--- | :--- | :--- | :--- |
| `/` | `app/src/pages/index.astro` | `products.json`, `tips.json` | 官網首頁 |
| `/geosim` | `app/src/pages/geosim.astro` | `products.json`, `tips.json` | GeoSim 產品專頁 |
| `/pikiewalker` | `app/src/pages/pikiewalker.astro` | `products.json`, `tips.json` | PikieWalker 產品專頁 |
| `/privacy`, `/terms`, `/404` | `privacy.astro`, `terms.astro`, `404.astro` | 靜態頁面 | Google Play 合規頁面 |
| `/tips/[slug]` | `app/src/pages/tips/[slug].astro` | `app/src/data/tips.json` | 13 篇攻略教學文 |
| `/geosim/story` | `app/src/pages/geosim/story.astro` | 靜態頁面 | 品牌開發故事 |
| `/geosim/spot-map` | `app/src/pages/geosim/spot-map.astro` | `app/src/data/locations.json` | 全球 360 處純點座標庫 |
| `/geosim/weekly-featured` | `app/src/pages/geosim/weekly-featured/index.astro` | `app/src/data/locations.json` | 歷期專欄總覽庫（16 期） |
| `/geosim/weekly-featured/[issue]`<br>`/latest`、`/staging` | `app/src/pages/geosim/weekly-featured/[issue].astro` | `locations.json` (`currentProductIssueId` / `currentStagingIssueId`) | 含頂部歷期巡檢切換器與底部導覽卡；支援 `?embed=true` 與 JS Bridge |
| `/geosim/weekly-featured/meta.json`<br>`/meta-staging.json` | `meta.json.ts`<br>`meta-staging.json.ts` | `locations.json` | GeoSim Android App 首頁動態偵測期號用 JSON 端點 |
| `/events/familymart-pikmin/`<br>`/events/familymart-pikmin/staging` | `app/src/pages/events/familymart-pikmin/{index,staging}.astro` | `fm_taipei_stores.json`, `fm_hot_routes*.json`, `fm-version.json` | **⚠️ 由 `tools/generate_fm_page.py` 產生**，切勿只手改 `.astro` |
| `/events/coco-pikmin/`<br>`/events/coco-pikmin/staging` | `app/src/pages/events/coco-pikmin.astro`<br>`.../coco-pikmin/staging.astro` | `coco_stores.json`, `coco_sync_state.json`, `coco-version.json` | 另有相容路由 `/geosim/events/coco-pikmin.astro` |
| `/wizard/` | `app/public/wizard/index.html` (+ `00~19.jpg`, `audio/00~19.mp3`) | `scratch/build_wizard.py` | **⚠️ 由 `scratch/build_wizard.py` 產生**（同步寫入 `D:\google_shared\wizard\`） |

### 2.1 公開靜態資料同步目錄 (`app/public/events/`)
提供下載或前端版本偵測用，更新活動門市時須與 `app/src/data/` 保持一致：
- 全家：`fm-taipei-stores.json`、`fm-taipei-stores.csv`、`fm-version.json`（及 `tools/data/familymart/fm-taipei.csv`）
- CoCo：`coco-stores.json`、`coco-stores.csv`、`coco-version.json`、`coco-geosim-gps.html`

### 2.2 外部串接與 App 整合介面
1. **群眾回報 Google Sheet API (GAS URL)**：
   - 定義於 `tools/patrol_manager.py` 與 `tools/coco_manager.py`：  
     `https://script.google.com/macros/s/AKfycbzgtI_7aWF-x5-y3ETnkDLHrb7wXCGeCw8zfZ-2TAMdty-UI6fox2-NR1EKhJhbdNGZLA/exec`
   - 回傳 JSON 陣列（時間戳、門市名、地區、舊座標、回報類型、新座標、備註），全家與 CoCo 共用此回報端點。
2. **Android WebView Embed 模式 (`?embed=true`)**：
   - 控制邏輯集中於 `app/src/layouts/BaseLayout.astro`：加上 `html.is-embed`、隱藏網站頂部 Nav 與 Footer、預設切換為淺色 `vibrant` 主題，並自動為所有 `/geosim/weekly-featured` 站內連結補上 `?embed=true`（已解鎖 App 內歷期切換與返回總覽庫）。
   - JS Bridge 接口（詳見 `docs/GEOSIM_ANDROID_SPEC.md`）：
     - 單點直傳：`window.AndroidGeoSim.setCoordinate(lat, lng, spotName)`
     - 整期路線：`window.AndroidGeoSim.setRoute(coordsString)`

---

## 3. 不可違背的安全紅線與業務邏輯規則

### 3.1 全家 / CoCo 門市巡檢安全閥值 (`tools/patrol_manager.py`)
| 情境 | 自動化權限 | 強制規則 / 安全紅線 |
| :--- | :--- | :--- |
| **座標微調 $\le 500\text{ m}$** | ✅ 可自動更新並發布 | 視為現場 GPS 精度微調，允許自動更新、同步 JSON/CSV、遞增 `fm-version.json`、重新產生頁面、建置並部署。 |
| **座標偏移 $> 500\text{ m}$** | 🛑 **嚴禁自動套用** | 必須安全攔截為「異常待確認項目」並呈報負責人手動核准（防玩家誤填跨區/他店座標）。 |
| **歇業門市下架** | ⚠️ 達門檻才自動觸發 | 須符合 **累積滿 5 筆** 或 **最舊待審回報超過 1 小時（3600 秒）** 才自動下架；未達門檻不得擅自刪除，除非負責人明確下令。 |
| **現場問題關鍵字導流** | ✅ 自動轉入歇業緩衝 | 備註含 `無全家`、`沒有`、`找不到`、`撤櫃`、`已關`、`拆除`、`空屋`、`不存在` 時，自動歸類至 `pending_closed_stores`。 |
| **每日定時自動巡檢** | 🛑 **已關閉（手動觸發）** | 負責人於 `2026-12-01` 明確關閉排程。**嚴禁自行重啟 Cron 排程**，僅在負責人要求時手動執行。 |

### 3.2 每週精選專欄與外部書籤庫 (`geosim-data`)
- **雙環境分離**：`locations.json` 中 `currentProductIssueId` 決定 `/latest` 與 `meta.json`；`currentStagingIssueId` 決定 `/staging` 與 `meta-staging.json`。完整發布 SOP 見 `docs/WEEKLY_RELEASE_SOP.md`。
- **禁止私自 Promote 外部 `geosim-data` Production**：若作業涉及外部書籤庫，絕不可手動將 staging 晉升至 production（僅由既定排程執行）。

### 3.3 互動教學精靈 (`/wizard/`) 維護規則
- **三大核心心法不可更動**：(1) 虛擬機內跑遊戲、(2) 真機裡跑 GPS 程式（GeoSim）、(3) 用完務必用懸浮鈕點選「關機」關閉虛擬機。
- **單一真相來源**：所有文案、UI 與 20 步紅框座標變更，**一律改 `scratch/build_wizard.py` 後重新執行產生**，切勿直接手改輸出 HTML。

### 3.4 客服與對外回覆規範
- 遵循 `客服案例/README_客服規範手冊.md`（親切誠懇、不打官腔、結尾署名 `Kairos Vector Studio`）。
- **Google Play 評價回覆嚴格限制在 350 字元以內**，交付前務必實測字元數。

---

## 4. 常用維運指令速查 (Runbook)

### 4.1 本地開發與驗證
```powershell
# 啟動 Astro 開發伺服器 (預設 localhost:4321)
cd app; npm run dev

# 驗證全站靜態建置與 sitemap 生成（無報錯、約 1~2 秒完成）
cd app; npm run build

# 本地預覽正式靜態建置結果
cd app; npm run preview
```

### 4.2 各子系統維運腳本
```powershell
# 1. 手動執行全家門市群眾回報巡檢（含自動校準、重產頁面、建置與部署 Cloudflare）
python tools/patrol_manager.py

# 2. 手動重新產生全家活動頁（僅 staging 不加 --prod；加 --prod 同時覆寫 index.astro 與 staging.astro）
python tools/generate_fm_page.py --prod

# 3. 每週精選專欄更新管線（建議先 --dry-run 驗證再 --deploy）
python tools/weekly_pipeline.py --auto --dry-run
python tools/weekly_pipeline.py --auto --deploy

# 4. 重新編譯 /wizard/ 互動教學精靈（同步輸出至 app/public/wizard 與 D:\google_shared\wizard）
python scratch/build_wizard.py
```

### 4.3 正式部署與 Git 雙遠端同步
```powershell
# 1. 編譯並部署至 Cloudflare Pages（務必在 app/ 目錄呼叫本機 wrangler）
cd app; npm run build; npx wrangler pages deploy dist --project-name=kairosvector --branch=main --commit-dirty=true

# 2. 驗證線上關鍵頁面 HTTP 200
powershell -Command "(Invoke-WebRequest -Uri 'https://kairosvector.pages.dev/' -UseBasicParsing).StatusCode"
powershell -Command "(Invoke-WebRequest -Uri 'https://kairosvector.pages.dev/wizard/' -UseBasicParsing).StatusCode"

# 3. 提交本次明確異動檔案並推送雙遠端 (kevycheng + kairosvector.github.io)
git add <明確列出本次異動檔案>
git commit -m "<type>(<scope>): <簡短說明>"
git push origin main
```

---

## 5. 當前系統最新狀態 (截至 2026-12-02)

### 5.1 線上服務現況
- **主生產環境**：`https://kairosvector.pages.dev/`（Astro 7.2.4，建置正常，無進行中的 feature branch，僅 `main` 分支）。
- **背景自動化任務**：**無運行中的定時排程**（每日巡檢已於 `2026-12-01` 關閉）。
- **全家台北市活動地圖 (`/events/familymart-pikmin/`)**：
  - 現存 **663 店**，版本 **Batch #29 (`v1.29`)**，最後更新 `11/24 00:06`（累計自動校準 47 次、自動路線 1 筆、`pending_closed_stores` 為空）。
- **CoCo 都可全台地圖 (`/events/coco-pikmin/`)**：
  - 現存 **356 店**，版本 **Batch #42 (`v42`)**，最後更新 `11/10 17:30`。
- **GeoSim 每周精選專欄 (`/geosim/weekly-featured/`)**：
  - 共 **16 期**（第 1～15 期 + 龍貓特別企劃）+ **360 處**純點地圖庫。
  - **正式版 (Published / Latest)**：`issue-14`（咖啡店巡航特輯）
  - **預覽版 (Staging)**：`issue-15`（銀白雪景冬日巡航特輯，2026-12-03 已雙邊同步 `geosim-data` Staging，預計週六 12/05 02:00 自動晉升正式版；後續輪替已排 `index 19` 璀璨夜景/冬夜點燈、`index 20` 夕陽/日落）
  - 已上線頂部歷期切換器、底部往期導覽卡片與 App `?embed=true` 導覽解鎖（commit `4a0e5a7`）。
- **互動教學精靈 (`/wizard/`)**：
  - 已部署至 `https://kairosvector.pages.dev/wizard/`（20 步語音 MP3 + 單一 DOM + 紅框圖片像素硬鎖定 + GeoSim 宣傳三件套）。

### 5.2 待負責人決策與清理項目
1. **2 間超過 500m 安全線之園區型全家門市（安全攔截中，待確認是否手動核准）**：
   - `台北松指部店`（松山區民權東路四段 121 號）：回報營區內部福利社座標 `25.06314, 121.56083`（偏移 **515m**）。
   - `台北台大楓林店`（大安區羅斯福路四段 1 號）：回報女九餐廳實際座標 `25.01968, 121.53922`（偏移 **633m**，原為校園正門座標）。
2. **工作區未納入 Git 的重要資產（⚠️ 換機前務必注意！）**：
   - `app/public/wizard/` 與 `scratch/build_wizard.py` 目前為 **untracked**（雖然已部署在 Cloudflare Pages，但尚未進 Git；若換到另一台電腦 `git clone`，會少了 `/wizard/` 頁面與建置腳本，建議確認後納入版控）。
   - `docs/social/threads_issue-11~15.md`、`客服案例/`、部分 `tools/` 輔助腳本目前為 untracked；`app/src/data/fm_patrol_state.json` 與 `tools/weekly_pipeline.py` 有未提交微調，建議視需要分批整理 commit 或調整 `.gitignore`。

---

## 6. 歷史踩雷教訓與相容性注意事項

1. **Windows PowerShell (`cp950`) 編碼與引號地雷**：
   - PowerShell 執行 `python -c "..."` 若含中文、Emoji 或複雜正則/括號，極易觸發 `UnicodeEncodeError` 或 PowerShell `ParserError`。
   - **鐵律**：凡含中文或複雜邏輯的 Python 腳本一律存成 UTF-8 `.py` 檔再執行，腳本開頭加上 `sys.stdout.reconfigure(encoding='utf-8')`；讀帶 BOM 檔案用 `encoding="utf-8-sig"`。
2. **Wrangler CLI 路徑坑**：
   - 本機全域無 `wrangler`，需先 `cd app` 再執行 `npx wrangler pages deploy dist --project-name=kairosvector --branch=main --commit-dirty=true`。
3. **全家頁面被產生器覆寫坑**：
   - `tools/patrol_manager.py` 在有異動時會自動呼叫 `python tools/generate_fm_page.py --prod` 覆寫 `app/src/pages/events/familymart-pikmin/{index,staging}.astro`。修改版面或功能**務必改在 `tools/generate_fm_page.py`**。
4. **`/wizard/` 雙 DOM 重疊與紅框跑位坑**：
   - 已重構為單一 DOM (`#stageImage` + `#focusBox`) 並透過 `ResizeObserver` 鎖定 `img.offsetWidth/offsetHeight/offsetLeft/offsetTop`，切勿再拆成桌機/手機雙 DOM。
   - 瀏覽器內「🎯 調框」僅存個人 `localStorage`，必須透過「📦 匯出全部點位」寫死回 `scratch/build_wizard.py` 才對所有用戶生效。
5. **群眾回報異常樣態**：
   - 曾出現跨縣市誤填（台中座標填入台北門市）、複製貼上他店座標、把歇業寫在「現場問題」裡 → 嚴守 500m 安全距離與關鍵字語意導流。
6. **Android 跨廠牌常見客服排除**：
   - **Samsung One UI + PikieWalker**：於 `Health Connect` → `資料來源與優先順序` 將 PikieWalker 調至第 1 順位（預設會被 Samsung Health 吃掉步數）。
   - **Android 12 + 虛擬大師**：需點 7 次版本號碼開啟開發人員選項；須選 **64-bit ROM**（32-bit 會看不到 Pikmin Bloom）。
   - **GeoSim 影響 Google 地圖**：屬全機模擬正常現象，停止模擬並重開 GPS 即恢復。

---

## 7. 溝通用語與回報風格守則

1. **語言**：一律使用 **繁體中文 (Traditional Chinese)**（外語客服回覆除外，並附中文對照）。
2. **格式**：**極簡要點、手機好讀**，善用條列、粗體關鍵字與表格。
3. **靜默原則**：巡檢或檢查無異動時，僅回報一行精簡狀態即可，不打擾負責人。
4. **安全確認優先**：涉及刪除門市、超過 500m 校正、變更正式版推播或不可逆操作，必先呈報風險並獲核准後再執行。

---

## 8. 關聯核心文件索引

- [AGENTS.md](../AGENTS.md)：新 Session 啟動總綱與最高接管協議
- [docs/website_architecture.md](./website_architecture.md)：網站路由與視覺設計架構
- [docs/GEOSIM_ANDROID_SPEC.md](./GEOSIM_ANDROID_SPEC.md)：GeoSim App ↔ WebView (`?embed=true`) 與 JS Bridge 整合規格
- [docs/WEEKLY_RELEASE_SOP.md](./WEEKLY_RELEASE_SOP.md)：每週精選專欄發布與備援 SOP
- [客服案例/README_客服規範手冊.md](../客服案例/README_客服規範手冊.md)：客服語氣與常見排除 SOP
