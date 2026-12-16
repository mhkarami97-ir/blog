---
title: "دستورهای SET در SQL Server و دام‌های تراکنش در ‎.NET"
description: "مرور دستورهای SET، مواردی که Rollback نمی‌شوند و معادل آن‌ها در ‎.NET"
categories: [SQL Server, .NET]
tags: [sql-server, transaction, xact-abort, ef-core, dotnet, performance]
mermaid: true
---

بیشتر ما ابتدای Stored Procedureها چند دستور `SET` می‌نویسیم، گاهی هم فقط از روی عادت. اما همین چند خط می‌توانند تعیین کنند که داده ناقص ذخیره شود یا نه، و حتی چرا یک کوئری در SSMS سریع و در برنامه کند است.

در این نوشته ابتدا دستورهای `SET` را مرور می‌کنیم، سپس سراغ مواردی می‌رویم که برخلاف انتظار Rollback نمی‌شوند و در پایان معادل آن‌ها را در ‎.NET می‌بینیم.

## دامنه‌ی اثر دستور SET

دستور `SET` رفتار **Session جاری** را تغییر می‌دهد.

- مقداری که داخل Stored Procedure یا Trigger تنظیم شود، پس از خروج به حالت قبل برمی‌گردد.
- در `sp_executesql` نیز تغییر فقط تا پایان همان Batch داخلی اعتبار دارد.
- دو گزینه‌ی `ANSI_NULLS` و `QUOTED_IDENTIFIER` در Procedure از تنظیم زمان ساخت آن گرفته می‌شوند.

## فهرست دستورهای SET

### اجرای کوئری

| دستور | کاربرد |
|---|---|
| `NOCOUNT` | حذف پیام تعداد رکوردها |
| `ROWCOUNT` | محدود کردن تعداد رکوردهای پردازش‌شده |
| `ARITHABORT` | توقف هنگام سرریز یا تقسیم بر صفر |
| `ARITHIGNORE` | حذف پیام خطای محاسباتی |
| `NUMERIC_ROUNDABORT` | خطا هنگام از دست رفتن دقت |
| `NOEXEC` | کامپایل بدون اجرا |
| `PARSEONLY` | بررسی Syntax |
| `FMTONLY` | دریافت Metadata (منسوخ) |
| `QUERY_GOVERNOR_COST_LIMIT` | سقف هزینه‌ی تخمینی |
| `TEXTSIZE` | سقف حجم داده‌های بزرگ در خروجی |
| `RESULT_SET_CACHING` | کش خروجی (فقط Azure Synapse) |

### تراکنش و قفل

| دستور | کاربرد |
|---|---|
| `XACT_ABORT` | لغو کل تراکنش هنگام خطای اجرا |
| `TRANSACTION ISOLATION LEVEL` | سطح ایزوله‌سازی |
| `IMPLICIT_TRANSACTIONS` | شروع خودکار تراکنش |
| `REMOTE_PROC_TRANSACTIONS` | تراکنش توزیع‌شده (منسوخ) |
| `LOCK_TIMEOUT` | حداکثر انتظار برای Lock |
| `DEADLOCK_PRIORITY` | اولویت هنگام Deadlock |

### استاندارد ANSI

| دستور | کاربرد |
|---|---|
| `ANSI_DEFAULTS` | تنظیم گروهی گزینه‌های ANSI |
| `ANSI_NULLS` | رفتار مقایسه با `NULL` |
| `ANSI_NULL_DFLT_ON` و `ANSI_NULL_DFLT_OFF` | پیش‌فرض Nullable بودن ستون |
| `ANSI_PADDING` | نگهداری فاصله‌ها و صفرهای انتهایی |
| `ANSI_WARNINGS` | هشدارها و خطاهای استاندارد |

### آمار و Execution Plan

| دستور | کاربرد |
|---|---|
| `STATISTICS IO` | تعداد Readها |
| `STATISTICS TIME` | زمان CPU و اجرا |
| `STATISTICS XML` و `STATISTICS PROFILE` | پلن واقعی |
| `SHOWPLAN_XML`، `SHOWPLAN_ALL` و `SHOWPLAN_TEXT` | پلن تخمینی بدون اجرا |
| `FORCEPLAN` | حفظ ترتیب Join مطابق متن کوئری |

### تاریخ و سایر موارد

| دستور | کاربرد |
|---|---|
| `DATEFIRST` | اولین روز هفته |
| `DATEFORMAT` | ترتیب روز، ماه و سال |
| `LANGUAGE` | زبان Session |
| `IDENTITY_INSERT` | درج دستی مقدار Identity |
| `QUOTED_IDENTIFIER` | معنای دابل‌کوتیشن |
| `CONCAT_NULL_YIELDS_NULL` | نتیجه‌ی الحاق با `NULL` |
| `CURSOR_CLOSE_ON_COMMIT` | بستن Cursor هنگام Commit |
| `CONTEXT_INFO` | نگهداری داده‌ی باینری در Session |
| `OFFSETS` | موقعیت کلیدواژه‌ها |
| `FIPS_FLAGGER` | بررسی انطباق با FIPS |

## XACT_ABORT؛ مهم‌ترین گزینه برای تراکنش

در حالت `OFF`، برخی خطاها فقط همان دستور را لغو می‌کنند و اجرا ادامه می‌یابد.

```sql
SET XACT_ABORT OFF;

DROP TABLE IF EXISTS #Test;
CREATE TABLE #Test (Id INT PRIMARY KEY);

BEGIN TRANSACTION;
    INSERT INTO #Test (Id) VALUES (1);
    INSERT INTO #Test (Id) VALUES (1); -- PK violation
    INSERT INTO #Test (Id) VALUES (3);
COMMIT TRANSACTION;

SELECT Id FROM #Test; -- 1, 3
```

الگویی که برای Procedureهای تغییردهنده‌ی داده پیشنهاد می‌کنم چنین است:

```sql
CREATE OR ALTER PROCEDURE dbo.ChangeOrderStatus
    @OrderId INT,
    @Status  TINYINT
AS
BEGIN
    SET NOCOUNT ON;
    SET XACT_ABORT ON;

    BEGIN TRY
        BEGIN TRANSACTION;

        UPDATE dbo.Orders
        SET Status = @Status
        WHERE Id = @OrderId;

        INSERT INTO dbo.OrderHistory (OrderId, Status)
        VALUES (@OrderId, @Status);

        COMMIT TRANSACTION;
    END TRY
    BEGIN CATCH
        IF XACT_STATE() <> 0
            ROLLBACK TRANSACTION;

        THROW;
    END CATCH
END;
```

```mermaid
flowchart TD
    A[BEGIN TRANSACTION] --> B[اجرای دستورها]
    B --> C{خطا رخ داد؟}
    C -- خیر --> D[COMMIT]
    C -- بله --> E[CATCH]
    E --> F[ROLLBACK]
    F --> G[THROW]
```

`TRY...CATCH` همه‌چیز را پوشش نمی‌دهد. هنگام Timeout سمت برنامه، بلوک `CATCH` اجرا نمی‌شود. خطای کامپایل در همان سطح اجرا نیز به آن نمی‌رسد. همچنین `RAISERROR` برخلاف `THROW` از `XACT_ABORT` پیروی نمی‌کند.

## چه چیزهایی Rollback نمی‌شوند؟

### مقدار Identity و Sequence

عددی که مصرف شده باشد، با `ROLLBACK` برنمی‌گردد. بنابراین وجود فاصله در شماره‌ها طبیعی است. اگر به شماره‌گذاری بدون فاصله نیاز دارید (مانند شماره‌ی فاکتور رسمی)، باید سازوکار جداگانه‌ای طراحی کنید.

### متغیرها و Table Variable

```sql
DECLARE @Logs TABLE (Message NVARCHAR(100));
DECLARE @Counter INT = 0;

BEGIN TRANSACTION;
    INSERT INTO @Logs (Message) VALUES (N'Started');
    SET @Counter = 1;
ROLLBACK TRANSACTION;

SELECT Message FROM @Logs; -- Started
SELECT @Counter;           -- 1
```

همین ویژگی برای نگهداری Log خطا مفید است: داده را در Table Variable بریزید و پس از Rollback در جدول اصلی ذخیره کنید. توجه داشته باشید که Temporary Table (با علامت `#`) برخلاف Table Variable، Rollback می‌شود.

### اثرات بیرون از دیتابیس

فایلی که ساخته شده، درخواست HTTP ارسال‌شده، پیامی که در Message Broker منتشر شده یا دستوری که با `xp_cmdshell` اجرا شده است، با لغو تراکنش برنمی‌گردد. برای هماهنگی دیتابیس و Message Broker از الگوی **Outbox** استفاده کنید.

### تنظیمات Session

`ROLLBACK` مقدار دستورهای `SET` را به حالت قبل برنمی‌گرداند.

## نکات تراکنش

### تراکنش تو در تو واقعی نیست

```sql
BEGIN TRANSACTION;     -- @@TRANCOUNT = 1
    BEGIN TRANSACTION; -- @@TRANCOUNT = 2
    COMMIT;            -- @@TRANCOUNT = 1, nothing is durable yet
ROLLBACK;              -- everything is rolled back
```

`COMMIT` داخلی فقط شمارنده را کم می‌کند، اما `ROLLBACK` بدون نام، کل تراکنش را لغو می‌کند. برای بازگشت بخشی از کار باید از `SAVE TRANSACTION` استفاده کرد. در حالتی که تراکنش غیرقابل Commit شده باشد (`XACT_STATE() = -1`)، بازگشت به Savepoint ممکن نیست.

### IMPLICIT_TRANSACTIONS

با روشن بودن این گزینه، دستورهایی مانند `INSERT` و `UPDATE` خودشان تراکنشی باز می‌کنند که تا `COMMIT` صریح باز می‌ماند. فراموش کردن آن به معنای نگه داشته شدن Lockها و در نهایت از دست رفتن تغییرات است.

### دستورهای غیرمجاز

دستورهایی مانند `ALTER DATABASE`، `CREATE DATABASE` و `BACKUP` را نمی‌توان داخل تراکنش صریح اجرا کرد. در مقابل، `TRUNCATE TABLE` برخلاف تصور رایج قابل Rollback است.

## دام‌های سایر گزینه‌ها

### ARITHABORT و کندی در برنامه

مقدار پیش‌فرض این گزینه در SSMS برابر `ON` و در `SqlClient` برابر `OFF` است. در نتیجه برای یک کوئری، دو پلن جداگانه در Cache ساخته می‌شود و ممکن است برنامه پلن نامناسبی داشته باشد که در SSMS دیده نمی‌شود. ریشه‌ی مشکل معمولاً **Parameter Sniffing** است و تغییر `ARITHABORT` آن را حل نمی‌کند؛ فقط برای بازتولید مشکل، در SSMS آن را `OFF` کنید.

### ROWCOUNT

این گزینه فقط `SELECT` را محدود نمی‌کند و روی `UPDATE` و `DELETE` هم اثر دارد. برای محدودسازی، `TOP` انتخاب بهتری است.

### ANSI_WARNINGS

خاموش کردن آن باعث می‌شود رشته‌های بلند بدون خطا بریده شوند. توصیه می‌شود روشن بماند.

### LOCK_TIMEOUT

پایان مهلت انتظار (خطای 1222) در حالت `XACT_ABORT OFF` تراکنش را لغو نمی‌کند.

### IDENTITY_INSERT

در هر Session تنها برای یک جدول می‌تواند روشن باشد و در `INSERT` باید نام ستون‌ها را ذکر کرد.

### DATEFIRST و LANGUAGE

خروجی `DATEPART(WEEKDAY, ...)` و تفسیر تاریخ متنی به این تنظیمات وابسته است. تاریخ را همیشه به‌صورت پارامتر از نوع تاریخ ارسال کنید.

### ایندکس‌های خاص

برای Filtered Index، Indexed View و ایندکس روی Computed Column، گزینه‌هایی مانند `ANSI_NULLS`، `QUOTED_IDENTIFIER` و `ANSI_PADDING` باید درست تنظیم شده باشند؛ در غیر این صورت تغییر داده با خطا روبه‌رو می‌شود.

## معادل‌ها و تفاوت‌ها در ‎.NET

| در SQL Server | در ‎.NET | نکته |
|---|---|---|
| `XACT_ABORT` | معادل مستقیم ندارد | پیش‌فرض `OFF` است |
| `ISOLATION LEVEL` | `BeginTransaction(IsolationLevel)` | پیش‌فرض `TransactionScope` برابر `Serializable` است |
| `LOCK_TIMEOUT` | `CommandTimeout` مشابه نیست | اولی انتظار Lock و دومی زمان اجرای Command است |
| `NOCOUNT` | خروجی `ExecuteNonQuery` | با `ON` مقدار `-1` برمی‌گردد |
| `DEADLOCK_PRIORITY` | معادل مستقیم ندارد | خطای 1205 را با Retry مدیریت کنید |

### تراکنش در EF Core

یک بار فراخوانی `SaveChanges` خودش تراکنشی است. برای چند مرحله، تراکنش صریح لازم است. کلاس زیر (مناسب ‎.NET 6 و 8) این کار را همراه با Retry متمرکز می‌کند:

```csharp
public interface ITransactionRunner
{
    Task ExecuteAsync(
        Func<CancellationToken, Task> operation,
        CancellationToken cancellationToken = default);
}

public sealed class EfTransactionRunner<TContext> : ITransactionRunner
    where TContext : DbContext
{
    private readonly TContext _context;

    public EfTransactionRunner(TContext context) => _context = context;

    public Task ExecuteAsync(
        Func<CancellationToken, Task> operation,
        CancellationToken cancellationToken = default)
    {
        var strategy = _context.Database.CreateExecutionStrategy();

        return strategy.ExecuteAsync(async token =>
        {
            // A retry must not reuse entities tracked by the failed attempt
            _context.ChangeTracker.Clear();

            await using var transaction =
                await _context.Database.BeginTransactionAsync(token);

            await operation(token);

            await transaction.CommitAsync(token);
        }, cancellationToken);
    }
}
```

تمام خواندن‌ها و تغییرها باید داخل `operation` انجام شوند. اگر ارتباط دقیقاً هنگام Commit قطع شود، نتیجه نامشخص است؛ بنابراین عملیات حساس را Idempotent طراحی کنید.

اگر داخل تراکنش، خطای `SaveChanges` را `catch` کنید و ادامه دهید، تغییرات مراحل قبلی قابل Commit می‌مانند. EF Core به کمک Savepoint فقط مرحله‌ی ناموفق را برمی‌گرداند. با فعال بودن MARS این Savepoint ساخته نمی‌شود.

### اعمال SET روی تمام Connectionها

```csharp
public sealed class SessionOptionsInterceptor : DbConnectionInterceptor
{
    private const string Script = "SET XACT_ABORT ON;";

    public override void ConnectionOpened(
        DbConnection connection,
        ConnectionEndEventData eventData)
    {
        using var command = CreateCommand(connection);
        command.ExecuteNonQuery();
    }

    public override async Task ConnectionOpenedAsync(
        DbConnection connection,
        ConnectionEndEventData eventData,
        CancellationToken cancellationToken = default)
    {
        await using var command = CreateCommand(connection);
        await command.ExecuteNonQueryAsync(cancellationToken);
    }

    private static DbCommand CreateCommand(DbConnection connection)
    {
        var command = connection.CreateCommand();
        command.CommandText = Script;

        return command;
    }
}
```

```csharp
services.AddDbContext<AppDbContext>(options => options
    .UseSqlServer(connectionString)
    .AddInterceptors(new SessionOptionsInterceptor()));
```

این روش به ازای هر بار باز شدن Connection یک رفت‌وبرگشت اضافه دارد. در مسیرهای حساس به Performance، نوشتن `SET` داخل خود Procedure گزینه‌ی بهتری است.

### Connection Pool و Isolation Level

هنگام استفاده‌ی مجدد از Connection، بیشتر تنظیمات Session بازنشانی می‌شوند، اما **Isolation Level** ممکن است از درخواست قبلی باقی بماند. اگر سطح خاصی برایتان مهم است، آن را صریح مشخص کنید.

### TransactionScope

```csharp
var options = new TransactionOptions
{
    IsolationLevel = IsolationLevel.ReadCommitted,
    Timeout = TransactionManager.DefaultTimeout
};

using var scope = new TransactionScope(
    TransactionScopeOption.Required,
    options,
    TransactionScopeAsyncFlowOption.Enabled);

await repository.SaveAsync(order, cancellationToken);

scope.Complete();
```

- بدون `AsyncFlowOption.Enabled` استفاده از `await` داخل Scope مشکل‌ساز می‌شود.
- باز کردن چند Connection ممکن است تراکنش را توزیع‌شده کند. ‎.NET Framework 4.6.2 از آن پشتیبانی می‌کند، ‎.NET 6 خیر و از ‎.NET 7 به بعد تنها در Windows و با فعال‌سازی صریح ممکن است.
- `using var` بالا به C# 8 نیاز دارد. در پروژه‌ی ‎.NET Framework 4.6.2 با تنظیمات پیش‌فرض، از بلوک `using (...)` استفاده کنید.

## چک‌لیست پایانی

1. ابتدای Procedureهای تغییردهنده‌ی داده `SET NOCOUNT ON` و `SET XACT_ABORT ON` بنویسید.
2. در `CATCH` ابتدا `ROLLBACK` و سپس `THROW` کنید.
3. تراکنش را کوتاه نگه دارید و داخل آن سرویس خارجی صدا نزنید.
4. روی پیوستگی شماره‌های Identity حساب نکنید.
5. در ‎.NET، `Commit` را فقط در انتهای مسیر موفق قرار دهید.
6. رفتار خطاها را روی نسخه‌ی SQL Server خودتان آزمایش کنید.
