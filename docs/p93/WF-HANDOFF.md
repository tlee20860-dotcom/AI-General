# WF-HANDOFF（專案交接快照）

上限：80 行（嚴格限制）
用途：提供下一輪對話 AI 的專案現況快照
records_pending: [WF-HANDOFF.md, WF-PROGRESS.md, WF-CONCLUSION.md, WF-DATA.md, WF-SQL.md, WF-DEBT.md]（本批修訂 commit 後清空為 []）

---

## 一、當前會話摘要

| 欄位 | 值 |
|---|---|
| 對話編號 | ai-wa-fs-003 |
| 下一個對話編號 | ai-wa-fs-004 |
| 本次範圍 | 登入後只讀驗收、Supabase RLS live 實查與 Phase 0+Phase 1 方案 B 修正、六份 WF 紀錄同步 |
| 狀態 | 核心功能已上線並完成登入驗收；RLS P0 暴露已封閉並驗證；四個計算問題待拍板 |

---

## 二、議題進度與重大變更

1. **登入後只讀驗收完成（2026-12-17）**：
   - 年度／月度／成員／待辦／保險／基金主要總額對平，全部主要頁面可載入。
   - 未驗證：寫入操作、桌面版面、真機 PWA、後端逐筆一致性。
2. **RLS P0 暴露證實並已修正**：
   - 原況：12 表 ALL＋`USING(true)` policy、`expense_categories` 開放 anon、公開 sign-up 開啟。
   - 修正：sign-up 關閉、anon grant 全收回（驗證 0 列）、新增 `family_members` 對應表與 `private.is_family_member()`、12 表改「Family members only」policy。
   - 財務資料零改動；修正後網站登入 5 頁資料正常。決策見 WF-CONCLUSION D-93-007。
3. **架構不變**：Vue 3 + Element Plus、Supabase、Cloudflare Pages 代理、虛擬 Email 登入。

---

## 三、重建條件（下一 AI 優先確認）

| # | 優先確認 |
|---|---|
| 1 | Auth sign-up 維持關閉；新帳戶由 Dashboard 建立並加入 `family_members`。 |
| 2 | 12 表 policy 均為「Family members only」，無 `true`、無 anon；anon grant 為 0。 |
| 3 | Cloudflare 代理與 PWA 快取正常；正式網址 https://ai-wa-fs.pages.dev/ 。 |

---

## 四、未完成事項（待執行）

| 項目 | 狀態 |
|---|---|
| 保險三口徑／成員頁已供滿保單 | 待拍板（應平攤 vs 已轉） |
| 基金總盈虧未計已提款 | 待拍板（提款去向） |
| 銀行結餘月初未標示／對帳模型 | 待拍板 |
| 年度分類疑似欄位誤讀 | 待逐欄複核 |
| Phase 2：Auth 細項、Data API、CORS、文件 | 待排期 |
| 實機 PWA、寫入操作、桌面版面驗證 | 待執行 |
| 90 專案凍結／封存 | 跨專案待決 |

---

## 五、下一步建議

| 順序 | 動作 |
|---|---|
| 1 | 使用者拍板四個計算問題業務定義後再改程式。 |
| 2 | 排期 Phase 2 縱深防禦。 |
| 3 | 本批六份 WF commit 後清空 records_pending，重新生成 93-SP。 |

/* ═══ EOF ═══
F: AI-General/docs/p93/WF-HANDOFF.md
V: 1797510904
W: ai-wa-fs-003
═══ */
