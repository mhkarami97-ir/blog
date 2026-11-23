---
title: "راهنمای جامع میررهای ایرانی برای برنامه نویسان و دوآپس"
description: "میرر چیست و چطور در داکر، پایتون، نود، لینوکس، گو، فلاتر، هاگینگ‌فیس و دات‌نت بدون فیلترشکن بسته‌ها را دانلود کنیم؟ راهنمای عملی کانفیگ، تست سلامت و ریورت به همراه لیست کامل آدرس تمام میررها و ابزارها."
categories: [devops, linux]
tags: [mirror, docker, pypi, npm, ubuntu, devops, iran-network, bypass-sanctions, huggingface, go, rust]
---

اگر در ایران با سرور، کدنویسی، کانتینر یا دیپلوی پایپ‌لاین‌های `CI/CD` سر و کار داشته باشید، حتماً بارها با این کابوس دست‌وپنجه نرم کرده‌اید:
دستور `docker pull` بعد از دو دقیقه معطلی با خطای `Client.Timeout` یا `403 Forbidden` فیل می‌شود؛ پروژه جدیدی را کلون کرده‌اید اما `npm install` سر دانلود یک پکیج گره می‌خورد؛ سرور جدید لینوکسی بالا آورده‌اید و حتی `apt update` قادر نیست با ریپازیتوری رسمی اوبونتو ارتباط برقرار کند؛ یا می‌خواهید یک مدل اوپن‌سورس را از `Hugging Face` تست کنید اما به سد تحریم می‌خورید.

راهکار دم‌دستی خیلی‌ها انداختن فیلترشکن و پروکسی روی سرور یا ترمینال است. اما هرکس حداقل یک‌بار این مسیر را رفته باشد می‌داند پروکسی روی سرور پروداکشن یعنی دردسر بی‌پایان: نشت `DNS`، قطعی مداوم تانل، افت شدید پهنای باند و پیچیدگی‌های بی‌مورد شبکه.

اینجاست که **میررها (Mirrors) و کش‌های داخلی** به عنوان پایدارترین، سریع‌ترین و بی‌دردسرترین راه‌حل به میدان می‌آیند. در این پست، اول خیلی شفاف و خودمانی بررسی می‌کنیم که اصلاً میرر چیست و چه فرقی با پروکسی دارد، بعد راهنمای راه‌اندازی و کانفیگ گام‌به‌گام را برای تک‌تک ابزارها مرور می‌کنیم، و در انتها **لیست کامل تمام آدرس‌های میرر به تفکیک ابزار و ارائه‌دهنده** را برای ارجاع سریع آورده‌ایم.

---

## ۱. میرر (Mirror) چیست و چطور کار می‌کند؟

به زبان خیلی ساده: **میرر یعنی کپی برابر با اصلِ یک مخزن جهانی در یک سرور داخلی.**

وقتی شما می‌گویید `pip install fastapi`، سیستم‌عامل به سرورهای `pypi.org` وصل می‌شود که در هلند یا آمریکاست. اما وقتی از یک میرر ایرانی استفاده می‌کنید، سیستم شما این بسته را از سروری در دیتاسنترهای داخل کشور (مثل افرانت، برج میلاد، آسیاتک یا رانفلر) دانلود می‌کند.

### تفاوت Full Mirror با Pull-Through Cache

میررهایی که در ایران راه‌اندازی شده‌اند معمولاً از دو سازوکار استفاده می‌کنند:

1. **میرر کامل (Full Mirror):** کل محتوای یک مخزن (مثلاً صدها گیگابایت مخازن اوبونتو یا آرچ‌لینوکس) به صورت زمان‌بندی‌شده (مثلاً ساعتی یا روزانه) روی سرور داخلی سنک (Sync) می‌شود. چه شما اولین کسی باشید که یک بسته را می‌خواهید و چه هزارمین نفر، بسته آماده دانلود است.
2. **کش ترانزیتی (Pull-Through Cache):** این مدل در سرویس‌های ابری مثل داکر آروان، لیارا یا آسیاتک خیلی رایج است. سرور محلی ابتدا خالی است یا فقط بسته‌های پرتقاضا را دارد. وقتی شما بسته‌ای را درخواست می‌کنید، سرور میرر آن را از مخزن اصلی جهانی با پهنای باند دیتاسنتری خود دانلود کرده، یک نسخه را به شما تحویل می‌دهد و یک نسخه را در حافظه کش خود ذخیره می‌کند. درخواست نفرات بعدی با حداکثر سرعت شبکه داخلی پاسخ داده می‌شود.

### چرا به جای پروکسی باید از میرر استفاده کنیم؟

| معیار | استفاده از فیلترشکن / پروکسی | استفاده از میرر داخلی (Mirror) |
| :--- | :--- | :--- |
| **سرعت و تاخیر** | افت سرعت زیاد، پینگ بالای ۱۵۰ میلی‌ثانیه | دانلود با حداکثر ظرفیت لینک دیتاسنتر، پینگ زیر ۲۰ms |
| **پایداری روی سرور** | ریست مکرر، بلاک شدن پورت‌ها، نیاز به نگهداشت سرویس پروکسی | راه‌اندازی با یک تغییر کانفیگ استاندارد، بدون وابستگی به پراسس جانبی |
| **هزینه ترافیک** | مصرف ترافیک بین‌الملل | محاسبه با تعرفه ترافیک داخلی (نیم‌بها یا یک‌سوم) |
| **امنیت پایپ‌لاین** | ریسک نشت دیتا از تانل‌های ناشناس | استفاده از هش، کلیدهای اعتبارسنجی و امضاهای امنیتی استاندارد بسته‌ها |

---

## ۲. هشدارهای فنی قبل از دست به کار شدن

قبل از اینکه کانفیگ‌ها را کپی کنید، سه نکته فنی را در ذهن داشته باشید:

1. **سهمیه ۲۰۰۰ ریکوئست رایگان رانفلر:** یکی از کامل‌ترین ارائه‌دهندگان میرر، سرویس `RunFlare` است؛ اما حواستان باشد سهمیه رایگان آن **۲۰۰۰ درخواست به ازای هر IP** است. اگر ترافیک پروداکشن بالایی دارید، باید آی‌پی سرور خود را در پنل آن ثبت کنید.
2. **پروتکل امنیتی HTTPS در برابر HTTP:** برخی ارائه‌دهندگان قدیمی‌تر مخازن لینوکسی را با `http://` سرو می‌کنند. با این‌که پکیج‌های لینوکسی (مثل `apt` و `pacman`) به کمک کلیدهای `GPG` در مقصد احراز هویت می‌شوند و محتوای مخرب نمی‌تواند وارد شود، اما همیشه اولویت را به میررهای `https://` بدهید تا ترافیک در شبکه لوکال مخدوش نشود. همچنین به هیچ عنوان از گزینه‌هایی مثل `trusted=yes` بدون دلیل موجه استفاده نکنید.
3. **امکان تست زنده قبل از فیکس کردن کانفیگ:** همیشه قبل از اینکه کانفیگ را به فایل اصلی سیستم‌عامل اعمال کنید، با یک دستور `curl` ساده مطمئن شوید که سرور هدف بالاست و پاسخ ۲۰۰ می‌دهد.

---

## ۳. راهنمای کاربردی استفاده از میررها در ابزارهای مختلف

در این بخش، نحوه تنظیم، تست و بازگشت به حالت اولیه (`Revert`) برای ابزارهای پرکاربرد آورده شده است.

---

### ۳.۱. داکر (Docker Hub و رجیستری‌های کانتینر)

برای داکر تمیزترین و استانداردترین روش، تنظیم داکر دیمن (`daemon.json`) است تا در صورت قطعی هر میرر، داکر خودکار سراغ بعدی برود.

#### تنظیم `registry-mirrors`:
فایل `/etc/docker/daemon.json` را باز کنید (اگر وجود ندارد بسازید):

```json
{
  "registry-mirrors": [
    "https://docker.arvancloud.ir",
    "https://mirror-docker.runflare.com",
    "https://docker.iranserver.com",
    "https://docker.mobinhost.com",
    "https://docker-mirror.liara.ir"
  ]
}
```

سپس سرویس داکر را مجدداً لود کنید:

```bash
sudo systemctl daemon-reload
sudo systemctl restart docker
```

#### تست صحت کارکرد:
```bash
docker pull hello-world:latest
docker run --rm hello-world
```

> **نکته برای ایمیج‌های خارج از Docker Hub:** اگر می‌خواهید ایمیج‌هایی از `ghcr.io`، `gcr.io` یا `registry.k8s.io` بگیرید، میرر داکر رانفلر به صورت هوشمند این ریپازیتوری‌ها را هم پروکسی می‌کند:  
> `docker pull mirror-docker.runflare.com/google-containers/pause:3.9`

---

### ۳.۲. پایتون (Python / pip / PyPI)

#### تنظیم دائم:
```bash
pip config --user set global.index-url https://mirror-pypi.runflare.com/simple
```

همچنین می‌توانید مستقیماً فایل `~/.config/pip/pip.conf` (در لینوکس) یا `%APPDATA%\pip\pip.ini` (در ویندوز) را ویرایش کنید:

```ini
[global]
index-url = https://mirror-pypi.runflare.com/simple
```

#### تست سریع:
```bash
pip install --dry-run requests
```

#### بازگشت به حالت اول (Revert):
```bash
pip config --user unset global.index-url
```

---

### ۳.۳. نود جی‌اس (Node.js / npm, Yarn, pnpm)

#### تنظیم برای `npm`:
```bash
npm config set registry https://mirror-npm.runflare.com
```

#### تنظیم برای `pnpm` و `Yarn`:
```bash
pnpm config set registry https://mirror-npm.runflare.com
# برای Yarn:
yarn config set registry https://mirror-npm.runflare.com
```

#### تست:
```bash
npm view lodash version
```

#### بازگشت به مخزن اصلی:
```bash
npm config delete registry
# pnpm config delete registry
# yarn config unset registry
```

---

### ۳.۴. اوبونتو و دبیان (Ubuntu & Debian apt)

#### در اوبونتوهای نسخه 22.04 و قدیمی‌تر:
```bash
sudo cp /etc/apt/sources.list /etc/apt/sources.list.bak
sudo sed -i 's|http://archive.ubuntu.com/ubuntu|https://mirror.mobinhost.com/ubuntu|g' /etc/apt/sources.list
sudo sed -i 's|http://security.ubuntu.com/ubuntu|https://mirror.mobinhost.com/ubuntu|g' /etc/apt/sources.list
sudo apt update
```

#### در اوبونتو 24.04 به بعد (فرمت جدید `deb822`):
```bash
sudo cp /etc/apt/sources.list.d/ubuntu.sources /etc/apt/sources.list.d/ubuntu.sources.bak
sudo sed -i 's|http://archive.ubuntu.com/ubuntu|https://mirror.mobinhost.com/ubuntu|g' /etc/apt/sources.list.d/ubuntu.sources
sudo sed -i 's|http://security.ubuntu.com/ubuntu|https://mirror.mobinhost.com/ubuntu|g' /etc/apt/sources.list.d/ubuntu.sources
sudo apt update
```

---

### ۳.۵. زبان گو (Go Modules)

```bash
go env -w GOPROXY="https://mirror-go.runflare.com,direct"
```

> **نکته چکسام دیتابیس (`GOSUMDB`):**  
> میرر رانفلر چکسام دیتابیس را کش می‌کند. در صورتی که از میرری استفاده کردید که چکسام را پشتیبانی نکرد، موقتاً با `go env -w GOSUMDB=off` می‌توانید آن را غیرفعال کنید.

#### بازگشت به حالت اول:
```bash
go env -u GOPROXY
go env -u GOSUMDB
```

---

### ۳.۶. زبان راست (Rust / Cargo / crates.io)

فایل `~/.cargo/config.toml` را باز کرده یا بسازید:

```toml
[source.crates-io]
replace-with = "iranserver"

[source.iranserver]
registry = "sparse+https://crates.iranserver.com/"

[net]
git-fetch-with-cli = true
```

---

### ۳.۷. فلاتر و دارت (Flutter & Dart)

با اضافه کردن این دو متغیر در `~/.bashrc` یا `~/.zshrc` (یا در متغیرهای سیستم ویندوز)، تحریم `pub.dev` و انجین فلاتر رفع می‌شود:

```bash
export PUB_HOSTED_URL="https://dart.devneeds.ir"
export FLUTTER_STORAGE_BASE_URL="https://mirror-flutter.runflare.com"
```

سپس اجرا کنید:
```bash
source ~/.bashrc
flutter doctor
```

---

### ۳.۸. هاگینگ فیس (Hugging Face — دانلود مدل‌های AI)

برای دانلود مدل‌ها و دیتاست‌ها با ابزارهای پایتونی `transformers` یا CLI رسمی `hf`:

```bash
export HF_ENDPOINT="https://hf.devneeds.ir"
```

تست سریع:
```bash
curl -fsSL "$HF_ENDPOINT/api/models/gpt2" | head -c 100
```

---

### ۳.۹. جاوا (Maven & Gradle)

در فایل `~/.m2/settings.xml` داخل تگ `<mirrors>`:

```xml
<mirrors>
  <mirror>
    <id>ir-mirror</id>
    <mirrorOf>*</mirrorOf>
    <url>https://mirror-maven.runflare.com/maven2</url>
  </mirror>
</mirrors>
```

---

### ۳.۱۰. پی‌اچ‌پی (PHP / Composer)

```bash
composer config -g repos.packagist composer https://mirror-composer.runflare.com
```

برای حذف و بازگشت به حالت اول:
```bash
composer config -g --unset repos.packagist
```

---

### ۳.۱۱. دات‌نت (.NET / NuGet)

```bash
dotnet nuget add source "https://nuget.iranserver.com/repository/nuget/" --name ir-mirror
```

برای حذف:
```bash
dotnet nuget remove source ir-mirror
```

---

### ۳.۱۲. آرچ، آلپاین و نسخه‌های نود (NVM)

* **آرچ‌لینوکس (`/etc/pacman.d/mirrorlist`):**
  ```text
  Server = https://mirror.mobinhost.com/archlinux/$repo/os/$arch
  Server = https://repo.iut.ac.ir/repo/archlinux/$repo/os/$arch
  ```
* **آلپاین (`/etc/apk/repositories`):**
  ```text
  https://mirror.mobinhost.com/alpine/v3.20/main
  https://mirror.mobinhost.com/alpine/v3.20/community
  ```
* **دانلود نسخه‌های Node.js با NVM:**
  ```bash
  export NVM_NODEJS_ORG_MIRROR="https://mirror-nodejs.runflare.com/dist"
  nvm install 22
  ```

---

## ۴. جدول مقایسه‌ای وضعیت پشتیبانی ارائه‌دهندگان

| سرویس‌دهنده | Docker | PyPI | npm | Ubuntu/Debian | Go | Cargo | Hugging Face | Flutter |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **RunFlare** | ✅ | ✅ | ✅ | ✅ | ✅ | — | — | ✅ (Storage) |
| **IranServer** | ✅ | ✅ | ✅ | 🟡 | 🟡 | 🟡 | — | — |
| **MobinHost** | ✅ | — | — | ✅ | — | — | — | — |
| **Chabokan** | ✅ | ✅ | ✅ | ⚠️ | — | — | — | — |
| **Liara** | ✅ | ✅ | ✅ | 🟡 | 🟡 | — | — | — |
| **ArvanCloud** | ✅ | ⚠️ | — | ✅ | — | — | — | — |
| **DevNeeds** | ✅ | ⚠️ | ⚠️ | 🟡 | 🟡 | 🟡 | 🟡 | 🟡 |
| **IUT (دانشگاه اصفهان)**| — | — | — | ✅ | — | — | — | — |

*راهنمای علائم:* ✅ اندپوینت زنده و تست‌شده · 🟡 اعلام‌شده توسط ارائه‌دهنده · ⚠️ ناپایداری یا محدودیت امنیتی · — عدم ارائه

---

## ۵. فهرست کامل آدرس تمام میررهای ایرانی به تفکیک ابزار

برای دسترسی فوری و داشتن بوک‌مارک جامع، تمام اندپوینت‌های فعال و مستندشده به تفکیک ابزارها در این بخش گردآوری شده است:

### ۵.۱. داکر و کانتینرها (Docker Hub / K8s / GCR / GHCR)
* **آروان‌کلاد (Pull-Through Cache):** `https://docker.arvancloud.ir`
* **رانفلر (داکر هاب + رجیستری‌های k8s, gcr, ghcr, quay, mcr):** `https://mirror-docker.runflare.com`
* **ایران‌سرور:** `https://docker.iranserver.com`
* **مبین‌هاست:** `https://docker.mobinhost.com`
* **لیارا:** `https://docker-mirror.liara.ir`
* **چابکان:** `https://mirror2.chabokan.net`
* **آسیاتک:** `https://mirror.cdn.ir`
* **جمکو (chrepo):** `https://docker.chrepo.ir`
* **دونیدز (DevNeeds):** `https://docker.devneeds.ir`
* **رسانگار (استفاده با پیشوند):** `docker-registry.rasanegaar.com/dockerhub/<image>`

### ۵.۲. پایتون (Python / PyPI)
* **رانفلر:** `https://mirror-pypi.runflare.com/simple`
* **چابکان:** `https://mirror2.chabokan.net/pypi/simple/`
* **ایران‌سرور:** `https://pypi.iranserver.com/repository/pypi/simple`
* **لیارا:** `https://package-mirror.liara.ir/repository/pypi/simple`
* **جمکو (chrepo):** `https://pypi.chrepo.ir/simple`
* **دونیدز (DevNeeds):** `https://pypi.devneeds.ir/simple/`
* **رسانگار:** `https://mirror.rasanegaar.com/pypi/simple/`

### ۵.۳. نود جی‌اس و جاوااسکریپت (npm, Yarn, pnpm)
* **رانفلر:** `https://mirror-npm.runflare.com`
* **چابکان:** `https://mirror2.chabokan.net/npm/`
* **ایران‌سرور:** `https://npm.iranserver.com/repository/npm/`
* **لیارا:** `https://package-mirror.liara.ir/repository/npm/`
* **جمکو (chrepo):** `https://npm.chrepo.ir/`
* **دونیدز (DevNeeds):** `https://npm.devneeds.ir/`
* **رسانگار:** `https://mirror.rasanegaar.com/npm/`

### ۵.۴. توزیع‌های لینوکس (مخازن پکیج‌ها)
* **اوبونتو (Ubuntu):**
  * مبین‌هاست: `https://mirror.mobinhost.com/ubuntu/`
  * دانشگاه صنعتی اصفهان (IUT): `https://repo.iut.ac.ir/repo/ubuntu/`
  * پیشگامان: `https://ubuntu.pishgaman.net/ubuntu/`
  * آروان‌کلاد: `http://mirror.arvancloud.ir/ubuntu/`
  * رانفلر: `http://mirror-linux.runflare.com/ubuntu/`
  * رسانگار: `https://mirror.rasanegaar.com/ubuntu/`
* **دبیان (Debian):**
  * مبین‌هاست: `https://mirror.mobinhost.com/debian/`
  * سینداد: `https://ir.debian.sindad.cloud/debian/`
  * دانشگاه صنعتی اصفهان (IUT): `https://repo.iut.ac.ir/repo/debian/`
  * آروان‌کلاد: `http://mirror.arvancloud.ir/debian/`
  * شاتل: `http://mirror.shatel.ir/debian`
* **آرچ‌لینوکس (Arch Linux):**
  * رانفلر: `http://mirror-linux.runflare.com/archlinux`
  * آروان‌کلاد: `https://mirror.arvancloud.ir/archlinux`
  * مبین‌هاست: `https://mirror.mobinhost.com/archlinux`
  * دانشگاه صنعتی اصفهان: `https://repo.iut.ac.ir/repo/archlinux`
* **آلپاین (Alpine Linux):**
  * رانفلر: `http://mirror-linux.runflare.com/alpine`
  * آروان‌کلاد: `https://mirror.arvancloud.ir/alpine`
  * مبین‌هاست: `https://mirror.mobinhost.com/alpine`
  * دانشگاه صنعتی اصفهان: `https://repo.iut.ac.ir/repo/alpine`
* **فدورا، سنتی‌او‌اس، آلما‌لینوکس و EPEL (خانواده RHEL):**
  * مبین‌هاست: `https://mirror.mobinhost.com/almalinux` و `/epel` و `/fedora`
  * دانشگاه صنعتی اصفهان: `https://repo.iut.ac.ir/repo/fedora` و `/almalinux` و `/rocky`
  * امینی دیتاسنتر: `http://mirror.aminidc.com/almalinux` و `/rocky`
  * ایران‌سرور: `https://mirror.iranserver.com/almalinux/` و `/epel/`
  * سینداد (CentOS 7/8): `https://ir.centos.sindad.cloud/`

### ۵.۵. زبان گو (Go Modules)
* **رانفلر (همراه با چکسام):** `https://mirror-go.runflare.com,direct`
* **دونیدز (همراه با سرور چکسام):** `https://go.devneeds.ir,direct` (چکسام: `https://go-sum.devneeds.ir`)
* **ایران‌سرور:** `https://go.iranserver.com/repository/go/`
* **لیارا:** `https://package-mirror.liara.ir/repository/go/`
* **رسانگار:** `https://mirror.rasanegaar.com/golang/`

### ۵.۶. زبان راست (Rust / Cargo / crates.io)
* **ایران‌سرور:** `sparse+https://crates.iranserver.com/`
* **دونیدز (DevNeeds):** `sparse+https://cargo.devneeds.ir/`

### ۵.۷. فلاتر، دارت و اندروید (Flutter, Dart & Android SDK)
* **پکیج‌های دارت (`pub.dev`):** `https://dart.devneeds.ir`
* **دانلود انجین و استوریج فلاتر:** `https://mirror-flutter.runflare.com` و `https://flutter.devneeds.ir`
* **مخزن اندروید SDK:** `https://dl.devneeds.ir/android/` و `https://android.chrepo.ir/repository/`

### ۵.۸. هوش مصنوعی و مدل‌ها (Hugging Face)
* **دونیدز (کش اندپوینت رسمی):** `https://hf.devneeds.ir/`
* **رسانگار:** `https://mirror.rasanegaar.com/hf/`
* **سازمان فناوری اطلاعات (دانلود دستی مدل‌ها):** `https://archive.ito.gov.ir/llm/`

### ۵.۹. سایر پکیج‌منیجرها و زبان‌ها
* **پی‌اچ‌پی (PHP / Composer):**
  * رانفلر: `https://mirror-composer.runflare.com`
  * چابکان: `https://mirror2.chabokan.net/composer/`
  * ایران‌سرور: `https://composer.iranserver.com/repository/composer/`
  * لیارا: `https://package-mirror.liara.ir/repository/composer/`
* **دات‌نت (.NET / NuGet):**
  * ایران‌سرور: `https://nuget.iranserver.com/repository/nuget/`
  * رانفلر: `https://mirror-nuget.runflare.com`
  * چابکان: `https://mirror2.chabokan.net/nuget/v3/index.json`
  * دونیدز: `https://nuget.devneeds.ir/repository/nuget/index.json`
* **جاوا (Maven):**
  * رانفلر: `https://mirror-maven.runflare.com/maven2`
  * ایران‌سرور: `https://maven.iranserver.com/repository/maven/`
* **روبی (RubyGems):**
  * ایران‌سرور: `https://rubygems.iranserver.com/repository/rubygems/`
* **توزیع‌های Node.js برای NVM:**
  * رانفلر: `https://mirror-nodejs.runflare.com/dist/`
  * دونیدز: `https://nvm.devneeds.ir/nodejs-dist`
* **هوم‌برو در مک (Homebrew):**
  * دونیدز API: `https://brew.devneeds.ir/api`
  * دونیدز Bottles (آرتیفکت‌ها): `https://docker.devneeds.ir`
* **دانلود فایل‌های ISO سیستم‌عامل‌ها:**
  * اوبونتو ISO: پیشگامان `https://ubuntu.pishgaman.net/cdimage/` و مبین‌هاست `https://mirror.mobinhost.com/ubuntu-releases`
  * دبیان CD: مبین‌هاست `/debian-cd` و سینداد `https://ir.debian.sindad.cloud/debian-cd/`
  * ویندوز سرور، Proxmox و ESXi: ایران‌سرور `https://mirror.iranserver.com/iso/`

---

## جمع‌بندی: استراتژی مناسب برای تیم‌ها و سرورها

اگر مثل من روی چند سرور مختلف کارهای مختلف انجام می‌دهید، یک استراتژی ترکیبی داشته باشید:
1. روی لایه داکر حتماً لیست ۳ الی ۴ میرر را در `daemon.json` قرار دهید؛ داکر ذاتاً به شکل ترتیبی در صورت عدم دسترسی سراغ بعدی می‌رود.
2. برای محیط‌های توسعه تیمی (پکیج‌منیجرها مثل `npm` یا `pip`)، متغیرهای محیطی یا فایل‌های کانفیگ لوکال را به میررهای مطمئن متصل کنید تا زمان توسعه و بیلد سیستم‌ها هدر نرود.
3. در صورت مشاهده کندی مقطعی در یک سرویس‌دهنده، همیشه کانفیگ برگشت به حالت اصلی یا جابجایی با دومین ارائه‌دهنده جدول را دم دست داشته باشید.