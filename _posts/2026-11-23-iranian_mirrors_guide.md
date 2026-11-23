---
title: "راهنمای جامع میررهای ایرانی برای برنامه‌نویسان و دوآپس؛ خداحافظی با تحریم و قطعی مخازن"
description: "میرر چیست و چطور در داکر، پایتون، نود، لینوکس، گو، فلاتر، هاگینگ‌فیس و دات‌نت بدون فیلترشکن بسته‌ها را دانلود کنیم؟ راهنمای عملی کانفیگ، تست سلامت و ریورت بر اساس تازه‌ترین وضعیت مخازن."
categories: [devops, linux]
tags: [mirror, docker, pypi, npm, ubuntu, devops, iran-network, bypass-sanctions, hugginface, go, rust]
---

اگر در ایران با سرور، کدنویسی، کانتینر یا دیپلوی پایپ‌لاین‌های `CI/CD` سر و کار داشته باشید، حتماً بارها با این کابوس دست‌وپنجه نرم کرده‌اید:
دستور `docker pull` بعد از دو دقیقه معطلی با خطای `Client.Timeout` یا `403 Forbidden` فیل می‌شود؛ پروژه جدیدی را کلون کرده‌اید اما `npm install` سر دانلود یک پکیج گره می‌خورد؛ سرور جدید لینوکسی بالا آورده‌اید و حتی `apt update` قادر نیست با ریپازیتوری رسمی اوبونتو ارتباط برقرار کند؛ یا می‌خواهید یک مدل اوپن‌سورس را از `Hugging Face` تست کنید اما به سد تحریم می‌خورید.

راهکار دم‌دستی خیلی‌ها انداختن فیلترشکن و پروکسی روی سرور یا ترمینال است. اما هرکس حداقل یک‌بار این مسیر را رفته باشد می‌داند پروکسی روی سرور پروداکشن یعنی دردسر بی‌پایان: نشت `DNS`، قطعی مداوم تانل، افت شدید پهنای باند و پیچیدگی‌های بی‌مورد شبکه.

اینجاست که **میررها (Mirrors) و کش‌های داخلی** به عنوان پایدارترین، سریع‌ترین و بی‌دردسرترین راه‌حل به میدان می‌آیند. در این پست، اول خیلی شفاف و خودمانی بررسی می‌کنیم که اصلاً میرر چیست و چه فرقی با پروکسی دارد، و بعد راهنمای راه‌اندازی و کانفیگ گام‌به‌گام را برای تک‌تک زبان‌ها و ابزارهای پرکاربرد مرور می‌کنیم.

---

## ۱. میرر (Mirror) چیست و چطور کار می‌کند؟

به زبان خیلی ساده: **میرر یعنی کپی برابر با اصلِ یک مخزن جهانی در یک سرور داخلی.**

وقتی شما می‌گویید `pip install fastapi`، سیستم‌عامل به سرورهای `pypi.org` وصل می‌شود که در هلند یا آمریکاست. اما وقتی از یک میرر ایرانی استفاده می‌کنید، سیستم شما این بسته را از سروری در دیتاسنترهای داخل کشور (مثل افرانت، برج میلاد، آسیاتک یا رانفلر) دانلود می‌کند.

### تفاوت Full Mirror با Pull-Through Cache

میررهایی که در ایران راه‌اندازی شده‌اند معمولاً از دو سازوکار استفاده می‌کنند:

1. **میرر کامل (Full Mirror):** کل محتوای یک مخزن (مثلاً صدها گیگابایت مخازن اوبونتو یا آرچ‌لینوکس) به صورت زمان‌بندی‌شده (مثلاً ساعتی یا روزانه) روی سرور داخلی سنک (Sync) می‌شود. چه شما اولین کسی باشید که یک بسته را می‌خواهید و چه هزارمین نفر، بسته آماده دانلود است.
2. **کش ترانزیتی (Pull-Through Cache):** این مدل در سرویس‌های ابری مثل داکر آروان، لیارا یا آسیاتک خیلی رایج است. سرور محلی ابتدا خالی است یا فقط بسته‌های پرتقاضا را دارد. وقتی شما بسته‌ای را درخواست می‌کنید، سرور میرر آن را از مخزن اصلی جهانی با پهنای باند دیتاسنتری خود دانلود کرده، یک نسخه را به شما تحویل می‌دهد و یک نسخه را در حافظه کش خود ذخیره می‌کند. درخواست نفرات بعدی با حداکثر سرعت شبکه داخلی پاسخ داده می‌شود.

### چرا به جای پروکسی باید از میرر استفاده کنیم؟

| معیار                | استفاده از فیلترشکن / پروکسی                             | استفاده از میرر داخلی (Mirror)                                      |
| :------------------- | :------------------------------------------------------- | :------------------------------------------------------------------ |
| **سرعت و تاخیر**     | افت سرعت زیاد، پینگ بالای ۱۵۰ میلی‌ثانیه                  | دانلود با حداکثر ظرفیت لینک دیتاسنتر، پینگ زیر ۲۰ms                 |
| **پایداری روی سرور** | ریست مکرر، بلاک شدن پورت‌ها، نیاز به نگهداشت سرویس پروکسی | راه‌اندازی با یک تغییر کانفیگ استاندارد، بدون وابستگی به پراسس جانبی |
| **هزینه ترافیک**     | مصرف ترافیک بین‌الملل                                     | محاسبه با تعرفه ترافیک داخلی (نیم‌بها یا یک‌سوم)                      |
| **امنیت پایپ‌لاین**   | ریسک نشت دیتا از تانل‌های ناشناس                          | استفاده از هش، کلیدهای اعتبارسنجی و امضاهای امنیتی استاندارد بسته‌ها |

---

## ۲. هشدارهای فنی قبل از دست به کار شدن

قبل از اینکه کانفیگ‌ها را کپی کنید، سه نکته فنی را در ذهن داشته باشید:

1. **سهمیه ۲۰۰۰ ریکوئست رایگان رانفلر:** یکی از کامل‌ترین ارائه‌دهندگان میرر، سرویس `RunFlare` است؛ اما حواستان باشد سهمیه رایگان آن **۲۰۰۰ درخواست به ازای هر IP** است. اگر ترافیک پروداکشن بالایی دارید، باید آی‌پی سرور خود را در پنل آن ثبت کنید.
2. **پروتکل امنیتی HTTPS در برابر HTTP:** برخی ارائه‌دهندگان قدیمی‌تر مخازن لینوکسی را با `http://` سرو می‌کنند. با این‌که پکیج‌های لینوکسی (مثل `apt` و `pacman`) به کمک کلیدهای `GPG` در مقصد احراز هویت می‌شوند و محتوای مخرب نمی‌تواند وارد شود، اما همیشه اولویت را به میررهای `https://` بدهید تا ترافیک در شبکه لوکال مخدوش نشود. همچنین به هیچ عنوان از گزینه‌هایی مثل `trusted=yes` بدون دلیل موجه استفاده نکنید.
3. **امکان تست زنده قبل از فیکس کردن کانفیگ:** همیشه قبل از اینکه کانفیگ را به فایل اصلی سیستم‌عامل اعمال کنید، با یک دستور `curl` ساده مطمئن شوید که سرور هدف بالاست و پاسخ ۲۰۰ می‌دهد.

---

## ۳. راهنمای کاربردی استفاده از میررها در ابزارهای مختلف

در این بخش، بهترین و تازه‌ترین اندپوینت‌های تست‌شده را به همراه نحوه تنظیم و نحوه بازگشت به حالت اولیه (`Revert`) برای هر محیط آورده‌ایم.

---

### ۳.۱. داکر (Docker Hub و رجیستری‌های کانتینر)

برای داکر دو راه وجود دارد: یا تغییر فایل تنظیمات داکر دیمن (`daemon.json`) که بهترین و تمیزترین روش است، یا پول کردن مستقیم با پیشوند میرر.

#### روش اصولی: تنظیم `registry-mirrors`
فایل `/etc/docker/daemon.json` را باز کنید (اگر وجود ندارد بسازید) و آدرس میررها را اضافه کنید. داکر به ترتیب لیست را امتحان می‌کند:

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

سپس سرویس داکر را مجدداً بارگذاری کنید:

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

برای اینکه در زمان اجرای `pip install` با سرعت بالا بسته‌ها را از کش داخلی بگیرید، کافی است ایندکس اصلی را روی یکی از میررهای مطمئن ست کنید.

#### تنظیم دائم:
```bash
pip config --user set global.index-url https://mirror-pypi.runflare.com/simple
```

اگر ترجیح می‌دهید از ارائه‌دهندگان دیگر استفاده کنید:
* **چابکان:** `https://mirror2.chabokan.net/pypi/simple/`
* **ایران‌سرور:** `https://pypi.iranserver.com/repository/pypi/simple`
* **لیارا:** `https://package-mirror.liara.ir/repository/pypi/simple`

همچنین می‌توانید مستقیماً فایل `~/.config/pip/pip.conf` (در لینوکس) یا `%APPDATA%\pip\pip.ini` (در ویندوز) را باز کرده و چنین تنظیمی بگذارید:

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

برای اکوسیستم جاوااسکریپت، تعویض ریجستری فقط یک خط دستور است:

#### تنظیم برای `npm`:
```bash
npm config set registry https://mirror-npm.runflare.com
```

#### تنظیم برای `pnpm` و `Yarn`:
```bash
pnpm config set registry https://mirror-npm.runflare.com
# برای Yarn کلاسیک:
yarn config set registry https://mirror-npm.runflare.com
```

گزینه‌های جایگزین باکیفیت:
* **چابکان:** `https://mirror2.chabokan.net/npm/`
* **ایران‌سرور:** `https://npm.iranserver.com/repository/npm/`
* **لیارا:** `https://package-mirror.liara.ir/repository/npm/`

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

یکی از آزاردهنده‌ترین لحظات، کندی یا تایم‌اوت در اجرای `apt-get update` روی سرورهای تازه خریداری‌شده است.

#### در اوبونتوهای قدیمی‌تر (تا نسخه 22.04):
ابتدا از فایل موجود بکاپ بگیرید، سپس آدرس‌های رسمی را با میرر معتبر جایگزین کنید (در این مثال از سرور پایدار مبین‌هاست استفاده شده است):

```bash
sudo cp /etc/apt/sources.list /etc/apt/sources.list.bak
sudo sed -i 's|http://archive.ubuntu.com/ubuntu|https://mirror.mobinhost.com/ubuntu|g' /etc/apt/sources.list
sudo sed -i 's|http://security.ubuntu.com/ubuntu|https://mirror.mobinhost.com/ubuntu|g' /etc/apt/sources.list
sudo apt update
```

#### در اوبونتو 24.04 به بعد (فرمت جدید `deb822`):
در نسخه‌های جدید، مخازن در فایل `/etc/apt/sources.list.d/ubuntu.sources` مدیریت می‌شوند:

```bash
sudo cp /etc/apt/sources.list.d/ubuntu.sources /etc/apt/sources.list.d/ubuntu.sources.bak
sudo sed -i 's|http://archive.ubuntu.com/ubuntu|https://mirror.mobinhost.com/ubuntu|g' /etc/apt/sources.list.d/ubuntu.sources
sudo sed -i 's|http://security.ubuntu.com/ubuntu|https://mirror.mobinhost.com/ubuntu|g' /etc/apt/sources.list.d/ubuntu.sources
sudo apt update
```

میررهای جایگزین و فعال برای مخازن اوبونتو:
* **مبین‌هاست (HTTPS):** `https://mirror.mobinhost.com/ubuntu/`
* **دانشگاه صنعتی اصفهان (IUT - HTTPS):** `https://repo.iut.ac.ir/repo/ubuntu/`
* **پیشگامان (HTTPS):** `https://ubuntu.pishgaman.net/ubuntu/`
* **آروان‌کلاد (HTTP):** `http://mirror.arvancloud.ir/ubuntu/`
* **رانفلر (HTTP):** `http://mirror-linux.runflare.com/ubuntu/`

---

### ۳.۵. زبان گو (Go Modules)

زبان `Go` به شکل پیش‌فرض از مکانیزم `GOPROXY` پشتیبانی می‌کند و تغییر آن فوق‌العاده راحت است:

```bash
go env -w GOPROXY="https://mirror-go.runflare.com,direct"
```

> **نکته در مورد دیتابیس اعتبارسنجی چکسام (`GOSUMDB`):**  
> اگر میرر انتخاب‌شده دیتابیس چکسام را کش نکند، ممکن است خطای بررسی امضا بگیرید. میرر رانفلر چکسام را پشتیبانی می‌کند؛ در غیر این صورت روی میررهایی مثل ایران‌سرور یا لیارا ممکن است مجبور شوید موقتاً `go env -w GOSUMDB=off` بگذارید، هرچند که در محیط‌های حساس ترجیح بر این است که `GOSUMDB` روشن بماند.

#### بازگشت به حالت اول:
```bash
go env -u GOPROXY
go env -u GOSUMDB
```

---

### ۳.۶. زبان راست (Rust / Cargo / crates.io)

برای بیلد پروژه‌های `Rust` و دانلود کِریت‌ها از داخل کشور، فایل `~/.cargo/config.toml` را باز کرده یا بسازید و تنظیمات پروتکل جدید `sparse` را قرار دهید:

```toml
[source.crates-io]
replace-with = "iranserver"

[source.iranserver]
registry = "sparse+https://crates.iranserver.com/"

[net]
git-fetch-with-cli = true
```

میررهای فعال راست در ایران:
* **ایران‌سرور:** `sparse+https://crates.iranserver.com/`
* **دِونییدز (DevNeeds):** `sparse+https://cargo.devneeds.ir/`

---

### ۳.۷. فلاتر و دارت (Flutter & Dart)

گوگل دسترسی کاربران با آی‌پی ایران به پکیج‌های `pub.dev` و حتی دانلود اولیه‌ی باینری‌های موتور فلاتر را مسدود می‌کند. با اضافه کردن این دو متغیر در `~/.bashrc` یا `~/.zshrc` (یا در بخش Environment Variables ویندوز)، مشکل کاملاً برطرف می‌شود:

```bash
export PUB_HOSTED_URL="https://dart.devneeds.ir"
export FLUTTER_STORAGE_BASE_URL="https://mirror-flutter.runflare.com"
```

سپس دستور زیر را بزنید تا تغییرات اعمال شود:
```bash
source ~/.bashrc
flutter doctor
```

---

### ۳.۸. هاگینگ فیس (Hugging Face - دانلود مدل‌های AI)

اگر با پروژه‌های هوش مصنوعی و مدل‌های زبانی (`LLM`) کار می‌کنید، قطعی‌های `huggingface.co` وقت زیادی را تلف می‌کند. کافی است متغیر محیطی زیر را ست کنید تا ابزارهای رسمی مثل کتابخانه پایتونی `transformers` یا CLI رسمی `hf` درخواست‌ها را از کش داخلی دریافت کنند:

```bash
export HF_ENDPOINT="https://hf.devneeds.ir"
```

تست سریع در ترمینال لینوکس یا پایتون:
```bash
curl -fsSL "$HF_ENDPOINT/api/models/gpt2" | head -c 100
```

---

### ۳.۹. جاوا (Maven & Gradle)

برای توسعه‌دهندگان جاوا، فایل `~/.m2/settings.xml` را باز کرده و داخل تگ `<mirrors>` کانفیگ زیر را اضافه کنید:

```xml
<mirrors>
  <mirror>
    <id>ir-mirror</id>
    <mirrorOf>*</mirrorOf>
    <url>https://mirror-maven.runflare.com/maven2</url>
  </mirror>
</mirrors>
```

گزینه دوم تست‌شده: `https://maven.iranserver.com/repository/maven/`

---

### ۳.۱۰. پی‌اچ‌پی (PHP / Composer)

برای بسته‌های کامپوزر در دنیای PHP، دستور زیر را در شل اجرا کنید:

```bash
composer config -g repos.packagist composer https://mirror-composer.runflare.com
```

گزینه‌های جایگزین:
* **چابکان:** `https://mirror2.chabokan.net/composer/`
* **ایران‌سرور:** `https://composer.iranserver.com/repository/composer/`

برای حذف تنظیم و بازگشت به Packagist اصلی:
```bash
composer config -g --unset repos.packagist
```

---

### ۳.۱۱. دات‌نت (.NET / NuGet)

توسعه‌دهندگان C# و .NET می‌توانند سورس اختصاصی مخزن را از طریق دستور `dotnet nuget` اضافه کنند:

```bash
dotnet nuget add source "https://nuget.iranserver.com/repository/nuget/" --name ir-mirror
```

میرر دوم فعال: `https://mirror-nuget.runflare.com`

برای پاک کردن میرر:
```bash
dotnet nuget remove source ir-mirror
```

---

### ۳.۱۲. سایر توزیع‌ها و ابزارهای پرکاربرد

* **آرچ‌لینوکس (Arch Linux):** در فایل `/etc/pacman.d/mirrorlist` خط اول را اضافه کنید:
  ```text
  Server = https://mirror.mobinhost.com/archlinux/$repo/os/$arch
  Server = https://repo.iut.ac.ir/repo/archlinux/$repo/os/$arch
  ```
* **آلپاین (Alpine Linux):** اگر ایمیج‌های سبک آلپاین را بیلد می‌کنید، در `/etc/apk/repositories`:
  ```text
  https://mirror.mobinhost.com/alpine/v3.20/main
  https://mirror.mobinhost.com/alpine/v3.20/community
  ```
* **مدیریت نسخه‌های نود (NVM):** برای دانلود سریع باینری‌های Node بدون قطعی:
  ```bash
  export NVM_NODEJS_ORG_MIRROR="https://mirror-nodejs.runflare.com/dist"
  nvm install 22
  ```

---

## ۴. جدول مقایسه‌ای وضعیت پشتیبانی ارائه‌دهندگان

بر اساس بررسی‌های زنده کاتالوگ‌های مرجع (از جمله کاتالوگ بازبینی‌شده `ir-mirrors-for-agents` و لیست علی بیگدلی):

| سرویس‌دهنده               | Docker | PyPI  |  npm  | Ubuntu/Debian |  Go   | Cargo | Hugging Face |   Flutter   |
| :----------------------- | :----: | :---: | :---: | :-----------: | :---: | :---: | :----------: | :---------: |
| **RunFlare**             |   ✅    |   ✅   |   ✅   |       ✅       |   ✅   |   -   |      -       | ✅ (Storage) |
| **IranServer**           |   ✅    |   ✅   |   ✅   |       🟡       |   🟡   |   🟡   |      -       |      -      |
| **MobinHost**            |   ✅    |   -   |   -   |       ✅       |   -   |   -   |      -       |      -      |
| **Chabokan**             |   ✅    |   ✅   |   ✅   |       ⚠️       |   -   |   -   |      -       |      -      |
| **Liara**                |   ✅    |   ✅   |   ✅   |       🟡       |   🟡   |   -   |      -       |      -      |
| **ArvanCloud**           |   ✅    |   ⚠️   |   -   |       ✅       |   -   |   -   |      -       |      -      |
| **DevNeeds**             |   ✅    |   ⚠️   |   ⚠️   |       🟡       |   🟡   |   🟡   |      🟡       |      🟡      |
| **IUT (دانشگاه اصفهان)** |   -    |   -   |   -   |       ✅       |   -   |   -   |      -       |      -      |

*علائم راهنما:*  
✅: اندپوینت زنده، پایدار و تست‌شده  
🟡: مستندشده توسط ارائه‌دهنده  
⚠️: ناپایداری مقطعی، خطاهای WAF یا عدم امضای رسمی پکیج  
-: در حال حاضر سرویس‌دهی ندارد

---

## جمع‌بندی: استراتژی مناسب برای تیم‌ها و سرورها

اگر مثل من روی چند سرور مختلف کارهای مختلف انجام می‌دهید، یک استراتژی ترکیبی داشته باشید:
1. روی لایه داکر حتماً لیست ۳ الی ۴ میرر را در `daemon.json` قرار دهید؛ داکر ذاتاً به شکل ترتیبی در صورت عدم دسترسی سراغ بعدی می‌رود.
2. برای محیط‌های توسعه تیمی (پکیج‌منیجرها مثل `npm` یا `pip`)، متغیرهای محیطی یا فایل‌های کانفیگ لوکال را به میررهای مطمئن متصل کنید تا زمان توسعه و بیلد سیستم‌ها هدر نرود.
3. در صورت مشاهده کندی مقطعی در یک سرویس‌دهنده، همیشه کانفیگ برگشت به حالت اصلی یا جابجایی با دومین ارائه‌دهنده جدول را دم دست داشته باشید.

اگر شما هم میرر پایدار دیگری می‌شناسید یا تجربه‌ای در راه‌اندازی این مخازن در زیرساخت خودتان دارید، خوشحال می‌شوم در بخش نظرات با هم به اشتراک بگذاریم!
