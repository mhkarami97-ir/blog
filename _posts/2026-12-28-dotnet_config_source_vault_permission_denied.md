---
title: "وقتی Vault خطای permission denied می‌دهد ولی مشکل از Vault نیست"
description: "تجربه عیب‌یابی یک حادثه واقعی: سرویس .NET روی IIS در محیط Staging با خطای 403 و permission denied از Vault بالا نمی‌آمد، در حالی که روی سیستم توسعه‌دهنده درست کار می‌کرد. ریشه ماجرا یک متغیر محیطی بود که بخشی از VaultConfig را از appsettings.Staging.json override می‌کرد. در این مطلب مسیر تشخیص، روش پیدا کردن منبع واقعی هر کلید Configuration، نکات مربوط به IIS و پروسه، و چک‌لیست جلوگیری از تکرار این وضعیت را مرور می‌کنیم."
categories: [dotnet, devops, troubleshooting]
tags: [aspnetcore, configuration, environment-variables, vault, iis, permission-denied, troubleshooting]
---

## مقدمه: خطایی که همه را به سمت اشتباه فرستاد

چند روز سرویس WebApi در محیط Staging روی سرور IIS بالا نمی‌آمد. خطای استارتاپ از سمت Vault بود:

```text
permission denied
```

از نظر تیم، این خطا عجیب بود:

- نه کدی منتشر شده بود و نه کانفیگ Vault تغییر کرده بود.
- روی سیستم توسعه‌دهنده، همان برنامه با همان فایل `appsettings.Staging.json` به Vault همان محیط وصل می‌شد و درست بالا می‌آمد.
- روی خود سرور هم با مرورگر به Vault لاگین می‌شد و کانفیگ‌ها دیده می‌شدند.
- حتی وقتی کاربر Vault در `appsettings.Staging.json` به یک کاربر ادمین تغییر داده شد، باز هم خطا می‌آمد.
- مقدار `Environment` هم بررسی شد و `Staging` بود.

طبیعتاً تمرکز اولیه رفت روی خود Vault: شاید policy عوض شده، شاید توکن به IP مقید است، شاید WAF یا پروکسی جلوی درخواست را گرفته، یا شاید کتابخانه Vault از متد `LIST` استفاده می‌کند و مسدود شده است.

همه این احتمال‌ها منطقی بودند، اما هیچ‌کدام مشکل نبودند. ریشه ماجرا این بود:

> برنامه در سرور، بخشی از تنظیمات `VaultConfig` را از **متغیرهای محیطی ویندوز** می‌خواند، نه از `appsettings.Staging.json`. آن متغیرها مقدار قدیمی یا اشتباهی داشتند و چون Environment Variables در .NET اولویت بالاتری از فایل‌های JSON دارد، مقدار داخل `appsettings.Staging.json` اصلاً به برنامه نمی‌رسید.

نتیجه این شد که برنامه با یک آدرس، کاربر یا مسیر متفاوت از آنچه فکر می‌کردیم به Vault وصل می‌شد و Vault با `403 permission denied` جواب می‌داد. تغییر دادن یوزر در `appsettings` هم بی‌فایده بود، چون آن مقدار عملاً override شده بود.

در ادامه، اول توضیح می‌دهم چرا این اتفاق در .NET می‌افتد و بعد مسیر تشخیص و درس‌هایی که از این حادثه گرفتم را مرور می‌کنیم.

---

## ۱. .NET Configuration چند منبع دارد و «آخرین منبع» برنده است

در یک برنامه ASP.NET Core، `IConfiguration` یک نمای یکپارچه روی چند provider است. `WebApplication.CreateBuilder` به‌طور پیش‌فرض این منابع را به ترتیب اضافه می‌کند:

1. `appsettings.json`
2. `appsettings.{Environment}.json`
3. User Secrets (فقط در محیط Development)
4. Environment Variables
5. Command Line Arguments

هر provider که بعدتر اضافه شود، اولویت بالاتری دارد. یعنی اگر یک کلید هم در `appsettings.Staging.json` باشد و هم در متغیرهای محیطی، مقدار متغیر محیطی برنده است.

این رفتار برای محیط‌های عملیاتی خیلی مفید است؛ مثلاً می‌شود رمز Vault را بدون گذاشتن در فایل روی سرور تزریق کرد. اما همین رفتار وقتی خطرناک می‌شود که کسی متغیر محیطی قدیمی روی سرور باقی گذاشته باشد و تیم تصور کند مقدار در حال استفاده همان چیزی است که در `appsettings.Staging.json` نوشته شده.

### نام‌گذاری متغیر محیطی برای تنظیمات تودرتو

در .NET برای رسیدن به کلیدهای تودرتو در متغیر محیطی از دو زیرخط (`__`) استفاده می‌شود. مثلاً برای این ساختار:

```json
{
  "VaultConfig": {
    "VaultAddress": "https://vault.example.local/",
    "BasePath": "MyPrj/Test/WebApi",
    "MountPoint": "fts",
    "UserPassAuthInfo": {
      "UserName": "app-user",
      "Password": "***"
    }
  }
}
```

نام‌های محیطی معادل این‌ها هستند:

```text
VaultConfig__VaultAddress
VaultConfig__BasePath
VaultConfig__MountPoint
VaultConfig__UserPassAuthInfo__UserName
VaultConfig__UserPassAuthInfo__Password
```

اگر یکی از این متغیرها روی سرور تعریف شده باشد، همان مقدار جای مقدار JSON را می‌گیرد. توجه کنید که فقط وجود یک متغیر برای override کردن یک کلید کافی است؛ لازم نیست همه تنظیمات `VaultConfig` از محیط بیایند. ممکن است یک کلید از `appsettings` بیاید و کلید بعدی از Environment Variables. دقیقاً همین حالت در این حادثه دیده شد.

### چرا Consul هم نتوانست این را درست کند؟

در این پروژه، ترتیب اجرا در `ConfigurationConfigs.cs` این بود که ابتدا `ConfigureVault()` و بعد `ConfigureConsul()` صدا زده می‌شد. ضمن اینکه `VaultConfig` قبل از اضافه شدن Consul خوانده می‌شد، پس Consul هم نمی‌توانست تنظیمات Vault را override کند. اگر دنبال این هستید که «شاید Consul مقدار درست را می‌دهد»، باید بدانید ترتیب providerها و زمانی که یک Section را `Get` می‌کنید اهمیت دارد.

---

## ۲. چطور بفهمیم یک مقدار از کجا آمده؟

این مهم‌ترین بخش ماجرا بود. `IConfiguration` فقط مقدار نهایی را به ما می‌دهد، اما از `IConfigurationRoot` می‌شود فهرست providerها را دید و فهمید هر کلید از کدام منبع می‌آید.

### ۲.۱. اطلاعات پایه و فهرست providerها

در استارتاپ برنامه این اطلاعات را لاگ کردیم:

```csharp
var configRoot = (IConfigurationRoot)builder.Configuration;

Console.WriteLine("========== CONFIGURATION DEBUG ==========");
Console.WriteLine($"IsDevelopment: {builder.Environment.IsDevelopment()}");
Console.WriteLine($"Environment: {builder.Environment.EnvironmentName}");
Console.WriteLine($"ContentRoot: {builder.Environment.ContentRootPath}");
Console.WriteLine($"CurrentDirectory: {Environment.CurrentDirectory}");
Console.WriteLine($"BaseDirectory: {AppContext.BaseDirectory}");

Console.WriteLine("Registered Providers:");
foreach (var provider in configRoot.Providers)
{
    Console.WriteLine(provider.GetType().FullName);
}
```

چند نکته مهم درباره این خروجی‌ها:

- **`EnvironmentName`** نشان می‌دهد برنامه واقعاً کدام فایل `appsettings.{Environment}.json` را باید بخواند. در این حادثه `Staging` بود، پس مشکل این نبود.
- **`ContentRootPath`** پوشه‌ای است که برنامه فایل‌های JSON را نسبت به آن پیدا می‌کند.
- **`Environment.CurrentDirectory`** پوشه جاری پروسه است و می‌تواند با `ContentRoot` یکی نباشد. اگر برنامه را از جای دیگری اجرا کنید، ممکن است `appsettings*.json` پیدا نشود. این موضوع یک تله جداگانه است که در ادامه به آن برمی‌گردیم.
- **`AppContext.BaseDirectory`** پوشه‌ای است که فایل‌های خروجی برنامه در آن قرار دارند.
- فهرست providerها نشان می‌دهد چه منابعی فعال هستند؛ مثلاً `JsonConfigurationProvider` برای فایل‌های JSON و `EnvironmentVariablesConfigurationProvider` برای متغیرهای محیطی.

### ۲.۲. پیدا کردن منبع واقعی هر کلید

برای هر کلید، providerها را از آخر به اول (از بالاترین اولویت به پایین‌ترین) بررسی می‌کنیم و اولین providerی که آن کلید را دارد، منبع مؤثر است:

```csharp
var vaultSection = builder.Configuration.GetSection("VaultConfig");

foreach (var item in vaultSection.AsEnumerable())
{
    if (item.Value is null)
    {
        continue;
    }

    var source = configRoot.Providers
        .Reverse()
        .FirstOrDefault(provider => provider.TryGet(item.Key, out _));

    Console.WriteLine(
        $"Key: {item.Key} | Source: {source?.GetType().FullName ?? "unknown"}");
}
```

چرا `Reverse()` مهم است؟ چون `Providers` به ترتیب اضافه شدن برمی‌گردد و آخرین provider اولویت بیشتری دارد. اگر از ابتدا بررسی کنیم، ممکن است provider کم‌اولویت‌تر (مثلاً فایل JSON) را به اشتباه به‌عنوان منبع گزارش کنیم.

در اجرای واقعی روی سرور، خروجی چیزی شبیه این بود:

```text
Key: VaultConfig:VaultAddress | Source: Microsoft.Extensions.Configuration.EnvironmentVariables.EnvironmentVariablesConfigurationProvider
Key: VaultConfig:BasePath | Source: Microsoft.Extensions.Configuration.Json.JsonConfigurationProvider
```

یعنی یک کلید از متغیر محیطی آمده بود و کلید دیگر از فایل JSON. همین یک خط ثابت کرد که ریشه مشکل، Vault نیست؛ برنامه اصلاً مقادیر مورد انتظار ما را نخوانده بود.

> **هشدار امنیتی:** در کد موقت اولیه، مقدار `Value` هم همراه کلید چاپ می‌شد. این کار برای بررسی سریع وسوسه‌کننده است، اما می‌تواند رمز عبور Vault یا Token را در لاگ‌ها، کنسول و فایل‌های diagnosing بیندازد. در نمونه امن بالا فقط منبع هر کلید چاپ می‌شود. اگر لازم است مقدار را ببینید، حتماً برای کلیدهای حساسی مثل `Password` و `Token` آن را ماسک کنید:

```csharp
var key = item.Key;
var isSensitive = key.EndsWith("Password", StringComparison.OrdinalIgnoreCase)
               || key.EndsWith("Token", StringComparison.OrdinalIgnoreCase)
               || key.EndsWith("Secret", StringComparison.OrdinalIgnoreCase);

var displayValue = isSensitive ? "***" : item.Value;
```

این کدها و لاگ‌های تشخیصی هم موقت هستند و قبل از انتشار نهایی باید حذف شوند؛ لاگ کردن Configuration در هر بار بالا آمدن برنامه، هم نویز ایجاد می‌کند و هم ریسک امنیتی دارد.

### دیدن خروجی Console وقتی برنامه زیر IIS اجرا می‌شود

یک نکته مهم که در همان مسیر بررسی به آن رسیدیم: وقتی برنامه زیر IIS اجرا می‌شود، `Console.WriteLine` لزوماً جایی قابل مشاهده نیست؛ مخصوصاً اگر برنامه در همان استارتاپ خطا بدهد و بالا نیاید، ممکن است هیچ لاگی نبینیم. برای دیدن خروجی Console و خطاهای Startup باید **stdout logging** را در `web.config` فعال کنیم.

فایل `web.config` کنار خروجی برنامه را باز کنید و مقدار `stdoutLogEnabled` را `true` کنید:

```xml
<aspNetCore processPath=".\YourApp.exe"
            stdoutLogEnabled="true"
            stdoutLogFile=".\logs\stdout"
            hostingModel="InProcess">
</aspNetCore>
```

اگر برنامه با `dotnet` و DLL اجرا می‌شود، `processPath` و `arguments` فعلی را تغییر ندهید و فقط دو ویژگی مربوط به لاگ را تنظیم کنید:

```xml
<aspNetCore processPath="dotnet"
            arguments=".\YourApp.dll"
            stdoutLogEnabled="true"
            stdoutLogFile=".\logs\stdout"
            hostingModel="InProcess">
</aspNetCore>
```

نکات اجرایی:

1. ASP.NET Core Module (ANCM) خروجی Console و خطاهای Startup را در فایل‌هایی با الگوی `logs\stdout_<تاریخ و ساعت>_<ProcessId>.log` ذخیره می‌کند؛ مثلاً `stdout_20261228112000_1234.log`.
2. پوشه `logs` کنار `web.config` باید قابل نوشتن باشد. به هویت Application Pool (مثلاً `IIS APPPOOL\YourAppPoolName`) روی این پوشه دسترسی `Modify` بدهید.
3. Application Pool را Recycle کنید، سایت را باز کنید تا برنامه اجرا شود، سپس جدیدترین فایل `stdout_*.log` را باز کنید.
4. `stdout logging` فقط برای عیب‌یابی موقت است؛ بعد از پیدا کردن مشکل آن را به `stdoutLogEnabled="false"` برگردانید.
5. این لاگ‌ها ممکن است شامل اطلاعات حساس باشند؛ قبل از ارسال یا نگه‌داری آن‌ها رمزها و Tokenها را حذف کنید.

با فعال بودن این گزینه، همان لاگ‌های تشخیصی بخش ۲ (مثل `Environment`، `ContentRoot` و منبع هر کلید `VaultConfig`) را می‌شود از فایل خواند، حتی وقتی برنامه زیر IIS در حال بالا آمدن است یا در استارتاپ خطا می‌دهد.

---

## ۳. متغیر محیطی از کجا آمده بود؟ سرور ویندوز و IIS چند جای مختلف دارد

وقتی فهمیدیم مقدار از Environment Variables می‌آید، سؤال بعدی این بود که «کدام متغیر محیطی؟» در ویندوز و IIS چند منبع مختلف برای متغیرهای محیطی وجود دارد:

1. **System Environment Variables**: متغیرهای سطح سیستم که برای همه کاربران و سرویس‌ها قابل مشاهده است.
2. **User Environment Variables**: متغیرهای مربوط به یک حساب کاربری خاص. برنامه‌ای که تحت هویت دیگری اجرا می‌شود، لزوماً این متغیرها را نمی‌بیند.
3. **Application Pool Identity**: سرویس IIS معمولاً تحت هویت Application Pool اجرا می‌شود؛ مثلاً `IIS APPPOOL\FundGatewayStaging`. این هویت با کاربری که به سرور RDP می‌زنید یکی نیست.
4. **`web.config`**: بخش `<environmentVariables>` در `web.config` می‌تواند متغیر محیطی تزریق کند.
5. **پروسه والد یا تنظیمات IIS**: در بعضی سناریوها متغیر از پروسه‌ای که برنامه را اجرا کرده یا تنظیمات دیگری که در IIS تعریف شده به ارث می‌رسد.

برای بررسی، این موارد را روی سرور چک کنید:

```powershell
# متغیرهای سطح سیستم
[Environment]::GetEnvironmentVariables("Machine")

# متغیرهای سطح کاربر
[Environment]::GetEnvironmentVariables("User")

# بررسی یک متغیر مشخص در سطح سیستم و کاربر
[Environment]::GetEnvironmentVariable("VaultConfig__UserName", "Machine")
[Environment]::GetEnvironmentVariable("VaultConfig__UserName", "User")

# همه متغیرهای محیطی پروسه فعلی (از داخل خود برنامه یا یک PowerShell که با همان هویت اجرا شده)
Get-ChildItem Env: | Where-Object Name -like "VaultConfig__*"
```

> توجه: این دستورهای PowerShell مقدار متغیر را برای حساب کاربری‌ای نشان می‌دهند که PowerShell با آن اجرا شده است؛ نه لزوماً حساب Application Pool. برای دیدن Environment واقعی پروسه IIS باید به همان پروسه نگاه کنید یا از داخل خود برنامه چاپش کنید.

داخل خود برنامه هم می‌شود این‌ها را دید:

```csharp
Console.WriteLine($"Process user: {Environment.UserName}");
Console.WriteLine($"Machine: {Environment.MachineName}");
foreach (System.Collections.DictionaryEntry entry in Environment.GetEnvironmentVariables())
{
    var key = entry.Key?.ToString();
    if (key is not null && key.StartsWith("VaultConfig__", StringComparison.OrdinalIgnoreCase))
    {
        Console.WriteLine($"{key} = {(key.Contains("Password", StringComparison.OrdinalIgnoreCase) ? "***" : entry.Value)}");
    }
}
```

نکات مهمی که در این حادثه یاد گرفتیم:

- اگر متغیر محیطی را در User Variables حذف کنید، ممکن است سرویس IIS همچنان آن را ببیند، چون Application Pool Identity همان کاربر نیست.
- صرفاً **Recycle** کردن Application Pool همیشه کافی نیست. برای اعمال قطعی تغییرات متغیرهای محیطی، سرویس یا Application Pool را کامل **Stop/Start** کنید (یا در صورت نیاز سرور را ری‌استارت کنید) و دوباره بررسی کنید که پروسه جدید چه Environment دارد.
- برای دیدن Environment واقعی پروسه در حال اجرا، می‌توانید با **Process Explorer** (یا ابزارهای مشابه) به پروسه `w3wp.exe` نگاه کنید. دیدن Environment داخل خود برنامه هم مطمئن‌ترین راه است، چون همان چیزی است که .NET می‌خواند.

### چرا `iisreset` مشکل را حل نکرد ولی ری‌استارت سرور حل کرد؟

این اتفاق با توجه به چیزی که تا اینجا بررسی کردیم، قابل توضیح است. محتمل‌ترین علت این بود که **Environment مربوط به پروسه‌های IIS بعد از حذف User Environment Variable به‌روز نشده بود**.

وقتی ویندوز بوت می‌شود، متغیرهای محیطی در اختیار پروسه‌های مختلف قرار می‌گیرند و هر پروسه Environment خود را هنگام ایجاد شدن از پروسه والد به ارث می‌برد:

```text
Windows Boot
    │
    ├── Environment Variables
    │
    ├── Services
    │
    ├── WAS (Windows Process Activation Service)
    │      │
    │      └── w3wp.exe
    │             │
    │             └── ASP.NET Core Application
    │
    └── IIS Application Pool
```

در IIS اجرای برنامه معمولاً زنجیره‌ای از پروسه‌هاست:

```text
services.exe → WAS → w3wp.exe → dotnet.exe یا EXE برنامه
```

وقتی User Environment Variable را حذف کردیم:

1. مقدار از Registry حذف شد.
2. پروسه‌هایی که قبلاً Environment را دریافت کرده بودند، همچنان نسخه قبلی آن را داشتند.
3. `iisreset` سرویس‌های IIS را Restart می‌کند، اما الزاماً همه پروسه‌های مرتبط و والدهای آن‌ها را با Environment تازه ایجاد نمی‌کند.
4. با Restart کامل ویندوز، پروسه‌های زیرساختی از ابتدا ساخته شدند و Environment جدید را دریافت کردند.

اگر یک پروسه والد هنوز Environment قدیمی را داشته باشد، پروسه فرزند (`w3wp.exe` و برنامه ASP.NET Core) هم می‌تواند همان مقادیر قدیمی را به ارث ببرد؛ حتی اگر متغیر در Registry دیگر وجود نداشته باشد. به همین دلیل برنامه بعد از `iisreset` هم همچنان مقدار قدیمی را از `EnvironmentVariablesConfigurationProvider` می‌خواند.

**راه‌حل بدون ری‌استارت کامل سرور:** بعد از تغییر Environment Variable این مراحل را انجام دهید:

1. Application Pool را Stop کنید.
2. مطمئن شوید `w3wp.exe` مربوط به آن Pool کاملاً متوقف شده است.
3. اگر پروسه‌های مرتبط باقی مانده‌اند، آن‌ها را بررسی و متوقف کنید.
4. سرویس `WAS` را بررسی کنید و در صورت نیاز Restart کنید. توجه کنید که Restart سرویس WAS می‌تواند روی همه Application Poolهای IIS اثر بگذارد؛ پس در سرور عملیاتی با احتیاط این کار را انجام دهید.
5. Application Pool را دوباره Start کنید.
6. از داخل پروسه جدید تأیید کنید که منبع `VaultConfig` حالا همان چیزی است که انتظار دارید.

> **نکته فنی:** نمی‌توان صرفاً از روی موفقیت بعد از Restart ویندوز نتیجه قطعی گرفت که حتماً WAS محیط قدیمی را نگه داشته است. اما با توجه به این‌که متغیر از User Variables حذف شد، مقدار در پروسه باقی ماند و بعد از Restart کامل مشکل رفع شد، این فرضیه قوی‌ترین توضیح فعلی است.

---

## ۴. چرا خطای Vault `permission denied` گمراه‌کننده بود؟

خطای `403 Forbidden` از Vault در حالت کلی می‌تواند دلایل مختلفی داشته باشد:

- کاربر یا رمز عبور اشتباه (البته در `userpass` خیلی وقت‌ها خطای اعتبارنامه `400` با پیام `invalid username or password` می‌دهد).
- توکن معتبر نیست یا منقضی شده است.
- سیاست‌ها (policy) دسترسی لازم به مسیر را نمی‌دهند.
- توکن به محدوده IP خاصی مقید شده (`CIDR-bound`) و IP مبدأ سرور تغییر کرده است.
- یک WAF، پروکسی یا Load Balancer در مسیر، درخواست را رد می‌کند.
- جلوی Vault یک Vault Proxy باشد که هدر `X-Vault-Request: true` را لازم دارد.
- در KV نسخه ۲، کتابخانه `VaultSharp.Extensions.Configuration` برای پیدا کردن کلیدها به‌طور پیش‌فرض یک درخواست `LIST` روی مسیر `metadata` می‌زند. اگر دسترسی `list` روی `metadata` وجود نداشته باشد، خطای 403 می‌گیریم. این رفتار با پارامتر `AlwaysAddTrailingSlashToBasePath` که پیش‌فرضش `true` است کنترل می‌شود.

همین تعداد زیاد، باعث شد در روزهای اول به دنبال دلایل سمت Vault و شبکه برویم. اما وقتی تغییر دادن کاربر در `appsettings` هیچ تأثیری نداشت و با مرورگر از همان سرور می‌شد Vault را دید، باید به یک احتمال جدی‌تر فکر می‌کردیم: **شاید برنامه اصلاً با کانفیگ مورد انتظار ما به Vault وصل نمی‌شود.**

برای تشخیص سریع در چنین شرایطی، این موارد کمک می‌کند:

1. **لاگ واقعی برنامه**: متن کامل exception و آدرس/مسیری که برنامه اجرا را با آن صدا می‌زند بررسی شود.
2. **منبع هر کلید Configuration**: همان روش بخش ۲ همین مطلب. قبل از هر چیز ثابت کنید برنامه چه مقداری را در کدام پارامترها دارد.
3. **مقایسه با تست مستقیم**: با `curl` یا CLI والت، از همان سرور و با همان کاربر، صحت دسترسی‌ها و درخواست‌ها را جدا تست کنید.
4. **Audit Log خود Vault**: اگر درخواست ناموفق در audit log باشد، خود Vault رد کرده و می‌توان `remote_address`، مسیر و دلیل را دید. اگر درخواست اصلاً در audit log نباشد، یعنی یک واسط (WAF/پروکسی/LB) یا مشکل DNS/شبکه مانع رسیدن درخواست به Vault شده است.
5. **مقایسه `LIST` و `GET ...?list=true`**: اگر `LIST` بلاک شود ولی `GET` کار کند، احتمالاً یک middlebox متد `LIST` را نمی‌پذیرد. بدنه پاسخ هم مهم است: پاسخ Vault معمولاً JSON با `errors` است، در حالی که یک WAF ممکن است HTML برگرداند.

در این حادثه، همین بررسی‌ها نشان داد که برنامه با کانفیگ مؤثری متفاوت از `appsettings.Staging.json` اجرا می‌شود و Vault در واقع به درخواستِ برنامه‌ای که مقدار اشتباه را داشت، پاسخ 403 می‌داد.

---

## ۵. تله جداگانه: Working Directory، ContentRoot و اجرای EXE از Explorer

در مسیر بررسی، یک نکته دیگر هم مطرح شد که ارزشمند است: چند بار برنامه مستقیماً از پوشه خروجی اجرا می‌شد؛ یک بار درست کار می‌کرد و بار دیگر `VaultConfig` را `null` می‌گرفت.

دلیلش تفاوت بین این سه مفهوم است:

| مفهوم | توضیح |
| --- | --- |
| `CurrentDirectory` | پوشه جاری پروسه؛ وقتی EXE را از جای دیگری اجرا کنید می‌تواند متفاوت باشد |
| `ContentRootPath` | پوشه‌ای که ASP.NET Core فایل‌های `appsettings*.json` را نسبت به آن پیدا می‌کند |
| `AppContext.BaseDirectory` | پوشه‌ای که فایل‌های باینری برنامه در آن قرار دارند |

وقتی یک EXE را با جست‌وجو در Windows Explorer اجرا می‌کنید، ممکن است پوشه جاری با پوشه فایل EXE یکی نباشد. در نتیجه برنامه `appsettings.Staging.json` را پیدا نمی‌کند و کانفیگ خالی یا `null` می‌شود.

برای جلوگیری از این وضعیت در برنامه‌های ASP.NET Core می‌توان ContentRoot را صریح مشخص کرد:

```csharp
var builder = WebApplication.CreateBuilder(new WebApplicationOptions
{
    Args = args,
    ContentRootPath = AppContext.BaseDirectory
});
```

این مورد علت اصلی حادثه IIS نبود، اما نشان می‌دهد چرا «یک بار اجرا شد، یک بار نشد» می‌تواند یک علامت مهم درباره محل پیدا کردن فایل‌های Configuration باشد.

---

## ۶. راه‌حل و جمع‌بندی

مشکل اصلی این بود که یک یا چند متغیر محیطی روی سرور، مقدار `VaultConfig` را از `appsettings.Staging.json` override می‌کردند. راه‌حل درست هم این نیست که فقط `appsettings.Staging.json` را تغییر دهیم؛ چون تا وقتی آن متغیر محیطی روی سرور وجود دارد، همچنان برنده است.

کارهایی که باید انجام شود:

1. متغیرهای محیطی مربوط به `VaultConfig` را روی سرور، در همان هویت و پروسه‌ای که برنامه اجرا می‌شود پیدا کنید.
2. بررسی کنید هر متغیر از کجا آمده: System Variables، User Variables، `web.config`، تنظیمات IIS یا پروسه والد.
3. یا مقدار متغیرها را اصلاح کنید تا با محیط Staging یکی شود، یا متغیرهای قدیمی و اشتباه را حذف کنید و منبع اصلی را `appsettings.Staging.json` (یا سیستم مدیریت کانفیگ مورد نظر) قرار دهید.
4. Application Pool یا سرویس را کامل Stop/Start کنید و مطمئن شوید پروسه جدید (`w3wp.exe`) اجرا شده است. اگر مقدار قدیمی همچنان دیده شد، احتمالاً یک پروسه والد مثل WAS هنوز Environment قبلی را دارد؛ در این حالت Restart سرویس WAS یا در نهایت Restart سرور را در نظر بگیرید.
5. با لاگ موقت بررسی کنید که منبع همه کلیدهای `VaultConfig` حالا همان چیزی است که انتظار دارید: `JsonConfigurationProvider` برای فایل JSON یا منبع مدیریت‌شده انتخابی شما.
6. بعد از تأیید، کدهای تشخیصی موقت را حذف کنید و لاگ‌های حساس را از سیستم پاک کنید.

---

## ۷. چک‌لیست جلوگیری از تکرار این وضعیت

### برای تیم توسعه

- هنگام طراحی Configuration، مشخص کنید هر تنظیم از کدام منبع خوانده می‌شود و اولویت منابع را مستند کنید.
- از خواندن یک بخش Configuration در چند جای مختلف با ترتیب‌های متفاوت پرهیز کنید، یا حداقل ترتیب providerها را بررسی و تست کنید.
- در لاگ‌های خطا (به‌ویژه در تست) فقط **نام provider / منبع** هر کلید را ثبت کنید، نه مقدار حساس.
- تست کنید که اگر یک متغیر محیطی کلید مهمی را override کرد، برنامه رفتار قابل انتظاری داشته باشد. بهتر است در استارتاپ خطای واضح بدهد تا با کانفیگ ناقص یا اشتباه بالا بیاید.

### برای تیم DevOps و سرور

- یک منبع حقیقت برای هر محیط انتخاب کنید. اگر رمزها را با متغیر محیطی تزریق می‌کنید، بقیه فیلدهای همان Section را هم به‌صورت مستند از همان‌جا یا از فایل مدیریت کنید تا ناهماهنگی ایجاد نشود.
- قبل از تحویل سرور، متغیرهای System/User مربوط به برنامه را بررسی و مستند کنید.
- بدانید برنامه تحت کدام Application Pool Identity اجرا می‌شود و متغیرهای محیطی آن با حساب کاربری شما یکی نیست.
- بعد از تغییر متغیر محیطی، فقط Recycle نکنید؛ Stop/Start کامل Application Pool را انجام دهید و مطمئن شوید پروسه قدیمی `w3wp.exe` از بین رفته است. اگر هنوز مقدار قدیمی در پروسه دیده شد، به Restart شدن WAS (با درنظرگرفتن اثر آن روی سایر سایت‌ها) یا Restart سرور فکر کنید.
- در `web.config` دنبال `<environmentVariables>` بگردید؛ متغیر محیطی فقط در فایل `appsettings` نباید باشد.

### برای عیب‌یابی Vault

- قبل از تغییر policy یا دسترسی، ابتدا مطمئن شوید برنامه واقعاً با همان آدرس، مسیر، کاربر و رمز مورد انتظار درخواست می‌زند.
- Audit log والت را چک کنید تا بفهمید درخواست به Vault رسیده یا نه.
- در مورد کتابخانه `VaultSharp.Extensions.Configuration` به یاد داشته باشید که دسترسی `list` روی مسیر `metadata` برای لیست کردن کلیدها لازم است و پیش‌فرض آن استفاده از `LIST` است. اگر این متد در محیط شما مسدود است، تست `GET ...?list=true` می‌تواند کمک کند.
- پاسخ‌های 403 را با یکدیگر مقایسه کنید: JSON بدنه پاسخ، هدر `Server`، گواهی TLS و DNS مقصد می‌تواند نشان دهد پاسخ از خود Vault است یا از یک واسط در مسیر.

---

## ۸. نتیجه‌گیری

این حادثه یک درس مهم درباره **قابل مشاهده بودن منبع Configuration** داشت. خطای `permission denied` از Vault یک علامت بود، نه لزوماً محل مشکل. تا وقتی فقط به مقدار نهایی فکر می‌کردیم، دنبال تغییرات policy و شبکه و WAF می‌گشتیم؛ اما وقتی دیدیم یک کلید از JSON و کلید بعدی از متغیرهای محیطی می‌آید، همه چیز روشن شد.

سه جمله‌ای که از این تجربه نگه می‌دارم:

1. «روی سیستم من کار می‌کند» وقتی متغیرهای محیطی در میان هستند، شاهد قوی‌ای نیست.
2. قبل از عیب‌یابی سرویس مقصد، منبع واقعی هر کلید Configuration را در همان پروسه و همان هویت بررسی کنید.
3. مقادیر حساس را هرگز در لاگ چاپ نکنید؛ نام کلید و نام provider برای تشخیص کافی است.
