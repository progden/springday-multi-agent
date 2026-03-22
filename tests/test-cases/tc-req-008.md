# TC-REQ-008：非功能性需求 測試案例

**需求 ID**：req-008
**建立日期**：2026-03-22
**建立者**：test-strategist agent
**測試案例數**：9（Happy Path: 2, Edge Case: 3, 負面測試: 2, Contract Test: 2）

---

## Happy Path

### TC-008-001：Seed Data 載入驗證（SEED_DATA_ENABLED=true）

| 項目 | 內容 |
|------|------|
| **ID** | TC-008-001 |
| **類型** | Happy Path |
| **優先順序** | High |
| **可自動化** | Yes |
| **測試層次** | Integration Test |

**前置條件**：
- 環境變數 `SEED_DATA_ENABLED=true`
- 系統尚未啟動

**Given** 系統設定 `SEED_DATA_ENABLED=true`
**When** 系統啟動完成
**Then**
1. 資料庫包含至少一個 Admin 角色使用者
2. 資料庫包含至少一個 SalesRep 角色使用者
3. 資料庫包含至少一筆 Account 資料
4. 至少一個 Account 的 `ownerId` 指向已存在的 SalesRep 使用者
5. Seed Data 涵蓋主要 Domain：Users、Accounts、Contacts、Opportunities、Activities

**驗證方式**：透過 API 查詢各 Domain 的列表端點，確認資料存在且關聯正確

---

### TC-008-002：Repository 切換 — InMemory 與 PostgreSQL CRUD 行為一致（Contract Test）

| 項目 | 內容 |
|------|------|
| **ID** | TC-008-002 |
| **類型** | Happy Path / Contract Test |
| **優先順序** | High |
| **可自動化** | Yes |
| **測試層次** | Integration Test (Contract Test) |

**前置條件**：
- 準備一套通用的 Repository Contract 測試案例
- InMemory 與 PostgreSQL 兩種實作皆可用

**Given** 同一套 CRUD 測試案例（建立、讀取、更新、刪除）
**When** 分別使用 InMemory Repository 實作和 PostgreSQL Repository 實作執行
**Then**
1. 兩種實作對相同操作回傳相同結果
2. 建立實體後可透過 ID 查詢到該實體
3. 更新欄位後再查詢反映最新值
4. 刪除後再查詢回傳空結果（或 404）
5. 查詢不存在的 ID 行為一致（回傳 null / Optional.empty / 404）

**Contract Test 實作建議**：
```
建議以抽象測試類別（Abstract Contract Test）方式實作：
1. 定義 AbstractRepositoryContractTest<T extends Repository>
2. 內含所有 CRUD 測試方法
3. InMemoryRepositoryTest extends AbstractRepositoryContractTest
4. PostgresRepositoryTest extends AbstractRepositoryContractTest（搭配 Testcontainers）
5. 每個 Aggregate Root 的 Repository 各建一組 Contract Test
```

---

## Edge Case

### TC-008-003：Seed Data 停用（SEED_DATA_ENABLED=false）

| 項目 | 內容 |
|------|------|
| **ID** | TC-008-003 |
| **類型** | Edge Case |
| **優先順序** | High |
| **可自動化** | Yes |
| **測試層次** | Integration Test |

**前置條件**：
- 環境變數 `SEED_DATA_ENABLED=false`
- 系統尚未啟動

**Given** 系統設定 `SEED_DATA_ENABLED=false`
**When** 系統啟動完成
**Then**
1. 資料庫不包含任何 User 資料
2. 資料庫不包含任何 Account 資料
3. 資料庫不包含任何 Contact、Opportunity、Activity 資料
4. 各 Domain 列表 API 回傳空陣列

---

### TC-008-004：Seed Data 冪等性（重複啟動）

| 項目 | 內容 |
|------|------|
| **ID** | TC-008-004 |
| **類型** | Edge Case |
| **優先順序** | High |
| **可自動化** | Yes |
| **測試層次** | Integration Test |

**前置條件**：
- 環境變數 `SEED_DATA_ENABLED=true`
- 系統已啟動並載入過 Seed Data

**Given** 系統已啟動且 Seed Data 已載入
**When** 系統重新啟動（模擬重啟或重新執行 Seed Data 載入邏輯）
**Then**
1. 資料庫中不出現重複的 Seed Data 記錄
2. User 數量與首次載入一致
3. Account、Contact 等 Entity 的數量不變
4. 已存在的資料 ID 不變（未被重新建立）

**驗證方式**：記錄第一次啟動後各 Entity 數量，重啟後再次查詢並比對

---

### TC-008-005：Docker 容器健康檢查

| 項目 | 內容 |
|------|------|
| **ID** | TC-008-005 |
| **類型** | Edge Case |
| **優先順序** | Medium |
| **可自動化** | Yes |
| **測試層次** | E2E Test |

**前置條件**：
- Docker 與 docker-compose 環境已安裝
- 專案包含 Dockerfile 與 docker-compose.yml

**Given** 使用 `docker-compose up` 啟動系統
**When** 容器狀態為 running
**Then**
1. 健康檢查端點（`/health` 或 `/actuator/health`）回應 HTTP 200
2. 回應 body 包含 `"status": "UP"` 或等效健康標記
3. 容器在健康檢查通過後 Docker 狀態顯示為 healthy

**驗證方式**：`curl http://localhost:<port>/actuator/health` 檢查回應

---

## 負面測試

### TC-008-006：API 缺少必要欄位 — 回傳 400 Bad Request

| 項目 | 內容 |
|------|------|
| **ID** | TC-008-006 |
| **類型** | 負面測試 |
| **優先順序** | High |
| **可自動化** | Yes |
| **測試層次** | Integration Test |

**前置條件**：
- 系統已啟動
- API 可用

**Given** 呼叫建立 Account 的 API（`POST /api/accounts`）
**When** 請求 body 缺少必要欄位 `ownerId`（僅提供 `name`）
**Then**
1. API 回傳 HTTP 400 Bad Request
2. 回應 body 包含錯誤訊息，明確指出缺少 `ownerId` 欄位
3. 資料庫中未新增任何 Account 記錄

**額外場景**：
- `POST /api/contacts` 缺少 `accountId` → 400
- `POST /api/opportunities` 缺少 `accountId` 或 `ownerId` → 400
- 所有建立 API 傳入空 body `{}` → 400

---

### TC-008-007：PostgreSQL 連線失敗 — 系統啟動失敗並回報錯誤

| 項目 | 內容 |
|------|------|
| **ID** | TC-008-007 |
| **類型** | 負面測試 |
| **優先順序** | High |
| **可自動化** | Yes |
| **測試層次** | Integration Test |

**前置條件**：
- 設定使用 PostgreSQL Repository 實作
- PostgreSQL 資料庫不可用（未啟動或連線資訊錯誤）

**Given** 系統設定為使用 PostgreSQL Repository
**And** PostgreSQL 資料庫連線資訊指向不存在的主機或錯誤的 port
**When** 嘗試啟動系統
**Then**
1. 系統啟動失敗（不會以降級模式執行）
2. 日誌輸出明確的錯誤訊息，包含連線失敗原因（如 "Connection refused" 或 "Host not found"）
3. 應用程式的退出碼為非零（exit code != 0）

---

## Contract Test（跨 Repository 實作一致性）

### TC-008-008：Repository Contract — 查詢與篩選行為一致性

| 項目 | 內容 |
|------|------|
| **ID** | TC-008-008 |
| **類型** | Contract Test |
| **優先順序** | High |
| **可自動化** | Yes |
| **測試層次** | Integration Test (Contract Test) |

**前置條件**：
- 抽象 Contract Test 架構已建立

**Given** 已透過 Repository 建立多筆 Account 資料（含不同 ownerId）
**When** 使用 `findByOwnerId(ownerId)` 篩選查詢
**Then**
1. InMemory 與 PostgreSQL 實作回傳相同數量的結果
2. 回傳結果的欄位值完全一致
3. 不屬於該 ownerId 的 Account 不在結果中

---

### TC-008-009：Repository Contract — 並發寫入行為一致性

| 項目 | 內容 |
|------|------|
| **ID** | TC-008-009 |
| **類型** | Contract Test |
| **優先順序** | Medium |
| **可自動化** | Yes |
| **測試層次** | Integration Test (Contract Test) |

**前置條件**：
- 抽象 Contract Test 架構已建立

**Given** 兩個執行緒同時對同一 Repository 執行寫入操作
**When** 同時建立具有相同唯一識別欄位的實體
**Then**
1. 兩種實作皆只成功建立一筆記錄（或一方拋出例外）
2. 最終資料狀態一致：不產生重複資料
3. 例外處理行為一致（同樣的 Exception 類型或錯誤碼）

---

## Contract Test 實作架構建議

```
測試架構：

tests/
├── contract/
│   ├── AbstractAccountRepositoryContractTest.java
│   ├── AbstractContactRepositoryContractTest.java
│   ├── AbstractOpportunityRepositoryContractTest.java
│   ├── AbstractActivityRepositoryContractTest.java
│   └── AbstractUserRepositoryContractTest.java
├── inmemory/
│   ├── InMemoryAccountRepositoryTest.java     ← extends Abstract...
│   ├── InMemoryContactRepositoryTest.java
│   └── ...
├── postgres/
│   ├── PostgresAccountRepositoryTest.java     ← extends Abstract...（使用 Testcontainers）
│   ├── PostgresContactRepositoryTest.java
│   └── ...
```

**關鍵原則**：
1. 所有業務行為測試寫在 Abstract Contract Test 中，僅寫一次
2. 各實作子類只負責提供具體 Repository 實例（透過 `@BeforeEach` 或工廠方法）
3. PostgreSQL 測試使用 Testcontainers 自動啟動資料庫容器
4. CI 中同時執行 InMemory 與 PostgreSQL 兩套測試，確保行為一致

---

## 測試案例總覽

| ID | 類型 | 說明 | 可自動化 | 測試層次 |
|----|------|------|---------|---------|
| TC-008-001 | Happy Path | Seed Data 載入驗證 | Yes | Integration |
| TC-008-002 | Happy Path / Contract | Repository CRUD 行為一致性 | Yes | Contract Test |
| TC-008-003 | Edge Case | Seed Data 停用 | Yes | Integration |
| TC-008-004 | Edge Case | Seed Data 冪等性 | Yes | Integration |
| TC-008-005 | Edge Case | Docker 健康檢查 | Yes | E2E |
| TC-008-006 | 負面測試 | API 缺少必要欄位 | Yes | Integration |
| TC-008-007 | 負面測試 | PostgreSQL 連線失敗 | Yes | Integration |
| TC-008-008 | Contract Test | 查詢與篩選一致性 | Yes | Contract Test |
| TC-008-009 | Contract Test | 並發寫入一致性 | Yes | Contract Test |
