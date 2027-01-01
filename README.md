# KoreanLearn 韓文線上學習平台

[![.NET](https://img.shields.io/badge/.NET-10.0-512BD4)](https://dotnet.microsoft.com/)
[![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-MVC-512BD4)](https://docs.microsoft.com/aspnet/core/)
[![EF Core](https://img.shields.io/badge/EF%20Core-10.0-512BD4)](https://docs.microsoft.com/ef/core/)
[![SQL Server](https://img.shields.io/badge/SQL%20Server-2022-CC2927)](https://www.microsoft.com/sql-server/)

韓文線上學習平台，提供課程瀏覽、購買、沉浸式學習、測驗、字卡複習、發音練習等完整學習體驗。支援三種角色（管理員 / 教師 / 學生），採嚴格單向相依的分層架構。

## 技術

| 項目 | 技術 |
|------|------|
| 框架 | ASP.NET Core MVC (.NET 10) |
| 資料庫 | SQL Server + Entity Framework Core |
| 身份驗證 | ASP.NET Core Identity（IAuthService 封裝）+ Google / Facebook / Apple / LINE 社群登入 + 兩步驟驗證（QRCoder 產生驗證器 QR Code） |
| ORM | Entity Framework Core (Code First + Fluent API) |
| 物件映射 | Mapster |
| PDF 產生 | QuestPDF |
| 日誌 | Serilog（結構化日誌 + 檔案輪替） |
| 前端 | Bootstrap 5 + Bootstrap Icons + Quill.js + SweetAlert2 |
| 安全 | Rate Limiting + SecurityHeaders + AntiForgery + CorrelationId |

## 專案結構

```
KoreaLearn/
├── src/
│   ├── KoreanLearn.Data/            # 資料存取層
│   │   ├── Entities/                # Entity 類別（不含 Fluent API 設定）
│   │   ├── Repositories/            # Interfaces/ + Implementation/
│   │   ├── UnitOfWork/              # IUnitOfWork + UnitOfWork
│   │   ├── Migrations/              # EF Core Migrations
│   │   ├── ApplicationDbContext.cs  # Fluent API 設定（OnModelCreating）+ 軟刪除攔截 + Global Query Filter
│   │   ├── DbInitializer.cs         # 種子資料（角色 + 管理員帳號 + 課程）
│   │   └── DependencyInjection.cs   # Data 層 DI 註冊
│   ├── KoreanLearn.Service/         # 商業邏輯層
│   │   ├── Services/                # Interfaces/ + Implementation/
│   │   ├── ViewModels/              # 按功能分目錄（Admin/, Course/, Learn/, Teacher/, Identity/）
│   │   ├── Mapper/                  # Mapster Profiles（IRegister）
│   │   └── Constants/               # CacheKeys 等常數
│   ├── KoreanLearn.Library/         # 共用工具庫（Helpers, Enums）— 無框架相依
│   └── KoreanLearn.Web/             # 展示層
│       ├── Areas/                   # Admin / Teacher / Learn / Identity
│       ├── Controllers/             # 公開頁面 + Api/
│       ├── Views/                   # Razor Views + Shared Components
│       ├── Infrastructure/          # Middleware, Extensions, Services, ViewComponents
│       └── wwwroot/                 # CSS（components/, pages/）, JS（core/）, uploads
├── KoreaLearning.slnx               # 方案檔
└── CLAUDE.md                        # Claude Code 開發指引
```

### 架構分層

```
Web → Service → Data → Library（單向相依）
```

- **Web 層**只在 DI 註冊、啟動與 Identity 設定處引用 Data：`DataServiceExtensions`（DI 與 Identity 註冊）、`Program.cs`（啟動時呼叫 `DbInitializer`）、`AppUserClaimsPrincipalFactory`（Identity 的 `AppUser`）；Controller 與 View 不引用 Data
- **Web 層**不直接使用 `SignInManager`/`UserManager`，透過 `IAuthService`（Service 層）操作
- **Fluent API 設定**集中在 `ApplicationDbContext.OnModelCreating`，Entity 類別不加 DataAnnotations
- **IDbContextFactory** 用於平行查詢和背景服務
- **BaseController** 系列（`BaseController`, `AdminBaseController`, `TeacherBaseController`, `LearnBaseController`, `IdentityBaseController`）統一共用邏輯

### 三種角色

| 角色 | Area | 說明 |
|------|------|------|
| 管理員 | `/Admin` | 系統管理、用戶管理、所有課程、橫幅、系統設定 |
| 教師 | `/Teacher` | 管理自己的課程、章節、單元（委派 + 所有權驗證） |
| 學生 | `/Learn` | 學習、進度追蹤、測驗、字卡、發音練習 |

## 快速開始

### 前置需求

- .NET 10 SDK
- SQL Server

### 安裝與執行

```bash
# 從範例建立 appsettings.json，並填入 SQL Server 連線字串
cp src/KoreanLearn.Web/appsettings.example.json src/KoreanLearn.Web/appsettings.json

# 管理員帳號用環境變數設定（見下方〈管理員帳號〉）
export SeedAdmin__Email="<管理員 Email>"
export SeedAdmin__Password="<管理員密碼>"

dotnet restore
dotnet build
dotnet run --project src/KoreanLearn.Web
```

每次啟動都會自動套用尚未執行的 Migration，並建立缺少的角色、管理員帳號（有設定時）與範例資料。預設網址：`https://localhost:7101`（HTTP：`http://localhost:5154`）

社群登入（Google / Facebook / Apple / LINE）依 `appsettings.json` 的 `Authentication` 區段啟用：`ClientId`（Facebook 是 `AppId`、LINE 是 `ChannelId`）有值的才會啟用。範例檔的 `YOUR_...` 佔位值也算有值，不用的登入方式請把這個欄位留空。

### 管理員帳號

程式裡沒有預設帳號、密碼，也沒有測試帳號。管理員帳號在啟動時依下面兩個設定建立，建議用環境變數設定，不要寫進 `appsettings.json`：

| 設定 | 環境變數 | 說明 |
|------|----------|------|
| `SeedAdmin:Email` | `SeedAdmin__Email` | 管理員的 Email，也是登入帳號 |
| `SeedAdmin:Password` | `SeedAdmin__Password` | 管理員密碼，要符合下方的密碼規則 |

- 兩個都有值才會建立；少一個就略過，啟動記錄會寫一行警告。
- 只在這個 Email 還沒有帳號時建立，已經有了就不動；之後改環境變數的密碼，不會改到已建立的帳號。
- 密碼不符合規則時不會建立，啟動記錄會寫出原因。
- `appsettings.example.json` 的 `SeedAdmin` 區塊是留空的欄位，建議維持空白、改用環境變數。
- 其他帳號由使用者自行註冊。範例課程沒有指定教師，管理員可以在後台管理所有課程。

> 密碼規則：至少 6 碼、需含數字，不要求大小寫與特殊字元。
>
> Email 驗證：新註冊的帳號要先完成 Email 驗證才能登入（啟動時建立的管理員帳號已預先驗證）。
>
> 帳號鎖定：連續 5 次錯誤鎖定 5 分鐘。
>
> 新註冊用戶自動獲得 Student 角色，管理員可在後台將用戶升級為 Teacher。

## 已實作功能

| 分類 | 功能 | 說明 |
|:----:|------|------|
| **課程與教材** | 課程管理 CRUD | 課程 / 章節 / 單元，管理員與教師雙入口 |
| | 影片課程 | HTML5 video 串流播放 + 進度自動儲存 |
| | 文字教材 | Quill.js 富文字編輯器 |
| | PDF 教材 | 上傳、線上預覽與下載 |
| | 課程附件 | LessonAttachment + IFileUploadService |
| **學習與練習** | 進度追蹤 | 課程進度百分比 + 單元完成標記 |
| | 測驗系統 | 選擇題 + 填空題 + 自動計分 + QuizAttempt 紀錄 |
| | 字卡系統 | SM-2 間隔重複演算法 + 翻轉動畫 + FlashcardLog |
| | 發音練習 | Web Audio API 錄音 + 標準音檔對照 |
| | 完課證書 | 完課 + 測驗 >= 70 分，QuestPDF 輸出 |
| **商業功能** | 訂單系統 | 模擬結帳流程 |
| | 選課紀錄 | Enrollment + Subscription 雙重權限檢查 |
| | 訂閱制 | 月 / 季 / 年方案，訂閱後解鎖所有課程 |
| | 付費門禁 | 未購買 / 未訂閱無法存取課程內容 |
| **社群互動** | 討論區 | 發文 + 回覆 + 軟刪除 |
| | 儀表板 | 學生 / 教師 / 管理員三種專屬儀表板 |
| **架構設計** | 四層架構 | Web → Service → Data → Library，28 個 Entity |
| | Repository + UoW | Unit of Work + IDbContextFactory 平行查詢 |
| | BaseController | Admin / Teacher / Learn / Identity 繼承體系 |
| | 教師委派模式 | TeacherCourseService → CourseAdminService |
| | Mapster 映射 | IRegister Profile，Entity 與 ViewModel 自動轉換 |
| | 軟刪除 | ISoftDeletable + Global Query Filter + RowVersion |
| | 查詢優化 | 批次載入取代逐筆查詢，消除 N+1 |
| **身份驗證與安全** | 三角色系統 | Admin / Teacher / Student + 用戶升降級 |
| | IAuthService | 封裝 Identity 操作，Controller 不直接使用 SignInManager / UserManager |
| | Identity MVC | 從 Razor Pages 遷移至 MVC Controller |
| | 社群登入 | Google / Facebook / Apple / LINE，有設定金鑰的才啟用 |
| | 兩步驟驗證 | 驗證器 App（TOTP，QR Code 設定）或 Email 驗證碼 |
| | Email 驗證與忘記密碼 | 註冊後需驗證 Email 才能登入，可重寄驗證信、以 Email 重設密碼 |
| | 密碼安全 | PasswordHistory 歷史紀錄 |
| | Rate Limiting | auth: 10/min, api: 30/min, global: 100/min |
| | SecurityHeaders | CSP, X-Frame-Options, Cookie HttpOnly/SameSite |
| **管理與運維** | 公告 | 前台公告列表與內容頁，後台公告 CRUD、置頂、拖曳排序、附件、上架期間 |
| | 橫幅管理 | Banner CRUD |
| | 系統設定 | SystemSetting CRUD |
| | 快取 / 郵件 | ICacheService + IEmailService (SMTP) |
| | 背景服務 | 訂閱到期檢查 + 字卡複習統計 |
| | Middleware | CorrelationId 請求追蹤 + MaintenanceMode 維護模式 |
| | 健康檢查 | `/health`，檢查 SQL Server 連線（維護模式下仍可存取） |
| | 日誌 | Serilog 結構化日誌，Console + File 輪替 30 天 |
| | 共用元件 | _CourseCard、_Pagination、LearningBadge ViewComponent |
| | API 端點 | FlashcardApi、ProgressApi |
| | 前端提示 | SweetAlert2 統一確認與通知 |

## 與初期規劃不同的地方

初期規劃的 Phase 1（基礎建設）、Phase 2（核心學習功能）、Phase 3（商業與社群功能）都已實作。實作和原規劃不同、或沒有照原規劃做的地方：

- 單元沒有拆成 VideoLesson / ArticleLesson / PdfLesson 三個 Entity，而是單一 `Lesson` 依 `LessonType`（Video / Article / Pdf）使用對應欄位
- 上傳的檔案由 `FileUploadService` 存到 `wwwroot/uploads/{folder}/`（影片 `videos`、PDF `pdfs`、音檔 `audio`、封面 `covers` 等），不是 `wwwroot/videos/`
- 付費內容的權限檢查在單元層級：已選課或有有效訂閱才能看，免費試看單元、管理員與該課程的教師除外；Learn Area 本身只要求登入
- 連續學習天數：`AppUser` 有 `ConsecutiveLearningDays`、`LastLearningDate` 欄位，但目前沒有程式寫入、計算或顯示
- 後台儀表板沒有「熱門課程」，目前顯示課程數、訂單數、總收入與近期訂單
- 每日背景服務 `DailyMaintenanceService` 做的是統計待複習字卡數量（寫進日誌）與停用過期訂閱，沒有字卡到期提醒，也沒有更新連續學習天數
- 原規劃以外另外做了：Teacher Area、公告、橫幅、系統設定、社群登入、兩步驟驗證、維護模式
