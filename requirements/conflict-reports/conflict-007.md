# 衝突分析報告：req-007 + Q2B/Q4A 決策影響

**分析時間**：2026-03-22
**分析範圍**：req-007（業務人員管理）vs req-001~006，含 Q2(B)、Q4(A) 決策影響
**依據決策**：
- Q2(B)：Opportunity.accountId 為選填（Opportunity 可不關聯 Account）
- Q4(A)：Account.ownerId 為必填，Owner = 業務人員（SalesRep）

---

## 舊衝突更新（已 Resolved）

### 衝突 #2：銷售機會與 Account 的關聯強度不一致 → **已 Resolved（部分）**

- **原衝突**：req-001 說銷售機會「可能」關聯 Account，req-003 說 Account 是核心聚合點、銷售機會「歸屬」Account，兩者矛盾。
- **Q2(B) 決策**：Opportunity.accountId 為選填，確立銷售機會可獨立存在。
- **遺留問題**：req-003 原文「活動、銷售機會、聯絡人都以 Account 為歸屬」此描述不再完全準確，需修正為「銷售機會可選擇性地歸屬 Account」。見下方新衝突 #N1。

### 衝突 #4：Owner 概念未在各需求中統一定義 → **已 Resolved（大部分）**

- **原衝突**：Owner 在 req-001/002/003/005 中定義不明，不知是否存在、是否必填、語意為何。
- **Q4(A) + req-007 決策**：
  - Account.ownerId = 必填，Owner = SalesRep（業務人員）
  - Opportunity.ownerId = req-007 建議必填，但尚未正式確認（見下方待決策事項）
  - Owner 語意統一為「負責的業務人員」
- **遺留問題**：Activity（接洽活動）的 Owner 仍未定義。req-006 活動報表提到「依業務員篩選」，暗示 Activity 有 Owner，但 req-002 和 req-007 均未明確定義此欄位。

### 衝突 #1、#3、#5 → **未 Resolved**

- **衝突 #1**（預設聯絡人歸屬）：不受 Q2B/Q4A/req-007 影響，仍待決策。
- **衝突 #3**（Lead vs Opportunity 術語）：不受影響，仍待決策。
- **衝突 #5**（報表跨領域時間欄位）：不受影響，仍待決策。

---

## 新衝突清單

### 新衝突 #N1：Q2(B) 與 req-003「核心聚合點」描述矛盾

- **類型**：D（隱性假設衝突）
- **涉及**：Q2(B) 決策、req-003（Account 管理）
- **衝突描述**：
  - Q2(B) 確認 Opportunity 可不關聯 Account（accountId 選填）。
  - req-003 原文：「Account 是 CRM 的核心聚合點：活動、銷售機會、聯絡人都以 Account 為歸屬」。
  - 銷售機會不再「必定」以 Account 為歸屬，此描述需修正。
- **影響範圍**：
  - req-006 Account 時間軸報表：若 Opportunity 未關聯 Account，則不會出現在該 Account 的時間軸中，這是預期行為還是資料遺漏？
  - 未關聯 Account 的 Opportunity 需要另一種查詢入口（例如依 Owner 查詢）。
- **建議處理**：req-003 修正措辭為「Account 是活動和聯絡人的必要歸屬點，銷售機會可選擇性歸屬」。此為文件修正，不需額外決策。

### 新衝突 #N2：req-007 與 req-005 的 User 實體邊界

- **類型**：E（邊界模糊）
- **涉及**：req-007（業務人員管理）、req-005（使用者管理）
- **衝突描述**：
  - req-005 管理 User 帳號的啟用/停用生命週期。
  - req-007 管理 User 作為 SalesRep 的 Owner 指派與轉移。
  - 兩者共用同一個 User 實體，邊界描述清晰，但有一個跨需求情境未處理：
    - **當業務人員被停用（req-005）時，其名下的 Account 和 Opportunity 如何處理？**
    - 是否需要強制轉移 Owner？是否允許停用仍有 Account 的業務人員？
- **建議處理**：
  - 定義業務規則：停用前是否必須先轉移所有 Owner 關係？或停用後系統自動標記為「需重新指派」？

---

## 需使用者決策的事項

### Q7：Opportunity.ownerId 是否為必填？

- **背景**：req-007 建議 Opportunity.ownerId 為必填，但尚未正式確認。
- **選項**：
  - **(A) 必填**：每個 Opportunity 必須有負責的業務人員。語意清晰，有利於報表和績效統計。
  - **(B) 選填**：允許尚未指派負責人的 Opportunity 存在。提供建立時的彈性。
- **影響**：若為必填，建立 Opportunity 時必須指定 ownerId；若為選填，需考慮報表中無 Owner 的 Opportunity 如何呈現。

### Q8：Activity 是否需要 Owner（負責業務員）欄位？

- **背景**：req-002 定義 Activity 有「參與人」，但未定義 Owner。req-006 活動報表提到「依業務員篩選」，暗示需要此欄位。req-007 未提及 Activity 的 Owner。
- **選項**：
  - **(A) Activity 有 ownerId（必填）**：明確記錄哪位業務員負責此活動，報表篩選直接可用。
  - **(B) Activity 不需 ownerId**：Activity 的關聯業務員透過其關聯的 Account/Opportunity 的 Owner 間接推導。
- **影響**：選 (A) 則 req-002 需新增 ownerId 欄位；選 (B) 則報表篩選邏輯較複雜，需透過 join 推導。

### Q9：業務人員停用時的 Owner 轉移規則？

- **背景**：req-005 允許停用使用者，req-007 要求 Account.ownerId 必填。若停用的 User 仍為某些 Account 的 Owner，產生資料一致性問題。
- **選項**：
  - **(A) 停用前必須先轉移**：系統不允許停用仍持有 Account/Opportunity 的業務人員，需先完成轉移。
  - **(B) 停用後標記待轉移**：允許停用，但標記其名下的 Account/Opportunity 為「待重新指派」狀態。
- **影響**：選 (A) 較嚴格但保證資料一致性；選 (B) 較彈性但需額外的待辦管理機制。

---

## 確認無衝突的需求組合

| 需求對 | 說明 |
|--------|------|
| req-007 vs req-002 | req-007 不直接管理 Activity，Activity 的 Owner 問題已在 Q8 中處理 |
| req-007 vs req-004 | 業務人員（內部 User）與聯絡人（外部 Contact）為不同實體，無衝突 |
| req-007 vs req-006 | req-007 提供 Owner 資料來源，req-006 報表可依 Owner 篩選，兩者互補無衝突 |
