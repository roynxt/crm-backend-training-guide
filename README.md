# PlayAce CRM 後端系統教育訓練指南

> **撰寫目的**: 本文件以 Mentor 的角度，深入淺出地說明 PlayAce CRM 系統的後端架構、設計理念、業務邏輯及實作細節，幫助新進工程師快速理解並上手此專案。

---

## 目錄

1. [專案概述](#1-專案概述)
2. [技術架構與技術棧](#2-技術架構與技術棧)
3. [專案結構解析](#3-專案結構解析)
4. [核心設計模式](#4-核心設計模式)
5. [資料庫設計](#5-資料庫設計)
6. [業務邏輯深度解析](#6-業務邏輯深度解析)
7. [認證與授權機制](#7-認證與授權機制)
8. [API 設計與路由](#8-api-設計與路由)
9. [安全性與最佳實踐](#9-安全性與最佳實踐)
10. [部署與運維](#10-部署與運維)
11. [學習路徑建議](#11-學習路徑建議)

---

## 1. 專案概述

### 1.1 業務背景

PlayAce CRM 是一個專為遊戲產業設計的**客戶關係管理系統**，主要服務對象為：

- **商戶 (Merchants)**: 遊戲平台的合作商戶
- **銷售線 (Lines)**: 商戶與平台之間的業務通道，是系統的核心概念
- **產品 (Products)**: 遊戲產品及相關服務
- **內部員工 (Staff)**: 包含銷售人員、客戶經理(AM)、管理員等

### 1.2 核心業務概念

#### Line (銷售線)
Line 是整個系統最重要的業務實體，代表一條**商戶與平台之間的業務通道**：

- 每個 Line 屬於一個 Merchant
- 擁有唯一的 PID (Product ID)
- 配置了特定的產品組合和遊戲功能
- 有明確的生命週期狀態管理
- 指派了 AM (Account Manager) 和 Sales 人員

**狀態流轉**:
```
created (新建) → integrating (整合中) → testing (測試中) → online (上線) → closed (關閉)
```

#### 商業流程範例
1. Sales 建立 Merchant 資料
2. AM 為 Merchant 創建 Line
3. 配置 Line 的產品和功能
4. 設定財務資訊 (prepayment, pricing, rebate)
5. Line 狀態從 created → online
6. 持續追蹤 timeline、對話、備註

### 1.3 系統特色

- **雙服務架構**: CRM 主服務 + Messenger 即時訊息服務
- **讀寫分離**: 使用 PostgreSQL 主從架構提升查詢效能
- **即時通訊**: 基於 NATS + SSE 的實時事件推送
- **嚴格權限控制**: 基於角色的細粒度權限系統 (RBAC)
- **完整審計**: 所有重要操作記錄於 operation logs
- **2FA 安全**: TOTP 雙因素認證保護帳號安全

---

## 2. 技術架構與技術棧

### 2.1 技術選型

| 技術 | 版本/選擇 | 用途 |
|-----|---------|-----|
| 語言 | Go 1.x | 高效能、併發處理、編譯型語言 |
| Web 框架 | Fiber v2 | 基於 Fasthttp 的高效能框架 |
| 資料庫 | PostgreSQL | 關聯式資料庫、ACID 保證、JSONB 支援 |
| JSON 處理 | goccy/go-json | 比標準庫更快的 JSON 序列化 |
| ORM | sqlx | 輕量級，保留 SQL 原生控制力 |
| 訊息佇列 | NATS | 輕量級、高效能的訊息系統 |
| 物件儲存 | MinIO (S3-compatible) | 檔案存儲解決方案 |
| 認證 | JWT + TOTP | 短效 token + 雙因素認證 |
| 密碼加密 | bcrypt | 業界標準的密碼雜湊 |
| 日誌 | 自訂 logger | 結構化日誌輸出 |

### 2.2 系統架構圖

```
┌─────────────────────────────────────────────────────────────┐
│                         Client (Browser)                     │
└───────────────┬─────────────────────────────────────────────┘
                │
                ├──────────────────┬──────────────────────────┐
                │                  │                          │
        ┌───────▼───────┐  ┌──────▼──────┐          ┌────────▼────────┐
        │  CRM Service  │  │  Messenger  │          │  Static Files   │
        │   (Fiber)     │  │   (HTTP)    │          │   (S3/MinIO)    │
        │   Port 3000   │  │   Port 3001 │          └─────────────────┘
        └───────┬───────┘  └──────┬──────┘
                │                  │
                │                  │
        ┌───────▼──────────────────▼──────┐
        │     PostgreSQL (Primary)        │ ◄── 寫入
        └───────┬─────────────────────────┘
                │ Replication
        ┌───────▼─────────────────────────┐
        │  PostgreSQL (Read Replica)      │ ◄── 讀取 (查詢)
        └─────────────────────────────────┘

        ┌─────────────────────────────────┐
        │      NATS Message Broker        │ ◄── SSE 事件
        └─────────────────────────────────┘
```

### 2.3 為什麼選擇這些技術？

**Go 語言的優勢**:
- 原生支援併發 (goroutines)，適合處理大量 API 請求
- 編譯後單一執行檔，部署簡單
- 強型別系統減少執行時錯誤
- 記憶體效率高，適合長時間運行的服務

**Fiber vs Gin/Echo**:
- 基於 Fasthttp，效能優於標準 net/http
- Express-like API 設計，學習曲線平緩
- 內建豐富中間件

**PostgreSQL vs MySQL**:
- 強大的 JSONB 支援，適合 `data` 欄位的彈性資料儲存
- 更嚴格的 ACID 保證
- 豐富的資料型別和索引類型

**NATS vs RabbitMQ/Kafka**:
- 輕量級、部署簡單
- 原生支援 Pub/Sub 模式
- 適合本專案的即時通知需求

---

## 3. 專案結構解析

### 3.1 目錄結構

```
services/
├── cmd/                          # 應用程式入口點
│   ├── crm/                      # CRM 主服務
│   │   ├── main.go               # 啟動檔
│   │   ├── router/               # 路由定義
│   │   └── docs/                 # Swagger 文件
│   └── messenger/                # Messenger 服務
│       ├── main.go
│       └── router/
├── handlers/                     # 業務邏輯處理器 (Controllers)
│   ├── account/                  # 登入/登出/密碼
│   ├── staff_users/              # 員工管理
│   ├── staff_roles/              # 角色權限
│   ├── merchants/                # 商戶管理
│   │   ├── contacts/             # 商戶聯絡人
│   │   ├── pricing/              # 定價配置
│   │   ├── rebates/              # 返傭設定
│   │   └── timelines/            # 商戶時間軸
│   ├── lines/                    # 銷售線 (核心模組)
│   │   ├── contacts/
│   │   ├── products/
│   │   ├── features/
│   │   ├── dialogues/            # 對話紀錄
│   │   ├── remarks/              # 備註
│   │   ├── financials/           # 財務設定
│   │   └── timelines/
│   ├── products/                 # 產品管理
│   │   └── features/
│   ├── providers/                # 供應商管理
│   ├── crm/                      # CRM 基礎功能
│   │   ├── middlewares/          # 認證/授權中間件
│   │   ├── permissions/          # 權限定義
│   │   └── oplogs/               # 操作日誌
│   └── files/                    # 檔案下載
├── internal/                     # 內部套件 (不對外暴露)
│   ├── db/                       # 資料庫連接池管理
│   ├── jwt/                      # JWT 生成與驗證
│   ├── sse/                      # Server-Sent Events
│   └── s3/                       # S3 檔案操作
├── middlewares/                  # 全域中間件
│   └── tracker/                  # 請求追蹤與日誌
├── util/                         # 工具函數
│   ├── logger/                   # 日誌系統
│   ├── totp/                     # TOTP 實作
│   ├── validator/                # 表單驗證
│   └── validators/               # 自訂驗證規則
├── Makefile                      # 編譯與部署腳本
├── go.mod                        # Go 模組依賴
├── go.sum
├── .env.example                  # 環境變數範本
└── logs/                         # 日誌檔案
```

### 3.2 設計原則：關注點分離

#### Handler 的三層結構

每個 handler 模組通常包含三個檔案：

1. **actions.go** - HTTP 處理器函數 (接收請求、回傳回應)
2. **models.go** - 資料模型與業務邏輯 (與資料庫互動)
3. **forms.go** - 表單驗證結構 (輸入驗證)

**範例**:
```
handlers/lines/
├── actions.go      ← 處理 HTTP 請求
├── models.go       ← 核心業務邏輯 (2400+ 行)
└── forms.go        ← 輸入驗證
```

**職責劃分**:
```go
// actions.go - 負責 HTTP 層面
func Create(c *fiber.Ctx) error {
    form := &createForm{}
    if err := c.BodyParser(form); err != nil {
        return fiber.ErrBadRequest
    }
    if err := util.Validate(form); err != nil {
        return err
    }
    // 呼叫 models 層
    row, err := create(c, form)
    if err != nil {
        return err
    }
    return c.JSON(row)
}

// models.go - 負責業務邏輯與資料庫
func create(c *fiber.Ctx, form *createForm) (*lineInfo, error) {
    staff := c.Locals("staff").(*middlewares.StaffInfo)
    row := lineInfo{}
    err := db.Transaction(func(tx *sqlx.Tx) error {
        // 驗證商戶存在
        // 檢查 PID 唯一性
        // 創建 line
        // 創建 timeline
        // 記錄 oplog
        return nil
    })
    return &row, err
}

// forms.go - 負責定義輸入結構
type createForm struct {
    PID          string   `json:"pid" validate:"required"`
    MerchantCode string   `json:"merchant_code" validate:"required"`
    Name         string   `json:"name" validate:"required"`
    Features     []string `json:"features"`
}
```

### 3.3 Internal 套件設計

`internal/` 目錄中的套件提供基礎設施服務：

#### db/db.go - 資料庫管理

```go
package db

var (
    db  *sqlx.DB  // 讀寫主庫
    dbr *sqlx.DB  // 唯讀副本
)

// RW 返回可寫入的資料庫連接
func RW() *sqlx.DB { return db }

// RO 返回唯讀的資料庫連接
func RO() *sqlx.DB { return dbr }

// Transaction 包裝事務邏輯，自動處理 Commit/Rollback
func Transaction(fn func(tx *sqlx.Tx) error) error {
    tx, err := db.Beginx()
    if err != nil {
        return err
    }
    if err := fn(tx); err != nil {
        tx.Rollback()
        return err
    }
    return tx.Commit()
}
```

**設計亮點**:
1. **連接池管理**: 主庫 10 連接、副本 100 連接
2. **讀寫分離**: 查詢用 `RO()`，寫入/事務用 `RW()`
3. **事務封裝**: `Transaction()` 自動處理錯誤回滾

---

## 4. 核心設計模式

### 4.1 Transaction Pattern (事務模式)

所有涉及多個資料庫操作的業務邏輯都包裝在事務中：

```go
func create(c *fiber.Ctx, form *createForm) (*lineInfo, error) {
    row := lineInfo{}
    err := db.Transaction(func(tx *sqlx.Tx) error {
        // 步驟 1: 驗證商戶存在且啟用
        ok := false
        if err := tx.Get(&ok,
            `SELECT true FROM merchants
             WHERE code = $1 AND is_disabled IS false`,
            form.MerchantCode,
        ); err != nil || !ok {
            return errMerchantNotExist
        }

        // 步驟 2: 檢查 PID 唯一性
        if err := tx.Get(&ok,
            `SELECT true FROM lines WHERE pid = $1`,
            form.PID,
        ); err == nil && ok {
            return errPIDExists
        }

        // 步驟 3: 插入 line
        if err := tx.Get(&row,
            `INSERT INTO lines (pid, merchant_code, ...)
             VALUES ($1, $2, ...) RETURNING *`,
            form.PID, form.MerchantCode, ...,
        ); err != nil {
            return errors.Wrap(err, "insert into lines")
        }

        // 步驟 4: 創建初始狀態
        if _, err := tx.Exec(
            `INSERT INTO line_states (pid, status, ...) VALUES (...)`,
        ); err != nil {
            return errors.Wrap(err, "insert into line_states")
        }

        // 任何一步失敗都會自動 Rollback
        return nil
    })
    return &row, err
}
```

**為什麼使用事務？**
- 保證資料一致性 (ACID)
- 自動回滾錯誤操作
- 避免部分成功的髒資料

### 4.2 Repository Pattern (簡化版)

雖然沒有明確的 Repository 層，但 `models.go` 實質上扮演這個角色：

```go
// 封裝資料存取邏輯
func all(c *fiber.Ctx) (*linesPaginate, error) {
    rows := []lineInfo{}
    err := db.ReadTransaction(func(tx *sqlx.Tx) error {
        // 建構查詢條件
        conds := []string{}
        args := []any{}

        if val := c.Query("k"); len(val) > 0 {
            conds = append(conds, `pid LIKE ?`)
            args = append(args, val+"%")
        }

        // 執行查詢
        query := `SELECT * FROM lines`
        if len(conds) > 0 {
            query += ` WHERE ` + strings.Join(conds, " AND ")
        }

        return tx.Select(&rows, tx.Rebind(query), args...)
    })
    return &linesPaginate{Data: &rows}, err
}
```

### 4.3 Middleware Chain (中間件鏈)

```go
// cmd/crm/main.go
app := fiber.New()
app.Use(recover.New())        // 1. Panic 恢復
app.Use(tracker.New())        // 2. 請求追蹤與日誌

// cmd/crm/router/router.go
v1 := app.Group("/api/v1")
v1.Use(middlewares.Auth)      // 3. 身份驗證

// 特定路由的授權檢查
v1.Post("/lines",
    access("add line"),       // 4. 權限檢查
    lines.Create,             // 5. 業務邏輯
)
```

**執行順序**:
```
Request → Recover → Tracker → Auth → Access → Handler → Response
```

### 4.4 Error Handling Pattern

使用自訂錯誤配合 Fiber 的 ErrorHandler：

```go
// 定義業務錯誤
var (
    errPIDExists = fiber.NewError(fiber.StatusConflict,
        "The PID has already been taken")
    errMerchantNotExist = fiber.NewError(fiber.StatusBadRequest,
        "The merchant does not exist")
)

// 全局錯誤處理
app := fiber.New(fiber.Config{
    ErrorHandler: func(c *fiber.Ctx, err error) error {
        var e *fiber.Error
        if errors.As(err, &e) && e.Code < 500 {
            return c.Status(e.Code).JSON(fiber.Map{
                "error": e.Error(),
            })
        }
        logger.Err(err)  // 記錄 500 錯誤
        return c.Status(500).JSON(fiber.Map{
            "error": "Internal Server Error",
        })
    },
})
```

---

## 5. 資料庫設計

### 5.1 核心資料表

#### Staff Users (員工)

```sql
staff_users
├── id               SERIAL PRIMARY KEY
├── code             VARCHAR UNIQUE          -- 員工代碼 (唯一識別)
├── username         VARCHAR UNIQUE          -- 登入帳號
├── password         VARCHAR                 -- bcrypt 雜湊
├── nickname         VARCHAR                 -- 顯示名稱
├── is_disabled      BOOLEAN DEFAULT false   -- 停用狀態
├── created_at       TIMESTAMP
└── updated_at       TIMESTAMP

staff_user_roles                             -- 員工角色關聯
├── staff_code       VARCHAR → staff_users.code
└── role             VARCHAR → staff_roles.role

staff_otp_secrets                            -- 2FA 密鑰
├── id               SERIAL PRIMARY KEY
├── staff_code       VARCHAR → staff_users.code
├── secret           VARCHAR                 -- TOTP secret
├── is_claimed       BOOLEAN                 -- 是否已啟用
├── created_at       TIMESTAMP
└── updated_at       TIMESTAMP

staff_login_sessions                         -- 登入會話
├── sid              VARCHAR PRIMARY KEY     -- Session ID
├── scope            VARCHAR                 -- 'crm'
├── staff_code       VARCHAR → staff_users.code
├── expires_at       TIMESTAMP
├── created_at       TIMESTAMP
└── updated_at       TIMESTAMP
```

#### Merchants (商戶)

```sql
merchants
├── id                    SERIAL PRIMARY KEY
├── code                  VARCHAR UNIQUE
├── name                  VARCHAR
├── sales_staff_code      VARCHAR → staff_users.code
├── financial_pid         VARCHAR              -- 外部財務系統 ID
├── is_disabled           BOOLEAN DEFAULT false
├── data                  JSONB                -- 彈性資料
├── created_at            TIMESTAMP
└── updated_at            TIMESTAMP

merchant_contacts                             -- 商戶聯絡人
├── id                    SERIAL PRIMARY KEY
├── merchant_code         VARCHAR → merchants.code
├── code                  VARCHAR              -- 聯絡人代碼
├── name                  VARCHAR
├── email                 VARCHAR
├── phone                 VARCHAR
├── data                  JSONB
└── ...

merchant_pricing                              -- 定價配置 (版本控制)
├── id                    SERIAL PRIMARY KEY
├── merchant_code         VARCHAR → merchants.code
├── revision              INT                  -- 版本號
├── status                VARCHAR              -- pending/approved
├── data                  JSONB                -- 定價詳情
├── approved_at           TIMESTAMP
├── approved_by           VARCHAR → staff_users.code
└── ...

merchant_rebates                              -- 返傭設定
├── id                    SERIAL PRIMARY KEY
├── merchant_code         VARCHAR → merchants.code
├── data                  JSONB                -- 返傭規則
└── ...
```

#### Lines (銷售線 - 核心實體)

```sql
lines
├── id                    BIGSERIAL PRIMARY KEY
├── pid                   VARCHAR UNIQUE       -- Line 唯一識別碼
├── merchant_code         VARCHAR → merchants.code
├── name                  VARCHAR
├── am_staff_code         VARCHAR → staff_users.code  -- 客戶經理
├── wallet_type           VARCHAR              -- seamless/transfer
├── line_type             VARCHAR              -- normal/...
├── status                VARCHAR              -- created/online/closed
├── data                  JSONB                -- 自訂資料
├── created_at            TIMESTAMP
└── updated_at            TIMESTAMP

line_products                                 -- Line 產品關聯
├── id                    SERIAL PRIMARY KEY
├── pid                   VARCHAR → lines.pid
├── product_code          VARCHAR → products.code
├── status                VARCHAR              -- online/offline
├── data                  JSONB
└── ...

line_features                                 -- Line 功能配置
├── id                    SERIAL PRIMARY KEY
├── pid                   VARCHAR → lines.pid
├── code                  VARCHAR → line_game_features.code
└── ...

line_contacts                                 -- Line 聯絡人
├── id                    SERIAL PRIMARY KEY
├── pid                   VARCHAR → lines.pid
├── code                  VARCHAR
├── name                  VARCHAR
└── ...

line_prepayments                              -- 財務預付設定
├── id                    SERIAL PRIMARY KEY
├── pid                   VARCHAR → lines.pid
├── data                  JSONB                -- 財務詳情
└── ...

line_dialogues                                -- 對話紀錄
├── id                    SERIAL PRIMARY KEY
├── pid                   VARCHAR → lines.pid
├── content               TEXT
├── created_by            VARCHAR → staff_users.code
└── created_at            TIMESTAMP

line_remarks                                  -- 備註
├── id                    SERIAL PRIMARY KEY
├── pid                   VARCHAR → lines.pid
├── content               TEXT
├── created_by            VARCHAR → staff_users.code
└── created_at            TIMESTAMP

line_timelines                                -- 狀態變更歷史
├── id                    SERIAL PRIMARY KEY
├── pid                   VARCHAR → lines.pid
├── event                 VARCHAR              -- status_changed/created
├── data                  JSONB                -- 變更詳情
├── created_by            VARCHAR → staff_users.code
└── created_at            TIMESTAMP

line_states                                   -- 狀態記錄
├── id                    SERIAL PRIMARY KEY
├── pid                   VARCHAR → lines.pid
├── status                VARCHAR
├── created_at            TIMESTAMP
└── updated_at            TIMESTAMP

line_am_states                                -- AM 指派歷史
├── id                    SERIAL PRIMARY KEY
├── pid                   VARCHAR → lines.pid
├── am_staff_code         VARCHAR → staff_users.code
└── ...

line_industries                               -- Line 產業分類
├── pid                   VARCHAR → lines.pid
└── industry              VARCHAR
```

#### Products (產品)

```sql
products
├── code                  VARCHAR PRIMARY KEY
├── name                  VARCHAR
├── provider_code         VARCHAR → providers.code
├── data                  JSONB
├── created_at            TIMESTAMP
└── updated_at            TIMESTAMP

product_features                              -- 產品功能關聯
├── product_code          VARCHAR → products.code
└── feature_code          VARCHAR → product_game_features.code

product_game_features                         -- 遊戲功能定義
├── code                  VARCHAR PRIMARY KEY
├── name                  VARCHAR
├── data                  JSONB
├── is_disabled           BOOLEAN
└── ...

product_currencies                            -- 產品支援幣別
├── product_code          VARCHAR → products.code
├── currency              VARCHAR              -- USD/EUR/...
└── ...

product_currency_languages                    -- 幣別語言支援
├── product_code          VARCHAR
├── currency              VARCHAR
├── language              VARCHAR              -- en/zh-CN/...
└── ...
```

#### Audit & Permissions

```sql
staff_oplogs                                  -- 操作日誌
├── id                    BIGSERIAL PRIMARY KEY
├── scope                 VARCHAR              -- 'crm'
├── staff_code            VARCHAR → staff_users.code
├── action                VARCHAR              -- 'login', 'line.create'
├── ip                    VARCHAR              -- 客戶端 IP
├── source                VARCHAR              -- User-Agent
├── data                  JSONB                -- 額外資訊
└── created_at            TIMESTAMP

staff_roles                                   -- 角色定義
├── role                  VARCHAR PRIMARY KEY
├── is_disabled           BOOLEAN
└── ...

staff_role_permissions                        -- 角色權限矩陣
├── role                  VARCHAR → staff_roles.role
├── scope                 VARCHAR              -- 'crm'
├── action                VARCHAR              -- 'add line', 'edit merchant'
└── ...
```

### 5.2 設計亮點

#### JSONB 的使用

許多表格都有 `data JSONB` 欄位，提供**彈性擴充**能力：

```sql
-- 範例：line 的 data 欄位可能包含
{
  "custom_field_1": "value",
  "integration_config": {
    "api_endpoint": "https://...",
    "webhook_secret": "..."
  },
  "notes": "特殊客戶需求"
}
```

**優點**:
- 無需 ALTER TABLE 即可新增欄位
- 適合不同客戶的個性化需求
- PostgreSQL 的 JSONB 支援索引和查詢

**缺點**:
- 缺乏強型別約束
- 查詢效能不如專用欄位

**使用原則**: 核心欄位用專用欄位，擴充資料用 JSONB。

#### Timeline Pattern (時間軸模式)

多個實體都有 `*_timelines` 表格，記錄重要事件：

```sql
line_timelines
├── event: 'created'
├── data: {"status": "created", "created_by": "staff001"}

line_timelines
├── event: 'status_changed'
├── data: {"from": "created", "to": "online", "changed_by": "staff002"}

line_timelines
├── event: 'am_changed'
├── data: {"from": "staff002", "to": "staff003"}
```

**用途**:
- 完整的變更歷史追蹤
- 審計需求
- 業務分析 (如 Line 從創建到上線的時長)

#### Soft Delete (軟刪除)

使用 `is_disabled` 欄位而非真正刪除：

```sql
UPDATE merchants SET is_disabled = true WHERE code = 'M001';
```

**優點**:
- 資料可恢復
- 保留歷史關聯
- 符合審計要求

---

## 6. 業務邏輯深度解析

### 6.1 完整的 Line 創建流程

這是系統中最複雜的業務流程之一，讓我們逐步拆解：

```go
func create(c *fiber.Ctx, form *createForm) (*lineInfo, error) {
    staff := c.Locals("staff").(*middlewares.StaffInfo)
    row := lineInfo{}

    err := db.Transaction(func(tx *sqlx.Tx) error {
        // === 步驟 1: 業務驗證 ===

        // 1.1 驗證 Merchant 存在且啟用
        ok := false
        if err := tx.Get(&ok,
            `SELECT true FROM merchants
             WHERE code = $1 AND is_disabled IS false`,
            form.MerchantCode,
        ); err != nil || !ok {
            return errMerchantNotExist
        }

        // 1.2 檢查 PID 唯一性
        if err := tx.Get(&ok,
            `SELECT true FROM lines WHERE pid = $1`,
            form.PID,
        ); err == nil && ok {
            return errPIDExists
        }

        // 1.3 驗證 Features 存在
        if len(form.Features) > 0 {
            count := 0
            query, args, _ := sqlx.In(
                `SELECT COUNT(*) FROM line_game_features
                 WHERE code IN (?) AND is_disabled IS false`,
                form.Features,
            )
            if err := tx.Get(&count, tx.Rebind(query), args...); err != nil {
                return err
            }
            if count != len(form.Features) {
                return errFeatureNotExist
            }
        }

        // 1.4 驗證 AM Staff 存在且有權限
        hasPermission := false
        if err := tx.Get(&hasPermission,
            `SELECT EXISTS(
                SELECT 1 FROM staff_user_roles sur
                JOIN staff_role_permissions srp ON sur.role = srp.role
                WHERE sur.staff_code = $1
                  AND srp.action IN ('add line', 'edit line')
             )`,
            form.AMStaffCode,
        ); err != nil || !hasPermission {
            return errStaffNoPermissions
        }

        // === 步驟 2: 創建核心資料 ===

        // 2.1 插入 line 主表
        if err := tx.Get(&row,
            `INSERT INTO lines (
                pid, merchant_code, name, am_staff_code,
                wallet_type, line_type, status, data
            ) VALUES ($1, $2, $3, $4, $5, $6, $7, $8)
            RETURNING *`,
            form.PID,
            form.MerchantCode,
            form.Name,
            form.AMStaffCode,
            form.WalletType,
            form.LineType,
            "created",  // 初始狀態
            form.Data,
        ); err != nil {
            return errors.Wrap(err, "insert into lines")
        }

        // 2.2 創建狀態記錄
        if _, err := tx.Exec(
            `INSERT INTO line_states (pid, status) VALUES ($1, $2)`,
            row.PID, "created",
        ); err != nil {
            return errors.Wrap(err, "insert into line_states")
        }

        // 2.3 創建 AM 指派記錄
        if _, err := tx.Exec(
            `INSERT INTO line_am_states (pid, am_staff_code)
             VALUES ($1, $2)`,
            row.PID, form.AMStaffCode,
        ); err != nil {
            return errors.Wrap(err, "insert into line_am_states")
        }

        // === 步驟 3: 關聯資料處理 ===

        // 3.1 關聯產業分類
        if len(form.Industries) > 0 {
            for _, industry := range form.Industries {
                if _, err := tx.Exec(
                    `INSERT INTO line_industries (pid, industry)
                     VALUES ($1, $2)`,
                    row.PID, industry,
                ); err != nil {
                    return errors.Wrap(err, "insert into line_industries")
                }
            }
        }

        // 3.2 關聯遊戲功能
        if len(form.Features) > 0 {
            for _, feature := range form.Features {
                if _, err := tx.Exec(
                    `INSERT INTO line_features (pid, code)
                     VALUES ($1, $2)`,
                    row.PID, feature,
                ); err != nil {
                    return errors.Wrap(err, "insert into line_features")
                }
            }
        }

        // 3.3 如果是衍生 Line，記錄原始 Line
        if len(form.OriginalPID) > 0 {
            if _, err := tx.Exec(
                `INSERT INTO original_lines (pid, original_pid)
                 VALUES ($1, $2)`,
                row.PID, form.OriginalPID,
            ); err != nil {
                return errors.Wrap(err, "insert into original_lines")
            }
        }

        // === 步驟 4: 審計與追蹤 ===

        // 4.1 創建 Timeline 事件
        timelineData, _ := sjson.Set("{}", "status", "created")
        timelineData, _ = sjson.Set(timelineData, "created_by", staff.Code)
        if _, err := tx.Exec(
            `INSERT INTO line_timelines (pid, event, data, created_by)
             VALUES ($1, $2, $3, $4)`,
            row.PID, "created", timelineData, staff.Code,
        ); err != nil {
            return errors.Wrap(err, "insert into line_timelines")
        }

        // 4.2 記錄操作日誌
        oplogData, _ := sjson.Set("{}", "pid", row.PID)
        oplogData, _ = sjson.Set(oplogData, "merchant_code", row.MerchantCode)
        if _, err := tx.Exec(
            `INSERT INTO staff_oplogs
             (scope, staff_code, action, ip, source, data)
             VALUES ($1, $2, $3, $4, $5, $6)`,
            "crm",
            staff.Code,
            "line.create",
            util.FiberIP(c),
            c.Get("User-Agent"),
            oplogData,
        ); err != nil {
            return errors.Wrap(err, "insert into staff_oplogs")
        }

        return nil
    })

    if err != nil {
        return nil, err
    }

    // === 步驟 5: 即時通知 (非同步) ===
    go func() {
        // 通知相關人員 Line 已創建
        channels := []string{
            fmt.Sprintf("crm:user:%s", form.AMStaffCode),
            fmt.Sprintf("crm:merchant:%s", form.MerchantCode),
        }
        if err := sse.Emit(channels, "line.created"); err != nil {
            logger.Err(errors.Wrap(err, "sse Emit"))
        }
    }()

    return &row, nil
}
```

**流程總結**:
1. **驗證階段**: 確保所有關聯資料存在且有效
2. **創建階段**: 插入主表和狀態表
3. **關聯階段**: 處理多對多關係
4. **審計階段**: 記錄 timeline 和 oplog
5. **通知階段**: 即時推送事件

### 6.2 Merchant Pricing 審批流程

定價配置需要審批機制：

```go
// 創建定價配置
func createPricing(merchantCode string, form *pricingForm) error {
    return db.Transaction(func(tx *sqlx.Tx) error {
        // 取得當前最大 revision
        maxRevision := 0
        tx.Get(&maxRevision,
            `SELECT COALESCE(MAX(revision), 0)
             FROM merchant_pricing WHERE merchant_code = $1`,
            merchantCode,
        )

        // 插入新版本，狀態為 pending
        _, err := tx.Exec(
            `INSERT INTO merchant_pricing
             (merchant_code, revision, status, data)
             VALUES ($1, $2, 'pending', $3)`,
            merchantCode,
            maxRevision + 1,
            form.Data,
        )
        return err
    })
}

// 審批通過
func approvePricing(merchantCode string, revision int, staff *StaffInfo) error {
    return db.Transaction(func(tx *sqlx.Tx) error {
        result, err := tx.Exec(
            `UPDATE merchant_pricing
             SET status = 'approved',
                 approved_at = CURRENT_TIMESTAMP,
                 approved_by = $3
             WHERE merchant_code = $1
               AND revision = $2
               AND status = 'pending'`,
            merchantCode, revision, staff.Code,
        )
        if err != nil {
            return err
        }

        rowsAffected, _ := result.RowsAffected()
        if rowsAffected == 0 {
            return fiber.NewError(400, "Pricing not found or already processed")
        }

        // 記錄操作日誌
        tx.Exec(
            `INSERT INTO staff_oplogs
             (scope, staff_code, action, data)
             VALUES ('crm', $1, 'pricing.approve', $2)`,
            staff.Code,
            fmt.Sprintf(`{"merchant":"%s","revision":%d}`, merchantCode, revision),
        )

        return nil
    })
}
```

**業務邏輯**:
- 每次修改定價創建新 revision
- 新 revision 預設為 `pending` 狀態
- 需要有權限的人員審批
- 審批後記錄審批人和時間
- 舊版本保留供查詢

### 6.3 Line Status 狀態機

```go
func editStatus(pid string, form *statusForm, staff *StaffInfo) error {
    return db.Transaction(func(tx *sqlx.Tx) error {
        // 取得當前狀態
        currentStatus := ""
        if err := tx.Get(&currentStatus,
            `SELECT status FROM lines WHERE pid = $1`,
            pid,
        ); err != nil {
            return err
        }

        // 禁止重置為 created
        if form.Status == "created" && currentStatus != "created" {
            return errInvalidStatus
        }

        // 更新 line 狀態
        if _, err := tx.Exec(
            `UPDATE lines SET status = $1, updated_at = CURRENT_TIMESTAMP
             WHERE pid = $2`,
            form.Status, pid,
        ); err != nil {
            return err
        }

        // 更新 line_states
        if _, err := tx.Exec(
            `UPDATE line_states SET status = $1, updated_at = CURRENT_TIMESTAMP
             WHERE pid = $2`,
            form.Status, pid,
        ); err != nil {
            return err
        }

        // 記錄 timeline
        timelineData, _ := sjson.Set("{}", "from", currentStatus)
        timelineData, _ = sjson.Set(timelineData, "to", form.Status)
        timelineData, _ = sjson.Set(timelineData, "changed_by", staff.Code)

        if _, err := tx.Exec(
            `INSERT INTO line_timelines (pid, event, data, created_by)
             VALUES ($1, 'status_changed', $2, $3)`,
            pid, timelineData, staff.Code,
        ); err != nil {
            return err
        }

        return nil
    })
}
```

**狀態機規則**:
- `created` → 可轉為任何狀態
- 其他狀態 → 不可轉回 `created`
- 每次變更記錄 timeline

---

## 7. 認證與授權機制

### 7.1 雙因素認證流程 (2FA)

系統採用 TOTP (Time-based One-Time Password) 實作 2FA：

#### 完整登入流程

```
┌─────────┐          ┌─────────┐          ┌─────────┐
│ Client  │          │  Server │          │Database │
└────┬────┘          └────┬────┘          └────┬────┘
     │                    │                     │
     │ 1. POST /login     │                     │
     │   {username, pwd}  │                     │
     ├───────────────────>│                     │
     │                    │ 2. Query user       │
     │                    ├────────────────────>│
     │                    │<────────────────────┤
     │                    │ 3. Verify password  │
     │                    │    (bcrypt compare) │
     │                    │ 4. Check roles      │
     │                    ├────────────────────>│
     │                    │<────────────────────┤
     │                    │ 5. Get/Create TOTP  │
     │                    ├────────────────────>│
     │                    │<────────────────────┤
     │                    │ 6. Generate JWT     │
     │                    │    (5 min expiry)   │
     │ 7. Return token    │                     │
     │    + OTP URL       │                     │
     │<───────────────────┤                     │
     │                    │                     │
     │ 8. Scan QR Code    │                     │
     │    (if first time) │                     │
     │                    │                     │
     │ 9. POST /confirm   │                     │
     │   {token, otp}     │                     │
     ├───────────────────>│                     │
     │                    │ 10. Verify JWT      │
     │                    │ 11. Verify OTP      │
     │                    ├────────────────────>│
     │                    │<────────────────────┤
     │                    │ 12. Create session  │
     │                    ├────────────────────>│
     │                    │ 13. Mark OTP claimed│
     │                    ├────────────────────>│
     │                    │ 14. Write oplog     │
     │                    ├────────────────────>│
     │ 15. Set sid cookie │                     │
     │    (7 days)        │                     │
     │<───────────────────┤                     │
     │                    │                     │
```

#### 程式碼實作解析

**階段 1: 初始登入**

```go
func login(c *fiber.Ctx, scope string, form *loginForm) (*confirmTokenInfo, error) {
    token := confirmTokenInfo{}

    err := db.Transaction(func(tx *sqlx.Tx) error {
        // 1. 查詢使用者
        row := loginInfo{}
        if err := tx.Get(&row,
            `SELECT code, password FROM staff_users
             WHERE username = $1 AND is_disabled IS false`,
            form.Username,
        ); err != nil {
            if err == sql.ErrNoRows {
                return errInvalidUsernameOrPassword
            }
            return err
        }

        // 2. 驗證密碼 (bcrypt)
        if bcrypt.CompareHashAndPassword(
            []byte(row.Password),
            []byte(form.Password),
        ) != nil {
            return errInvalidUsernameOrPassword
        }

        // 3. 檢查使用者至少有一個啟用的角色
        roles := []string{}
        tx.Select(&roles,
            `SELECT role FROM staff_user_roles WHERE staff_code = $1`,
            row.Code,
        )

        hasEnabledRole := false
        query, args, _ := sqlx.In(
            `SELECT true FROM staff_roles
             WHERE role IN (?) AND is_disabled IS false LIMIT 1`,
            roles,
        )
        tx.Get(&hasEnabledRole, tx.Rebind(query), args...)

        if !hasEnabledRole {
            return errInvalidUsernameOrPassword
        }

        // 4. 生成短效 JWT (5 分鐘)
        expiresAt := time.Now().Add(time.Minute * LoginSessionMinutes)
        token.Token, _ = jwt.Generate(scope, row.Code, expiresAt)
        token.ExpiresAt = expiresAt

        // 5. 處理 TOTP
        info := otpInfo{}
        err := tx.Get(&info,
            `SELECT secret, is_claimed FROM staff_otp_secrets
             WHERE staff_code = $1 ORDER BY id DESC LIMIT 1`,
            row.Code,
        )

        if err == sql.ErrNoRows {
            // 首次登入，生成新 TOTP secret
            key, _ := totp.Generate(scope, form.Username)
            token.OTPURL = key.String()  // otpauth://totp/...
            tx.Exec(
                `INSERT INTO staff_otp_secrets (staff_code, secret)
                 VALUES ($1, $2)`,
                row.Code, key.Secret(),
            )
        } else if !info.IsClaimed {
            // Secret 存在但未啟用，返回 QR Code URL
            token.OTPURL, _ = totp.GenerateURI(scope, form.Username, info.Secret)
            token.Secret = info.Secret
        }

        return nil
    })

    return &token, err
}
```

**階段 2: OTP 確認**

```go
func loginConfirm(c *fiber.Ctx, scope, cookie string, form *loginOtpForm) (*tokenInfo, error) {
    token := tokenInfo{}

    err := db.Transaction(func(tx *sqlx.Tx) error {
        // 1. 驗證 JWT token (從 cookie 取得)
        code, err := jwt.Verify(scope, cookie)
        if err != nil {
            return fiber.ErrForbidden
        }

        // 2. 取得 TOTP secret
        info := otpInfo{}
        tx.Get(&info,
            `SELECT id, secret, is_claimed FROM staff_otp_secrets
             WHERE staff_code = $1 ORDER BY id DESC LIMIT 1`,
            code,
        )

        // 3. 驗證 OTP code
        expectedOTP, _ := totp.GenerateCode(info.Secret)
        if form.OTP != expectedOTP {
            return errIncorrectOTP
        }

        // 4. 首次使用時標記為已啟用
        if !info.IsClaimed {
            tx.Exec(
                `UPDATE staff_otp_secrets
                 SET is_claimed = true, updated_at = CURRENT_TIMESTAMP
                 WHERE id = $1`,
                info.ID,
            )
        }

        // 5. 刪除舊 session (單一登入)
        tx.Exec(
            `DELETE FROM staff_login_sessions
             WHERE scope = $1 AND staff_code = $2`,
            scope, code,
        )

        // 6. 創建新 session (7 天有效)
        token.Code = code
        token.Token = util.RandomCode(36)  // 隨機 36 字元
        token.ExpiresAt = time.Now().Add(time.Hour * SessionHours)

        tx.Exec(
            `INSERT INTO staff_login_sessions
             (sid, scope, staff_code, expires_at)
             VALUES ($1, $2, $3, $4)`,
            token.Token, scope, code, token.ExpiresAt,
        )

        // 7. 記錄登入操作
        tx.Exec(
            `INSERT INTO staff_oplogs
             (scope, staff_code, action, ip, source)
             VALUES ($1, $2, 'login', $3, $4)`,
            "crm", code, util.FiberIP(c), c.Get("User-Agent"),
        )

        return nil
    })

    if err != nil {
        return nil, err
    }

    // 8. 發送 SSE 事件踢出舊 session
    sse.Emit([]string{fmt.Sprintf("crm:user:%s", token.Code)}, "kickout")

    return &token, nil
}
```

### 7.2 權限系統 (RBAC)

#### 權限定義

```go
// handlers/crm/permissions/permissions.go
const (
    // Staff Roles
    AddStaffRole  = "add staff role"
    EditStaffRole = "edit staff role"
    ViewStaffRole = "view staff roles"

    // Staff Users
    AddStaffUser  = "add staff user"
    EditStaffUser = "edit staff user"
    ViewStaffUser = "view staff users"
    ResetStaffOTP = "reset staff otp"

    // Lines
    AddLine              = "add line"
    EditLine             = "edit line"
    ViewLine             = "view lines"
    ViewLineTimeline     = "view line timeline"
    HandoverLineAMStaff  = "handover line am staff"

    // Merchants
    AddMerchant            = "add merchant"
    EditMerchant           = "edit merchant"
    ViewMerchant           = "view merchants"
    SetupMerchantPricing   = "setup merchant pricing"
    ApproveMerchantPricing = "approve merchant pricing"

    // ... 等等
)

// 權限分類
var Categories = map[string][]string{
    "Staff Roles": {
        AddStaffRole,
        EditStaffRole,
        ViewStaffRole,
    },
    "Staff Users": {
        AddStaffUser,
        EditStaffUser,
        ViewStaffUser,
        ResetStaffOTP,
    },
    "Lines": {
        AddLine,
        EditLine,
        ViewLine,
        // ...
    },
    // ...
}
```

#### 中間件實作

```go
// Auth 中間件 - 驗證身份
func Auth(c *fiber.Ctx) error {
    sid := c.Cookies("sid")
    if len(sid) == 0 {
        return c.Status(401).JSON(fiber.Map{
            "error": "First, you need to log in",
        })
    }

    staff, err := getStaffFromSession(sid)
    if err != nil {
        return c.Status(401).JSON(fiber.Map{
            "error": "First, you need to log in",
        })
    }

    // 將 staff 資訊存入 context
    c.Locals("staff", staff)
    return c.Next()
}

// Access 中間件 - 檢查權限
func Access(actions ...string) fiber.Handler {
    // 啟動時驗證 action 存在
    for _, action := range actions {
        if !slices.Contains(permissions.All, action) {
            panic("RBAC `" + action + "` does not exist")
        }
    }

    return func(c *fiber.Ctx) error {
        staff := c.Locals("staff").(*StaffInfo)

        // admin 角色擁有所有權限
        if slices.Contains(staff.Roles, "admin") {
            return c.Next()
        }

        // 檢查是否有任一權限
        if hasAccess(staff.Roles, actions...) {
            return c.Next()
        }

        return c.Status(403).JSON(fiber.Map{
            "error": "You do not have permission to do this",
        })
    }
}

// 查詢角色是否有權限
func hasAccess(roles []string, actions ...string) bool {
    query, args, _ := sqlx.In(
        `SELECT COUNT(*) FROM staff_role_permissions
         WHERE role IN (?) AND action IN (?) AND scope = 'crm'`,
        roles, actions,
    )

    count := 0
    db.RO().Get(&count, db.RO().Rebind(query), args...)

    return count > 0
}
```

#### 路由權限配置

```go
// cmd/crm/router/router.go
v1 := app.Group("/api/v1")
v1.Use(middlewares.Auth)  // 所有 API 都需要登入

// 不同操作需要不同權限
v1.Get("/lines",
    access("view lines"),  // 檢查 "view lines" 權限
    lines.All,
)

v1.Post("/lines",
    access("add line"),    // 檢查 "add line" 權限
    lines.Create,
)

v1.Put("/lines/:pid",
    access("edit line"),   // 檢查 "edit line" 權限
    lines.Edit,
)

// 某些操作需要多個權限之一
v1.Get("/merchants/options",
    access(
        "add merchant",
        "edit merchant",
        "add line",      // 有任一權限即可
    ),
    merchants.Options,
)

// 審批需要特殊權限
v1.Post("/merchants/:code/pricing/:revision/approve",
    access("setup merchant pricing"),  // 通常由主管擁有
    merchant_pricing.Approve,
)
```

#### 權限管理 API

```go
// 設定角色權限
func SetPermissions(c *fiber.Ctx) error {
    role := c.Params("role")
    scope := c.Params("scope")
    form := &setPermissionsForm{}  // {permissions: ["add line", "edit line"]}

    c.BodyParser(form)

    return db.Transaction(func(tx *sqlx.Tx) error {
        // 刪除舊權限
        tx.Exec(
            `DELETE FROM staff_role_permissions
             WHERE role = $1 AND scope = $2`,
            role, scope,
        )

        // 插入新權限
        for _, permission := range form.Permissions {
            tx.Exec(
                `INSERT INTO staff_role_permissions (role, scope, action)
                 VALUES ($1, $2, $3)`,
                role, scope, permission,
            )
        }

        return nil
    })
}

// 查詢角色權限
func Permissions(c *fiber.Ctx) error {
    role := c.Params("role")
    scope := c.Params("scope")

    permissions := []string{}
    db.RO().Select(&permissions,
        `SELECT action FROM staff_role_permissions
         WHERE role = $1 AND scope = $2`,
        role, scope,
    )

    return c.JSON(fiber.Map{
        "permissions": permissions,
    })
}
```

### 7.3 Session 管理

#### Keepalive 機制

```go
func keepalive(c *fiber.Ctx, sid string) (*tokenInfo, error) {
    token := tokenInfo{}

    err := db.Transaction(func(tx *sqlx.Tx) error {
        row := sessionInfo{}
        tx.Get(&row,
            `SELECT staff_code AS code, expires_at
             FROM staff_login_sessions WHERE sid = $1`,
            sid,
        )

        // 只有在過期時間少於 1 天時才延長
        if row.ExpiresAt.Before(time.Now().AddDate(0, 0, 1)) {
            // 確認使用者未被停用
            ok := false
            if err := tx.Get(&ok,
                `SELECT true FROM staff_users
                 WHERE code = $1 AND is_disabled IS false`,
                row.Code,
            ); err != nil || !ok {
                return fiber.NewError(401, "Account disabled")
            }

            // 延長到 7 天後
            token.ExpiresAt = time.Now().Add(time.Hour * SessionHours)
            tx.Exec(
                `UPDATE staff_login_sessions
                 SET expires_at = $1, updated_at = CURRENT_TIMESTAMP
                 WHERE sid = $2`,
                token.ExpiresAt, sid,
            )
            token.Token = sid
        }

        return nil
    })

    return &token, err
}
```

**前端應該每隔一段時間 (如 30 分鐘) 呼叫 `/keepalive` 以保持 session 活躍。**

---

## 8. API 設計與路由

### 8.1 RESTful 設計原則

系統遵循 RESTful 慣例：

| HTTP Method | 用途 | 範例 |
|------------|-----|------|
| GET | 查詢資源 | `GET /lines` - 列表<br>`GET /lines/:pid` - 單筆 |
| POST | 創建資源 | `POST /lines` - 創建新 line |
| PUT | 更新資源 | `PUT /lines/:pid` - 更新 line |
| DELETE | 刪除資源 | `DELETE /staff-users/:code/on-leaves/:id` |

### 8.2 巢狀資源路由

反映資源之間的從屬關係：

```go
// Line 的子資源
GET    /lines/:pid/products          // Line 的產品
PUT    /lines/:pid/products/:code    // 更新 Line 產品狀態

GET    /lines/:pid/contacts          // Line 的聯絡人
POST   /lines/:pid/contacts          // 新增 Line 聯絡人

GET    /lines/:pid/dialogues         // Line 的對話
POST   /lines/:pid/dialogues         // 新增對話

GET    /lines/:pid/timelines         // Line 的時間軸

// Merchant 的子資源
GET    /merchants/:code/contacts
POST   /merchants/:code/contacts
PUT    /merchants/:merchant_code/contacts/:code

GET    /merchants/:code/pricing
POST   /merchants/:code/pricing
POST   /merchants/:code/pricing/:revision/approve
```

### 8.3 分頁與篩選

使用 query parameters 實作分頁：

```go
func all(c *fiber.Ctx) (*linesPaginate, error) {
    // 關鍵字搜尋
    if keyword := c.Query("k"); len(keyword) > 0 {
        conds = append(conds, `pid LIKE ?`)
        args = append(args, strings.ToUpper(keyword)+"%")
    }

    // 按商戶篩選
    if merchantCode := c.Query("merchant_code"); len(merchantCode) > 0 {
        conds = append(conds, `merchant_code = ?`)
        args = append(args, merchantCode)
    }

    // Cursor-based pagination
    if after := c.QueryInt("after"); after > 0 {
        conds = append(conds, `id < ?`)
        args = append(args, after)
    }

    if before := c.QueryInt("before"); before > 0 {
        conds = append(conds, `id > ?`)
        args = append(args, before)
    }

    // 每頁數量
    limit := 50
    if val := c.QueryInt("limit"); val > 0 {
        limit = val
    }

    // 執行查詢
    query := `SELECT * FROM lines`
    if len(conds) > 0 {
        query += ` WHERE ` + strings.Join(conds, " AND ")
    }
    query += fmt.Sprintf(` ORDER BY id DESC LIMIT %d`, limit)

    tx.Select(&rows, tx.Rebind(query), args...)

    // 返回分頁資訊
    return &linesPaginate{
        NewestID: newestID,
        OldestID: oldestID,
        Data:     &rows,
    }, nil
}
```

**前端呼叫範例**:
```
GET /api/v1/lines?k=ABC&merchant_code=M001&after=12345&limit=20
```

### 8.4 Options Endpoints

提供下拉選單資料：

```go
// GET /lines/options
func Options(c *fiber.Ctx) error {
    rows := []lineOption{}
    db.RO().Select(&rows,
        `SELECT pid, name FROM lines
         WHERE status = 'online'
         ORDER BY name`,
    )
    return c.JSON(rows)
}

// GET /merchants/options
func Options(c *fiber.Ctx) error {
    rows := []merchantOption{}
    db.RO().Select(&rows,
        `SELECT code, name FROM merchants
         WHERE is_disabled IS false
         ORDER BY name`,
    )
    return c.JSON(rows)
}
```

**前端使用**:
```javascript
// 取得商戶選項填充下拉選單
const response = await fetch('/api/v1/merchants/options');
const merchants = await response.json();
// [{code: "M001", name: "Merchant A"}, ...]
```

---

## 9. 安全性與最佳實踐

### 9.1 安全措施清單

#### 密碼安全
```go
// 使用 bcrypt (cost 10) 加密密碼
encryptedPassword, _ := bcrypt.GenerateFromPassword([]byte(password), 10)

// 驗證時使用 constant-time 比較
if bcrypt.CompareHashAndPassword([]byte(stored), []byte(input)) != nil {
    return errInvalidPassword
}
```

#### 敏感資料遮罩
```go
// middlewares/tracker/tracker.go
var sensitivekeys = []string{"password", "old_password", "confirm_password"}

for _, k := range sensitivekeys {
    if gjson.Get(msg, k).Exists() {
        msg, _ = sjson.Set(msg, k, "REDACTED")
    }
}
```

日誌輸出：
```
INFO [12ab34cd] 127.0.0.1 <- POST /api/v1/login/crm {"username":"admin","password":"REDACTED"}
```

#### SQL Injection 防護
```go
// 使用參數化查詢
tx.Get(&row,
    `SELECT * FROM lines WHERE pid = $1`,  // ← $1 佔位符
    userInput,                              // ← 自動轉義
)

// sqlx.In 處理 IN 查詢
query, args, _ := sqlx.In(
    `SELECT * FROM lines WHERE pid IN (?)`,
    pids,  // []string{"A", "B", "C"}
)
tx.Select(&rows, tx.Rebind(query), args...)
// 最終: SELECT * FROM lines WHERE pid IN ($1, $2, $3)
```

#### XSS 防護
- 所有輸出都是 JSON，由前端框架 (React/Vue) 自動轉義
- 不直接輸出 HTML

#### CSRF 防護
```go
// 可選啟用 CSRF 保護
// app.Use(csrf.New(csrf.Config{KeyLookup: "cookie:csrf_"}))
```

#### Rate Limiting
建議在 Nginx 層級實作：
```nginx
limit_req_zone $binary_remote_addr zone=login:10m rate=5r/m;

location /api/v1/login {
    limit_req zone=login burst=3;
    proxy_pass http://backend;
}
```

### 9.2 錯誤處理最佳實踐

#### 不洩漏內部資訊

```go
// ❌ 錯誤示範
if err != nil {
    return c.JSON(fiber.Map{
        "error": err.Error(),  // 可能洩漏 SQL 語句、檔案路徑
    })
}

// ✅ 正確做法
if err != nil {
    logger.Err(errors.Wrap(err, "context"))  // 記錄完整錯誤
    return fiber.NewError(500, "Internal Server Error")  // 回傳通用訊息
}
```

#### 自訂業務錯誤

```go
var (
    errPIDExists = fiber.NewError(fiber.StatusConflict,
        "The PID has already been taken")
    errMerchantNotExist = fiber.NewError(fiber.StatusBadRequest,
        "The merchant does not exist")
)

// 直接返回，全局 ErrorHandler 會處理
if pidExists {
    return errPIDExists
}
```

### 9.3 資料庫連接池設定

```go
// 寫入庫：較少連接，避免鎖競爭
db.DB.SetMaxOpenConns(10)
db.DB.SetMaxIdleConns(5)
db.DB.SetConnMaxLifetime(time.Hour)

// 讀取庫：較多連接，提高併發
dbr.DB.SetMaxOpenConns(100)
dbr.DB.SetMaxIdleConns(50)
dbr.DB.SetConnMaxLifetime(time.Hour)
```

### 9.4 日誌與監控

#### 結構化日誌

```go
// util/logger/logger.go
func Info(args ...any) {
    log.Println(append([]any{"[INFO]"}, args...)...)
}

func Err(err error) {
    log.Println("[ERROR]", err)
}

// 使用
logger.Info("User logged in", "code:", staff.Code, "ip:", ip)
// 輸出: [INFO] User logged in code: staff001 ip: 192.168.1.1
```

#### 操作審計

所有重要操作都記錄到 `staff_oplogs`：

```go
tx.Exec(
    `INSERT INTO staff_oplogs (scope, staff_code, action, ip, source, data)
     VALUES ($1, $2, $3, $4, $5, $6)`,
    "crm",
    staff.Code,
    "line.create",  // 操作類型
    util.FiberIP(c),
    c.Get("User-Agent"),
    jsonData,  // 額外上下文
)
```

**常見 actions**:
- `login` / `logout`
- `password.change`
- `line.create` / `line.edit` / `line.status_change`
- `merchant.create` / `merchant.edit`
- `pricing.approve` / `pricing.disapprove`

---

## 10. 部署與運維

### 10.1 環境配置

#### .env 檔案

```bash
# 服務配置
LISTEN=:3000                          # 監聽地址
SECRET=your-jwt-secret-key-here       # JWT 簽名金鑰 (必須保密)
ENV=prod                              # dev/prod

# 主資料庫 (讀寫)
DB_HOST=db-primary.internal
DB_PORT=5432
DB_NAME=playace
DB_USER=playace
DB_PASSWORD=your-strong-password

# 副本資料庫 (唯讀)
DBR_HOST=db-replica.internal
DBR_PORT=5432
DBR_NAME=playace
DBR_USER=playace_readonly
DBR_PASSWORD=your-strong-password

# NATS 訊息佇列
NATS_URI=nats://nats.internal:4222
NATS_PREFIX=playace

# S3 物件儲存
S3_ENDPOINT=minio.internal:9000
S3_AWS_ACCESS_KEY_ID=your-access-key
S3_AWS_SECRET_ACCESS_KEY=your-secret-key
S3_BUCKET=playace
```

### 10.2 編譯與部署

#### Makefile 指令

```makefile
# 開發環境運行
crm-dev:
    @go run cmd/crm/main.go

messenger-dev:
    @go run cmd/messenger/main.go

# 編譯生產版本
crm-build:
    @go build -o bin/crm cmd/crm/main.go

messenger-build:
    @go build -o bin/messenger cmd/messenger/main.go

# 部署到 Staging
crm-pub-stg:
    @$(MAKE) crm-build
    @rsync -avz bin/crm user@crm-stg01:/www/crm/
    @ssh user@crm-stg01 'cd /www/crm && docker-compose restart crm'

# 部署到 Production
crm-pub-prod:
    @$(MAKE) crm-build
    @rsync -avz bin/crm user@crm-prod01:/www/crm/
    @ssh user@crm-prod01 'cd /www/crm && docker-compose restart crm'
```

#### Docker Compose 範例

```yaml
version: '3.8'

services:
  crm:
    image: golang:1.21-alpine
    container_name: crm
    working_dir: /www/crm
    command: ./bin/crm
    ports:
      - "3000:3000"
    volumes:
      - ./:/www/crm
      - ./logs:/www/crm/logs
    env_file:
      - .env
    restart: unless-stopped
    depends_on:
      - postgres
      - nats

  messenger:
    image: golang:1.21-alpine
    container_name: messenger
    working_dir: /www/crm
    command: ./bin/messenger
    ports:
      - "3001:3001"
    volumes:
      - ./:/www/crm
    env_file:
      - .env
    restart: unless-stopped
    depends_on:
      - nats

  postgres:
    image: postgres:15-alpine
    container_name: postgres
    environment:
      POSTGRES_DB: playace
      POSTGRES_USER: playace
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"

  nats:
    image: nats:latest
    container_name: nats
    ports:
      - "4222:4222"
      - "8222:8222"

  minio:
    image: minio/minio:latest
    container_name: minio
    command: server /data --console-address ":9001"
    ports:
      - "9000:9000"
      - "9001:9001"
    volumes:
      - minio_data:/data
    environment:
      MINIO_ROOT_USER: ${S3_AWS_ACCESS_KEY_ID}
      MINIO_ROOT_PASSWORD: ${S3_AWS_SECRET_ACCESS_KEY}

volumes:
  postgres_data:
  minio_data:
```

### 10.3 日誌管理

#### 日誌輪替

```go
// util/logger/logger.go
func Init(name string) {
    filename := fmt.Sprintf("logs/%s-%s.log",
        name,
        time.Now().Format("20060102"),
    )
    f, _ := os.OpenFile(filename, os.O_APPEND|os.O_CREATE|os.O_WRONLY, 0644)
    log.SetOutput(f)
}
```

每天自動創建新的日誌檔案：
```
logs/
├── crm-20250101.log
├── crm-20250102.log
└── messenger-20250101.log
```

#### 日誌清理腳本

```bash
# 保留最近 30 天的日誌
find /www/crm/logs -name "*.log" -mtime +30 -delete
```

### 10.4 健康檢查

```go
// handlers/handlers.go
func Check(c *fiber.Ctx) error {
    // 檢查資料庫連接
    if err := db.RW().Ping(); err != nil {
        return c.Status(503).SendString("Database unavailable")
    }

    return c.SendString("OK")
}
```

```yaml
# Docker healthcheck
healthcheck:
  test: ["CMD", "wget", "-q", "-O", "-", "http://localhost:3000/check"]
  interval: 30s
  timeout: 10s
  retries: 3
```

### 10.5 監控建議

#### Prometheus Metrics
可整合 `github.com/gofiber/fiber/v2/middleware/monitor`:

```go
app.Get("/metrics", monitor.New())
```

#### 關鍵指標
- Request rate (QPS)
- Response time (p50, p95, p99)
- Error rate (4xx, 5xx)
- Database connection pool usage
- Active sessions count

---

## 11. 學習路徑建議

### 11.1 新進工程師學習步驟

#### 第 1 週：環境設置與基礎理解
1. ✅ 閱讀本文件概述部分
2. ✅ 設置本地開發環境
   ```bash
   cp .env.example .env
   # 編輯 .env 設定資料庫連線
   make crm-dev
   ```
3. ✅ 使用 Postman 測試基本 API
   - 登入流程
   - 查詢 lines
   - 查詢 merchants
4. ✅ 閱讀 `cmd/crm/main.go` 理解啟動流程
5. ✅ 閱讀 `cmd/crm/router/router.go` 理解路由配置

#### 第 2 週：資料庫與業務邏輯
1. ✅ 使用 SQL client 連接資料庫，檢視表格結構
2. ✅ 理解核心資料表關聯
   - staff_users → staff_user_roles → staff_role_permissions
   - merchants → lines → line_products
3. ✅ 深入閱讀一個簡單 handler
   - `handlers/account/models.go` (登入邏輯)
4. ✅ 深入閱讀一個複雜 handler
   - `handlers/lines/models.go` (Line CRUD)
5. ✅ 嘗試修改一個小功能 (如新增一個欄位)

#### 第 3 週：進階主題
1. ✅ 理解事務處理模式
2. ✅ 理解 RBAC 權限系統
3. ✅ 學習 SSE 即時通訊機制
4. ✅ 閱讀 middleware 實作
   - `middlewares/tracker/tracker.go`
   - `handlers/crm/middlewares/middlewares.go`

#### 第 4 週：實作練習
1. ✅ 新增一個簡單的 CRUD 功能模組
2. ✅ 為新模組配置權限
3. ✅ 撰寫基本的單元測試
4. ✅ 提交 Pull Request 接受 Code Review

### 11.2 常見問題 (FAQ)

#### Q1: 為什麼使用 sqlx 而非 ORM (GORM)?
**A**:
- 更精確的 SQL 控制
- 更好的效能 (無額外抽象層)
- 更容易除錯 (直接看到執行的 SQL)
- 團隊對 SQL 熟悉度高

#### Q2: 為什麼 Line 使用 PID 而非 ID?
**A**:
- PID 是業務識別碼，有商業意義 (如 `ABC123`)
- ID 是資料庫自增 ID，僅供內部使用
- PID 可作為外部系統整合的穩定識別碼

#### Q3: 什麼時候用 db.Transaction vs db.ReadTransaction?
**A**:
- `db.Transaction()`: 有寫入操作 (INSERT/UPDATE/DELETE)
- `db.ReadTransaction()`: 只有讀取操作 (SELECT)
- ReadTransaction 使用唯讀副本，降低主庫壓力

#### Q4: 如何除錯 SQL 查詢?
**A**:
```go
query, args, _ := sqlx.In(`SELECT * FROM lines WHERE pid IN (?)`, pids)
rebindQuery := tx.Rebind(query)
fmt.Println("SQL:", rebindQuery)
fmt.Println("Args:", args)
```

#### Q5: 如何測試需要登入的 API?
**A**:
```bash
# 1. 登入取得 token
curl -X POST http://localhost:3000/api/v1/login/crm \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"password"}' \
  -c cookies.txt

# 2. 確認 OTP
curl -X POST http://localhost:3000/api/v1/login/crm/confirm \
  -H "Content-Type: application/json" \
  -d '{"otp":"123456"}' \
  -b cookies.txt \
  -c cookies.txt

# 3. 使用 session cookie 呼叫 API
curl http://localhost:3000/api/v1/lines \
  -b cookies.txt
```

### 11.3 推薦學習資源

#### Go 語言
- [Go by Example](https://gobyexample.com/)
- [Effective Go](https://go.dev/doc/effective_go)

#### Fiber 框架
- [Fiber Documentation](https://docs.gofiber.io/)

#### PostgreSQL
- [PostgreSQL Tutorial](https://www.postgresqltutorial.com/)
- [JSONB 用法](https://www.postgresql.org/docs/current/datatype-json.html)

#### 安全性
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [bcrypt 詳解](https://en.wikipedia.org/wiki/Bcrypt)

---

## 結語

PlayAce CRM 是一個設計良好、架構清晰的企業級 Go 應用程式。它展示了：

- **清晰的關注點分離**: Handler/Model/Form 三層架構
- **嚴謹的事務管理**: 確保資料一致性
- **完善的權限系統**: 基於角色的細粒度控制
- **全面的審計追蹤**: Timeline + Operation Logs
- **高效能設計**: 讀寫分離 + 連接池優化
- **安全性優先**: 2FA、密碼加密、敏感資料遮罩

作為工程師，理解這個系統不僅能幫助你快速上手專案，更能學習到企業級應用的最佳實踐。

**記住**: 程式碼會說謊，但資料庫不會。當遇到問題時，先檢查資料庫狀態，再檢視程式邏輯。

祝學習順利！

---

**文件版本**: 1.0
**最後更新**: 2025-12-08
**維護者**: Development Team
**聯絡方式**: 請透過內部 Issue Tracker 提問
