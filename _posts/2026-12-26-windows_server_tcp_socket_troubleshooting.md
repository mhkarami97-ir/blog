---
title: عیب‌یابی مصرف Socket و اتصال‌های TCP در Windows Server
description: مجموعه دستورهای PowerShell و CMD برای شناسایی پردازش‌های پرمصرف، بررسی وضعیت اتصال‌های TCP و پیدا کردن نشانه‌های کمبود منابع شبکه در Windows Server.
tags: [Windows Server, PowerShell, TCP, Networking, Troubleshooting]
categories: [Windows]
---

## مقدمه
برای بررسی خطاهایی مانند خطای زیر در Windows Server، ابتدا باید مشخص شود کدام پردازش بیشترین اتصال‌های TCP را ایجاد کرده و وضعیت این اتصال‌ها چگونه است:

```text
An operation on a socket could not be performed because the system lacked sufficient buffer space or because a queue was full
```

این خطا لزوماً به معنی پر شدن تعداد Socketهای یک برنامه نیست. کمبود پورت‌های موقت (Ephemeral Ports)، منابع حافظه کرنل مانند Nonpaged Pool یا منابع بافر شبکه نیز می‌توانند در بروز آن نقش داشته باشند.

دستورهای این مقاله را می‌توان در PowerShell با دسترسی Administrator اجرا کرد؛ مگر اینکه دستور به‌طور مشخص برای CMD نوشته شده باشد.

## ۱. شناسایی پردازش‌هایی با بیشترین اتصال TCP

این دستور تعداد اتصال‌های TCP هر Process را محاسبه و ۲۰ پردازش دارای بیشترین اتصال را نمایش می‌دهد:

```powershell
Get-NetTCPConnection | Group-Object OwningProcess | Sort-Object Count -Descending | Select-Object -First 20 @{N='Process';E={(Get-Process -Id $_.Name -ErrorAction SilentlyContinue).ProcessName}},@{N='PID';E={$_.Name}},Count
```

خروجی شامل نام پردازش، شناسه Process یا PID و تعداد اتصال‌ها است. اگر یک پردازش تعداد بسیار بیشتری اتصال نسبت به سایر پردازش‌ها داشته باشد، بهتر است بررسی آن از همان‌جا آغاز شود.

## ۲. بررسی تعداد اتصال‌ها بر اساس وضعیت TCP

برای مشاهده تعداد اتصال‌ها در هر وضعیت می‌توان از دستور زیر استفاده کرد:

```powershell
Get-NetTCPConnection | Group-Object State | Sort-Object Count -Descending | Select-Object Name,Count
```

وضعیت‌های مهم TCP عبارت‌اند از:

| وضعیت | توضیح |
| --- | --- |
| `Established` | اتصال برقرار است و امکان تبادل داده وجود دارد. |
| `TimeWait` | اتصال بسته شده است، اما سیستم برای مدتی آن را در این وضعیت نگه می‌دارد. |
| `CloseWait` | سمت مقابل اتصال را بسته است، اما برنامه محلی هنوز اتصال را نبسته است. |
| `SynSent` | درخواست برقراری اتصال ارسال شده و سیستم منتظر پاسخ است. |
| `Listen` | پردازش در حال گوش دادن روی یک پورت است. |
| `SynReceived` | درخواست اتصال دریافت شده و سیستم در انتظار تکمیل فرایند برقراری اتصال است. |

تعداد زیاد هر وضعیت باید با نوع برنامه و الگوی ترافیک آن مقایسه شود. برای مثال، تعداد بالای `CloseWait` می‌تواند نشانه‌ای از بسته نشدن صحیح اتصال‌ها در برنامه باشد؛ اما به‌تنهایی اثبات‌کننده نشت منابع نیست.

## ۳. شناسایی پردازش‌هایی با بیشترین اتصال Established

این دستور فقط اتصال‌های برقرارشده را در نظر می‌گیرد و پردازش‌ها را بر اساس تعداد اتصال مرتب می‌کند:

```powershell
Get-NetTCPConnection -State Established | Group-Object OwningProcess | Sort-Object Count -Descending | Select-Object -First 20 @{N='Process';E={(Get-Process -Id $_.Name -ErrorAction SilentlyContinue).ProcessName}},@{N='PID';E={$_.Name}},Count
```

این خروجی برای شناسایی سرویس‌هایی مفید است که تعداد زیادی اتصال هم‌زمان دارند.

## ۴. بررسی اتصال‌های TIME_WAIT

برای مشاهده پورت‌های محلی که بیشترین اتصال `TIME_WAIT` را دارند:

```powershell
Get-NetTCPConnection -State TimeWait | Group-Object LocalPort | Sort-Object Count -Descending | Select-Object -First 20 Name,Count
```

وضعیت `TIME_WAIT` بخشی طبیعی از چرخه عمر TCP است. با این حال، تعداد بسیار زیاد آن می‌تواند در کنار ایجاد مکرر اتصال‌های کوتاه‌مدت، نشانه‌ای از الگوی نامناسب استفاده از اتصال‌ها باشد.

نکته مهم: اتصال‌های `TIME_WAIT` معمولاً دیگر مالکیت فعالی در سطح Process ندارند؛ بنابراین نباید انتظار داشت PID نمایش‌داده‌شده در این وضعیت همیشه منشأ واقعی اتصال را مشخص کند. بررسی پورت محلی، مقصد اتصال و الگوی ترافیک می‌تواند اطلاعات تکمیلی ارائه دهد.

## ۵. شناسایی پردازش‌هایی با اتصال CLOSE_WAIT

برای پیدا کردن پردازش‌هایی که بیشترین اتصال `CLOSE_WAIT` را دارند:

```powershell
Get-NetTCPConnection -State CloseWait | Group-Object OwningProcess | Sort-Object Count -Descending | Select-Object -First 20 @{N='Process';E={(Get-Process -Id $_.Name -ErrorAction SilentlyContinue).ProcessName}},@{N='PID';E={$_.Name}},Count
```

در وضعیت `CLOSE_WAIT`، سمت مقابل اتصال را بسته است؛ اما برنامه محلی هنوز آن را آزاد نکرده است. اگر تعداد این اتصال‌ها برای یک Process به‌صورت مداوم افزایش پیدا کند، باید مسیرهای بستن اتصال و مدیریت Exception در همان برنامه بررسی شوند.

## ۶. شناسایی مقصدهایی با بیشترین اتصال

این دستور اتصال‌های برقرارشده را بر اساس IP و پورت مقصد گروه‌بندی می‌کند:

```powershell
Get-NetTCPConnection -State Established | Group-Object RemoteAddress,RemotePort | Sort-Object Count -Descending | Select-Object -First 20 Name,Count
```

خروجی مشخص می‌کند بیشترین اتصال‌ها به کدام مقصدهای شبکه برقرار شده‌اند. این اطلاعات برای بررسی ارتباط‌های پرتکرار با یک سرویس خارجی یا یک سرور مشخص مفید است.

## ۷. بررسی پورت‌های محلی پرتکرار

برای مشاهده پورت‌های محلی که بیشترین اتصال را دارند:

```powershell
Get-NetTCPConnection | Group-Object LocalPort | Sort-Object Count -Descending | Select-Object -First 20 Name,Count
```

این خروجی به شناسایی پورت‌هایی کمک می‌کند که تعداد زیادی اتصال روی آن‌ها ثبت شده است. باید توجه داشت که یک پورت محلی می‌تواند برای اتصال‌های مختلف استفاده شود و تعداد بالای آن لزوماً به معنی اشغال شدن یک پورت توسط یک اتصال واحد نیست.

## ۸. مشاهده آمار کلی TCP

دستور زیر در CMD یا PowerShell قابل اجرا است و آمار کلی پروتکل TCP را نمایش می‌دهد:

```cmd
netstat -s -p tcp
```

این آمار شامل اطلاعاتی درباره اتصال‌ها، بسته‌های ارسال و دریافت‌شده و برخی خطاهای TCP است. برای بررسی وضعیت سرور در کنار خروجی `Get-NetTCPConnection` مفید است.

## ۹. بررسی محدوده پورت‌های موقت TCP

Windows برای اتصال‌های خروجی از محدوده‌ای از پورت‌های موقت استفاده می‌کند. برای مشاهده محدوده پورت‌های موقت IPv4:

```cmd
netsh int ipv4 show dynamicport tcp
```

برای شمارش اتصال‌هایی که در چند وضعیت رایج TCP قرار دارند نیز می‌توان از دستور زیر استفاده کرد:

```cmd
netstat -an | findstr /C:"TIME_WAIT" /C:"ESTABLISHED" /C:"SYN_SENT" | find /C /V ""
```

این دستور فقط تعداد خط‌های خروجی مطابق وضعیت‌های مشخص‌شده را می‌شمارد؛ بنابراین تعداد پورت‌های موقت آزاد یا مصرف‌شده را به‌صورت دقیق محاسبه نمی‌کند. برای تشخیص نزدیک شدن به محدودیت پورت‌های موقت، باید تعداد پورت‌های درگیر، محدوده پورت‌ها و خطاهای ثبت‌شده نیز بررسی شوند.

## ۱۰. بررسی مصرف حافظه Nonpaged Pool

بخشی از حافظه سیستم‌عامل در Kernel استفاده می‌شود. حافظه `Nonpaged Pool` می‌تواند در بررسی مشکلات مصرف منابع شبکه و درایورها اهمیت داشته باشد.

برای مشاهده مقادیر مرتبط:

```powershell
Get-CimInstance Win32_PerfFormattedData_PerfOS_Memory | Select-Object NonpagedPoolBytes,PoolNonpagedBytes,PoolPagedBytes
```

افزایش غیرعادی مصرف این حافظه می‌تواند نیازمند بررسی بیشتر در سطح سیستم‌عامل، درایورها و سرویس‌های فعال باشد. صرفاً بالا بودن این مقدار برای نتیجه‌گیری درباره علت خطا کافی نیست.

## ۱۱. بررسی Handleهای پردازش‌ها

Socketها نیز در ویندوز به‌عنوان Handleهای سیستم مدیریت می‌شوند. برای مشاهده پردازش‌هایی که بیشترین Handle را دارند:

```powershell
Get-Process | Sort-Object HandleCount -Descending | Select-Object -First 20 ProcessName,Id,HandleCount,Threads
```

افزایش مداوم تعداد Handleهای یک پردازش می‌تواند نشانه‌ای از آزاد نشدن منابع باشد. البته تمام Handleها مربوط به Socket نیستند و این دستور به‌تنهایی تعداد Socketهای هر برنامه را مشخص نمی‌کند.

## ۱۲. مشاهده اتصال‌های یک Process مشخص

پس از شناسایی PID مشکوک، می‌توان جزئیات اتصال‌های آن را مشاهده کرد. در دستور زیر، مقدار `1234` را با PID موردنظر جایگزین کنید:

```powershell
Get-NetTCPConnection -OwningProcess 1234 | Format-Table LocalAddress,LocalPort,RemoteAddress,RemotePort,State -AutoSize
```

این خروجی آدرس و پورت محلی، آدرس و پورت مقصد و وضعیت هر اتصال را نمایش می‌دهد.

## بررسی‌های تکمیلی برای برنامه‌های .NET

اگر Process مشکوک متعلق به یک سرویس .NET است، موارد زیر ارزش بررسی دارند:

- **طول عمر HttpClient:** ایجاد مکرر نمونه‌های `HttpClient` می‌تواند باعث افزایش اتصال‌های کوتاه‌مدت و مشکلات مرتبط با پورت‌های موقت شود. استفاده از `IHttpClientFactory` یا مدیریت صحیح طول عمر `HttpClient` را بررسی کنید.
- **آزادسازی Socket و TcpClient:** اطمینان حاصل کنید منابع شبکه پس از پایان کار، از جمله در مسیرهای بروز Exception، به‌درستی آزاد می‌شوند.
- **مدیریت اتصال‌های هم‌زمان:** تعداد درخواست‌های هم‌زمان و محدودیت‌های اتصال به سرویس‌های مقصد را بررسی کنید.
- **Connection Pool:** تنظیمات Pool و نحوه استفاده از اتصال‌های HTTP و پایگاه داده را بررسی کنید.
- **مدیریت Timeout و Cancellation:** درخواست‌هایی که برای مدت طولانی باز می‌مانند می‌توانند منابع اتصال را اشغال کنند.

مستندات رسمی مرتبط:

- [Microsoft Learn - IHttpClientFactory](https://learn.microsoft.com/en-us/dotnet/core/extensions/httpclient-factory)
- [Microsoft Learn - HttpClient guidelines](https://learn.microsoft.com/en-us/dotnet/fundamentals/networking/http/httpclient-guidelines)

## ترتیب پیشنهادی برای عیب‌یابی

برای شروع بررسی، اجرای این دستورها به ترتیب زیر کافی است:

| اولویت | دستور | هدف |
| --- | --- | --- |
| ۱ | `Get-NetTCPConnection` به تفکیک Process | پیدا کردن پردازش‌های دارای بیشترین اتصال |
| ۲ | گروه‌بندی بر اساس `State` | بررسی وضعیت کلی اتصال‌ها |
| ۳ | بررسی `CloseWait` | شناسایی اتصال‌هایی که احتمالاً به‌درستی بسته نشده‌اند |
| ۴ | بررسی `TimeWait` | شناسایی تعداد بالای اتصال‌های کوتاه‌مدت |
| ۵ | `netsh int ipv4 show dynamicport tcp` | مشاهده محدوده پورت‌های موقت |
| ۶ | بررسی `NonpagedPoolBytes` | بررسی مصرف حافظه Kernel |

در نهایت، برای تشخیص دقیق علت خطا باید خروجی این دستورها در کنار زمان وقوع خطا، لاگ برنامه و وضعیت منابع سرور بررسی شود. بالا بودن تعداد اتصال‌ها به‌تنهایی به معنی وجود مشکل نیست؛ الگوی افزایش اتصال‌ها، وضعیت آن‌ها و رفتار Process در طول زمان اهمیت بیشتری دارد.
