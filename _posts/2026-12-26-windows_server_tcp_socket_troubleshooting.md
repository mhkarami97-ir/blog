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

این مقاله دستورهای عیب‌یابی را برای هر دو سیستم‌عامل Windows Server و Linux ارائه می‌کند. دستورهای Windows را در PowerShell با دسترسی Administrator و دستورهای Linux را با دسترسی root یا sudo اجرا کنید.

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


# عیب‌یابی اتصال‌های TCP در Linux

در توزیع‌های لینوکسی، ابزار اصلی برای بررسی اتصال‌ها `ss` است. ابزارهای `nstat`، `lsof` و فایل‌های اطلاعاتی زیر `/proc` نیز برای بررسی منابع شبکه و پردازش‌ها کاربرد دارند.

دستورهای این بخش را با دسترسی `root` یا `sudo` اجرا کنید. در صورت نبودن بعضی ابزارها، بسته‌های مربوط به آن‌ها را نصب کنید؛ برای مثال `iproute2` ابزار `ss` و بسته `net-tools` ابزار قدیمی `netstat` را فراهم می‌کند.

## ۱. شناسایی پردازش‌هایی با بیشترین اتصال TCP

```bash
# نمایش ۲۰ پردازشی که بیشترین اتصال TCP را دارند
ss -Htanp | grep -oE 'pid=[0-9]+' | cut -d= -f2 | sort | uniq -c | sort -rn | head -20
```

این دستور PID پردازش‌های نمایش‌داده‌شده در خروجی `ss` را استخراج و تعداد اتصال‌های هر PID را محاسبه می‌کند. برای دیدن نام پردازش‌ها می‌توان PID را با `ps` بررسی کرد:

```bash
# نمایش نام و مشخصات پردازش‌های دارای PID مشخص
ps -p 1234 -o pid,comm,args
```

مقدار `1234` را با PID موردنظر جایگزین کنید. توجه داشته باشید که این روش فقط اتصال‌هایی را می‌شمارد که `ss` توانسته مالک پردازشی آن‌ها را نمایش دهد.

## ۲. بررسی تعداد اتصال‌ها بر اساس وضعیت TCP

```bash
# نمایش تعداد اتصال‌ها در هر وضعیت TCP
ss -Htan | awk '{count[$1]++} END {for (state in count) print state,count[state]}' | sort -k2,2nr
```

وضعیت‌های مهم TCP:

| وضعیت | توضیح |
| --- | --- |
| `ESTAB` | اتصال برقرار است. |
| `TIME-WAIT` | اتصال بسته شده و سیستم آن را برای مدتی در این وضعیت نگه می‌دارد. |
| `CLOSE-WAIT` | سمت مقابل اتصال را بسته است، اما برنامه محلی هنوز آن را نبسته است. |
| `SYN-SENT` | درخواست اتصال ارسال شده و منتظر پاسخ است. |
| `LISTEN` | برنامه در حال گوش دادن روی پورت است. |
| `SYN-RECV` | درخواست اتصال دریافت شده و فرایند برقراری اتصال در جریان است. |

## ۳. بررسی اتصال‌های برقرارشده (ESTABLISHED)

```bash
# نمایش تعداد اتصال‌های ESTABLISHED به تفکیک PID
ss -Htanp state established | grep -oE 'pid=[0-9]+' | cut -d= -f2 | sort | uniq -c | sort -rn | head -20
```

این دستور برای شناسایی پردازش‌هایی مفید است که تعداد زیادی اتصال هم‌زمان دارند. نتیجه به سطح دسترسی کاربر و امکان مشاهده اطلاعات پردازش‌ها وابسته است.

## ۴. بررسی اتصال‌های TIME_WAIT

```bash
# شمارش اتصال‌های TIME_WAIT
ss -Htan state time-wait | wc -l
```

```bash
# نمایش مقصدهایی که بیشترین اتصال TIME_WAIT را دارند
ss -Htan state time-wait | awk '{print $5}' | sort | uniq -c | sort -rn | head -20
```

`TIME_WAIT` بخشی طبیعی از چرخه عمر TCP است. تعداد زیاد آن به‌تنهایی نشانه نشت Socket نیست؛ اما می‌تواند در کنار ایجاد مکرر اتصال‌های کوتاه‌مدت، به محدودیت پورت‌های موقت منجر شود.

## ۵. بررسی اتصال‌های CLOSE_WAIT

```bash
# نمایش تعداد اتصال‌های CLOSE_WAIT به تفکیک PID
ss -Htanp state close-wait | grep -oE 'pid=[0-9]+' | cut -d= -f2 | sort | uniq -c | sort -rn | head -20
```

افزایش مداوم `CLOSE_WAIT` برای یک پردازش می‌تواند نشانه بسته نشدن اتصال در برنامه باشد. مسیرهای Dispose و مدیریت Exception در برنامه را بررسی کنید.

## ۶. شناسایی مقصدهایی با بیشترین اتصال

```bash
# نمایش مقصدهایی که بیشترین اتصال ESTABLISHED را دارند
ss -Htan state established | awk '{print $5}' | sort | uniq -c | sort -rn | head -20
```

این خروجی مشخص می‌کند بیشترین اتصال‌ها به کدام IP و پورت مقصد برقرار شده‌اند.

## ۷. بررسی پورت‌های محلی پرتکرار

```bash
# نمایش پورت‌های محلی با بیشترین تعداد اتصال
ss -Htan | awk '{print $4}' | sed 's/.*://' | sort | uniq -c | sort -rn | head -20
```

این دستور پورت محلی را از خروجی `ss` استخراج می‌کند. در آدرس‌های IPv6 یا قالب‌های خاص ممکن است برای تحلیل دقیق‌تر به پردازش جداگانه نیاز باشد.

## ۸. مشاهده آمار کلی TCP

```bash
# نمایش آمار و شمارنده‌های شبکه در Kernel
nstat -az
```

در صورت نصب بودن `net-tools`، دستور زیر نیز آمار کلی شبکه را نمایش می‌دهد:

```bash
# نمایش آمار کلی پروتکل‌های شبکه
netstat -s
```

## ۹. بررسی محدوده پورت‌های موقت

```bash
# نمایش محدوده پورت‌های موقت IPv4
cat /proc/sys/net/ipv4/ip_local_port_range
```

خروجی معمولاً شامل دو عدد است که حد پایین و بالای محدوده پورت‌های موقت را مشخص می‌کنند.

```bash
# شمارش اتصال‌های TCP در وضعیت‌های رایج
ss -Htan | wc -l
```

این شمارش تعداد ردیف‌های اتصال TCP را نشان می‌دهد و معادل تعداد دقیق پورت‌های موقت مصرف‌شده نیست. برای تشخیص کمبود پورت باید وضعیت اتصال‌ها، محدوده پورت‌ها و خطاهای برنامه نیز بررسی شوند.

## ۱۰. بررسی مصرف حافظه Socket و Kernel

```bash
# نمایش آمار مصرف Socketهای شبکه در Kernel
cat /proc/net/sockstat
```

خروجی نمونه:

```text
sockets: used 1234
TCP: inuse 120 alloc 140 mem 25
UDP: inuse 10
```

فیلدهای مهم در خط TCP:

- `inuse`: تعداد Socketهای TCP در حال استفاده.
- `alloc`: تعداد ساختارهای Socket تخصیص‌یافته در Kernel.
- `mem`: تعداد صفحات حافظه مصرف‌شده برای بافرهای TCP.

مقادیر دقیق و فیلدهای خروجی ممکن است با نسخه Kernel تفاوت داشته باشند.

برای مشاهده اطلاعات حافظه Kernel نیز می‌توان از دستور زیر استفاده کرد:

```bash
# نمایش شاخص‌های مرتبط با حافظه Kernel
grep -E 'Slab|SReclaimable|SUnreclaim|MemAvailable' /proc/meminfo
```

## ۱۱. بررسی File Descriptorهای پردازش‌ها

در لینوکس Socketها نیز به‌صورت File Descriptor در اختیار پردازش قرار می‌گیرند. برای مشاهده پردازش‌هایی که بیشترین File Descriptor باز دارند:

```bash
# نمایش ۲۰ پردازش با بیشترین تعداد File Descriptor باز
for p in /proc/[0-9]*; do pid=${p##*/}; count=$(find "$p/fd" -maxdepth 1 -type l 2>/dev/null | wc -l); name=$(ps -p "$pid" -o comm= 2>/dev/null); printf '%s %s %s\n' "$count" "$pid" "$name"; done | sort -rn | head -20
```

این دستور تعداد تمام File Descriptorها را می‌شمارد، نه فقط Socketها. برای مشاهده Socketهای یک پردازش مشخص، از `lsof` استفاده کنید:

```bash
# نمایش Socketهای باز متعلق به یک PID مشخص
lsof -nP -a -p 1234 -i
```

## ۱۲. مشاهده اتصال‌های یک Process مشخص

```bash
# نمایش اتصال‌های TCP متعلق به PID مشخص
ss -Htanp | grep 'pid=1234'
```

در این دستور `1234` را با PID موردنظر جایگزین کنید. برای مشاهده تمام فایل‌ها و Socketهای باز پردازش نیز می‌توان از دستور زیر استفاده کرد:

```bash
# نمایش تمام File Descriptorهای باز یک پردازش
ls -l /proc/1234/fd
```

## ۱۳. بررسی محدودیت File Descriptor

```bash
# نمایش محدودیت File Descriptor برای Shell فعلی
ulimit -n
```

```bash
# نمایش حداکثر تعداد File Descriptor قابل تخصیص در سطح سیستم
cat /proc/sys/fs/file-max
```

```bash
# نمایش تعداد File Descriptorهای تخصیص‌یافته، آزاد و حداکثر مجاز
cat /proc/sys/fs/file-nr
```

محدودیت `ulimit -n` مربوط به Shell و پردازش‌هایی است که از آن اجرا می‌شوند. برای سرویس‌های `systemd` باید محدودیت همان سرویس، از جمله مقدار `LimitNOFILE`، نیز بررسی شود.

## ۱۴. مشاهده خلاصه وضعیت Socketها

```bash
# نمایش خلاصه تعداد Socketها و وضعیت پروتکل‌ها
ss -s
```

این دستور خلاصه‌ای از تعداد Socketها و وضعیت پروتکل‌های مختلف را نمایش می‌دهد و برای بررسی اولیه مناسب است.

## مقایسه دستورات Windows و Linux

| موضوع | Windows | Linux |
| --- | --- | --- |
| اتصال‌های TCP | `Get-NetTCPConnection` | `ss -tanp` |
| وضعیت اتصال‌ها | `Group-Object State` | `ss -s` یا گروه‌بندی خروجی `ss` |
| آمار TCP | `netstat -s` | `nstat -az` |
| TIME_WAIT | `Get-NetTCPConnection -State TimeWait` | `ss -tan state time-wait` |
| CLOSE_WAIT | `Get-NetTCPConnection -State CloseWait` | `ss -tan state close-wait` |
| محدوده پورت موقت | `netsh int ipv4 show dynamicport tcp` | `/proc/sys/net/ipv4/ip_local_port_range` |
| آمار حافظه Socket | Performance Counters | `/proc/net/sockstat` |
| محدودیت Handle / FD | Process Handle Count | `ulimit -n` و `/proc/sys/fs/file-max` |
| اتصال‌های یک Process | `-OwningProcess PID` | `ss -tanp` یا `lsof` |

## اولویت پیشنهادی برای عیب‌یابی Linux

برای شروع بررسی در Linux، این پنج دستور اطلاعات اولیه مناسبی ارائه می‌کنند:

```bash
# 1. خلاصه وضعیت Socketها
ss -s

# 2. تعداد اتصال‌ها به تفکیک وضعیت
ss -Htan | awk '{count[$1]++} END {for (state in count) print state,count[state]}' | sort -k2,2nr

# 3. آمار مصرف Socket در Kernel
cat /proc/net/sockstat

# 4. محدوده پورت‌های موقت
cat /proc/sys/net/ipv4/ip_local_port_range

# 5. وضعیت File Descriptorهای سیستم
cat /proc/sys/fs/file-nr
```

در لینوکس نیز تعداد زیاد `TIME_WAIT` به‌تنهایی اثبات‌کننده نشت Socket نیست. برای تشخیص دقیق باید تعداد اتصال‌ها، مصرف حافظه Socket، محدودیت File Descriptor و روند تغییر آن‌ها در طول زمان بررسی شوند.

## بررسی‌های تکمیلی برای برنامه‌های .NET

اگر Process مشکوک متعلق به یک سرویس .NET است، موارد زیر ارزش بررسی دارند:

- **طول عمر HttpClient:** ایجاد مکرر نمونه‌های `HttpClient` می‌تواند باعث افزایش اتصال‌های کوتاه‌مدت و مشکلات مرتبط با پورت‌های موقت شود. استفاده از `IHttpClientFactory` یا مدیریت صحیح طول عمر `HttpClient` را بررسی کنید.
- **آزادسازی Socket و TcpClient:** اطمینان حاصل کنید منابع شبکه پس از پایان کار، از جمله در مسیرهای بروز Exception، به‌درستی آزاد می‌شوند.
- **مدیریت اتصال‌های هم‌زمان:** تعداد درخواست‌های هم‌زمان و محدودیت‌های اتصال به سرویس‌های مقصد را بررسی کنید.
- **Connection Pool:** تنظیمات Pool و نحوه استفاده از اتصال‌های HTTP و پایگاه داده را بررسی کنید.
- **مدیریت Timeout و Cancellation:** درخواست‌هایی که برای مدت طولانی باز می‌مانند می‌توانند منابع اتصال را اشغال کنند.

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
