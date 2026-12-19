---
title: "پیکربندی Vault در .NET با متغیرهای محیطی؛ تفکیک Business و Secret و بارگذاری خودکار"
description: "روش استفاده از HashiCorp Vault در پروژه‌های .NET با VaultSharp.Extensions.Configuration: مدیریت متغیرهای محیطی، تفکیک تنظیمات Business و Secret، احراز هویت UserPass و Token، بارگذاری مجدد خودکار و نمونه ConfigMap."
categories: [dotnet, security, devops]
tags: [vault, dotnet, configuration, secrets-management, userpass, vaultsharp, configmap, env]
---

در مطلب قبلی ([استفاده از Vault بجای AppSetting در .Net](/posts/use_vault_net/)) یک روش ساده برای خواندن تنظیمات از Vault با `VaultSharp.Extensions.Configuration` دیدیم. اما وقتی پروژه بزرگ‌تر می‌شود، چند مسئله جدی پیش می‌آید:

- تنظیمات عادی برنامه (Business) و اطلاعات محرمانه (Secret) باید از هم جدا شوند و هر کدام مسیر و دسترسی جداگانه داشته باشند.
- آدرس سرور، نام Mount و روش احراز هویت نباید داخل `appsettings.json` هاردکد شوند؛ چون بین محیط‌ها (Development، Beta، Production) متفاوت‌اند.
- بعضی محیط‌ها فقط `Username/Password` دارند و بعضی فقط `Token`.
- باید بتوان بدون ری‌استارت کردن سرویس، تغییرات Vault را دریافت کرد.

در این نوشته یک پیاده‌سازی کامل و قابل استفاده را مرور می‌کنیم که همه‌ی این موارد را با **متغیرهای محیطی** مدیریت می‌کند. کد به دو بخش تقسیم شده است: کلاس ثابت‌های نام متغیرها و کلاس Extension برای اتصال Vault به `IHostBuilder`.

## پیش‌نیازها

- یک سرور HashiCorp Vault با موتور **KV نسخه ۲**
- فعال بودن Auth Method از نوع `userpass` (یا Token)
- پکیج `VaultSharp.Extensions.Configuration` در پروژه

```bash
dotnet add package VaultSharp.Extensions.Configuration
```

> نکته: این پکیج روی VaultSharp ساخته شده و از KV2 پشتیبانی می‌کند. طبق مستندات آن، مسیر خواندن هر کلید به شکل `{mount}/{basePath}` است و برای تشخیص تغییرات، نسخه‌ی متادیتای کلید را بررسی می‌کند؛ پس کاربر Vault باید علاوه بر `data` به `metadata` هم دسترسی خواندن داشته باشد.

## بخش اول: تعریف نام متغیرهای محیطی

به‌جای پراکنده‌کردن رشته‌های `"VAULT_..."` در کد، همه‌ی نام‌ها در یک کلاس `static` با کامنت‌های مستند جمع شده‌اند. این کار از غلط املایی جلوگیری می‌کند و مرجع واحدی برای مستندسازی و تنظیمات Deployment می‌سازد.

```csharp
namespace Common.Vault;

internal static class VaultEnvironmentVariables
{
    // ==========================================
    // Common Vault Configuration
    // ==========================================

    // آدرس سرور Vault
    // [Required] اگر آدرس اختصاصی Business و Secret تنظیم نشده باشد.
    public const string Address = "VAULT_ADDR";

    // نام KV Mount Point اصلی
    // [Required] برای پروژه: amsv2
    public const string ProjectRootKey = "VAULT_PROJECT_ROOT_KEY";

    // مسیر اصلی تنظیمات برنامه در Vault
    // [Required] اگر BasePath اختصاصی تعریف نشده باشد.
    // مثال: AssetManagement/fund-hub/backofficetwin/Appsetings
    public const string BasePath = "VAULT_BASEPATH";

    // نام Auth Method Mount پیش‌فرض
    // [Optional] مقدار پیش‌فرض: userpass
    public const string Mount = "VAULT_MOUNT";

    // توکن احراز هویت قدیمی
    // [Legacy] فقط برای سازگاری با تنظیمات قبلی
    public const string Secret = "VAULT_SECRET";

    // نام کاربری احراز هویت قدیمی
    // [Legacy] فقط برای سازگاری با تنظیمات قبلی
    public const string Username = "VAULT_USERNAME";

    // رمز عبور احراز هویت قدیمی
    // [Legacy] فقط برای سازگاری با تنظیمات قبلی
    public const string Password = "VAULT_PASSWORD";

    // ==========================================
    // Business Configuration
    // ==========================================

    // آدرس اختصاصی Vault برای Business
    // [Optional] در صورت عدم تنظیم، از VAULT_ADDR استفاده می‌شود.
    public const string BusinessAddress = "VAULT_BUSINESS_ADDR";

    // نام KV Mount Point اختصاصی Business
    // [Optional] در صورت عدم تنظیم، از VAULT_PROJECT_ROOT_KEY استفاده می‌شود.
    public const string BusinessMount = "VAULT_BUSINESS_MOUNT";

    // مسیر تنظیمات Business
    // [Optional] در صورت عدم تنظیم، از VAULT_BASEPATH استفاده می‌شود.
    public const string BusinessBasePath = "VAULT_BUSINESS_BASEPATH";

    // نام Auth Method Mount برای Business
    // [Optional] مقدار پیش‌فرض: userpass
    public const string BusinessAuthMount = "VAULT_BUSINESS_AUTH_MOUNT";

    // نام کاربری احراز هویت Business
    // [Required] در صورت استفاده از روش UserPass
    public const string BusinessUsername = "VAULT_BUSINESS_USERNAME";

    // رمز عبور احراز هویت Business
    // [Required] در صورت استفاده از روش UserPass
    public const string BusinessPassword = "VAULT_BUSINESS_PASSWORD";

    // توکن احراز هویت Business
    // [Alternative] جایگزین Username و Password
    public const string BusinessToken = "VAULT_BUSINESS_TOKEN";

    // ==========================================
    // Secret Configuration
    // ==========================================

    // آدرس اختصاصی Vault برای Secret
    // [Optional] در صورت عدم تنظیم، از VAULT_ADDR استفاده می‌شود.
    public const string SecretAddress = "VAULT_SECRET_ADDR";

    // نام KV Mount Point اختصاصی Secret
    // [Optional] در صورت عدم تنظیم، از VAULT_PROJECT_ROOT_KEY استفاده می‌شود.
    public const string SecretMount = "VAULT_SECRET_MOUNT";

    // مسیر تنظیمات Secret
    // [Optional] پیش‌فرض: secrets/{VAULT_BASEPATH}
    public const string SecretBasePath = "VAULT_SECRET_BASEPATH";

    // نام Auth Method Mount برای Secret
    // [Optional] مقدار پیش‌فرض: userpass
    public const string SecretAuthMount = "VAULT_SECRET_AUTH_MOUNT";

    // نام کاربری احراز هویت Secret
    // [Optional] در صورت عدم تنظیم، احراز هویت Business استفاده می‌شود.
    public const string SecretUsername = "VAULT_SECRET_USERNAME";

    // رمز عبور احراز هویت Secret
    // [Optional] در صورت عدم تنظیم، احراز هویت Business استفاده می‌شود.
    public const string SecretPassword = "VAULT_SECRET_PASSWORD";

    // توکن احراز هویت Secret
    // [Alternative] برای احراز هویت مستقل Secret
    // در صورت عدم تنظیم، احراز هویت Business استفاده می‌شود.
    public const string SecretToken = "VAULT_SECRET_TOKEN";

    // ==========================================
    // General Options
    // ==========================================

    // اجازه اتصال بدون اعتبارسنجی Certificate
    // [Optional] مقدار پیش‌فرض: false
    public const string Insecure = "VAULT_INSECURE";

    // فعال‌سازی بررسی تغییرات تنظیمات Vault
    // [Optional] مقدار پیش‌فرض: false
    public const string ReloadOnChange = "VAULT_RELOAD_ONCHANGE";

    // فاصله زمانی بررسی تغییرات برحسب ثانیه
    // [Optional] مقدار پیش‌فرض: 180
    public const string Interval = "VAULT_INTERVAL";

    // ==========================================
    // Default Values
    // ==========================================

    // نام پیش‌فرض Auth Method
    public const string DefaultAuthMount = "userpass";

    // پیشوند مسیر تنظیمات محرمانه
    public const string DefaultSecretPathPrefix = "secrets";

    // فاصله پیش‌فرض بررسی تغییرات
    public const int DefaultReloadInterval = 180;
}
```

### سه گروه تنظیمات

| گروه | کاربرد | متغیرها |
|---|---|---|
| Common | مقادیر پایه که Business و Secret از آن‌ها ارث می‌برند | `VAULT_ADDR`، `VAULT_PROJECT_ROOT_KEY`، `VAULT_BASEPATH`، `VAULT_MOUNT` |
| Business | تنظیمات عادی برنامه (غیرحساس یا کم‌حساس) | `VAULT_BUSINESS_*` |
| Secret | اطلاعات محرمانه با مسیر و دسترسی جداگانه | `VAULT_SECRET_*` |
| General | رفتار اتصال و Reload | `VAULT_INSECURE`، `VAULT_RELOAD_ONCHANGE`، `VAULT_INTERVAL` |
| Legacy | سازگاری با تنظیمات قدیمی | `VAULT_USERNAME`، `VAULT_PASSWORD`، `VAULT_SECRET` |

## بخش دوم: کلاس Extension برای اتصال به Vault

این کلاس یک Extension روی `IHostBuilder` تعریف می‌کند که دو Configuration Provider به سیستم اضافه می‌کند: یکی برای Business و یکی برای Secret. همچنین در صورت فعال بودن Reload، سرویس `VaultChangeWatcher` را ثبت می‌کند.

```csharp
using System.Security.Authentication;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using VaultSharp.Extensions.Configuration;
using VaultSharp.V1.AuthMethods;
using VaultSharp.V1.AuthMethods.Token;
using VaultSharp.V1.AuthMethods.UserPass;

namespace Common.Vault;

public static class VaultConfigurationExtensions
{
    public static void AddVaultConfigurations(this IHostBuilder hostBuilder)
    {
        ArgumentNullException.ThrowIfNull(hostBuilder);

        var businessAuthMethod = CreateBusinessAuthMethod();
        var secretAuthMethod = CreateSecretAuthMethod(businessAuthMethod);

        var reloadOnChange = GetBoolean(VaultEnvironmentVariables.ReloadOnChange);

        hostBuilder.ConfigureAppConfiguration((_, configuration) =>
        {
            AddBusinessConfiguration(configuration, businessAuthMethod);
            AddSecretConfiguration(configuration, secretAuthMethod);
        });

        if (reloadOnChange)
        {
            hostBuilder.ConfigureServices((_, services) => { services.AddHostedService<VaultChangeWatcher>(); });
        }
    }

    private static void AddBusinessConfiguration(IConfigurationBuilder configuration, IAuthMethodInfo authMethod)
    {
        var address = GetEnvironmentVariable(
            VaultEnvironmentVariables.BusinessAddress,
            GetRequiredEnvironmentVariable(VaultEnvironmentVariables.Address));

        var basePath = GetEnvironmentVariable(
            VaultEnvironmentVariables.BusinessBasePath,
            GetRequiredEnvironmentVariable(VaultEnvironmentVariables.BasePath));

        var mountPoint = GetEnvironmentVariable(
            VaultEnvironmentVariables.BusinessMount,
            GetRequiredEnvironmentVariable(VaultEnvironmentVariables.ProjectRootKey));

        configuration.AddVaultConfiguration(
            () => CreateVaultOptions(address, authMethod),
            basePath,
            mountPoint);
    }

    private static void AddSecretConfiguration(IConfigurationBuilder configuration, IAuthMethodInfo authMethod)
    {
        var address = GetEnvironmentVariable(
            VaultEnvironmentVariables.SecretAddress,
            GetRequiredEnvironmentVariable(VaultEnvironmentVariables.Address));

        var basePath = GetEnvironmentVariable(
            VaultEnvironmentVariables.SecretBasePath,
            $"{VaultEnvironmentVariables.DefaultSecretPathPrefix}/{GetRequiredEnvironmentVariable(VaultEnvironmentVariables.BasePath)}");

        var mountPoint = GetEnvironmentVariable(
            VaultEnvironmentVariables.SecretMount,
            GetRequiredEnvironmentVariable(VaultEnvironmentVariables.ProjectRootKey));

        configuration.AddVaultConfiguration(
            () => CreateVaultOptions(address, authMethod),
            basePath,
            mountPoint);
    }

    private static IAuthMethodInfo CreateBusinessAuthMethod()
    {
        var authMount = GetEnvironmentVariable(
            VaultEnvironmentVariables.BusinessAuthMount,
            GetEnvironmentVariable(VaultEnvironmentVariables.Mount, VaultEnvironmentVariables.DefaultAuthMount));

        return CreateAuthMethod(
            authMount,
            VaultEnvironmentVariables.BusinessUsername,
            VaultEnvironmentVariables.BusinessPassword,
            VaultEnvironmentVariables.BusinessToken,
            VaultEnvironmentVariables.Username,
            VaultEnvironmentVariables.Password,
            VaultEnvironmentVariables.Secret);
    }

    private static IAuthMethodInfo CreateSecretAuthMethod(IAuthMethodInfo businessAuthMethod)
    {
        var authMount = GetEnvironmentVariable(
            VaultEnvironmentVariables.SecretAuthMount,
            GetEnvironmentVariable(VaultEnvironmentVariables.Mount, VaultEnvironmentVariables.DefaultAuthMount));

        return CreateAuthMethod(
            authMount,
            VaultEnvironmentVariables.SecretUsername,
            VaultEnvironmentVariables.SecretPassword,
            VaultEnvironmentVariables.SecretToken,
            fallbackAuthMethod: businessAuthMethod);
    }

    private static IAuthMethodInfo CreateAuthMethod(
        string authMount,
        string usernameKey,
        string passwordKey,
        string tokenKey,
        string? legacyUsernameKey = null,
        string? legacyPasswordKey = null,
        string? legacyTokenKey = null,
        IAuthMethodInfo? fallbackAuthMethod = null)
    {
        var username = GetEnvironmentVariable(usernameKey);
        var password = GetEnvironmentVariable(passwordKey);

        if (string.IsNullOrWhiteSpace(username) &&
            string.IsNullOrWhiteSpace(password) &&
            legacyUsernameKey is not null &&
            legacyPasswordKey is not null)
        {
            username = GetEnvironmentVariable(legacyUsernameKey);
            password = GetEnvironmentVariable(legacyPasswordKey);
        }

        if (!string.IsNullOrWhiteSpace(username) || !string.IsNullOrWhiteSpace(password))
        {
            if (string.IsNullOrWhiteSpace(username) || string.IsNullOrWhiteSpace(password))
            {
                throw new AuthenticationException($"Both '{usernameKey}' and '{passwordKey}' must be provided.");
            }

            return new UserPassAuthMethodInfo(authMount, username, password);
        }

        var token = GetEnvironmentVariable(tokenKey);

        if (string.IsNullOrWhiteSpace(token) && legacyTokenKey is not null)
        {
            token = GetEnvironmentVariable(legacyTokenKey);
        }

        if (!string.IsNullOrWhiteSpace(token))
        {
            return new TokenAuthMethodInfo(token);
        }

        if (fallbackAuthMethod is not null)
        {
            return fallbackAuthMethod;
        }

        throw new AuthenticationException($"Vault authentication configuration for '{usernameKey}' is invalid.");
    }

    private static VaultOptions CreateVaultOptions(string address, IAuthMethodInfo authMethod)
    {
        return new VaultOptions(
            vaultAddress: address,
            authMethod: authMethod,
            insecureConnection: GetBoolean(VaultEnvironmentVariables.Insecure),
            reloadOnChange: GetBoolean(VaultEnvironmentVariables.ReloadOnChange),
            reloadCheckIntervalSeconds: GetInteger(VaultEnvironmentVariables.Interval, VaultEnvironmentVariables.DefaultReloadInterval));
    }

    private static string GetRequiredEnvironmentVariable(string name)
    {
        var value = Environment.GetEnvironmentVariable(name);

        if (string.IsNullOrWhiteSpace(value))
        {
            throw new InvalidOperationException($"Environment variable '{name}' is not configured.");
        }

        return value;
    }

    private static string GetEnvironmentVariable(string name, string? defaultValue = null)
    {
        var value = Environment.GetEnvironmentVariable(name);

        return string.IsNullOrWhiteSpace(value)
            ? defaultValue ?? string.Empty
            : value;
    }

    private static bool GetBoolean(string name, bool defaultValue = false)
    {
        var value = Environment.GetEnvironmentVariable(name);

        if (string.IsNullOrWhiteSpace(value))
        {
            return defaultValue;
        }

        if (!bool.TryParse(value, out var result))
        {
            throw new InvalidOperationException($"Environment variable '{name}' must be a valid boolean.");
        }

        return result;
    }

    private static int GetInteger(string name, int defaultValue)
    {
        var value = Environment.GetEnvironmentVariable(name);

        if (string.IsNullOrWhiteSpace(value))
        {
            return defaultValue;
        }

        if (!int.TryParse(value, out var result) || result <= 0)
        {
            throw new InvalidOperationException($"Environment variable '{name}' must be a positive integer.");
        }

        return result;
    }
}
```

## منطق کد چگونه کار می‌کند؟

### ۱. دو Provider مستقل روی یک Host

متد `AddVaultConfigurations` ابتدا احراز هویت Business و Secret را می‌سازد و سپس در `ConfigureAppConfiguration` دو بار `AddVaultConfiguration` را صدا می‌زند:

- **Business** روی مسیر `{VAULT_BUSINESS_BASEPATH}` (یا `{VAULT_BASEPATH}`) در Mount مشخص‌شده.
- **Secret** روی مسیر `{VAULT_SECRET_BASEPATH}` و اگر تنظیم نشده باشد، به‌صورت خودکار `secrets/{VAULT_BASEPATH}`.

چون Provider مربوط به Secret بعد از Business اضافه می‌شود، اگر کلیدی در هر دو وجود داشته باشد، **مقدار Secret بر Business غلبه می‌کند** (رفتار استاندارد ترتیب Providerها در .NET Configuration).

### ۲. اولویت‌بندی آدرس، Mount و BasePath

هر مقدار اختصاصی (Business یا Secret) اول بررسی می‌شود و اگر خالی بود، از مقدار مشترک استفاده می‌شود:

```text
Business Address  ← VAULT_BUSINESS_ADDR  ← VAULT_ADDR
Business Mount    ← VAULT_BUSINESS_MOUNT ← VAULT_PROJECT_ROOT_KEY
Business BasePath ← VAULT_BUSINESS_BASEPATH ← VAULT_BASEPATH

Secret Address    ← VAULT_SECRET_ADDR    ← VAULT_ADDR
Secret Mount      ← VAULT_SECRET_MOUNT   ← VAULT_PROJECT_ROOT_KEY
Secret BasePath   ← VAULT_SECRET_BASEPATH ← secrets/{VAULT_BASEPATH}
```

اگر مقدار مشترک هم تنظیم نشده باشد، برنامه با خطای واضح `InvalidOperationException` متوقف می‌شود؛ یعنی خطای پیکربندی زودتر از اجرای سرویس مشخص می‌شود.

### ۳. زنجیره‌ی احراز هویت

متد `CreateAuthMethod` به ترتیب زیر تصمیم می‌گیرد:

1. اگر `Username` و `Password` اختصاصی تنظیم شده باشند، از `UserPassAuthMethodInfo` استفاده می‌کند.
2. اگر فقط یکی از آن‌ها تنظیم شده باشد، خطای `AuthenticationException` می‌دهد (چون UserPass بدون هر دو کار نمی‌کند).
3. اگر هیچ‌کدام تنظیم نشده باشند و `Token` موجود باشد، از `TokenAuthMethodInfo` استفاده می‌کند.
4. برای Business، در نبود مقادیر جدید به متغیرهای Legacy (`VAULT_USERNAME`/`VAULT_PASSWORD`/`VAULT_SECRET`) برمی‌گردد.
5. برای Secret، اگر هیچ اعتبارنامه‌ی مستقلی تنظیم نشده باشد، همان احراز هویت Business را استفاده می‌کند.

این یعنی ساده‌ترین حالت این است که فقط یک بار `VAULT_BUSINESS_USERNAME` و `VAULT_BUSINESS_PASSWORD` را تنظیم کنید و Secret هم از همان استفاده کند؛ اما اگر Secret باید با کاربر و Policy جداگانه‌ای خوانده شود، می‌توانید `VAULT_SECRET_USERNAME` و `VAULT_SECRET_PASSWORD` (یا `VAULT_SECRET_TOKEN`) را جدا تنظیم کنید.

### ۴. بارگذاری مجدد خودکار

اگر `VAULT_RELOAD_ONCHANGE=true` باشد:

- در `VaultOptions` مقدار `reloadOnChange` فعال می‌شود.
- سرویس Hosted `VaultChangeWatcher` ثبت می‌شود.
- هر `VAULT_INTERVAL` ثانیه (پیش‌فرض ۱۸۰) تغییرات Vault بررسی می‌شود.

برای استفاده از مقادیر به‌روز در سرویس‌ها، الگوهای `IOptionsSnapshot` یا `IOptionsMonitor` را به کار ببرید؛ سرویس‌هایی که مقدار را یک بار در Constructor می‌خوانند، تغییرات را نمی‌بینند.

## استفاده در Program.cs

چون Extension روی `IHostBuilder` است، در مدل مینیمال ASP.NET Core کافی است قبل از `Build` روی `builder.Host` صدا زده شود:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Host.AddVaultConfigurations();

var app = builder.Build();
app.Run();
```

نکته‌ی مهم: کد مقادیر را مستقیم از `Environment.GetEnvironmentVariable` می‌خواند، نه از `IConfiguration`. پس متغیرها باید واقعاً در محیط پردازش (Process) وجود داشته باشند؛ یعنی از طریق `launchSettings.json`، Docker، Kubernetes یا ابزار Deployment تزریق شوند.

## نمونه‌ی تنظیمات محیطی (ConfigMap)

نمونه‌ی زیر متغیرها را برای یک Worker در محیط Beta تعریف می‌کند:

```yaml
configs:
  - name: vault-env
    configType: configMap
    mountType: env
    data:
      VAULT_ADDR: "https://betavault.local:8200"
      VAULT_PROJECT_ROOT_KEY: "company"
      VAULT_BASEPATH: "My/Prj/Worker/AppSettings"
      VAULT_SECRET_BASEPATH: "secrets/My/Prj/Worker/AppSettings"
      VAULT_MOUNT: "userpass"
      VAULT_USERNAME: "vault-viewer"
      VAULT_PASSWORD: "pass"
      VAULT_INSECURE: "true"
      VAULT_INTERVAL: "1800"
      ASPNETCORE_ENVIRONMENT: "Beta"
```

در این نمونه:

- Mount اصلی `company` است و هر دو مسیر Business و Secret زیر آن قرار دارند.
- احراز هویت با متغیرهای Legacy (`VAULT_USERNAME`/`VAULT_PASSWORD`) تنظیم شده که برای Business به‌عنوان Fallback عمل می‌کند و Secret هم همان را به ارث می‌برد.
- `VAULT_INSECURE=true` برای سرور Beta با Certificate خودامضا لازم است.
- `VAULT_INTERVAL=1800` فاصله‌ی بررسی تغییرات را نیم ساعت می‌کند، اما توجه کنید که بدون `VAULT_RELOAD_ONCHANGE=true` این مقدار اثری ندارد و Watcher ثبت نمی‌شود.

> هشدار امنیتی: رمز عبور را در ConfigMap معمولی (که به‌صورت متن ساده در کلاستر ذخیره می‌شود) قرار ندهید. این مقادیر را در Secret کلاستر یا سیستم مدیریت Secret نگه دارید و فقط به‌صورت متغیر محیطی تزریق کنید. مقدار `VAULT_INSECURE=true` را هم فقط در محیط‌های غیرProduction با Certificate خودامضا فعال کنید.

## آماده‌سازی سمت Vault

### ۱. فعال‌سازی KV نسخه ۲ روی Mount پروژه

```bash
vault secrets enable -path=company -version=2 kv
```

### ۲. فعال‌سازی UserPass و ساخت کاربر

```bash
vault auth enable userpass

vault write auth/userpass/users/vault-viewer \
  password='pass' \
  policies='worker-read'
```

### ۳. نوشتن تنظیمات Business و Secret

```bash
vault kv put company/My/Prj/Worker/AppSettings \
  SomeOption="value" \
  AnotherOption="value2"

vault kv put company/secrets/My/Prj/Worker/AppSettings \
  ApiKey="..." \
  JwtSigningKey="..."
```

داده‌ی هر مسیر در Vault باید یک JSON object باشد. برای کلیدهای تودرتو (مثل بخش `Jwt` در `appsettings.json`) می‌توانید همان ساختار تودرتو را در JSON قرار دهید؛ این پکیج ساختار تودرتو را به کلیدهای Configuration تبدیل می‌کند:

```json
{
  "Jwt": {
    "SigningKey": "...",
    "Issuer": "..."
  },
  "ApiKey": "..."
}
```

### ۴. Policy با کمترین دسترسی

کاربر فقط باید به `data` و `metadata` مسیرهای موردنیاز دسترسی خواندن داشته باشد. دسترسی به `metadata` برای بررسی تغییرات (Reload) لازم است:

```hcl
path "company/data/My/Prj/Worker/AppSettings" {
  capabilities = ["read"]
}

path "company/metadata/My/Prj/Worker/AppSettings" {
  capabilities = ["read"]
}

path "company/data/secrets/My/Prj/Worker/AppSettings" {
  capabilities = ["read"]
}

path "company/metadata/secrets/My/Prj/Worker/AppSettings" {
  capabilities = ["read"]
}
```

## خطاهای رایج و راه‌حل

| پیام خطا | علت | راه‌حل |
|---|---|---|
| `Environment variable 'VAULT_ADDR' is not configured.` | متغیر مشترک یا اختصاصی آدرس تنظیم نشده | `VAULT_ADDR` یا `VAULT_BUSINESS_ADDR`/`VAULT_SECRET_ADDR` را تنظیم کنید |
| `Both '...USERNAME' and '...PASSWORD' must be provided.` | فقط یکی از نام کاربری یا رمز تنظیم شده | هر دو را تنظیم کنید یا به‌جای آن Token بدهید |
| `Environment variable 'VAULT_INSECURE' must be a valid boolean.` | مقدار غیر از `true`/`false` | مقدار را `true` یا `false` بگذارید |
| `Environment variable 'VAULT_INTERVAL' must be a positive integer.` | مقدار صفر، منفی یا غیرعددی | یک عدد صحیح مثبت مثل `180` بگذارید |
| خطای Certificate / TLS | سرور Vault گواهی خودامضا دارد | در محیط غیرProduction مقدار `VAULT_INSECURE=true` را تنظیم کنید |
| خطای 403 هنگام خواندن | Policy کاربر مسیر را پوشش نمی‌دهد | دسترسی `read` روی `data` و `metadata` همان مسیر را اضافه کنید |
| تغییرات Vault اعمال نمی‌شود | `VAULT_RELOAD_ONCHANGE` فعال نیست یا سرویس مقدار را یک بار خوانده | Reload را فعال کنید و از `IOptionsMonitor`/`IOptionsSnapshot` استفاده کنید |

## جمع‌بندی

این ساختار سه مزیت اصلی دارد:

1. **پیکربندی بدون کد**: تغییر آدرس، Mount، مسیر یا روش احراز هویت فقط با تغییر متغیرهای محیطی انجام می‌شود.
2. **تفکیک Business از Secret**: هر گروه مسیر، Mount و حتی اعتبارنامه‌ی مستقل دارد و می‌توان دسترسی‌ها را با Policy دقیق محدود کرد.
3. **سازگاری و انعطاف**: متغیرهای Legacy و Fallback باعث می‌شوند مهاجرت از تنظیمات قبلی بدون شکستن سرویس‌های موجود انجام شود.

اگر می‌خواهید امنیت را یک قدم بالاتر ببرید، به‌جای `UserPass` با رمز ثابت، از روش‌های مبتنی بر Token کوتاه‌عمر یا AppRole استفاده کنید و رمزها را از ConfigMap به Secret کلاستر منتقل کنید.
