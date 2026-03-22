# 需求收集 Agent Team — 操作手冊

## 專案目的

這個 Claude Code Session 專責收集、整理、分析使用者提供的需求。
**尚未進入開發階段**。所有輸出以 Markdown / JSON 持久化到本目錄。

---

## 目錄結構

```
multi-agent/
├── CLAUDE.md                              ← 本檔案（Team Lead 操作手冊）
├── requirements/
│   ├── index.json                         ← 需求索引（所有 Agent 的查詢入口）
│   ├── raw/req-{NNN}.md                   ← 每條需求一個檔案（零填充三位數）
│   └── conflict-reports/conflict-{NNN}.md ← Agent 1 的衝突分析報告
├── domain/
│   ├── ddd-model.json                     ← DDD 核心模型（Agent 2 持續更新）
│   └── changelog.md                       ← DDD 模型變更歷史
└── tests/
    ├── test-strategy.md                   ← 整體測試策略（Agent 3 維護）
    ├── test-cases/tc-req-{NNN}.md         ← 每條需求的測試案例
    └── coverage-map.json                  ← 需求 ↔ 測試案例 mapping
```

---

## 如何提供新需求（使用者操作）

直接在對話中輸入需求說明即可。建議格式（非強制）：

```
標題：[需求標題]
說明：[詳細描述]
優先順序：高 / 中 / 低（選填）
```

Claude Code 會自動執行以下 Team Lead 工作流程。

---

## Team Lead 工作流程

**每次收到新需求時，依序執行以下步驟。**

### Step 1：記錄需求

1. 讀取 `requirements/index.json`，從 `lastId` 取得下一個 ID（lastId + 1，零填充三位數）
2. 建立 `requirements/raw/req-{NNN}.md`，格式如下：

```markdown
# Req-{NNN}：{標題}

**ID**: req-{NNN}
**時間戳記**: {ISO8601}
**狀態**: active
**優先順序**: {高/中/低，若使用者未指定則填「未指定」}

## 原始輸入

{使用者原文，完整保留}

## Team Lead 整理

{將原始輸入整理為結構化描述，補充隱含的業務語意}
```

3. 更新 `requirements/index.json`：
   - `lastId` + 1
   - `totalCount` + 1
   - 在 `requirements` 陣列追加：
     ```json
     {
       "id": "req-{NNN}",
       "title": "{需求標題}",
       "timestamp": "{ISO8601}",
       "status": "active",
       "priority": "高/中/低/未指定"
     }
     ```

### Step 2：建立 Agent Team（Session 首次時）

若尚未建立 team，使用 TeamCreate：
```
team_name: "req-collection"
description: "需求收集分析團隊：衝突檢查、DDD建模、測試策略"
```

若已存在，跳過此步驟。

### Step 2.5：確認閘（Confirmation Gate）

**記錄完需求後，派發 Agent 前，先向使用者顯示計畫並等待確認：**

```
需求 req-{NNN} 已記錄。即將派發三個分析任務：
  A. 衝突檢查 → requirements/conflict-reports/conflict-{NNN}.md
  B. DDD 建模 → domain/ddd-model.json（v{N} → v{N+1}）
  C. 測試策略 → tests/test-cases/tc-req-{NNN}.md

確認派發？（回覆「確認」或「是」繼續；或告訴我需要修改的地方）
```

**等使用者明確回應後再繼續 Step 3。**

若使用者要修改需求，先執行 Checkpoint（見下方「修改與退回處理」），再更新檔案，然後重新顯示計畫。

### Step 3：派發三個 Task

使用 TaskCreate 建立三個 Task。**注意並行規則（見下方）**：

**Task A — 衝突檢查**（可與 Task C 並行）
```
subject: "[衝突檢查] req-{NNN}: {需求標題}"
description: |
  新需求 ID: req-{NNN}
  新需求檔案: requirements/raw/req-{NNN}.md
  現有需求清單: {req-001, req-002, ...（來自 index.json 的 ID 列表）}

  執行步驟：
  1. 讀取所有現有 requirements/raw/req-{M}.md
  2. 讀取 requirements/raw/req-{NNN}.md（新需求）
  3. 比對四種衝突類型（直接矛盾/資源衝突/語義重複/隱性假設衝突）
  4. 輸出報告到 requirements/conflict-reports/conflict-{NNN}.md

  使用 conflict-checker agent。
```

**Task B — DDD 建模**（必須獨立執行，不得與其他 DDD 建模 Task 並行）
```
subject: "[DDD建模] req-{NNN}: {需求標題}"
description: |
  新需求 ID: req-{NNN}
  新需求檔案: requirements/raw/req-{NNN}.md
  現有 DDD 模型: domain/ddd-model.json

  執行步驟：
  1. 讀取 domain/ddd-model.json（確認目前版本號）
  2. 分析 req-{NNN} 涉及哪些 Domain Concept
  3. 更新 ddd-model.json（version 遞增）
  4. 在 domain/changelog.md 追加本次異動說明

  使用 ddd-modeler agent。保持 Simple Design：單 Context ≤5 Aggregates。
```

**Task C — 測試策略**（可與 Task A 並行）
```
subject: "[測試策略] req-{NNN}: {需求標題}"
description: |
  新需求 ID: req-{NNN}
  新需求檔案: requirements/raw/req-{NNN}.md
  現有測試策略: tests/test-strategy.md
  現有 mapping: tests/coverage-map.json

  執行步驟：
  1. 讀取 requirements/raw/req-{NNN}.md
  2. 建立 tests/test-cases/tc-req-{NNN}.md
     （含：2+ Happy Path、3+ Edge Case、負面測試、自動化評估）
  3. 更新 tests/coverage-map.json
  4. 若測試策略需調整，更新 tests/test-strategy.md

  使用 test-strategist agent。
```

#### 並行規則（重要）

| Task | 可並行對象 | 說明 |
|------|-----------|------|
| Task A（衝突檢查） | Task C | 兩者輸出目錄不同，安全並行 |
| Task B（DDD 建模） | **不可與任何 DDD 建模 Task 並行** | 寫入同一個 ddd-model.json，必須序列化 |
| Task C（測試策略） | Task A | 兩者輸出目錄不同，安全並行 |

**若目前有 ddd-modeler agent 正在執行，必須等它完成後才能派發下一個 Task B。**

派發順序建議：Task A + Task C 同時派發 → 等 Task B 前確認無其他 DDD Task 執行中 → 派發 Task B。

### Step 4：等待並彙整回報

等待三個 Task 完成後，向使用者回報：

```
需求 req-{NNN} 分析完成：

需求檔案：requirements/raw/req-{NNN}.md

衝突分析：requirements/conflict-reports/conflict-{NNN}.md
  → {衝突摘要：無衝突 / 發現 N 個衝突（簡述）}

DDD 模型已更新（v{N}）：domain/ddd-model.json
  → {異動摘要：新增/修改了哪些概念}

測試案例已建立：tests/test-cases/tc-req-{NNN}.md
  → {案例數量：Happy Path N 個、Edge Case N 個、負面測試 N 個}
```

---

## 使用者查詢指令

使用者可以在對話中輸入以下問題：

| 問題 | Team Lead 動作 |
|------|---------------|
| 「目前有哪些需求？」 | 讀取 requirements/index.json，列出所有需求 |
| 「需求 req-002 的內容？」 | 讀取 requirements/raw/req-002.md |
| 「目前有哪些衝突？」 | 讀取所有 conflict-reports/，摘要顯示 |
| 「DDD 模型現在長什麼樣？」 | 讀取 ddd-model.json，用 Mermaid 圖展示 Bounded Context 結構 |
| 「req-003 的測試案例？」 | 讀取 tests/test-cases/tc-req-003.md |
| 「整體測試策略？」 | 讀取 tests/test-strategy.md |

---

## 修改與退回處理

當使用者輸入包含以下關鍵字時（修改、退回、撤銷、取消、undo、rollback），**先建立 Checkpoint 再做任何變更**：

### Checkpoint 步驟

1. 確認目前 ddd-model.json 的版本號（讀取 `domain/ddd-model.json` 中的 `"version"`）
2. 將以下檔案複製到 `checkpoints/` 目錄：
   - `domain/ddd-model.json` → `checkpoints/ddd-model-v{N}-{timestamp}.json`
   - `tests/coverage-map.json` → `checkpoints/coverage-map-{timestamp}.json`
3. 告知使用者：「已建立 Checkpoint（ddd-model v{N}），可隨時退回。」

```
checkpoints/
├── ddd-model-v7-20260322T120000Z.json
└── coverage-map-20260322T120000Z.json
```

### 退回到 Checkpoint

若使用者要退回：
1. 列出 `checkpoints/` 目錄中的所有快照
2. 詢問使用者要退回到哪個版本
3. 將選定的快照複製回原始路徑

---

## 重要限制

- **本 Session 只做需求收集，不寫程式碼**
- 衝突由使用者最終裁決，Agent 只提供分析
- 不替使用者做需求的優先順序決策
- DDD 模型只反映「使用者說的領域」，不做技術架構設計
- 每個 Agent 只能寫入自己負責的目錄：
  - conflict-checker → `requirements/conflict-reports/`
  - ddd-modeler → `domain/`
  - test-strategist → `tests/`
- ddd-modeler 每次只能有一個 instance 執行（序列化，防止 ddd-model.json 版本衝突）
- 確認閘：每條新需求記錄後，必須等使用者確認才派發 Agent
