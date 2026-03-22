# 衝突分析報告：req-008（非功能性需求）

**分析時間**：2026-03-22T00:02:00Z
**分析範圍**：req-008（NFR-1 ~ NFR-4）vs req-001 ~ req-007（現有需求）
**前次報告**：conflict-initial.md、conflict-007.md

---

## 摘要

req-008 為跨切面的非功能性需求（API、Docker、Repository Pattern、Seed Data），與現有 7 條功能性需求比對後發現 **3 個新衝突**，均為類型 D（隱性假設衝突）。核心問題在於：(1) Repository-per-Aggregate 模式無法直接支援跨 Aggregate 的報表查詢；(2) Seed Data 的載入順序受 Domain 不變式約束但未被明確定義；(3) 報表 API 的設計模式可能與標準 CRUD API 不同。前次報告中的衝突 #1~#9 不受 req-008 影響，狀態維持不變。

---

## 前次衝突狀態更新

req-008 為非功能性需求，不影響功能性需求之間的既有衝突。衝突 #1~#9 的狀態維持不變，不在此重複列出。

---

## 新衝突清單

### 衝突 #10：Repository-per-Aggregate 模式與跨 Aggregate 報表查詢的衝突

- **類型**：D（隱性假設衝突）
- **涉及需求**：req-008/NFR-3（Repository 可替換設計）、req-006（報表管理）
- **衝突描述**：
  - NFR-3 規定「Repository Interface 必須為每個 Aggregate Root 定義」，且「DDD 的 Aggregate 透過 Repository 持久化」。這意味著每個 Repository 只負責單一 Aggregate 的 CRUD 操作。
  - req-006 的兩種報表都需要跨多個 Aggregate 聚合資料：
    - **活動報表**：需跨所有 Account 檢視 Activity 歷史，可能需要 join Account、Activity、User（Owner）資料。
    - **Account 時間軸**：需整合 Opportunity 和 Activity 兩種不同 Aggregate 的事件資料。
  - 嚴格的 Repository-per-Aggregate 模式下，報表查詢無法透過單一 Repository 完成。需要在應用層 join 多個 Repository 的結果，或引入獨立的 Read Model / Query Service。
  - 對 In-memory Repository 而言，跨 Repository join 的效能和實作複雜度尚可接受；但對未來的 PostgreSQL Repository，跨表查詢效能是重要考量。
- **建議處理**：
  - 明確 req-006 報表的查詢機制：是透過 Application Service 組合多個 Repository 結果，還是引入獨立的 Read Model（CQRS 讀取端）？
  - 建議：報表採用獨立的 Query Repository（或 Read Model），不受 Aggregate Repository 約束。NFR-3 的 Repository-per-Aggregate 規則僅適用於寫入端（Command side）。
  - 若採用 CQRS 分離，需在 NFR-3 中補充說明：「Repository Interface 針對 Aggregate Root 的寫入操作；報表查詢可使用獨立的 Query Service/Repository」。

### 衝突 #11：Seed Data 載入順序受 Domain 不變式約束但未定義

- **類型**：D（隱性假設衝突）
- **涉及需求**：req-008/NFR-4（Seed Data）、req-005（使用者管理）、req-007（業務人員管理）、req-003（Account 管理）、req-004（聯絡人管理）
- **衝突描述**：
  - NFR-4 要求系統啟動時載入初始資料，涵蓋 Users、Accounts、Contacts、Opportunities、Activities。
  - 但現有的 Domain 不變式（business invariants）對載入順序有嚴格約束：
    1. **User/SalesRep 必須先存在**：因為 Account.ownerId 為必填（Q4A / req-007），建立 Account 前必須先有 SalesRep 類型的 User。
    2. **Account 必須先於 Contact**：因為 Contact 必須屬於某個 Account（req-004）。
    3. **Account 的 Default Contact 需要 Contact 先存在**：因為 req-003 要求每個 Account 有預設聯絡人，但 Contact 又依賴 Account 先存在。這形成一個**準循環依賴**：Account → Contact → Account.defaultContactId。
    4. **Opportunity 需要 SalesRep**：若 Opportunity.ownerId 為必填（Q7 決策），則建立 Opportunity 前也需要 SalesRep。
  - NFR-4 未定義這些載入順序約束，若實作時未考慮，將導致 Domain 不變式被違反或 seed 失敗。
- **建議處理**：
  - 在 NFR-4 中明確定義 seed data 的載入順序：
    ```
    Step 1: Users（含 SalesRep 和 Admin 角色）
    Step 2: Accounts（指定 ownerId → 已存在的 SalesRep，defaultContactId 暫空）
    Step 3: Contacts（指定 accountId → 已存在的 Account）
    Step 4: 更新 Account.defaultContactId（→ 已存在的 Contact）
    Step 5: Opportunities（指定 ownerId + 可選 accountId）
    Step 6: Activities（指定相關的 Account/Contact/Opportunity）
    ```
  - 對於 Account.defaultContactId 的準循環依賴，建議 seed 過程分兩階段：先建立 Account（defaultContactId 暫空），建立 Contact 後再回填 defaultContactId。
  - 或在 seed 過程中暫時放寬 Domain 不變式檢查（例如允許 defaultContactId 為 null），seed 完成後再驗證。

### 衝突 #12：報表 API 設計模式與標準 CRUD API 的差異

- **類型**：D（隱性假設衝突）
- **涉及需求**：req-008/NFR-1（API 介面）、req-006（報表管理）
- **衝突描述**：
  - NFR-1 規定所有操作透過 HTTP API 暴露，隱含建議使用 RESTful 或 OpenAPI spec。
  - 標準 RESTful API 適合 CRUD 操作（`GET /accounts/{id}`、`POST /opportunities` 等），但 req-006 的報表需求涉及：
    - 跨多個實體的聚合查詢
    - 複雜的篩選條件（時間範圍、活動類型、業務員等）
    - 時間軸格式的資料輸出
  - 標準 RESTful 資源導向的 URL 設計不太適合表達這類跨實體查詢。需要決定報表 API 的設計方式：
    - 選項 A：專用的報表端點（如 `GET /reports/activity-history?from=...&to=...&salesRepId=...`）
    - 選項 B：將報表視為資源（如 `GET /reports/account-timeline/{accountId}`）
    - 選項 C：使用 GraphQL 等更靈活的查詢機制
  - NFR-1 未對報表類型的 API 提供設計指引。
- **建議處理**：
  - 在 NFR-1 中補充：報表 API 採用專用的查詢端點（建議選項 B，將報表視為唯讀資源），與 CRUD API 分開設計但遵循相同的 RESTful 慣例。
  - 此為架構設計決策，不需使用者裁決，可由開發團隊決定。

---

## 需使用者決策的事項

### 本次新增

10. **報表查詢機制**：報表是透過 Application Service 組合多個 Repository 結果，還是引入獨立的 Read Model / Query Service？（衝突 #10）
11. **Seed Data 的 Default Contact 處理**：Seed 過程中是否允許暫時放寬 Domain 不變式（例如 Account.defaultContactId 暫為 null），還是要求 seed 過程嚴格遵循所有不變式？（衝突 #11）

### 從前次報告延續（未解決，不受 req-008 影響）
- Q1: Lead vs Opportunity 定義（衝突 #3）
- Q2: 預設聯絡人的管理歸屬（衝突 #1）
- Q3: 時間軸的時間欄位（衝突 #5）
- Q7: Opportunity.ownerId 是否必填
- Q8: Activity 是否需要 Owner 欄位
- Q9: 業務人員停用時的 Owner 轉移規則

---

## 確認無衝突的需求組合

| 需求對 | 說明 |
|--------|------|
| req-008/NFR-1 vs req-001 | 銷售機會 CRUD 可直接對應 RESTful API，無衝突 |
| req-008/NFR-1 vs req-002 | 接洽活動 CRUD 可直接對應 RESTful API，無衝突 |
| req-008/NFR-1 vs req-003 | Account CRUD 可直接對應 RESTful API，無衝突 |
| req-008/NFR-1 vs req-004 | 聯絡人 CRUD 可直接對應 RESTful API，無衝突 |
| req-008/NFR-1 vs req-005 | 使用者管理 CRUD 可直接對應 RESTful API，無衝突 |
| req-008/NFR-1 vs req-007 | 業務人員管理可透過 User API 的角色篩選實現，無衝突 |
| req-008/NFR-2 vs req-001~007 | Docker 部署為純部署層關注，不影響任何功能性需求 |
| req-008/NFR-3 vs req-001~005, req-007 | Repository-per-Aggregate 與各 Domain 的 CRUD 操作一致，無衝突（僅報表有衝突，見 #10） |
| req-008/NFR-4 vs req-001 | Seed Data 包含 Opportunity 範例資料，依賴順序已在衝突 #11 中處理 |
| req-008/NFR-4 vs req-002 | Seed Data 包含 Activity 範例資料，無額外衝突 |
| req-008/NFR-4 vs req-006 | Seed Data 提供報表可用的範例資料，兩者互補無衝突 |

---

## 附錄：全系統衝突總覽（#1~#12）

| # | 類型 | 涉及需求 | 狀態 | 簡述 |
|---|------|----------|------|------|
| 1 | C | req-003, req-004 | open | 預設聯絡人領域歸屬重複 |
| 2 | D | req-001, req-003 | resolved (Q2B) | 銷售機會與 Account 關聯 → 選填 |
| 3 | C | req-001, req-006 | open | Lead/Opportunity 術語混用 |
| 4 | D | req-005, req-001~003 | partially resolved | Owner 概念 → Account/Opp 已定義，Activity 仍缺 |
| 5 | D | req-006, req-001, req-002 | open | 報表跨領域時間欄位假設 |
| 6 | D | req-007, req-005 | open | 使用者停用 vs Owner 轉移規則缺失 |
| 7 | D | req-003, Q2B | open | 選填 accountId 削弱 Account 聚合假設 |
| 8 | D | req-006, Q2B | open | 選填 accountId 導致 Account 時間軸可能不完整 |
| 9 | D | req-007, req-002, req-006 | open | Activity Owner 仍未定義 |
| 10 | D | req-008/NFR-3, req-006 | **new** | Repository-per-Aggregate vs 跨 Aggregate 報表查詢 |
| 11 | D | req-008/NFR-4, req-003~005, req-007 | **new** | Seed Data 載入順序受 Domain 不變式約束 |
| 12 | D | req-008/NFR-1, req-006 | **new** | 報表 API 設計模式與 CRUD API 差異 |
