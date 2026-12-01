---
title: "مرجع کامل دستورات عیب‌یابی شبکه، سرور و زیرساخت در لینوکس و ویندوز (بدون ابزار اضافه و با ابزار)"
description: "راهنمای جامع و عملی دستورات عیب‌یابی برای مهندسان DevOps، شبکه و زیرساخت؛ از تست دسترسی به سرور دیگر، بررسی پورت و DNS و SSL تا تحلیل منابع سیستم و لاگ‌ها در لینوکس و ویندوز (ابتدا دستورات پیش‌فرض سیستم‌عامل و سپس ابزارهای حرفه‌ای اضافه)."
categories: [devops, linux, network]
tags: [devops, troubleshooting, linux, windows, network, sysadmin, powershell, bash, debugging]
---

وقتی در محیط پروداکشن یک سرویس بالا نمی‌آید، درخواست‌ها به یک سرور دیگر تایم‌اوت می‌خورند یا سرعت سیستم به شکل عجیبی افت کرده است، اولین چیزی که یک مهندس `DevOps`، شبکه یا زیرساخت به آن نیاز دارد، دسترسی سریع به دستورات درست برای ریشه‌یابی مشکل است.

در سرورهای واقعی (به‌خصوص سرورهای ایزوله یا پروداکشن) همیشه امکان نصب ابزارهای جانبی وجود ندارد؛ به همین دلیل این راهنما به **دو بخش مجزا** تقسیم شده است:

1. **بخش اول: دستورات پیش‌فرض سیستم‌عامل (بدون نیاز به نصب ابزار اضافه)** در لینوکس و ویندوز (`CMD` و `PowerShell`)
2. **بخش دوم: ابزارهای تکمیلی (نیازمند نصب)** که عیب‌یابی‌های پیچیده را بسیار سریع‌تر و دقیق‌تر می‌کنند.

---

## بخش اول: دستورات پیش‌فرض (بدون نیاز به نصب ابزار اضافه)

در این بخش فقط از ابزارهایی استفاده می‌کنیم که به صورت پیش‌فرض روی اکثر توزیع‌های لینوکس (`Ubuntu`/`Debian`/`RHEL`) و ویندوز سرور/کلاینت وجود دارند.

---

### ۱. تست دسترسی به سرور دیگر (Connectivity & Port Check)

وقتی می‌خواهید بفهمید «آیا این سرور اصلاً به سرور مقصد دسترسی دارد یا نه؟» نباید فقط به `ping` اکتفا کنید؛ چون بسیاری از سرورها و فایروال‌ها `ICMP` را می‌بندند اما پورت سرویس (مثلاً `443` یا `5432`) باز است.

#### در لینوکس

```bash
# ۱. تست پایه لایه شبکه (ICMP) با تعداد محدود بسته
ping -c 4 10.10.20.5

# ۲. تست باز بودن یک پورت TCP بدون نیاز به telnet یا nc (با ویژگی داخلی Bash)
timeout 3 bash -c 'cat < /dev/null > /dev/tcp/10.10.20.5/5432' && echo "OPEN" || echo "CLOSED/TIMEOUT"

# ۳. تست ارتباط HTTP/HTTPS و دیدن کد وضعیت و زمان‌های اتصال
curl -Iv --connect-timeout 5 https://api.example.com

# ۴. اندازه‌گیری دقیق زمان DNS، اتصال TCP، هندشیک TLS و اولین بایت پاسخ
curl -o /dev/null -s -w "dns: %{time_namelookup}s | connect: %{time_connect}s | tls: %{time_appconnect}s | ttfb: %{time_starttransfer}s | total: %{time_total}s\n" https://api.example.com
```

> **نکته:** اگر دستور `bash -c '... > /dev/tcp/IP/PORT'` فوراً خطای `Connection refused` داد یعنی بسته به سرور مقصد رسیده ولی سرویس روی آن پورت گوش نمی‌دهد. اگر تا پایان `timeout 3` منتظر ماند یعنی احتمالاً فایروال بسته را `DROP` کرده است.

#### در ویندوز (`PowerShell` و `CMD`)

```powershell
# ۱. تست پینگ ساده
ping -n 4 10.10.20.5

# ۲. بهترین جایگزین پیش‌فرض برای telnet در پاورشل (تست پورت TCP)
Test-NetConnection -ComputerName 10.10.20.5 -Port 5432

# ۳. تست پورت با خروجی خلاصه و سریع
(Test-NetConnection -ComputerName 10.10.20.5 -Port 443).TcpTestSucceeded

# ۴. تست دسترسی HTTP/HTTPS در PowerShell
Invoke-WebRequest -Uri "https://api.example.com" -Method Head -TimeoutSec 5 -UseBasicParsing

# ۵. تست سریع در ویندوزهای جدیدتر که curl.exe پیش‌فرض دارند (از ویندوز ۱۰/سرور ۲۰۱۹ به بعد)
curl.exe -Iv --connect-timeout 5 https://api.example.com
```

---

### ۲. بررسی مسیر شبکه و مسیریابی (Routing & Path)

برای اینکه بفهمید ترافیک از چه `Gateway` و چه مسیرهایی عبور می‌کند و در کجا متوقف می‌شود:

#### در لینوکس

```bash
# نمایش جدول مسیریابی (Routing Table)
ip route show
# یا مشخص کردن مسیر دقیق برای رسیدن به یک IP خاص (بسیار کاربردی در سرورهای چندکارته)
ip route get 8.8.8.8

# ردیابی مسیر بسته‌ها (بسته به توزیع ممکن است traceroute یا tracepath پیش‌فرض باشد)
tracepath -n 10.10.20.5
# یا در صورت وجود:
traceroute -n 10.10.20.5

# نمایش جدول ARP (مشاهده همسایه‌های لایه ۲ و تشخیص تداخل IP)
ip neigh show
```

#### در ویندوز

```powershell
# نمایش جدول مسیریابی
route print
# یا در PowerShell:
Get-NetRoute -AddressFamily IPv4

# ردیابی مسیر
tracert -d 10.10.20.5

# ردیابی مسیر + بررسی Packet Loss در طول چند دقیقه (پیش‌فرض در ویندوز)
pathping -n 10.10.20.5

# نمایش جدول ARP
arp -a
```

---

### ۳. بررسی وضعیت کارت شبکه و IP ها

#### در لینوکس

```bash
# نمایش خلاصه و رنگی آدرس‌های IP و وضعیت UP/DOWN کارت‌ها
ip -br addr show

# نمایش آمار خطاها و پکت‌های Drop شده روی کارت شبکه (برای تشخیص مشکل سخت‌افزاری یا MTU)
ip -s link show eth0

# بررسی تنظیمات DNS سیستم
cat /etc/resolv.conf
# یا در سیستم‌های دارای systemd-resolved:
resolvectl status
```

#### در ویندوز

```powershell
# نمایش کامل IP، Gateway، DNS و MAC
ipconfig /all

# نسخه مرتب‌تر در PowerShell
Get-NetIPConfiguration
Get-NetAdapter | Select-Object Name, Status, LinkSpeed

# مشاهده آمار خطا و پکت‌های Drop شده روی کارت شبکه
Get-NetAdapterStatistics
```

---

### ۴. عیب‌یابی DNS (Name Resolution)

خیلی وقت‌ها سرور مقصد مشکلی ندارد و فقط نام دامنه درست `Resolve` نمی‌شود یا کش قدیمی است.

#### در لینوکس

```bash
# تست Resolve بر اساس ترتیب فایل /etc/nsswitch.conf و /etc/hosts (شبیه‌ساز واقعی رفتار اپلیکیشن)
getent hosts api.example.com

# اگر nslookup یا host روی سیستم باشد:
nslookup api.example.com
nslookup api.example.com 8.8.8.8

# بررسی فایل hosts محلی برای اطمینان از نبودن Override اشتباه
cat /etc/hosts
```

#### در ویندوز

```powershell
# تست DNS با PowerShell (دقیق‌تر از nslookup)
Resolve-DnsName api.example.com
Resolve-DnsName api.example.com -Server 8.8.8.8 -Type A

# تست با nslookup
nslookup api.example.com

# مشاهده و پاک کردن کش DNS ویندوز
ipconfig /displaydns
ipconfig /flushdns

# بررسی فایل hosts
Get-Content C:\Windows\System32\drivers\etc\hosts
```

---

### ۵. بررسی پورت‌های باز و اتصالات فعال (Listening Ports & Connections)

برای اینکه بفهمید «آیا سرویس واقعاً روی پورت درست و روی `0.0.0.0` (یا `127.0.0.1`) گوش می‌دهد؟» و «چه تعداد اتصال در وضعیت `TIME_WAIT` یا `CLOSE_WAIT` مانده‌اند؟»:

#### در لینوکس

> توجه: در لینوکس‌های مدرن دستور `ss` جایگزین `netstat` شده و به صورت پیش‌فرض نصب است.

```bash
# نمایش تمام پورت‌های در حال گوش دادن (TCP و UDP) به همراه نام پروسه
sudo ss -tulnp

# نمایش تمام اتصالات فعال TCP
ss -tan

# شمارش اتصالات بر اساس وضعیت (ESTABLISHED, TIME-WAIT, CLOSE-WAIT, SYN-SENT)
ss -tan | awk 'NR>1 {print $1}' | sort | uniq -c | sort -nr

# پیدا کردن اینکه چه پروسه‌ای پورت 8080 را اشغال کرده است
sudo ss -tulnp | grep :8080
```

**تفسیر سریع وضعیت‌های مهم:**
- `SYN-SENT` زیاد: سرور شما درخواست اتصال فرستاده ولی جوابی نگرفته (فایروال یا قطعی شبکه در مسیر).
- `CLOSE-WAIT` زیاد: سرور مقابل اتصال را بسته، اما اپلیکیشن خودتان سوکت را نبسته (باگ یا Leak در کد).
- `TIME-WAIT` زیاد: تعداد بسیار بالای درخواست‌های کوتاه‌مدت (احتمال پر شدن Ephemeral Ports).

#### در ویندوز

```powershell
# نمایش پورت‌های در حال گوش دادن به همراه PID پروسه (CMD)
netstat -ano | findstr LISTENING

# پیدا کردن نام پروسه از روی PID
tasklist /FI "PID eq 4512"

# روش مدرن و تمیز در PowerShell (نمایش پورت، PID و نام پروسه یکجا)
Get-NetTCPConnection -State Listen | Select-Object LocalAddress, LocalPort, OwningProcess, @{N='Process';E={(Get-Process -Id $_.OwningProcess).ProcessName}} | Sort-Object LocalPort

# شمارش وضعیت اتصالات در PowerShell (معادل آمار ss در لینوکس)
Get-NetTCPConnection | Group-Object State | Select-Object Name, Count
```

---

### ۶. بررسی فایروال (Firewall)

#### در لینوکس

```bash
# اوبونتو / دبیان (UFW)
sudo ufw status verbose

# ردهت / راکی / سنت‌او‌اس (firewalld)
sudo firewall-cmd --list-all

# بررسی مستقیم قوانین کرنل (iptables یا nftables)
sudo iptables -L -n -v
sudo nft list ruleset
```

#### در ویندوز

```powershell
# مشاهده وضعیت پروفایل‌های فایروال (Domain, Private, Public)
Get-NetFirewallProfile | Select-Object Name, Enabled, DefaultInboundAction, DefaultOutboundAction

# جستجوی قوانین فایروال برای یک پورت خاص (مثلاً 1433 یا 80)
Get-NetFirewallPortFilter | Where-Object {$_.LocalPort -eq 1433} | Get-NetFirewallRule | Select-Object DisplayName, Enabled, Direction, Action

# دستور قدیمی‌تر ولی سریع در CMD
netsh advfirewall show allprofiles state
```

---

### ۷. بررسی گواهی SSL/TLS و زمان سیستم (Certificates & Time)

بسیاری از خطاهای ارتباط بین دو سرور به خاطر منقضی شدن گواهی `SSL` یا اختلاف ساعت (`Time Drift`) رخ می‌دهد.

#### در لینوکس

```bash
# بررسی گواهی SSL یک سرور از راه دور و تاریخ انقضای آن (با openssl پیش‌فرض)
echo | openssl s_client -servername api.example.com -connect api.example.com:443 2>/dev/null | openssl x509 -noout -dates -subject -issuer

# بررسی همگام‌سازی زمان سیستم (NTP)
timedatectl status
```

#### در ویندوز

```powershell
# بررسی تاریخ انقضای گواهی یک سایت با PowerShell بدون ابزار اضافه
$req = [Net.HttpWebRequest]::Create("https://api.example.com")
try { $req.GetResponse().Dispose() } catch {}
$req.ServicePoint.Certificate | Select-Object Subject, Issuer, @{N='NotAfter';E={$_.GetExpirationDateString()}}

# بررسی وضعیت همگام‌سازی ساعت ویندوز
w32tm /query /status
```

---

### ۸. بررسی منابع سیستم: CPU، RAM، Disk و I/O

گاهی مشکل از شبکه نیست؛ سرور مقصد به دلیل پر شدن دیسک، کمبود `Inode` یا قفل شدن `I/O` پاسخ نمی‌دهد.

#### در لینوکس

```bash
# ۱. بررسی آپتایم و Load Average (مقایسه با تعداد هسته‌های CPU با nproc)
uptime && nproc

# ۲. وضعیت حافظه رم و Swap به صورت خوانا
free -h

# ۳. وضعیت فضای دیسک
df -h

# ۴. بررسی پر شدن Inode ها (خیلی مهم! گاهی دیسک جا دارد ولی فایل کوچک زیاد است و اجازه ساخت فایل نمی‌دهد)
df -i

# ۵. پیدا کردن پوشه‌های حجیم در مسیر فعلی
du -h --max-depth=1 | sort -hr | head -n 15

# ۶. مشاهده وضعیت لحظه‌ای CPU، Swap و I/O wait (هر ۱ ثانیه، ۵ بار)
vmstat 1 5

# ۷. بررسی زنده پروسه‌های پرمصرف (با top پیش‌فرض؛ کلید M برای مرتب‌سازی RAM و P برای CPU)
top
# یا گرفتن ۱۰ پروسه پرمصرف CPU و RAM بدون ورود به محیط تعاملی:
ps aux --sort=-%cpu | head -n 11
ps aux --sort=-%mem | head -n 11
```

#### در ویندوز

```powershell
# ۱. بررسی وضعیت دیسک‌ها (فضای کل و فضای آزاد)
Get-CimInstance Win32_LogicalDisk -Filter "DriveType=3" | Select-Object DeviceID, @{N='Size(GB)';E={[math]::Round($_.Size/1GB,2)}}, @{N='Free(GB)';E={[math]::Round($_.FreeSpace/1GB,2)}}

# ۲. بررسی مصرف RAM کل و آزاد
Get-CimInstance Win32_OperatingSystem | Select-Object @{N='TotalRAM(GB)';E={[math]::Round($_.TotalVisibleMemorySize/1MB,2)}}, @{N='FreeRAM(GB)';E={[math]::Round($_.FreePhysicalMemory/1MB,2)}}

# ۳. ۱۰ پروسه پرمصرف بر اساس RAM
Get-Process | Sort-Object WorkingSet64 -Descending | Select-Object -First 10 Name, Id, @{N='RAM(MB)';E={[math]::Round($_.WorkingSet64/1MB,1)}}, CPU

# ۴. ۱۰ پروسه پرمصرف بر اساس CPU
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10 Name, Id, CPU
```

---

### ۹. بررسی سرویس‌ها و لاگ‌های سیستم (Services & Logs)

#### در لینوکس

```bash
# لیست سرویس‌هایی که Fail شده‌اند
systemctl --failed

# وضعیت دقیق یک سرویس خاص
sudo systemctl status nginx --no-pager

# مشاهده لاگ‌های یک سرویس (۵۰ خط آخر و دنبال کردن زنده)
sudo journalctl -u nginx -n 50 -f

# مشاهده لاگ‌های کرنل و خطاهای سخت‌افزاری یا OOM Killer (کشته شدن پروسه به خاطر کمبود رم)
sudo dmesg -T | grep -iE "oom|killed|error|fail" | tail -n 20
```

#### در ویندوز

```powershell
# مشاهده سرویس‌هایی که باید خودکار بالا بیایند ولی متوقف هستند
Get-Service | Where-Object {$_.StartType -eq 'Automatic' -and $_.Status -ne 'Running'}

# مشاهده ۲۰ خطای اخیر در Event Log بخش System و Application
Get-WinEvent -LogName System -MaxEvents 20 | Where-Object {$_.LevelDisplayName -in @('Error','Critical')} | Format-Table TimeCreated, ProviderName, Message -Wrap
Get-WinEvent -LogName Application -MaxEvents 20 | Where-Object {$_.LevelDisplayName -eq 'Error'} | Format-Table TimeCreated, ProviderName, Message -Wrap
```

---

## بخش دوم: ابزارهای تکمیلی (نیازمند نصب)

وقتی دستورات پیش‌فرض نشان می‌دهند که «مشکل وجود دارد» اما برای پیدا کردن ریشه دقیق (مثل پکت‌لاس، اسنیف ترافیک، گلوگاه دیسک یا تست پهنای باند) به دید عمیق‌تری نیاز دارید، این ابزارها بهترین انتخاب‌ها هستند.

---

### ۱. `mtr` - ترکیب `ping` و `traceroute` زنده

بهترین ابزار برای تشخیص **Packet Loss** و **Jitter** در مسیر رسیدن به یک سرور دیگر (خیلی دقیق‌تر از `traceroute` ساده).

**نصب:**
```bash
# Ubuntu/Debian
sudo apt update && sudo apt install -y mtr-tiny
# RHEL/Rocky
sudo dnf install -y mtr
```

**دستورات کاربردی:**
```bash
# گزارش دقیق با ۱۰۰ بسته (بدون حل نام DNS برای سرعت بالا)
mtr -rw -c 100 -n 10.10.20.5

# تست روی پورت TCP (وقتی ICMP بسته است)
mtr -rw -T -P 443 -c 50 -n api.example.com
```
*(در ویندوز می‌توانید از **WinMTR** استفاده کنید.)*

---

### ۲. `nmap` - بررسی پورت‌ها، فایروال و سرویس‌های شبکه

وقتی می‌خواهید باز بودن چند پورت را همزمان تست کنید یا بفهمید پورت `Filtered` است (فایروال مسدود کرده) یا `Closed` (سرویس خاموش است).

**نصب:**
```bash
# Ubuntu/Debian
sudo apt install -y nmap
# Windows (با winget)
winget install Insecure.Nmap
```

**دستورات کاربردی:**
```bash
# تست سریع چند پورت مشخص روی سرور مقصد
nmap -Pn -p 22,80,443,5432,6379 10.10.20.5

# تشخیص نسخه سرویس و سیستم‌عامل (برای بررسی اینکه پشت پورت دقیقاً چه چیزی است)
nmap -sV -p 443,8080 10.10.20.5
```

---

### ۳. `nc` (`netcat`) یا `ncat` - تست اتصال TCP/UDP و انتقال داده

برای تست سریع پورت‌های **UDP** (که ابزارهای معمولی نمی‌توانند تست کنند) و ساخت یک شنونده ساده برای تست فایروال بین دو سرور.

**نصب:**
```bash
# Ubuntu/Debian
sudo apt install -y netcat-openbsd
# RHEL/Rocky
sudo dnf install -y nmap-ncat
```

**دستورات کاربردی:**
```bash
# تست باز بودن پورت TCP
nc -zv -w 3 10.10.20.5 5432

# تست باز بودن پورت UDP (مثلاً DNS یا Syslog)
nc -zvu -w 3 10.10.20.5 53

# باز کردن موقت یک پورت روی سرور مقصد برای تست عبور ترافیک از فایروال
# روی سرور مقصد:
nc -l -p 9999
# روی سرور مبدا:
nc -zv 10.10.20.5 9999
```

---

### ۴. `tcpdump` و `tshark` - ضبط و تحلیل ترافیک شبکه (Packet Capture)

وقتی مطمئن نیستید بسته اصلاً به سرور می‌رسد یا نه، یا می‌خواهید ببینید چرا `TLS Handshake` یا کوئری دیتابیس قطع می‌شود.

**نصب:**
```bash
# Ubuntu/Debian
sudo apt install -y tcpdump
# برای تحلیل پیشرفته پروتکل‌ها:
sudo apt install -y tshark
# Windows (همراه Wireshark نصب می‌شود):
winget install WiresharkFoundation.Wireshark
```

**دستورات کاربردی:**
```bash
# دیدن ترافیک رد و بدل شده با یک سرور خاص روی پورت مشخص
sudo tcpdump -i any -nn host 10.10.20.5 and port 5432

# دیدن پکت‌های DNS
sudo tcpdump -i any -nn port 53

# ذخیره پکت‌ها در فایل برای باز کردن با Wireshark روی سیستم شخصی
sudo tcpdump -i any -nn -w /tmp/capture.pcap host 10.10.20.5
```

---

### ۵. `iperf3` - اندازه‌گیری پهنای باند واقعی بین دو سرور

برای زمانی که سرعت کپی فایل یا ارتباط بین دو سرور کند است و می‌خواهید حداکثر توان شبکه را بسنجید.

**نصب:**
```bash
# Linux
sudo apt install -y iperf3
# Windows
winget install ar51an.iPerf3
```

**دستورات کاربردی:**
```bash
# ۱. روی سرور مقصد (حالت سرور):
iperf3 -s

# ۲. روی سرور مبدا (تست سرعت ۱۰ ثانیه‌ای با ۴ رشته همزمان):
iperf3 -c 10.10.20.5 -P 4 -t 10

# تست سرعت معکوس (دانلود از سرور مقصد به مبدا):
iperf3 -c 10.10.20.5 -R
```

---

### ۶. `dig` - عیب‌یابی عمیق DNS

از `nslookup` بسیار دقیق‌تر است و اطلاعات کاملی از رکوردها، `TTL` و مسیر `DNS` می‌دهد.

**نصب:**
```bash
# Ubuntu/Debian
sudo apt install -y dnsutils
# RHEL/Rocky
sudo dnf install -y bind-utils
```

**دستورات کاربردی:**
```bash
# گرفتن پاسخ کوتاه و مستقیم IP
dig +short api.example.com

# پرس‌وجو از یک DNS Server مشخص
dig @1.1.1.1 api.example.com A

# بررسی رکوردهای MX، TXT یا CNAME
dig example.com MX +noall +answer

# ردیابی کامل مسیر DNS از Root Server ها
dig +trace api.example.com
```

---

### ۷. ابزارهای مانیتورینگ زنده منابع (`htop`، `iotop`، `iftop`، `ncdu`)

اگر با `top` و `vmstat` دیدید که سیستم زیر فشار است، این ابزارها دقیقاً نشان می‌دهند **کدام پروسه** باعث فشار شده است:

**نصب:**
```bash
# Ubuntu/Debian
sudo apt install -y htop iotop iftop ncdu
```

**کاربرد هرکدام:**
- `htop`: نمایش گرافیکی‌تر و رنگی `CPU`، هسته‌ها، `RAM` و درخت پروسه‌ها.
- `sudo iotop -o`: نشان می‌دهد **دقیقاً کدام پروسه** در حال خواندن و نوشتن سنگین روی دیسک است.
- `sudo iftop -nNP`: نشان می‌دهد **دقیقاً کدام IP و پورت** در حال مصرف پهنای باند شبکه سرور است.
- `ncdu /var/log`: اسکن سریع دیسک و پیدا کردن فایل‌ها و پوشه‌هایی که فضا را پر کرده‌اند (بسیار سریع‌تر و راحت‌تر از `du`).

---

### ۸. ابزارهای حرفه‌ای برای ویندوز (`Sysinternals Suite`)

در سرورهای ویندوزی، مجموعه رایگان و رسمی مایکروسافت یعنی **Sysinternals** بهترین ابزار عیب‌یابی است:

**نصب سریع با `winget`:**
```powershell
winget install Microsoft.Sysinternals.Suite
```

**مهم‌ترین ابزارهای این مجموعه:**
- **`psping`**: معادل `ping` روی پورت `TCP` با اندازه‌گیری دقیق تاخیر (Latency):
  ```powershell
  psping -n 10 10.10.20.5:5432
  ```
- **`TCPView`**: نمایش گرافیکی و زنده تمام پورت‌های باز، اتصالات فعال و پروسه‌های پشت آن‌ها.
- **`Process Explorer`**: جایگزین بسیار پیشرفته Task Manager برای دیدن فایل‌ها، DLL ها و رشته‌های درگیر هر پروسه.
- **`ProcMon` (Process Monitor)**: رصد زنده تمام دسترسی‌های فایل، رجیستری و شبکه برای فهمیدن اینکه یک برنامه چرا `Access Denied` می‌خورد یا کرش می‌کند.

---

## چک‌لیست سریع عیب‌یابی (از پایین به بالا)

وقتی دو سرور به هم وصل نمی‌شوند، این ترتیب را به صورت مرحله‌به‌مرحله جلو بروید تا در کمتر از ۲ دقیقه علت را پیدا کنید:

1. **لایه شبکه و مسیر:** آیا `ip route get <DEST_IP>` مسیر درستی نشان می‌دهد؟
2. **لایه نام‌گذاری (DNS):** آیا `getent hosts` یا `Resolve-DnsName` آی‌پی درست را برمی‌گرداند؟
3. **لایه پورت (TCP):** آیا `bash /dev/tcp` یا `Test-NetConnection` پورت را باز می‌بیند؟
   - اگر **Timeout** داد ← مشکل فایروال یا مسیریابی (`ufw`, `iptables`, `Windows Firewall`, Security Group).
   - اگر **Connection Refused** داد ← بسته رسیده ولی سرویس روی سرور مقصد خاموش است یا فقط روی `127.0.0.1` گوش می‌دهد (`ss -tulnp` / `Get-NetTCPConnection` را در سرور مقصد چک کنید).
4. **لایه TLS / HTTP:** آیا گواهی منقضی نشده (`openssl s_client`) و زمان دو سرور یکی است (`timedatectl` / `w32tm`)؟
5. **لایه منابع و لاگ:** آیا دیسک پر نشده (`df -h` / `df -i`) و سرویس خطایی در `journalctl` یا `Event Viewer` ثبت نکرده است؟
