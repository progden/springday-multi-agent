# DDD 模型變更日誌

<!-- 每次 ddd-modeler agent 更新模型時，在此追加一個版本記錄 -->
<!-- 格式：## v{N} — {ISO8601} — 因應 req-{NNN} -->

## v1 — 2026-03-22T00:00:00Z — 因應 req-001, req-002, req-003, req-004, req-005, req-006

### 初始 DDD 模型建立

**3 個 Bounded Contexts：**

1. **Sales Context**（核心領域）— 3 個 Aggregates
   - **Account** Aggregate（Root）：包含 Contact Entity，管理預設聯絡人。Address 為 Value Object。
   - **Opportunity** Aggregate（Root）：銷售機會生命週期狀態機（Prospect → ClosedWon/ClosedLost）。OpportunityStage 為 Value Object。
   - **Activity** Aggregate（Root）：客戶接洽活動記錄，透過 ID 參考 Account/Contact/Opportunity。ActivityType 為 Value Object。

2. **Identity Context**（支撐領域）— 1 個 Aggregate
   - **User** Aggregate（Root）：使用者帳號、角色（Admin/SalesRep/Manager）與啟用狀態。UserRole 為 Value Object。

3. **Reporting Context**（讀模型）— 2 個 Read Model Aggregates
   - **ActivityReport**：跨 Account 活動歷史報表
   - **AccountTimeline**：單一 Account 的 Opportunity + Activity 時間軸

**關鍵設計決策：**
- Contact 設計為 Account Aggregate 內的 Entity（非獨立 Aggregate），因為聯絡人必須歸屬 Account，且 Default Contact 規則由 Account 強制執行
- Opportunity 為獨立 Aggregate，因為有自己的生命週期狀態機
- Activity 為獨立 Aggregate，因為需支援跨 Account 查詢（Activity Report）
- Reporting Context 為純讀模型，訂閱 Sales Context 的 Domain Events 建立投影

**Domain Events：** 共 14 個（Sales: 10, Identity: 4）
**總 Aggregates：** 6 個（Sales: 3, Identity: 1, Reporting: 2）

## v2 — 2026-03-22T00:01:00Z — 因應 req-007, Q2(B), Q4(A)

### 變更摘要

**Q2(B)：Opportunity.accountId 改為選填**
- `Opportunity.accountId` 的 `isRequired` 從 `true` 改為 `false`
- 允許銷售機會在初期尚未關聯 Account 時即可建立
- 更新 Opportunity invariants：移除 accountId 必填約束

**Q4(A)：Account.ownerId 和 Opportunity.ownerId 改為必填**
- `Account.ownerId` 的 `isRequired` 從 `false` 改為 `true`
- `Opportunity.ownerId` 的 `isRequired` 從 `false` 改為 `true`
- 新增 invariant：負責人須為 SalesRep 或 Manager 角色的 User

**req-007：業務人員（負責人）管理**
- Sales Context 的 Ubiquitous Language 新增 Owner 和 SalesRep 定義
- Identity Context 的 Ubiquitous Language 新增 SalesRep 和 Owner 概念說明
- User Aggregate description 補充負責人角色說明
- 不需新增 Aggregate（業務人員由 Identity Context 的 User 表達）

**新增 Domain Events：**
- `AccountOwnerChanged`：Account 負責人變更時觸發（payload: accountId, previousOwnerId, newOwnerId, changedAt）
- `OpportunityOwnerChanged`：Opportunity 負責人變更時觸發（payload: opportunityId, previousOwnerId, newOwnerId, changedAt）

**Domain Events：** 共 16 個（Sales: 12, Identity: 4），新增 2 個 OwnerChanged 事件
**Aggregate 數量不變：** 6 個（結構未改變，僅屬性、語意與事件調整）

## v3 — 2026-03-22T00:02:00Z — 因應 req-008

### 變更摘要：新增 Repository Interface 語意與架構備註

**Repository Interface 語意（NFR-3）**
- Account Aggregate description 加入「透過 IAccountRepository 持久化」
- Opportunity Aggregate description 加入「透過 IOpportunityRepository 持久化」
- Activity Aggregate description 加入「透過 IActivityRepository 持久化」
- User Aggregate description 加入「透過 IUserRepository 持久化」
- ActivityReport Aggregate description 加入「透過 IActivityReportRepository 查詢（唯讀）」
- AccountTimeline Aggregate description 加入「透過 IAccountTimelineRepository 查詢（唯讀）」

**Ubiquitous Language 擴充**
- Sales Context 新增 Repository、Seed Data 術語定義
- Identity Context 新增 Repository 術語定義
- Identity Context 新增 Seed Data 定義：「系統啟動時依設定載入的初始範例資料，由 SEED_DATA_ENABLED 環境變數控制」

**_meta 架構備註（architecture_notes）** — 陣列格式
- Repository Pattern 為強制架構要求：每個 Aggregate Root 對應一個 Repository Interface
- 提供兩種 Repository 實作：InMemoryXxxRepository（開發/測試）和 PostgresXxxRepository（生產）
- 透過設定（環境變數）切換實作，不需修改 Domain Model
- Seed Data 依賴順序：User → Account（需 ownerId）→ Contact → Opportunity → Activity

**Aggregate 數量不變：** 6 個
**Domain Events 數量不變：** 16 個
**無結構性變更，僅語意與架構備註補充**

## v4 — 2026-03-22T00:03:00Z — 因應 Q7, Q8, Q9 決策

### 變更摘要：套用 Q7/Q8/Q9 業務決策

**Q7：Opportunity.ownerId 預設規則**
- Opportunity entity 新增屬性 `createdBy`（UUID, isRequired: true）
- 新增 invariant：「Opportunity 建立時，若建立者（createdBy）具有 SalesRep 角色，則 ownerId 預設為 createdBy；若建立者不具有 SalesRep 角色（如 Admin），則 ownerId 為必填且必須明確指定一位 SalesRep」

**Q8：Activity 不需要獨立 ownerId**
- 確認 Activity 無 ownerId 欄位（維持不變）
- Activity invariant 補充：performedBy 兼具此 Activity 的 Owner 語意
- Sales Context Ubiquitous Language 新增：「performedBy: Activity 的執行者，即對此接觸負責的業務人員，兼具 Owner 語意」

**Q9：User 停用前強制 Owner 轉移**
- User invariants 新增：「User 停用前，系統必須確認該 User 名下無任何 active Account 或 Opportunity；若有，必須先完成 Owner 轉移，否則阻擋停用」
- Identity Context 新增 Domain Event：`UserDeactivationBlocked`（試圖停用仍有 Owner 關係的 User 時觸發）
- Identity Context 新增 Domain Event：`OwnerTransferCompleted`（Account 或 Opportunity 完成 Owner 轉移後觸發）

**Aggregate 數量不變：** 6 個
**Domain Events：** 共 18 個（Sales: 12, Identity: 6），新增 2 個事件

## v5 — 2026-03-22T00:04:00Z — 因應 Q10, Q12 決策

### 變更摘要：補充 Query Service 語意（CQRS 讀端架構）

**Reporting Context Ubiquitous Language 擴充**
- 新增「Query Service」術語：跨領域資料聚合的查詢服務，不走 Aggregate Repository，直接讀取 Read Model 投影
- 新增「Read Model」術語：由 Sales Context Domain Events 觸發更新的事件驅動投影，支撐 Query Service 查詢

**ActivityReport Aggregate description 補充**
- 新增語意：由專屬 Query Service（ActivityQueryService）支撐，不走 IActivityReportRepository 的 CRUD 模式

**AccountTimeline Aggregate description 補充**
- 新增語意：由專屬 Query Service（AccountTimelineQueryService）支撐，API endpoint 為 GET /accounts/{id}/timeline

**_meta.architecture_notes 新增**
- CQRS 隱含架構：Command 端（寫）走 Domain Model + Repository；Query 端（讀）走 Query Service + Read Model，兩端職責分離
- 報表 API endpoint：GET /reports/activities（活動報表，支援篩選）、GET /accounts/{accountId}/timeline（Account 時間軸）

**Aggregate 數量不變：** 6 個
**Domain Events 數量不變：** 18 個
**無結構性變更，僅語意、架構備註與 CQRS 讀端職責補充**

## v6 — 2026-03-22T00:05:00Z — 移除架構實作語意

### 變更摘要：還原為純 Domain Model

DDD 模型應只反映 Domain 概念與業務規則，架構決策（如 CQRS 分層、Query Service 命名、API endpoint 路由）屬於實作階段，不應出現在領域模型中。

**Reporting Context Ubiquitous Language 清理**
- 移除「Query Service」術語定義（架構實作概念）
- 移除「Read Model」術語定義（架構實作概念）
- 保留「Activity Report」和「Account Timeline」的業務定義

**ActivityReport description 清理**
- 移除末尾關於 ActivityQueryService 的補充句子
- 保留業務說明：活動報表讀模型的資料來源與唯讀特性

**AccountTimeline description 清理**
- 移除末尾關於 AccountTimelineQueryService 和 API endpoint 的補充句子
- 保留業務說明：時間軸讀模型的資料來源與唯讀特性

**_meta.architecture_notes 清理**
- 移除「CQRS 隱含架構」備註（架構決策，非需求）
- 移除「報表 API endpoint」備註（實作細節，非需求）
- 保留 v3 原有的 Repository Pattern、雙實作、環境變數切換、Seed Data 依賴順序等備註（來自 NFR req-008，屬於需求）

**Aggregate 數量不變：** 6 個
**Domain Events 數量不變：** 18 個
**無結構性變更，僅移除 v5 誤加的架構實作語意**

## v7 — 2026-03-22T00:06:00Z — 還原 Query Service 為正式業務需求概念

### 變更摘要：Query Service 還原為正式需求語意

v6 將 Query Service 與 Read Model 視為純架構實作概念而移除，但 Query Service 實為 req-006（報表管理）驅動的業務需求概念，負責跨領域資料聚合以提供報表視圖，應保留在領域模型中。本版還原並重新定義，不加入架構實作細節（無 CQRS、無 API endpoint 路徑）。

**Reporting Context Ubiquitous Language 新增**
- Query Service: 跨領域資料聚合的查詢服務，由報表管理需求（req-006）驅動，負責整合多個 Aggregate 的資料以提供報表視圖
- Read Model: Reporting Context 維護的資料投影，整合 Sales Context 的事件，供 Query Service 查詢使用

**ActivityReport description 補充**
- 末尾新增：「由 Query Service 負責跨 Aggregate 資料聚合，以支援跨所有 Account 的歷史查詢」

**AccountTimeline description 補充**
- 末尾新增：「由 Query Service 整合 Opportunity 與 Activity 的事件，以 occurredAt 統一排序呈現」

**Aggregate 數量不變：** 6 個
**Domain Events 數量不變：** 18 個
**無結構性變更，僅還原 Query Service 與 Read Model 為正式業務需求概念**
