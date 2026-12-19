---
title: "پیکربندی Vault در .NET با متغیرهای محیطی؛ تفکیک Business و Secret و بارگذاری خودکار"
description: "روش استفاده از HashiCorp Vault در پروژه‌های .NET با VaultSharp.Extensions.Configuration: نگاشت نام متغیرهای محیطی از values.yaml و VAULT_NAMES_JSON، تفکیک تنظیمات Business و Secret، احراز هویت UserPass و Token، بارگذاری مجدد خودکار و نمونه ConfigMap."
categories: [dotnet, security, devops]
tags: [vault, dotnet, configuration, secrets-management, userpass, vaultsharp, configmap, env, kubernetes, argocd]
---

در مطلب قبلی ([استفاده از Vault بجای AppSetting در .Net](/posts/use_vault_net/)) یک روش ساده برای خواندن تنظیمات از Vault با `VaultSharp.Extensions.Configuration` دیدیم. اما وقتی پروژه بزرگ‌تر می‌شود، چند مسئله جدی پیش می‌آید:

- تنظیمات عادی برنامه (Business) و اطلاعات محرمانه (Secret) باید از هم جدا شوند و هر کدام مسیر و دسترسی جداگانه داشته باشند.
- آدرس سرور، نام Mount و روش احراز هویت نباید داخل کد هاردکد شوند؛ چون بین محیط‌ها (Development، Beta، Production) متفاوت‌اند.
- بعضی محیط‌ها فقط `Username/Password` دارند و بعضی فقط `Token`.
- باید بتوان بدون ری‌استارت کردن سرویس، تغییرات Vault را دریافت کرد.

در این نوشته یک پیاده‌سازی کامل و قابل استفاده را مرور می‌کنیم که همه‌ی این موارد را با **متغیرهای محیطی** مدیریت می‌کند و نام همین متغیرها را هم از ریپوی deploy قابل تنظیم می‌کند. کد به دو بخش تقسیم شده است: کلاس نگاشت نام متغیرها (که نام‌ها را از `VAULT_NAMES_JSON` در `values.yaml` می‌خواند) و کلاس Extension برای اتصال Vault به `IHostBuilder`.

## پیش‌نیازها

- یک سرور HashiCorp Vault با موتور **KV نسخه ۲**
- فعال بودن Auth Method از نوع `userpass` (یا Token)
- پکیج `VaultSharp.Extensions.Configuration` در پروژه

```bash
dotnet add package VaultSharp.Extensions.Configuration
```

> نکته: این پکیج روی VaultSharp ساخته شده و از KV2 پشتیبانی می‌کند. طبق مستندات آن، مسیر خواندن هر کلید به شکل `{mount}/{basePath}` است و برای تشخیص تغییرات، نسخه‌ی متادیتای کلید را بررسی می‌کند؛ پس کاربر Vault باید علاوه بر `data` به `metadata` هم دسترسی خواندن داشته باشد.

## نگاشت نام متغیرها از `values.yaml`

هدف این است که تیم توسعه درگیر نام متغیرها و کانفیگ آن‌ها نباشد و تیم DevOps بتواند بدون هیچ تغییری در کد و بدون بیلد دوباره، نام متغیرهای محیطی Vault را تغییر دهد. چون استقرار با Kubernetes و Argo CD انجام می‌شود، این نام‌ها در ریپوی deploy و داخل `values.yaml` نگهداری می‌شوند و کد فقط یک نام ثابت (`VAULT_NAMES_JSON`) را می‌شناسد.

در واقع نام‌ها از کد به ریپوی deploy منتقل شده‌اند؛ نه اینکه کاملاً حذف شوند. یک متغیر ثابت به نام `VAULT_NAMES_JSON` باقی می‌ماند که محتوایش یک JSON با کلید «نام فیلد در کد» و مقدار «نام متغیر محیطی» است. هر کلیدی که در این JSON نباشد، نام پیش‌فرض داخل کد (`VAULT_...`) را می‌گیرد.

### نمونه‌ی کامل `VAULT_NAMES_JSON` در `values.yaml`

در `values.yaml`، داخل بخش `configs` (با `configType: configMap` و `mountType: env`)، متغیر `VAULT_NAMES_JSON` را با مقدار چندخطی (`|`) تعریف می‌کنیم. برای اینکه DevOps همه‌ی نام‌ها را یک‌جا ببیند، هر ۲۴ نام در این نمونه آمده است:

```yaml
configs:
  - name: vault-env
    configType: configMap
    mountType: env
    data:
      VAULT_NAMES_JSON: |
        {
          "Address": "VAULT_ADDR",
          "ProjectRootKey": "VAULT_PROJECT_ROOT_KEY",
          "BasePath": "VAULT_BASEPATH",
          "Mount": "VAULT_MOUNT",
          "Secret": "VAULT_SECRET",
          "Username": "VAULT_USERNAME",
          "Password": "VAULT_PASSWORD",
          "BusinessAddress": "VAULT_BUSINESS_ADDR",
          "BusinessMount": "VAULT_BUSINESS_MOUNT",
          "BusinessBasePath": "VAULT_BUSINESS_BASEPATH",
          "BusinessAuthMount": "VAULT_BUSINESS_AUTH_MOUNT",
          "BusinessUsername": "VAULT_BUSINESS_USERNAME",
          "BusinessPassword": "VAULT_BUSINESS_PASSWORD",
          "BusinessToken": "VAULT_BUSINESS_TOKEN",
          "SecretAddress": "VAULT_SECRET_ADDR",
          "SecretMount": "VAULT_SECRET_MOUNT",
          "SecretBasePath": "VAULT_SECRET_BASEPATH",
          "SecretAuthMount": "VAULT_SECRET_AUTH_MOUNT",
          "SecretUsername": "VAULT_SECRET_USERNAME",
          "SecretPassword": "VAULT_SECRET_PASSWORD",
          "SecretToken": "VAULT_SECRET_TOKEN",
          "Insecure": "VAULT_INSECURE",
          "ReloadOnChange": "VAULT_RELOAD_ONCHANGE",
          "Interval": "VAULT_INTERVAL"
        }
```

کلیدهای این JSON همان نام فیلدهای کلاس `VaultEnvironmentVariables` هستند. اگر DevOps بخواهد مثلاً نام متغیر رمز عبور را از `VAULT_PASSWORD` به `VAULT_APP_PASSWORD` تغییر دهد، کافی است مقدار `"Password"` را در همین JSON عوض کند و متغیر محیطی را هم با همان نام جدید تعریف کند.

### مقدارهای مهم در همان `data`

کنار `VAULT_NAMES_JSON`، فقط متغیرهایی که واقعاً استفاده می‌شوند مقدار نمونه می‌گیرند. بقیه‌ی متغیرها اختیاری‌اند و فقط در صورت نیاز تنظیم می‌شوند:

```yaml
      VAULT_ADDR: "https://vault.example.local:8200"
      VAULT_PROJECT_ROOT_KEY: "company"
      VAULT_BASEPATH: "My/Prj/Worker/AppSettings"
      VAULT_SECRET_BASEPATH: "secrets/My/Prj/Worker/AppSettings"
      VAULT_MOUNT: "userpass"
      VAULT_USERNAME: "vault-viewer"
      VAULT_PASSWORD: "<از Secret بیاید>"
      VAULT_INSECURE: "true"
      VAULT_INTERVAL: "1800"
      ASPNETCORE_ENVIRONMENT: "Beta"
```

> هشدار امنیتی: `VAULT_USERNAME` و `VAULT_PASSWORD` (و هر Token یا اعتبارنامه‌ی دیگر Vault) نباید در ConfigMap قرار بگیرند؛ چون ConfigMap داده را به‌صورت متن ساده نگه می‌دارد و برای داده‌ی محرمانه ساخته نشده است. این مقادیر را در `Secret` کلاستر یا سیستم مدیریت Secret نگه دارید و به‌صورت متغیر محیطی تزریق کنید. مقدار `VAULT_PASSWORD` در نمونه‌ها فقط یک جای‌نگهدار است و رمز واقعی نیست.

### کلاس نگاشت

```csharp
using System.Text.Json;

namespace Common.Vault;

internal static class VaultEnvironmentVariables
{
    private const string NamesJsonVariable = "VAULT_NAMES_JSON";

    // باید قبل از همه‌ی فیلدهای زیر تعریف شود، چون initializerها به ترتیب متن اجرا می‌شوند
    private static readonly IReadOnlyDictionary<string, string> Overrides = LoadOverrides();

    // ==========================================
    // Common Vault Configuration
    // ==========================================

    // آدرس سرور Vault
    // [Required] اگر آدرس اختصاصی Business و Secret تنظیم نشده باشد.
    public static readonly string Address = Resolve(nameof(Address), "VAULT_ADDR");

    // نام KV Mount Point اصلی
    // [Required] برای پروژه: amsv2
    public static readonly string ProjectRootKey = Resolve(nameof(ProjectRootKey), "VAULT_PROJECT_ROOT_KEY");

    // مسیر اصلی تنظیمات برنامه در Vault
    // [Required] اگر BasePath اختصاصی تعریف نشده باشد.
    // مثال: AssetManagement/fund-hub/backofficetwin/Appsetings
    public static readonly string BasePath = Resolve(nameof(BasePath), "VAULT_BASEPATH");

    // نام Auth Method Mount پیش‌فرض
    // [Optional] مقدار پیش‌فرض: userpass
    public static readonly string Mount = Resolve(nameof(Mount), "VAULT_MOUNT");

    // توکن احراز هویت قدیمی
    // [Legacy] فقط برای سازگاری با تنظیمات قبلی
    public static readonly string Secret = Resolve(nameof(Secret), "VAULT_SECRET");

    // نام کاربری احراز هویت قدیمی
    // [Legacy] فقط برای سازگاری با تنظیمات قبلی
    public static readonly string Username = Resolve(nameof(Username), "VAULT_USERNAME");

    // رمز عبور احراز هویت قدیمی
    // [Legacy] فقط برای سازگاری با تنظیمات قبلی
    public static readonly string Password = Resolve(nameof(Password), "VAULT_PASSWORD");

    // ==========================================
    // Business Configuration
    // ==========================================

    // آدرس اختصاصی Vault برای Business
    // [Optional] در صورت عدم تنظیم، از VAULT_ADDR استفاده می‌شود.
    public static readonly string BusinessAddress = Resolve(nameof(BusinessAddress), "VAULT_BUSINESS_ADDR");

    // نام KV Mount Point اختصاصی Business
    // [Optional] در صورت عدم تنظیم، از VAULT_PROJECT_ROOT_KEY استفاده می‌شود.
    public static readonly string BusinessMount = Resolve(nameof(BusinessMount), "VAULT_BUSINESS_MOUNT");

    // مسیر تنظیمات Business
    // [Optional] در صورت عدم تنظیم، از VAULT_BASEPATH استفاده می‌شود.
    public static readonly string BusinessBasePath = Resolve(nameof(BusinessBasePath), "VAULT_BUSINESS_BASEPATH");

    // نام Auth Method Mount برای Business
    // [Optional] مقدار پیش‌فرض: userpass
    public static readonly string BusinessAuthMount = Resolve(nameof(BusinessAuthMount), "VAULT_BUSINESS_AUTH_MOUNT");

    // نام کاربری احراز هویت Business
    // [Required] در صورت استفاده از روش UserPass
    public static readonly string BusinessUsername = Resolve(nameof(BusinessUsername), "VAULT_BUSINESS_USERNAME");

    // رمز عبور احراز هویت Business
    // [Required] در صورت استفاده از روش UserPass
    public static readonly string BusinessPassword = Resolve(nameof(BusinessPassword), "VAULT_BUSINESS_PASSWORD");

    // توکن احراز هویت Business
    // [Alternative] جایگزین Username و Password
    public static readonly string BusinessToken = Resolve(nameof(BusinessToken), "VAULT_BUSINESS_TOKEN");

    // ==========================================
    // Secret Configuration
    // ==========================================

    // آدرس اختصاصی Vault برای Secret
    // [Optional] در صورت عدم تنظیم، از VAULT_ADDR استفاده می‌شود.
    public static readonly string SecretAddress = Resolve(nameof(SecretAddress), "VAULT_SECRET_ADDR");

    // نام KV Mount Point اختصاصی Secret
    // [Optional] در صورت عدم تنظیم، از VAULT_PROJECT_ROOT_KEY استفاده می‌شود.
    public static readonly string SecretMount = Resolve(nameof(SecretMount), "VAULT_SECRET_MOUNT");

    // مسیر تنظیمات Secret
    // [Optional] پیش‌فرض: secrets/{VAULT_BASEPATH}
    public static readonly string SecretBasePath = Resolve(nameof(SecretBasePath), "VAULT_SECRET_BASEPATH");

    // نام Auth Method Mount برای Secret
    // [Optional] مقدار پیش‌فرض: userpass
    public static readonly string SecretAuthMount = Resolve(nameof(SecretAuthMount), "VAULT_SECRET_AUTH_MOUNT");

    // نام کاربری احراز هویت Secret
    // [Optional] در صورت عدم تنظیم، احراز هویت Business استفاده می‌شود.
    public static readonly string SecretUsername = Resolve(nameof(SecretUsername), "VAULT_SECRET_USERNAME");

    // رمز عبور احراز هویت Secret
    // [Optional] در صورت عدم تنظیم، احراز هویت Business استفاده می‌شود.
    public static readonly string SecretPassword = Resolve(nameof(SecretPassword), "VAULT_SECRET_PASSWORD");

    // توکن احراز هویت Secret
    // [Alternative] برای احراز هویت مستقل Secret
    // در صورت عدم تنظیم، احراز هویت Business استفاده می‌شود.
    public static readonly string SecretToken = Resolve(nameof(SecretToken), "VAULT_SECRET_TOKEN");

    // ==========================================
    // General Options
    // ==========================================

    // اجازه اتصال بدون اعتبارسنجی Certificate
    // [Optional] مقدار پیش‌فرض: false
    public static readonly string Insecure = Resolve(nameof(Insecure), "VAULT_INSECURE");

    // فعال‌سازی بررسی تغییرات تنظیمات Vault
    // [Optional] مقدار پیش‌فرض: false
    public static readonly string ReloadOnChange = Resolve(nameof(ReloadOnChange), "VAULT_RELOAD_ONCHANGE");

    // فاصله زمانی بررسی تغییرات برحسب ثانیه
    // [Optional] مقدار پیش‌فرض: 180
    public static readonly string Interval = Resolve(nameof(Interval), "VAULT_INTERVAL");

    // ==========================================
    // Default Values
    // ==========================================

    // نام پیش‌فرض Auth Method
    public const string DefaultAuthMount = "userpass";

    // پیشوند مسیر تنظیمات محرمانه
    public const string DefaultSecretPathPrefix = "secrets";

    // فاصله پیش‌فرض بررسی تغییرات
    public const int DefaultReloadInterval = 180;

    private static string Resolve(string key, string defaultValue)
    {
        return Overrides.TryGetValue(key, out var value) && !string.IsNullOrWhiteSpace(value)
            ? value
            : defaultValue;
    }

    private static IReadOnlyDictionary<string, string> LoadOverrides()
    {
        var json = Environment.GetEnvironmentVariable(NamesJsonVariable);

        return string.IsNullOrWhiteSpace(json)
            ? new Dictionary<string, string>()
            : Parse(json);
    }

    private static IReadOnlyDictionary<string, string> Parse(string json)
    {
        var options = new JsonSerializerOptions
        {
            ReadCommentHandling = JsonCommentHandling.Skip,
            AllowTrailingCommas = true
        };

        return JsonSerializer.Deserialize<Dictionary<string, string>>(json, options)
               ?? new Dictionary<string, string>();
    }
}
```

### این تغییر چه چیزی را عوض می‌کند؟

- **نام‌ها از `VAULT_NAMES_JSON` می‌آیند:** `LoadOverrides` اول مقدار `VAULT_NAMES_JSON` را با `Environment.GetEnvironmentVariable` می‌خواند. اگر تنظیم شده باشد، JSON را با `Parse` به دیکشنری تبدیل می‌کند. هر کلیدی که در این دیکشنری نباشد یا مقدارش خالی باشد، `Resolve` همان نام پیش‌فرض `VAULT_...` را برمی‌گرداند.
- **در نبود `VAULT_NAMES_JSON` هیچ استثنایی پرتاب نمی‌شود:** اگر این متغیر تنظیم نشده یا خالی باشد، `Overrides` یک دیکشنری خالی می‌شود و همه‌ی نام‌ها پیش‌فرض می‌مانند.
- **JSON نامعتبر عمداً استثنا می‌دهد:** اگر `VAULT_NAMES_JSON` مقدار نامعتبری داشته باشد، `JsonSerializer.Deserialize` در استارتاپ `JsonException` پرتاب می‌کند تا خطا زود دیده شود. با `ReadCommentHandling = JsonCommentHandling.Skip` و `AllowTrailingCommas = true` کامنت‌ها و کاماهای اضافه‌ی انتهایی در JSON پذیرفته می‌شوند.
- **ترتیب مقداردهی مهم است:** `Overrides` باید قبل از فیلدهای `Address` و بقیه تعریف شود، چون فیلدهای `static` به ترتیب متن مقداردهی می‌شوند و در غیر این صورت `Overrides` هنوز `null` است.
- **فقط نام‌ها از JSON می‌آیند، نه مقدارها:** مقدار واقعی هر متغیر همچنان با `Environment.GetEnvironmentVariable` در کلاس Extension خوانده می‌شود. یعنی `VAULT_NAMES_JSON` فقط «نقشه‌ی نام‌ها» است.
- **نام‌ها یک بار در طول عمر پردازش خوانده می‌شوند:** `static readonly` فقط بار اول مقداردهی می‌شود؛ تغییر ConfigMap بدون ری‌استارت‌شدن Pod، نام متغیرها را عوض نمی‌کند.
- **ترتیب اولویت:** `VAULT_NAMES_JSON` ← پیش‌فرض داخل کد.

### جریان کار DevOps

1. DevOps در ریپوی deploy فایل `values.yaml` را ویرایش می‌کند و نام‌ها را در `VAULT_NAMES_JSON` (و در صورت نیاز نام متغیرهای محیطی متناظر) تغییر می‌دهد.
2. تغییر commit و push می‌شود.
3. Argo CD تغییر را sync می‌کند و ConfigMap به‌روز می‌شود. اگر Automated Sync فعال باشد، Argo CD با تشخیص اختلاف بین Git و کلاستر خودش sync را انجام می‌دهد؛ در غیر این صورت sync دستی انجام می‌شود.
4. چون نام‌ها فقط یک بار در استارتاپ خوانده می‌شوند، Pod باید ری‌استارت شود. طبق مستندات Kubernetes، ConfigMapهایی که به‌صورت متغیر محیطی مصرف می‌شوند به‌صورت خودکار به‌روز نمی‌شوند و به ری‌استارت Pod نیاز دارند.

> نکته‌ی «باید بررسی شود»: مشخص نیست چارت deploy با تغییر ConfigMap به‌صورت خودکار rollout را انجام می‌دهد یا نه؛ این رفتار به خود چارت بستگی دارد و در اینجا درباره‌ی schema آن حدسی زده نمی‌شود. اگر چارت این کار را انجام نمی‌دهد، راه‌حل‌های احتمالی، ری‌استارت دستی Deployment (مثلاً با `kubectl rollout restart`) یا افزودن یک checksum annotation از محتوای ConfigMap به Pod template است تا تغییر ConfigMap باعث rollout شود.

### گروه‌های تنظیمات

| گروه | کاربرد | نام‌های پیش‌فرض |
|---|---|---|
| Common | مقادیر پایه که Business و Secret از آن‌ها ارث می‌برند | `VAULT_ADDR`، `VAULT_PROJECT_ROOT_KEY`، `VAULT_BASEPATH`، `VAULT_MOUNT` |
| Business | تنظیمات عادی برنامه (غیرحساس یا کم‌حساس) | `VAULT_BUSINESS_*` |
| Secret | اطلاعات محرمانه با مسیر و دسترسی جداگانه | `VAULT_SECRET_*` |
| General | رفتار اتصال و Reload | `VAULT_INSECURE`، `VAULT_RELOAD_ONCHANGE`، `VAULT_INTERVAL` |
| Legacy | سازگاری با تنظیمات قدیمی | `VAULT_USERNAME`، `VAULT_PASSWORD`، `VAULT_SECRET` |

## بخش دوم: کلاس Extension برای اتصال به Vault

این کلاس یک Extension روی `IHostBuilder` تعریف می‌کند که دو Configuration Provider به سیستم اضافه می‌کند: یکی برای Business و یکی برای Secret. همچنین در صورت فعال بودن Reload، سرویس `VaultChangeWatcher` را ثبت می‌کند. این کلاس نام‌ها را از کلاس `VaultEnvironmentVariables` می‌خواند و خودش تغییری نکرده است.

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

نکته‌ی مهم: کد مقادیر را مستقیم از `Environment.GetEnvironmentVariable` می‌خواند، نه از `IConfiguration`. پس متغیرها باید واقعاً در محیط پردازش (Process) وجود داشته باشند؛ یعنی از طریق `launchSettings.json`، Kubernetes یا ابزار Deployment تزریق شوند.

## نمونه‌ی ConfigMap

نمونه‌ی کامل `configs` برای یک Worker در محیط Beta؛ همان نمونه‌ای که در بخش `values.yaml` دیدیم، این بار یک‌جا و با همه‌ی مقدارهای مهم:

```yaml
configs:
  - name: vault-env
    configType: configMap
    mountType: env
    data:
      VAULT_NAMES_JSON: |
        {
          "Address": "VAULT_ADDR",
          "ProjectRootKey": "VAULT_PROJECT_ROOT_KEY",
          "BasePath": "VAULT_BASEPATH",
          "Mount": "VAULT_MOUNT",
          "Secret": "VAULT_SECRET",
          "Username": "VAULT_USERNAME",
          "Password": "VAULT_PASSWORD",
          "BusinessAddress": "VAULT_BUSINESS_ADDR",
          "BusinessMount": "VAULT_BUSINESS_MOUNT",
          "BusinessBasePath": "VAULT_BUSINESS_BASEPATH",
          "BusinessAuthMount": "VAULT_BUSINESS_AUTH_MOUNT",
          "BusinessUsername": "VAULT_BUSINESS_USERNAME",
          "BusinessPassword": "VAULT_BUSINESS_PASSWORD",
          "BusinessToken": "VAULT_BUSINESS_TOKEN",
          "SecretAddress": "VAULT_SECRET_ADDR",
          "SecretMount": "VAULT_SECRET_MOUNT",
          "SecretBasePath": "VAULT_SECRET_BASEPATH",
          "SecretAuthMount": "VAULT_SECRET_AUTH_MOUNT",
          "SecretUsername": "VAULT_SECRET_USERNAME",
          "SecretPassword": "VAULT_SECRET_PASSWORD",
          "SecretToken": "VAULT_SECRET_TOKEN",
          "Insecure": "VAULT_INSECURE",
          "ReloadOnChange": "VAULT_RELOAD_ONCHANGE",
          "Interval": "VAULT_INTERVAL"
        }
      VAULT_ADDR: "https://vault.example.local:8200"
      VAULT_PROJECT_ROOT_KEY: "company"
      VAULT_BASEPATH: "My/Prj/Worker/AppSettings"
      VAULT_SECRET_BASEPATH: "secrets/My/Prj/Worker/AppSettings"
      VAULT_MOUNT: "userpass"
      VAULT_USERNAME: "vault-viewer"
      VAULT_PASSWORD: "<از Secret بیاید>"
      VAULT_INSECURE: "true"
      VAULT_INTERVAL: "1800"
      ASPNETCORE_ENVIRONMENT: "Beta"
```

در این نمونه:

- Mount اصلی `company` است و هر دو مسیر Business و Secret زیر آن قرار دارند.
- `VAULT_NAMES_JSON` همه‌ی نام‌ها را تعریف کرده است؛ اگر نامی در آن نبود، همان نام پیش‌فرض `VAULT_...` استفاده می‌شد.
- احراز هویت با متغیرهای Legacy (`VAULT_USERNAME`/`VAULT_PASSWORD`) تنظیم شده که برای Business به‌عنوان Fallback عمل می‌کند و Secret هم همان را به ارث می‌برد. این دو مقدار باید از `Secret` بیایند، نه ConfigMap؛ مقدار `VAULT_PASSWORD` در نمونه جای‌نگهدار است.
- `VAULT_INSECURE=true` برای سرور Beta با Certificate خودامضا لازم است؛ آن را فقط در محیط‌های غیرProduction فعال کنید.
- `VAULT_INTERVAL=1800` فاصله‌ی بررسی تغییرات را نیم ساعت می‌کند، اما بدون `VAULT_RELOAD_ONCHANGE=true` اثری ندارد و Watcher ثبت نمی‌شود. این متغیر اختیاری است و فقط در صورت نیاز Reload باید اضافه شود.
- `ASPNETCORE_ENVIRONMENT=Beta` فقط محیط اجرای برنامه را مشخص می‌کند و در این روش نام متغیرها از `VAULT_NAMES_JSON` می‌آید.

> هشدار امنیتی: رمز عبور و نام کاربری Vault را در ConfigMap معمولی (که به‌صورت متن ساده در کلاستر ذخیره می‌شود) قرار ندهید. این مقادیر را در `Secret` کلاستر یا سیستم مدیریت Secret نگه دارید و فقط به‌صورت متغیر محیطی تزریق کنید.

## آماده‌سازی سمت Vault

### ۱. فعال‌سازی KV نسخه ۲ روی Mount پروژه

```bash
vault secrets enable -path=company -version=2 kv
```

### ۲. فعال‌سازی UserPass و ساخت کاربر

```bash
vault auth enable userpass

vault write auth/userpass/users/vault-viewer \
  password='<password>' \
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

داده‌ی هر مسیر در Vault باید یک JSON object باشد. برای کلیدهای تودرتو (مثل بخش `Jwt` در تنظیمات برنامه) می‌توانید همان ساختار تودرتو را در JSON قرار دهید؛ این پکیج ساختار تودرتو را به کلیدهای Configuration تبدیل می‌کند:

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
| `Environment variable 'VAULT_ADDR' is not configured.` | متغیر مشترک یا اختصاصی آدرس تنظیم نشده (نام داخل پیام، نام واقعی پس از اعمال `VAULT_NAMES_JSON` است) | `VAULT_ADDR` یا `VAULT_BUSINESS_ADDR`/`VAULT_SECRET_ADDR` را تنظیم کنید |
| `Both '...USERNAME' and '...PASSWORD' must be provided.` | فقط یکی از نام کاربری یا رمز تنظیم شده | هر دو را تنظیم کنید یا به‌جای آن Token بدهید |
| `JsonException` در استارتاپ | مقدار `VAULT_NAMES_JSON` نامعتبر است | JSON را اصلاح کنید؛ نامعتبر بودن عمداً استثنا می‌دهد تا زود دیده شود |
| `Environment variable 'VAULT_INSECURE' must be a valid boolean.` | مقدار غیر از `true`/`false` | مقدار را `true` یا `false` بگذارید |
| `Environment variable 'VAULT_INTERVAL' must be a positive integer.` | مقدار صفر، منفی یا غیرعددی | یک عدد صحیح مثبت مثل `180` بگذارید |
| خطای Certificate / TLS | سرور Vault گواهی خودامضا دارد | در محیط غیرProduction مقدار `VAULT_INSECURE=true` را تنظیم کنید |
| خطای 403 هنگام خواندن | Policy کاربر مسیر را پوشش نمی‌دهد | دسترسی `read` روی `data` و `metadata` همان مسیر را اضافه کنید |
| تغییرات Vault اعمال نمی‌شود | `VAULT_RELOAD_ONCHANGE` فعال نیست یا سرویس مقدار را یک بار خوانده | Reload را فعال کنید و از `IOptionsMonitor`/`IOptionsSnapshot` استفاده کنید |
| تغییر نام‌ها اعمال نمی‌شود | Pod پس از تغییر ConfigMap ری‌استارت نشده یا نام متغیر محیطی با JSON هماهنگ نیست | Pod را ری‌استارت کنید و نام‌ها را در `VAULT_NAMES_JSON` و متغیرهای محیطی یکسان کنید |

## محدودیت‌ها

- `VAULT_NAMES_JSON` خودش یک نام ثابت در کد است؛ تغییر همین یک نام نیاز به تغییر کد و بیلد دوباره دارد.
- خطای تایپی در کلید JSON بی‌صدا نادیده گرفته می‌شود و نام پیش‌فرض همان فیلد استفاده می‌شود؛ مثلاً نوشتن `"Pasword"` به‌جای `"Password"` باعث می‌شود `VAULT_PASSWORD` پیش‌فرض باقی بماند.
- نام‌ها فقط یک بار در استارتاپ خوانده می‌شوند؛ تغییر `values.yaml` و ConfigMap بدون ری‌استارت Pod روی پردازش در حال اجرا اثری ندارد.
- فقط نام متغیرها قابل تغییر است، نه مقدارشان؛ مقدارها همچنان از متغیرهای محیطی خوانده می‌شوند.
- پشتیبانی چارت deploy از مقدار چندخطی (`|`) برای `VAULT_NAMES_JSON` باید تست شود. اگر چارت یا مسیر پردازش آن، این مقدار را درست به ConfigMap منتقل نمی‌کند، جایگزین، نوشتن همان JSON به‌صورت تک‌خطی است.

## جمع‌بندی

این ساختار سه مزیت اصلی دارد:

1. **پیکربندی بدون کد**: تغییر آدرس، Mount، مسیر، روش احراز هویت و نام متغیرهای محیطی فقط با تغییر `values.yaml` در ریپوی deploy و متغیرهای محیطی انجام می‌شود؛ بدون تغییر کد یا بیلد دوباره. نام‌ها از کد به ریپوی deploy منتقل شده‌اند و تنها یک نام ثابت (`VAULT_NAMES_JSON`) در کد باقی مانده است.
2. **تفکیک Business از Secret**: هر گروه مسیر، Mount و حتی اعتبارنامه‌ی مستقل دارد و می‌توان دسترسی‌ها را با Policy دقیق محدود کرد.
3. **سازگاری و انعطاف**: متغیرهای Legacy و Fallback باعث می‌شوند مهاجرت از تنظیمات قبلی بدون شکستن سرویس‌های موجود انجام شود.

اگر می‌خواهید امنیت را یک قدم بالاتر ببرید، به‌جای `UserPass` با رمز ثابت، از روش‌های مبتنی بر Token کوتاه‌عمر یا AppRole استفاده کنید و رمزها را از ConfigMap به Secret کلاستر منتقل کنید.

## منابع

- [Environment.GetEnvironmentVariable — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/api/system.environment.getenvironmentvariable)
- [JsonSerializerOptions — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/api/system.text.json.jsonserializeroptions)
- [JsonSerializer.Deserialize — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/api/system.text.json.jsonserializer.deserialize)
- [JsonCommentHandling — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/api/system.text.json.jsoncommenthandling)
- [ConfigMaps — Kubernetes](https://kubernetes.io/docs/concepts/configuration/configmap/)
- [Secrets — Kubernetes](https://kubernetes.io/docs/concepts/configuration/secret/)
- [Automated Sync Policy — Argo CD](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)
- [Sync Options — Argo CD](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-options/)
- [Key/Value v2 — HashiCorp Vault](https://developer.hashicorp.com/vault/docs/secrets/kv/kv-v2)
- [Userpass — HashiCorp Vault](https://developer.hashicorp.com/vault/docs/auth/userpass)
- [VaultSharp.Extensions.Configuration — NuGet](https://www.nuget.org/packages/VaultSharp.Extensions.Configuration)
