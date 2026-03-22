# CRM 系統測試策略

<!-- 由 test-strategist agent 維護，每次新增需求時視情況更新相關段落 -->

**版本**：1.0
**建立日期**：2026-03-22
**適用範圍**：req-001 ~ req-008（8 個 Epic）

---

## 整體原則

1. **測試金字塔**：單元測試為基礎，整合測試驗證跨層互動，E2E 測試覆蓋核心業務流程
2. **真實資料庫**：整合測試使用 Testcontainers 而非 Mock，避免 Mock 與實際行為不一致
3. **業務導向**：測試案例以業務情境（Given/When/Then）撰寫，確保可讀性與可追溯性
4. **持續整合**：所有自動化測試納入 CI pipeline，單元測試每次 commit 執行，整合測試每次 PR 執行
5. **風險驅動**：高風險區域（跨領域聚合、狀態機、參照完整性）優先覆蓋

---

## 測試金字塔配比

- Unit Tests：55%（Domain Model、驗證邏輯、狀態機規則）
- Integration Tests：25%（Service 層、Repository 層、跨 Aggregate 互動、權限）
- Contract Tests：10%（跨 InMemory/PostgreSQL Repository 實作一致性驗證）
- E2E Tests：10%（核心使用者流程，從 UI 到資料庫）
- Manual Tests：僅限探索性測試與 UX 驗收

---

## 測試層次詳述

### 單元測試
- **範圍**：Domain Model、Value Object、驗證邏輯、狀態機規則
- **工具**：JUnit 5 + Mockito
- **責任**：開發人員
- **執行頻率**：每次 commit

### 整合測試
- **範圍**：Service 層、Repository 層、跨 Aggregate 互動、權限中介層
- **工具**：Spring Boot Test + Testcontainers
- **責任**：開發人員
- **執行頻率**：每次 PR

### E2E 測試
- **範圍**：核心使用者流程
- **工具**：Playwright 或 Cypress
- **責任**：QA + 開發人員
- **執行頻率**：Nightly build / Release 前

### Contract Tests（Repository 一致性）
- **範圍**：所有 Aggregate Root 的 Repository Interface 實作（InMemory vs PostgreSQL）
- **工具**：JUnit 5 + Testcontainers（PostgreSQL）
- **方式**：以抽象測試類別定義通用 CRUD 與查詢行為測試，InMemory 與 PostgreSQL 子類各繼承執行
- **責任**：開發人員
- **執行頻率**：每次 PR
- **關鍵原則**：測試邏輯寫一次（Abstract Contract Test），兩種實作各跑一次，確保行為完全一致

### 效能測試
- **範圍**：報表查詢、大資料量場景
- **工具**：JMeter 或 k6
- **執行頻率**：Release 前

---

## 高風險區域

| 風險區域 | 相關需求 | 風險說明 | 緩解策略 |
|---------|---------|---------|---------|
| 銷售機會狀態機 | req-001 | 狀態流轉規則不明確，可能允許非法轉換 | 單元測試窮舉所有狀態轉換組合 |
| 跨領域資料聚合 | req-006 | Account 時間軸整合 Opportunity + Activity，聚合邏輯複雜 | 整合測試使用真實資料庫驗證 |
| 參照完整性鏈 | req-001~004 | Account→Contact→Activity→Opportunity 的關聯刪除 | 每個刪除場景設計整合測試 |
| 使用者停用影響 | req-005 | 停用使用者對 Owner 關聯的業務影響 | 停用前重新指派的業務規則測試 |
| 業務人員停用對 Owner 關聯完整性 | req-005 + req-007 | 停用業務人員時，其負責的 Account/Opportunity 的 ownerId 參照完整性可能被破壞 | 系統強制停用前轉移（Q9-A）；補充 TC-005-Q9B 跨需求回歸測試 |
| 預設聯絡人切換 | req-003/004 | 同一 Account 只能有一位預設聯絡人的一致性 | 並發測試驗證唯一性 |
| Repository 實作不一致 | req-008 | InMemory 與 PostgreSQL 行為差異導致測試通過但生產失敗 | Contract Test 同一套案例跑兩種實作 |
| Seed Data 冪等性 | req-008 | 重複啟動導致資料重複載入 | 整合測試驗證重啟後資料數量不變 |

---

## 需人工驗收的場景類型

1. **UX 可用性**：報表的時間軸呈現方式、篩選操作的直覺性
2. **視覺呈現**：Account 時間軸的事件排列、顏色區分
3. **跨瀏覽器相容性**：報表在不同瀏覽器的呈現
4. **參照完整性的業務規則確認**：刪除 Account/Contact 時的提示訊息是否符合業務期望（TC-001-005、TC-004-005）

---

## 測試資料策略

| 測試層次 | 資料策略 | 說明 |
|---------|---------|------|
| 單元測試 | Builder Pattern / Test Fixture | 記憶體中建立，無外部依賴 |
| 整合測試 | Testcontainers + Seed Data | 每次測試前 seed 必要資料，測試後自動清理 |
| E2E 測試 | API 預建 + 清理 | 透過 API 建立前置資料，測試完成後清理 |
| 效能測試 | 資料產生器 | 1000+ Account、10000+ Activity 的仿真資料 |

---

## 測試環境

| 環境 | 用途 | 資料來源 |
|------|------|---------|
| Dev | 單元測試 + 整合測試 | Testcontainers / In-memory |
| QA | E2E 測試 + 探索性測試 | 仿真資料集 |
| Staging | 效能測試 + Release 驗證 | 接近生產規模資料 |

---

## 進入與退出標準

### 進入標準
- 需求文件已完成審查
- 測試環境可用
- 測試資料已準備

### 退出標準
- 所有 Happy Path 案例通過
- Critical / Major 缺陷全部修復
- Edge Case + 負面案例通過率 >= 95%
- 行覆蓋率 >= 80%

---

## 缺陷管理

- 嚴重度：Critical / Major / Minor / Trivial
- Critical 缺陷 24 小時內修復
- 所有缺陷關聯至對應需求
- 修復後加入回歸測試

---

## 需求覆蓋統計

- 已涵蓋需求數：8
- 總測試案例數：69

| 需求 | 測試檔案 | Happy Path | Edge Case | 負面測試 | Contract Test | Q7/Q9 補充 | 合計 |
|------|---------|-----------|-----------|---------|--------------|-----------|------|
| req-001 | tc-req-001.md | 2 | 3 | 2 | — | 3 | 10 |
| req-002 | tc-req-002.md | 2 | 3 | 2 | — | — | 7 |
| req-003 | tc-req-003.md | 2 | 3 | 2 | — | — | 7 |
| req-004 | tc-req-004.md | 2 | 3 | 2 | — | — | 7 |
| req-005 | tc-req-005.md | 2 | 3 | 3 | — | 3 | 11 |
| req-006 | tc-req-006.md | 2 | 3 | 3 | — | — | 8 |
| req-007 | tc-req-007.md | 2 | 3 | 3 | — | 2 | 10 |
| req-008 | tc-req-008.md | 2 | 3 | 2 | 2 | — | 9 |
| **合計** | | **16** | **24** | **19** | **2** | **8** | **69** |
