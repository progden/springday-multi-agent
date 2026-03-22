# 測試案例：req-007 — 業務人員（負責人）管理

**需求摘要**：業務人員（SalesRep）在 CRM 中扮演「負責人（Owner）」角色。每個 Account 必須有一個業務人員作為負責人（ownerId 必填），Opportunity 也應有負責人。需支援負責人指派、轉移，以及查詢某業務人員負責的 Account/Opportunity 清單。

**測試設計日期**：2026-03-22

---

## 驗收標準

1. 建立 Account 時必須指定 ownerId（必填），且 ownerId 須對應一位啟用中且具有 SalesRep 或 Manager 角色的使用者
2. 建立 Opportunity 時應指定 ownerId（建議必填）
3. 可將 Account 的負責人從業務人員 A 轉移至業務人員 B
4. 可查詢某業務人員負責的所有 Account 清單
5. 可查詢某業務人員負責的所有 Opportunity 清單
6. 停用業務人員時，系統應處理其負責的 Account/Opportunity（阻擋或要求重新指派）

---

## Happy Path 測試案例（2 個）

### TC-007-001：建立 Account 時指定業務人員為負責人

**Given**：系統中存在啟用中的業務人員 "陳業務"（userId: U-001，角色: SalesRep）
**When**：使用者建立新 Account "春日科技有限公司"，指定 ownerId 為 U-001
**Then**：
- Account 成功建立
- Account.ownerId 為 U-001
- 查詢 "陳業務" 的負責 Account 清單時，包含 "春日科技有限公司"

### TC-007-002：將 Account 負責人從業務 A 轉移至業務 B

**Given**：
- Account "春日科技有限公司" 的 ownerId 為 "陳業務"（U-001）
- 系統中存在另一位啟用中的業務人員 "林業務"（U-002，角色: SalesRep）
**When**：將 Account "春日科技有限公司" 的 ownerId 從 U-001 改為 U-002
**Then**：
- Account.ownerId 更新為 U-002
- 查詢 "陳業務" 的負責 Account 清單時，不包含 "春日科技有限公司"
- 查詢 "林業務" 的負責 Account 清單時，包含 "春日科技有限公司"

---

## Edge Case 測試案例（3 個）

### TC-007-003：業務人員停用後對其負責 Account 的處理

**Given**：業務人員 "陳業務"（U-001）負責 2 個 Account 和 1 個 Opportunity
**When**：管理員嘗試停用 "陳業務" 的帳號
**Then**：
- 系統應阻擋停用操作，提示 "此業務人員仍有 2 個 Account 及 1 個 Opportunity 需重新指派負責人"
- 或者：系統允許停用，但強制要求先完成負責人重新指派後才能確認停用
- 停用完成後，不應存在任何 Account/Opportunity 的 ownerId 指向已停用的使用者
**Edge Case 說明**：驗證停用流程與 Owner 參照完整性的聯動（跨 req-005 + req-007）

### TC-007-004：查詢業務人員負責的 Account 清單（含 0 筆情境）

**Given**：
- "陳業務"（U-001）負責 3 個 Account
- "林業務"（U-002）目前沒有負責任何 Account
**When**：分別查詢 U-001 和 U-002 負責的 Account 清單
**Then**：
- U-001 的查詢結果回傳 3 筆 Account
- U-002 的查詢結果回傳空清單（0 筆），回應狀態碼 200，回傳空陣列而非錯誤
**Edge Case 說明**：驗證空結果的正確處理，不應回傳 404 或錯誤

### TC-007-005：同一業務人員同時負責多個 Account 和 Opportunity

**Given**：業務人員 "陳業務"（U-001）已被指定為：
- 5 個 Account 的 Owner
- 8 個 Opportunity 的 Owner
**When**：查詢 "陳業務" 的所有負責資源
**Then**：
- Account 清單正確回傳 5 筆
- Opportunity 清單正確回傳 8 筆
- 每筆資料的 ownerId 均為 U-001
- 查詢效能在可接受範圍內（回應時間 < 500ms）
**Edge Case 說明**：驗證一對多關聯的正確性與查詢效能

---

## 負面測試案例（3 個）

### TC-007-E01：建立 Account 時不填 ownerId

**Given**：使用者嘗試建立新 Account
**When**：建立 Account 時未提供 ownerId 欄位
**Then**：
- 系統拒絕建立，回傳 400 Bad Request
- 錯誤訊息明確指出 "ownerId 為必填欄位"

### TC-007-E02：指定不存在的 userId 為 ownerId

**Given**：系統中不存在 userId 為 "U-999" 的使用者
**When**：建立 Account 時指定 ownerId 為 "U-999"
**Then**：
- 系統拒絕建立，回傳 400 Bad Request 或 422 Unprocessable Entity
- 錯誤訊息指出 "指定的負責人不存在"

### TC-007-E03：指定已停用的 User 為 ownerId

**Given**：使用者 "前員工"（U-100）的帳號狀態為 "停用"
**When**：建立 Account 或將現有 Account 的 ownerId 改為 U-100
**Then**：
- 系統拒絕操作，回傳 400 Bad Request 或 422 Unprocessable Entity
- 錯誤訊息指出 "無法指派已停用的使用者為負責人"

---

## 測試層次建議

| 測試案例 | 建議層次 | 理由 |
|---------|---------|------|
| TC-007-001 | 整合測試 | 涉及 Account 建立與 User 實體的跨領域驗證 |
| TC-007-002 | 整合測試 | 業務人員轉移需驗證前後 Owner 清單的正確性 |
| TC-007-003 | 整合測試 | 停用流程跨 req-005 與 req-007，需真實資料庫驗證參照完整性 |
| TC-007-004 | 整合測試 | 查詢邏輯包含空結果處理，需 Repository 層參與 |
| TC-007-005 | 整合測試 | 一對多關聯查詢需真實資料庫驗證 |
| TC-007-E01 | 單元測試 | ownerId 必填為 Domain Model 驗證邏輯 |
| TC-007-E02 | 整合測試 | 需查詢 User Repository 確認使用者是否存在 |
| TC-007-E03 | 單元測試 / 整合測試 | 停用狀態檢查可在 Domain 層驗證，指派流程需整合測試 |

---

## 自動化可行性評估

- **高度可自動化**：TC-007-001、TC-007-002、TC-007-E01、TC-007-E02、TC-007-E03 — 標準 CRUD 與驗證邏輯
- **可自動化**：TC-007-003、TC-007-004、TC-007-005 — 需要特定前置資料設定但流程明確
- **建議自動化框架**：ownerId 必填驗證使用 JUnit 5 單元測試；轉移與停用影響使用 Spring Boot Test + Testcontainers 整合測試
- **與 req-005 聯合測試**：TC-007-003 應與 TC-005-003 整合為跨需求回歸測試套件

---

## Q9 補充案例 — 停用業務員的歷史記錄與指派限制

### TC-007-Q9A：查詢停用業務員的歷史負責 Account 清單

**Given**：
- 業務人員 "陳業務"（U-001）曾負責 Account "春日科技" 和 "夏天公司"
- 陳業務的所有 Account 和 Opportunity 已轉移給其他業務人員
- 陳業務帳號已被停用
**When**：管理員查詢 U-001 的歷史負責 Account 記錄
**Then**：
- 系統回傳歷史記錄，顯示 "春日科技" 和 "夏天公司" 曾由 U-001 負責
- 記錄包含負責的起始時間與轉移時間
- 目前的 Account Owner 清單中不包含 U-001（因已轉移）

**測試層次**：整合測試
**自動化**：可自動化
**說明**：驗證停用不會刪除歷史 Owner 記錄，歷史資料應保留供稽核與報表使用

### TC-007-Q9B：已停用業務員無法被指派為新 Account 的 Owner

**Given**：
- 業務人員 "陳業務"（U-001）帳號已被停用
- 系統中存在待建立的 Account "新客戶公司"
**When**：使用者嘗試建立 Account "新客戶公司"，ownerId 指定為 U-001
**Then**：
- 系統拒絕建立，回傳 400 Bad Request 或 422 Unprocessable Entity
- 錯誤訊息為「無法指派已停用的使用者為負責人」

**測試層次**：整合測試
**自動化**：高度可自動化
**說明**：此案例與 TC-007-E03 互補，TC-007-E03 驗證「指定已停用 User」的通用場景，本案例聚焦在「經由 Q9 流程停用後」的行為一致性
