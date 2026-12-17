# WF-CONCLUSION（專案滾動結論）

用途：WebApp Family V3 專案滾動式累積結論（議題 + 設計 + 決策）

---

## 一、議題清單

| # | 議題 | 狀態 |
|---|---|---|
| 1 | 廢棄 90 專案，全新建立 93 專案 | 已完成 |
| 2 | 前端架構從 Vanilla JS 轉向 Vue 3 + Element Plus | 已完成 |
| 3 | 後端架構從 Firebase 轉向 Supabase (PostgreSQL) | 已完成 |
| 4 | 解決 Supabase DNS 封鎖與 530 代理崩潰問題 | 已完成 |
| 5 | 實作七大核心模組（工作台、收支、結算、保險、基金、報表、設定） | 已完成 |
| 6 | 加入 PWA 支援與全局 UI 優化 | 已完成 |
| 7 | 登入後只讀驗收與四個計算問題 | 已驗收，計算定義待拍板 |
| 8 | Supabase RLS P0 暴露與授權模型修正 | 已完成（Phase 0+Phase 1 方案 B） |

---

## 二、設計結論

### 2.1 全新技術棧（D-93-001 定案）
1. **前端**：Vue 3 (Composition API) + Vite + Element Plus。
2. **後端**：Supabase (PostgreSQL)。
3. **狀態與路由**：Vue Router。
4. **部署**：Cloudflare Pages。

### 2.2 網路代理機制（D-93-002 定案）
1. **背景**：特定電信商會封鎖 `*.supabase.co` 的 DNS。
2. **解法**：建立 `functions/api/supabase/[[path]].js`，透過 Cloudflare Workers 進行反向代理。
3. **防呆**：過濾所有 Cloudflare 內部標頭（如 `cf-connecting-ip`），並使用 `arrayBuffer` 讀取 Body，徹底解決 `HTTP 530` 崩潰。

### 2.3 虛擬帳號登入（D-93-003 定案）
1. **背景**：家庭成員不習慣輸入完整 Email。
2. **解法**：前端 `LoginView.vue` 攔截輸入，自動補齊 `@fs-app.com` 後綴。使用者只需輸入 `admin` 或 `老婆` 即可登入。

### 2.4 高自由度輸入與連動（D-93-004 定案）
1. **自訂分類**：在收支流水輸入新分類時，系統自動寫入資料庫，下次即可直接選用。
2. **固定支出模板**：設定頁可建立模板，收支頁可一鍵匯入當月固定開銷。
3. **保險成本推算**：基金成本不需手動輸入，系統根據「關聯保單月均 × 已繳月數 × 分配比例」自動即時推算。
4. **真實盈虧**：基金盈虧公式為 `(當前現值 + 已提款) - 投入成本`，精準反映真實獲利。

### 2.5 授權模型（D-93-007 定案，2026-12-17）
1. **背景**：live 實查證實 12 表 policy 為 ALL＋`USING(true)`、`expense_categories` 開放 anon、公開 sign-up 開啟，任何註冊者理論上可讀寫刪除全部家庭財務資料（P0）。
2. **決策**：採 family_members 對應表方案——Auth 帳戶綁定家庭，policy 以 `private.is_family_member(family_id)` 檢查；子表經父表判斷；`family_members` 本身 RLS 開啟且無 policy，經 API 不可讀寫。
3. **配套**：公開 sign-up 關閉、新帳戶由管理員建立並加入對應表、anon 全部 grant 收回。
4. **理由**：白名單方案帳戶增減須改 12 條 policy 且不支援多家庭；對應表方案即使 sign-up 日後誤開，非家庭成員亦讀不到資料，長期正確且前端零改動。
5. **驗證**：anon grant 0 列、12 表無 `true`／無 anon、財務資料零改動、登入後 5 頁正常。

---

## 三、決策記錄

| 編號 | 決策 | 說明 |
|---|---|---|
| D-93-001 | 廢棄 90 轉向 93 | 為解決 90 專案配置僵化與 UI 操作不順的問題。 |
| D-93-002 | 使用 Supabase 取代 Firebase | 為了未來更強大的 SQL 關聯式報表能力與資料庫檢視。 |
| D-93-003 | 導入 Cloudflare 代理轉發 | 徹底繞過電信商對 Supabase 網域的封鎖。 |
| D-93-004 | 採用虛擬 Email 登入 | 提升家庭成員登入的直覺性。 |
| D-93-005 | 自訂分類自動存檔 | 減少使用者頻繁切換設定頁的摩擦。 |
| D-93-006 | 基金歷史快照與提款紀錄 | 補齊真實投資場景中的「轉出」與「提款」需求。 |
| D-93-007 | family_members 授權模型 | 封閉 RLS P0：家庭成員對應表＋is_family_member 檢查、關閉公開 sign-up、收回 anon grant。 |

---

## 四、關聯檔案

| 主題 | 檔案 |
|---|---|
| 專案交接 | WF-HANDOFF.md |
| 資料表與 RLS | WF-DATA.md、WF-SQL.md |
| 體系架構經驗 | `W-08-vue-supabase.md` |
| 前端程式碼庫 | `AI-WA-FS` (GitHub) |

/* ═══ EOF ═══
F: AI-General/docs/p93/WF-CONCLUSION.md
V: 1797510503
W: ai-wa-fs-003
═══ */
