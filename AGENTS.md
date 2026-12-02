# Project Instructions (Kairos Vector Web)

本倉庫為 **Kairos Vector Studio 官方網站與營運中樞**（Astro SSG + Cloudflare Pages + Python 自動化維運工具），並兼作旗下 Android App（GeoSim、PikieWalker）之設計規格與客服知識庫。

---

## AI Agent Handover & Operations Protocol (最高優先接管協議)

任何新啟動的 AI Session 在執行任何修改前，**必須強制遵守以下協議**：

1. **優先讀取交接手冊**：立即讀取 **[docs/HANDOFF.md](docs/HANDOFF.md)**，掌握最新系統狀態、待決策項目與歷史踩雷教訓。
2. **嚴守全家 / CoCo 巡檢安全紅線**：
   - 座標微調 **$\le 500\text{ m}$** 可自動更新並部署；**$> 500\text{ m}$** 必須安全攔截並呈報負責人手動確認。
   - 歇業門市下架須符合 **5 筆或等待超過 1 小時** 自動門檻，禁止擅自強制刪除。
   - 每日自動巡檢排程已於 `2026-12-01` **關閉（改為手動觸發）**，禁止自行重啟排程。
3. **保護單一真相來源（SSOT Generator）**：
   - **全家活動頁 (`/events/familymart-pikmin/*`)**：由 `tools/generate_fm_page.py --prod` 產生，修改版面或功能務必改在產生器腳本，勿只手改 `.astro`（會被覆寫）。
   - **互動教學精靈 (`/wizard/`)**：維持單一 DOM 與圖片像素硬鎖定架構；所有文案與 20 步座標變更皆須透過 `scratch/build_wizard.py` 重新產生，嚴守三大核心心法（虛擬機跑遊戲、真機跑 GeoSim、用完以懸浮鈕關機）。
4. **Windows 環境與編碼紀律**：
   - 嚴禁在 PowerShell 使用 `python -c "..."` 內聯中文或 Emoji（會觸發 `cp950` 錯誤），改寫成 UTF-8 `.py` 腳本執行。
5. **標準發布與雙遠端同步**：
   - 靜態編譯：`cd app; npm run build`
   - 雲端部署：`cd app; npx wrangler pages deploy dist --project-name=kairosvector --branch=main --commit-dirty=true`
   - 版本控管：提交明確異動檔案並推送 `git push origin main`（`origin` 已綁定雙遠端 `kevycheng/kairosVector_web` + `kairosvector/kairosvector.github.io`）。
6. **溝通風格守則**：
   - 一律使用 **繁體中文 (Traditional Chinese)**，以**極簡要點、手機好讀**形式呈報。
   - 對外客服回覆遵循 `客服案例/README_客服規範手冊.md`；Google Play 評價回覆嚴格控制於 **350 字元以內**。

---

## Project Documents & Operational Guides

- **[docs/HANDOFF.md](docs/HANDOFF.md)**：AI 專案維運與交接手冊（所有新 Session 必讀）
- **[docs/GEOSIM_ANDROID_SPEC.md](docs/GEOSIM_ANDROID_SPEC.md)**：GeoSim Android App ↔ WebView (`?embed=true`) 與 JS Bridge 整合規格
- **[docs/WEEKLY_RELEASE_SOP.md](docs/WEEKLY_RELEASE_SOP.md)**：每週精選專欄發布與社群文案 SOP
- **[docs/website_architecture.md](docs/website_architecture.md)**：官網路由、資料檔與設計系統架構
- **[客服案例/README_客服規範手冊.md](客服案例/README_客服規範手冊.md)**：客服語氣、Health Connect 優先權與常見排除 SOP
- `docs/product.md` / `docs/prompts/`：Android 產品規格草案與設計訪談提示

---

## Android App Design & Prototyping Guidelines (設計階段保留規範)

若任務涉及新 Android App 功能設計與原形規劃，請遵守以下設計流程（勿直接撰寫生產級 Android 程式碼）：

1. Complete `docs/product.md`
2. Generate Android-feasible UI/UX directions (Material 3 first)
3. Select one direction before building a prototype or wireframe
4. Produce Android Jetpack Compose implementation spec before coding
5. Clearly separate UX decisions, visual design, and native Material 3 vs. custom Compose components

### Useful Skills
- `web-design-engineer`：UI/UX、Landing Page、原型、設計系統
- `gpt-image-2`：App Icon、主視覺、插圖與視覺素材提示詞
- `kb-retriever`：檢索本地產品與知識庫文件
