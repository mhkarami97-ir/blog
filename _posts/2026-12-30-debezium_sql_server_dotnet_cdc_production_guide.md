---
title: "راهنمای جامع Debezium روی SQL Server و مصرف آن در .NET Core؛ از صفر تا پروداکشن"
description: "راهنمای عملی پیاده‌سازی Debezium روی SQL Server برای مصرف در .NET Core: مفاهیم CDC، معماری Kafka Connect، پیش‌نیازها و فعال‌سازی CDC، کانفیگ کامل کانکتور، اسنپ‌شات اولیه و اسنپ‌شات افزایشی، پشتیبانی Always On و read-only replica، مانیتورینگ با REST و JMX و DMV، چالش‌های پروداکشن، ران‌بوک دستورها و چک‌لیست استقرار."
categories: [kafka, cdc]
tags: [debezium, cdc, sql-server, kafka-connect, kafka, dotnet, csharp, always-on, monitoring, production]
---

## این مطلب برای چه کسی است

این مطلب برای کسی نوشته شده که تا امروز با Debezium کار نکرده و می‌خواهد آن را در یک سیستم واقعی و پربار، در محیط پروداکشن، راه‌اندازی و نگهداری کند. مسیر را از صفر شروع می‌کنیم و تا جایی پیش می‌رویم که بتوانی یک پایپ‌لاین CDC کامل روی SQL Server بسازی، تغییرات را در `.NET Core` مصرف کنی، روی Always On و read-only replica راه‌اندازی کنی و عملیات را مانیتور و عیب‌یابی کنی.

تمام نکات این مطلب بر اساس مستندات رسمی خود Debezium و مایکروسافت است. هر جا لازم بوده، نام دقیق پراپرتی، پیش‌فرض‌ها و رفتار واقعی را آورده‌ام؛ چیزی که مطمئن نبوده‌ام را ننوشته‌ام.

---

## بخش ۱: CDC چیست و Debezium چه کاری می‌کند

### مفهوم CDC

CDC یا Change Data Capture یعنی «شناسایی و ثبت تغییراتی که در جداول یک دیتابیس رخ می‌دهد» به شکلی که بتوانی آن‌ها را به‌صورت جریانی (stream) به سیستم‌های دیگر منتقل کنی. وقتی می‌گوییم CDC، منظورمان معمولاً این است: بدون اینکه خود برنامه‌ی روی دیتابیس را تغییر بدهیم، بفهمیم چه رکوردی insert، update یا delete شده و همان زمان‌ترتیب‌شده آن را به مصرف‌کننده‌ها برسانیم.

سه روش متداول برای این کار وجود دارد:

- **Query-based (polling):** به‌صورت دوره‌ای جدول‌های `UpdatedAt`/`Version` را می‌خوانی. سبک است ولی تاخیر دارد، delete را از دست می‌دهد و روی بار زیاد، فشار read به دیتابیس اضافه می‌کند.
- **Trigger-based:** روی هر جدول trigger می‌گذاری و تغییرات را در یک جدول کمکی می‌نویسی. کنترل خوبی دارد ولی روی دیتابیس پرتراکنش هزینه‌ی نوشتن و قفل به آن اضافه می‌کند و schema را دست‌کاری می‌کند.
- **Log-based:** تغییرات را از transaction log دیتابیس می‌خوانی، بدون هیچ تغییری در برنامه یا اضافه‌کردن trigger. این روش کم‌هزینه‌تر و دقیق‌تر است و delete را هم می‌گیرد.

Debezium یک پلتفرم متن‌باز CDC است که روی روش **log-based** کار می‌کند و برای SQL Server، منطقاً به مکانیزم **CDC بومی خود SQL Server** تکیه می‌کند (نه اینکه مستقل از آن transaction log را بخواند). یعنی پیش از هر چیز باید CDC خود SQL Server روی دیتابیس و جدول‌های مورد نظر فعال شده باشد.

### Debezium چه چیزی به ما می‌دهد

- تغییرات را به‌صورت یک جریان رویداد (event stream) روی Kafka (و سایر سیستم‌ها) می‌نویسد.
- برای هر رویداد یک ساختار استاندارد (envelope) با `before`، `after`، نوع عملیات (`op`) و اطلاعات منبع می‌سازد.
- اسنپ‌شات اولیه‌ی جدول‌ها را می‌گیرد تا مصرف‌کننده از یک وضعیت کامل شروع کند، و بعد به حالت streaming می‌رود.
- «اسنپ‌شات افزایشی» دارد؛ بدون قفل طولانی می‌شود جدول‌ها را وسط راه snapshot کرد.
- به‌صورت استاندارد روی **Apache Kafka Connect** اجرا می‌شود؛ می‌توان با connectorهای تنوع، به مقصدهای دیگر (Elasticsearch، S3، ...) هم فرستاد.

### چه چیزی Debezium نیست

- جایگزین طراحی داده نیست؛ فقط تغییرات را می‌رساند، منطق مصرف برای توست.
- تضمین «دقیقاً یک‌بار» (exactly-once) ندارد؛ مدل تحویل **حداقل یک‌بار (at-least-once)** است. پس در سمت مصرف باید idempotent باشی.
- ترتیب رویدادها فقط **در سطح هر key** تضمین می‌شود (چون Kafka هر key را در یک partition نگه می‌دارد)، نه ترتیب سراسری بین کلیدهای مختلف.

---

## بخش ۲: معماری و جریان رویداد

### معماری کلی

معماری استاندارد Debezium بر پایه‌ی Kafka Connect است:

```
SQL Server (CDC)  →  Debezium SQL Server Connector (running inside Kafka Connect)  →  Kafka topics
                                                                                          │
                                                                                          ▼
                                                                        .NET Core consumers / sink connectors
```

- **Kafka Connect** سرویسی است که connectorها را اجرا و مدیریت می‌کند. Debezium یک **source connector** است که داخل آن اجرا می‌شود.
- connector تغییرات را از CDC می‌خواند و روی **Kafka topic** می‌نویسد.
- مصرف‌کننده‌ها (اینجا `.NET Core`) از آن topic می‌خوانند و کار خودشان را می‌کنند.
- اگر مقصد نهایی Kafka نبود، می‌توان با **sink connector** داخل همان Kafka Connect، از topic به مقصد دیگر هم نوشت.

سه روش استقرار وجود دارد:

- **Kafka Connect (پیشنهادی برای پروداکشن):** مقیاس‌پذیر، توزیع‌شده، مدیریت connector با REST API.
- **Debezium Server:** یک فرآیند مستقل بدون Kafka Connect؛ برای استقرار سبک. در این حالت همه‌ی پراپرتی‌های connector با پیشوند `debezium.source.` نوشته می‌شوند.
- **Debezium Operator روی Kubernetes:** برای اجرای Debezium Server با CR در K8s.

در ادامه، چون سیستم پروداکشن و SQL Server و `.NET Core` داریم، فرض کار را روی **Kafka Connect** می‌گذاریم.

### نام‌گذاری topicها

برای کانکتور SQL Server، هر جدول یک topic می‌گیرد با این قاعده:

```
<topic.prefix>.<databaseName>.<schemaName>.<tableName>
```

مثلاً اگر `topic.prefix = fulfillment`، دیتابیس `testDB` و schema `dbo` باشد:

```
fulfillment.testDB.dbo.customers
fulfillment.testDB.dbo.orders
```

نکته‌ی بحرانی: پراپرتی `topic.prefix` را **بعداً عوض نکن**. اگر عوضش کنی، connector دیگر به topicهای قبلی نمی‌نویسد و topic schema history خودش را هم نمی‌تواند بازیابی کند؛ درواقع تاریخچه‌اش گم می‌شود.

### ساختار رویداد (Event Envelope)

با هر تغییر، یک پیام روی topic تولید می‌شود با ساختار ثابت `io.debezium.data.Envelope`:

```json
{
  "before": null,
  "after": {
    "id": 1001,
    "name": "Ali",
    "balance": "150000"
  },
  "source": {
    "version": "3.x",
    "connector": "sqlserver",
    "name": "fulfillment",
    "ts_ms": 1767000000000,
    "db": "testDB",
    "schema": "dbo",
    "table": "customers",
    "lsn": 5678901234
  },
  "op": "c",
  "ts_ms": 1767000000123
}
```

معنی فیلدها:

- `before`: مقدار ردیف قبل از تغییر (برای insert مقدارش `null` است).
- `after`: مقدار ردیف پس از تغییر (برای delete مقدارش `null` است).
- `op`: نوع عملیات:
  - `r` = read (خوانده‌شده در اسنپ‌شات اولیه)
  - `c` = create (insert)
  - `u` = update
  - `d` = delete
  - بعضی کانکتورها برای truncate یا message هم `t` و `m` تولید می‌کنند.
- `ts_ms`: زمان رویداد بر حسب میلی‌ثانیه. فیلدهای `ts_us` و `ts_ns` هم در دسترس‌اند.
- `source`: اطلاعات منبع؛ برای SQL Server شامل نام دیتابیس، schema، جدول و `lsn` (شماره‌ی Log Sequence Number) است.

> این ساختار بین کانکتورها یکسان است؛ پس اگر بعداً کانکتور دیگری (مثلاً PostgreSQL) اضافه کنی، شکل پیام عوض نمی‌شود.

### topicهای داخلی که Kafka Connect خودش می‌سازد

علاوه بر topicهای داده، چند topic داخلی هم وجود دارد:

- **topic تاریخچه‌ی schema:** برای هر connector یک topic که تغییرات DDL را نگه می‌دارد (`schema.history.internal.kafka.topic`).
- **topicهای ذخیره‌سازی Kafka Connect:** `config.storage.topic`، `offset.storage.topic` و `status.storage.topic`.
  - `offset.storage.topic` باید **log compaction** فعال داشته باشد، وگرنه وضعیت offset خراب می‌شود.
- **topic هارت‌بیت (اختیاری):** برای نگه‌داشتن offset حتی وقتی تغییری رخ نمی‌دهد.
- **topic تغییرات DDL:** در صورت فعال بودن، پیام‌های DDL را منتشر می‌کند.

این topicهای داخلی را مصرف نکن و رویشان آلارم نگذار؛ فقط بدان که وجود دارند.

---

## بخش ۳: پیش‌نیازهای SQL Server

### لزوم نسخه، دسترسی و Agent

فعال‌سازی CDC روی SQL Server چند شرط قطعی دارد:

- نسخه باید **Standard، Enterprise یا Azure SQL Managed Instance** باشد.
- برای فعال‌سازی باید عضو رول سرور `sysadmin` و مالک (`db_owner`) دیتابیس باشی.
- سرویس **SQL Server Agent** باید در حال اجرا باشد.
- روی دیتابیس `master` نمی‌توان CDC را فعال کرد.
- نکته‌ی مهم: اگر سرویس SQL Server یا SQL Server Agent زیر اکانت `NETWORK SERVICE` اجرا شود، CDC کار نمی‌کند (خطای 22832).

### فعال‌سازی روی دیتابیس و جدول‌ها

فعال‌سازی در سطح دیتابیس:

```sql
-- باید db_owner باشی
USE [MyAppDB];
GO
EXEC sys.sp_cdc_enable_db;
GO
```

فعال‌سازی روی هر جدول:

```sql
USE [MyAppDB];
GO
EXEC sys.sp_cdc_enable_table
     @source_schema = N'dbo',
     @source_name   = N'Customers',
     @role_name     = N'cdc_reader',
     @filegroup_name = N'CDC_FileGroup',
     @supports_net_changes = 0;
GO
```

نکات دقیق این پارامترها:

- `@filegroup_name` باید از قبل وجود داشته باشد. توصیه‌ی مایکروسافت این است که **همان filegroup جدول‌های مبدأ نباشد** تا نوشتن تغییرات، I/O اصلی را تحت فشار نگذارد.
- `@role_name` را بگذار (مثلاً `cdc_reader`) و بعد به کاربر Debezium عضویت در آن را بده؛ به‌جز دسترسی `SELECT` روی جدول.
- اگر امنیت دیتابیس وجود دارد، Debezium فقط به `db_datareader` و همان رول لازم دارد.

### بررسی صحت فعال‌سازی

```sql
-- آیا CDC روی دیتابیس فعال است؟
SELECT name, is_cdc_enabled
FROM sys.databases
WHERE name = 'MyAppDB';

-- آیا جدول تحت CDC است؟
SELECT name, is_tracked_by_cdc
FROM sys.tables
WHERE name = 'Customers';

-- جزئیات کامل capture instanceها
EXEC sys.sp_cdc_help_change_data_capture;
```

اگر `sys.sp_cdc_help_change_data_capture` نتیجه‌ی خالی برگرداند، احتمالاً دسترسی کافی نداری یا جدول فعال نشده.

### jobهای CDC (نکته‌ی بسیار مهم برای پروداکشن)

با فعال‌سازی، SQL Server Agent دو job می‌سازد:

- **job capture:** به‌صورت پیش‌فرض پیوسته اجرا می‌شود، در هر دور حداکثر ۱۰۰۰ تراکنش را اسکن می‌کند و ۵ ثانیه بین دورها فاصله است. این job، تغییرات را از log به جدول‌های تغییر می‌ریزد.
- **job cleanup:** به‌صورت پیش‌فرض روزانه ساعت ۲ بامداد اجرا می‌شود، تغییرات را **۴۳۲۰ دقیقه (۳ روز)** نگه می‌دارد و در هر دستور حداکثر ۵۰۰۰ رکورد را پاک می‌کند.

تغییر تنظیمات jobها (مثلاً افزایش retention یا کاهش بازه‌ی polling):

```sql
-- تغییر maxscans و pollinginterval مربوط به job capture
EXEC sys.sp_cdc_change_job
     @job_type = N'capture',
     @maxtrans = 1000,
     @maxscans = 10,
     @continuous = 1,
     @pollinginterval = 5;

-- تغییر retention مربوط به job cleanup (مثلاً ۵ روز)
EXEC sys.sp_cdc_change_job
     @job_type  = N'cleanup',
     @retention = 7200;

-- تغییرات فقط پس از stop و start اعمال می‌شود!
EXEC sys.sp_cdc_stop_job  @job_type = N'capture';
EXEC sys.sp_cdc_start_job @job_type = N'capture';
```

دیدن تنظیمات فعلی:

```sql
EXEC sys.sp_cdc_help_jobs;
-- یا مستقیماً از جدول msdb:
SELECT * FROM msdb.dbo.cdc_jobs;
```

نکته‌ی آرامش‌بخش: **stop کردن job capture باعث از دست رفتن داده نمی‌شود**؛ فقط اسکن تغییرات عقب می‌افتد.

### retention چگونه با تاخیر مصرف‌کننده بازی می‌کند

اگر cleanup job تغییری را قبل از اینکه Debezium آن را بخواند پاک کند، آن رویداد برای همیشه از دست می‌رود. پس:

- `retention` را باید بزرگ‌تر از حداکثر تاخیر مصرف‌کننده و حداکثر زمان قطع connector بگیر.
- در شرکتی که «قطع‌نشدن مهم است»، retention کوتاه‌ترین نقطه‌ی شکست است. مثلاً اگر connector ممکن است چند ساعت در تعمیر و نگهداری بماند، ۳ روز پیش‌فرض عاقلانه است؛ ولی اگر حجم تغییرات بالا و ریسک توقف طولانی‌تر بالاست، افزایشش بده (با هزینه‌ی دیسک).

### سه نکته‌ای که به‌راحتی وضع را خراب می‌کند

- **تغییر primary key:** اگر جدول هنگام فعال‌سازی CDC، PK داشته باشد، SQL Server تا وقتی CDC فعال است **اجازه‌ی تغییر PK را نمی‌دهد**. اگر جدول PK نداشته و بعداً PK اضافه شود، CDC آن را **نادیده می‌گیرد**. قبل از هر تغییر کلید، اول CDC را روی آن جدول غیرفعال کن.
- **restore/attach:** اگر دیتابیس را به سرور دیگر restore کنی، به‌صورت پیش‌فرض CDC غیرفعال می‌شود. برای حفظش از گزینه‌ی `KEEP_CDC` استفاده کن. (روی نسخه‌ی غیر از Standard/Enterprise/Managed Instance، restore با `KEEP_CDC` با خطای 934 مسدود می‌شود.)
- **contained database:** CDC در دیتابیس‌های contained پشتیبانی نمی‌شود.

---

## بخش ۴: نصب و راه‌اندازی Kafka Connect + افزونه Debezium

### روش پیشنهادی: ایمیج آماده‌ی Debezium

برای پروداکشن، سریع‌ترین و مطمئن‌ترین راه، ایمیج رسمی است که افزونه داخلش نصب است:

```bash
docker run -d --name connect \
  --network asa-net \
  -p 8083:8083 \
  -p 9010:9010 \
  -e BOOTSTRAP_SERVERS="kafka1:9092,kafka2:9092,kafka3:9092" \
  -e GROUP_ID="debezium-connect-sqlserver" \
  -e CONFIG_STORAGE_TOPIC="debezium_connect_configs" \
  -e OFFSET_STORAGE_TOPIC="debezium_connect_offsets" \
  -e STATUS_STORAGE_TOPIC="debezium_connect_statuses" \
  -e CONFIG_STORAGE_REPLICATION_FACTOR=3 \
  -e OFFSET_STORAGE_REPLICATION_FACTOR=3 \
  -e STATUS_STORAGE_REPLICATION_FACTOR=3 \
  -e JMXPORT=9010 \
  quay.io/debezium/connect:3.4.0.Final
```

- `GROUP_ID` باید برای هر خوشه‌ی Connect یکتا باشد.
- topicهای `OFFSET_STORAGE_TOPIC` باید **log compaction** داشته باشند؛ در پروداکشن replication factor را ۳ بگذار.
- `JMXPORT` را بگذار تا متریک‌های JMX را برای مانیتورینگ در دسترس داشته باشی.
- نسخه را همیشه به یک تگ مشخص pin کن؛ از `latest` استفاده نکن.

> نسخه‌ی دقیق پایدار را از صفحه‌ی رسمی دانلود Debezium بردار و در همه‌ی محیط‌ها یکسان نگه دار.

### اگر افزونه را دستی نصب می‌کنی

اگر Kafka Connect مستقل داری، فایل tar افزونه‌ی `debezium-connector-sqlserver` را از Debezium دانلود و در مسیر plugin (`plugin.path`) اکسترکت کن و Connect را ریستارت کن. حداقل افزونه‌های لازم:

- `debezium-connector-sqlserver` (شامل core و `debezium-api`).
- اگر با Avro کار می‌کنی، `debezium-connector-sqlserver` + libraryهای Avro و Schema Registry.

### تبدیل‌گرها (Converters)

- **JSON (سبک و پرکاربرد در .NET):** با `schemas.enable=false` حجم پیام به‌طور محسوس کم می‌شود.
- **Avro:** با `io.confluent.connect.avro.AvroConverter` و `schema.registry.url`؛ برای schema evolution جدی‌تر است ولی نیاز به Schema Registry دارد.

برای `.NET Core` که در ادامه پیاده می‌کنیم، JSON بدون schema انتخاب می‌کنیم.

---

## بخش ۵: کانفیگ کامل کانکتور SQL Server

### ثبت connector با REST API

```bash
curl -s -X POST http://localhost:8083/connectors \
  -H "Content-Type: application/json" \
  -d @sqlserver-cdc-connector.json
```

### فایل کانفیگ نمونه (پروداکشن)

```json
{
  "name": "sqlserver-cdc-connector",
  "config": {
    "connector.class": "io.debezium.connector.sqlserver.SqlServerConnector",
    "tasks.max": "1",

    "database.hostname": "ag-listener.asa.local",
    "database.port": "1433",
    "database.user": "cdc_user",
    "database.password": "${file:/opt/debezium/secrets.properties:db_password}",
    "database.names": "MyAppDB",
    "database.instance": "",
    "driver.applicationIntent": "ReadOnly",

    "topic.prefix": "fulfillment",
    "table.include.list": "dbo.Customers,dbo.Orders,dbo.OrderItems",

    "schema.history.internal.kafka.bootstrap.servers": "kafka1:9092,kafka2:9092,kafka3:9092",
    "schema.history.internal.kafka.topic": "schemahistory.fulfillment",

    "key.converter": "org.apache.kafka.connect.json.JsonConverter",
    "value.converter": "org.apache.kafka.connect.json.JsonConverter",
    "key.converter.schemas.enable": "false",
    "value.converter.schemas.enable": "false",

    "transforms": "unwrap",
    "transforms.unwrap.type": "io.debezium.transforms.ExtractNewRecordState",
    "transforms.unwrap.add.fields": "op,table,lsn,source.ts_ms",
    "transforms.unwrap.add.headers": "db",
    "transforms.unwrap.delete.tombstone.handling.mode": "rewrite",

    "decimal.handling.mode": "string",
    "time.precision.mode": "isostring",
    "snapshot.isolation.mode": "snapshot",
    "snapshot.mode": "initial",

    "heartbeat.interval.ms": "5000",
    "poll.interval.ms": "500",
    "signal.enabled.channels": "source",
    "signal.data.collection": "MyAppDB.dbo.debezium_signal",

    "errors.tolerance": "all",
    "errors.deadletterqueue.topic.name": "debezium-dlq",
    "errors.deadletterqueue.context.headers.enable": "true",

    "topic.transaction": "fulfillment.transaction"
  }
}
```

### جدول پراپرتی‌های کلیدی

| پراپرتی | مقدار نمونه | توضیح |
| --- | --- | --- |
| `name` | `sqlserver-cdc-connector` | نام یکتا برای connector |
| `connector.class` | `io.debezium.connector.sqlserver.SqlServerConnector` | کلاس کانکتور SQL Server |
| `tasks.max` | `1` | اگر `database.names` چند دیتابیس باشد، می‌توانی تا تعداد دیتابیس‌ها بالا ببری (multi-partition خودکار فعال می‌شود) |
| `database.hostname` | `ag-listener.asa.local` | آدرس سرور. برای HA، نام listener را بگذار |
| `database.port` | `1433` | پورت؛ اگر ست شود، `database.instance` نادیده گرفته می‌شود |
| `database.names` | `MyAppDB` | لیست دیتابیس‌ها با کاما |
| `topic.prefix` | `fulfillment` | یکتا؛ **هرگز بعداً عوضش نکن** |
| `table.include.list` | `dbo.Customers,dbo.Orders` | قالب `schema.table` |
| `schema.history.internal.kafka.topic` | `schemahistory.fulfillment` | topic تاریخچه‌ی schema (فقط داخلی) |
| `value.converter.schemas.enable` | `false` | پیام JSON سبک‌تر |
| `snapshot.isolation.mode` | `snapshot` | حالت ایزوله‌ی اسنپ‌شات |
| `snapshot.mode` | `initial` | حالت اسنپ‌شات |
| `decimal.handling.mode` | `string` | نگاشت decimal |
| `time.precision.mode` | `isostring` | نگاشت زمان/تاریخ |
| `heartbeat.interval.ms` | `5000` | ضربان برای به‌روزنگه‌داشتن offset |
| `poll.interval.ms` | `500` | فاصله‌ی چک کردن CDC |
| `signal.data.collection` | `MyAppDB.dbo.debezium_signal` | جدول سیگنال برای اسنپ‌شات افزایشی |
| `errors.tolerance` | `all` | ادامه‌ی کار به‌جای توقف روی خطا |
| `errors.deadletterqueue.topic.name` | `debezium-dlq` | topic DLQ |

### نکات مهم این پراپرتی‌ها

- `table.include.list` قالبش `schema.table` است و به‌صورت regex لنگرانداخته تفسیر می‌شود. **همزمان `table.include.list` و `table.exclude.list` را نگذار.**
- اگر از `column.include.list` استفاده می‌کنی، **حتماً ستون‌های primary key را هم صریحاً بیاور**، وگرنه ساختار key رویداد خراب می‌شود.
- پیش‌فرض `decimal.handling.mode` روی `precise` است. در حالت `precise` مقدار decimal به‌صورت بایت سریالایز می‌شود و در JSON به base64 تبدیل می‌شود که خواندنش برای مصرف‌کننده سخت است. برای مصرف راحت‌تر در `.NET`، `string` یا `double` منطقی‌تر است. (با `string` مقدار به‌صورت رشته‌ی عددی می‌آید.)
- `time.precision.mode` پیش‌فرض `adaptive` است و بسته به نوع ستون، میلی/میکرو/نانوثانیه انتخاب می‌کند. اگر مصرف‌کننده‌ات تاریخ خوانا می‌خواهد، `isostring` یا `connect` را بررسی کن. (برای حساس‌بودن به دقت، `adaptive` را نگه دار.)
- `heartbeat.interval.ms` پیش‌فرض **غیرفعال** است. ضربان فقط در چرخه‌های polling منتشر می‌شود، پس عملاً هر `min(heartbeat, poll.interval)` کار می‌کند. مقدار heartbeat را بزرگ‌تر یا مساوی `poll.interval.ms` بگذار (مثلاً poll روی ۵۰۰ و heartbeat روی ۵۰۰۰). فایده‌اش: offsetها تازه می‌مانند و بعد از ریستارت، رویدادهای کمتری دوباره فرستاده می‌شود.
- `poll.interval.ms` یعنی connector چقدر بین دو بررسی CDC صبر کند. مقادیر بزرگ‌تر از ۵۰۰۰ms به ۵۰۰۰ms محدود می‌شوند.
- `event.processing.failure.handling.mode`: مقدار `fail` (پیش‌فرض امن) exception را منتشر می‌کند و connector را متوقف می‌کند؛ `warn` رویداد را رد و offset را لاگ می‌کند؛ `skip` فقط رد می‌کند. در پروداکشن قبل از انتخاب `warn`/`skip` بدان که رویداد از دست می‌رود.

### SSL و امنیت اتصال

به‌صورت پیش‌فرض `driver.encrypt=true` است و مسیر truststore لازم می‌شود:

```json
{
  "driver.trustStore": "/opt/debezium/certs/truststore.jks",
  "driver.trustStorePassword": "${file:/opt/debezium/secrets.properties:truststore_password}"
}
```

- **هرگز `driver.trustServerCertificate` را روشن نکن.** اینکار گواهی سرور را بدون اعتبارسنجی قبول می‌کند و راه man-in-the-middle باز می‌شود. فقط در محیط dev قابل قبول است.
- اگر `driver.trustStore` و پسوردش را نگذاری، باید `driver.encrypt=false` کند (که در پروداکشن توصیه نمی‌شود).
- برای Azure SQL با Entra می‌توان `driver.authentication=ActiveDirectoryManagedIdentity` را استفاده کرد.

### پنهان‌سازی رمزها

هیچ پسوردی را خام در JSON نگذار. از ConfigProvider استفاده کن (`config.providers` + جایگزین `${...}`). نمونه‌ی File provider در config بالا آمده. در K8s می‌توان از `KubernetesSecretConfigProvider` استفاده کرد.

---

## بخش ۶: اسنپ‌شات اولیه و اسنپ‌شات افزایشی

### گردش کار اسنپ‌شات اولیه

وقتی connector برای اولین بار با `snapshot.mode=initial` بالا می‌آید:

۱. به دیتابیس وصل می‌شود.
۲. جدول‌های مورد نظر را مشخص می‌کند (پیش‌فرض: همه به‌جز جدول‌های سیستم).
۳. جدول‌ها را **قفل** می‌کند تا ساختارشان وسط کار تغییر نکند.
۴. حداکثر `LSN` را از transaction log می‌خواند.
۵. schema را به topic تاریخچه‌ی schema می‌نویسد.
۶. قفل‌ها را آزاد می‌کند.
۷. جدول‌ها را در همان LSN می‌خواند و رویدادهای `READ` (`op=r`) تولید می‌کند؛ همه با یک LSN.
۸. تکمیل این مرحله را در offsetها ثبت می‌کند.
۹. سپس از همان LSN مرحله‌ی ۴ وارد حالت **streaming** می‌شود.

اگر connector وسط اسنپ‌شات از کار بیفتد، بعد از ریستارت از همان مرحله ادامه می‌دهد و **دیتای قدیمی را دوباره ارسال نمی‌کند**.

### حالت اسنپ‌شات (`snapshot.mode`)

| مقدار | رفتار |
| --- | --- |
| `initial` (پیش‌فرض) | اسنپ‌شات اولیه، بعد streaming |
| `initial_only` | فقط اسنپ‌شات؛ وارد streaming نمی‌شود |
| `no_data` | بدون اسنپ‌شات؛ فقط از لحظه‌ی بالا آمدن، تغییرات را stream می‌کند (`schema_only` قدیمی همین است) |
| `recovery` | اگر قبلاً اسنپ‌شات شده، دوباره نمی‌گیرد |
| `when_needed` | فقط در شرایط خاص (schema ناسازگار) اسنپ‌شات می‌گیرد |
| `always` | هر بار که بالا می‌آید اسنپ‌شات می‌گیرد (برای پروداکشن معمولاً مناسب نیست) |
| `when_needed_no_data` | مثل above ولی بدون دیتا |
| `configuration_based` | بر اساس پراپرتی‌های `snapshot.*` |
| `custom` | سفارشی |

### حالت ایزوله‌ی اسنپ‌شات (`snapshot.isolation.mode`)

| مقدار | سازگاری | قفل‌کردن |
| --- | --- | --- |
| `exclusive` | تضمین کامل (تاریخچه خطی) | همه‌ی جدول‌ها را قفل انحصاری می‌کند |
| `snapshot` | تضمین کامل (تاریخچه خطی) | جدول‌ها را قفل ساختاری می‌کند ولی جلوی update را نمی‌گیرد |
| `repeatable_read` | ممکن است یک رکورد دو بار بیاید | جلوی update را می‌گیرد |
| `read_committed` | ممکن است یک رکورد دو بار بیاید | جلوی update را نمی‌گیرد |
| `read_uncommitted` | هیچ تضمینی نیست | هیچ |

> فقط `exclusive` و `snapshot` تاریخچه‌ی کاملاً خطی می‌دهند. یعنی رکوردی که در اسنپ‌شات آمده، دیگر در streaming تکرار نمی‌شود. در `repeatable_read` و `read_committed` احتمال تکرار یک رکورد هست؛ برای mirroring معمولاً کافی است ولی مصرف‌کننده باید idempotent باشد.

### اسنپ‌شات افزایشی (بدون قفل طولانی)

اسنپ‌شات اولیه ممکن است روی جدول بزرگ، قفل و بار جدی ایجاد کند. راه‌حل: **incremental snapshot** که با watermarking و حذف تکراری‌ها کار می‌کند و قفل طولانی نمی‌گیرد.

**پیش‌نیاز: ساخت جدول سیگنال.** ساختار سه‌ستونه‌ی اجباری (نام ستون‌ها باید دقیقاً `id`, `type`, `data` باشند):

```sql
USE [MyAppDB];
GO
CREATE TABLE dbo.debezium_signal (
    id   VARCHAR(42)  PRIMARY KEY,
    type VARCHAR(32)  NOT NULL,
    data VARCHAR(2048) NULL
);
```

کاربر Debezium باید اجازه‌ی `INSERT` روی این جدول را داشته باشد. سپس در connector این دو پراپرتی را ست کن:

```json
{
  "signal.enabled.channels": "source",
  "signal.data.collection": "MyAppDB.dbo.debezium_signal"
}
```

**اجرای اسنپ‌شات افزایشی:**

```sql
INSERT INTO dbo.debezium_signal (id, type, data)
VALUES ('ad-hoc-1',
        'execute-snapshot',
        '{"data-collections": ["MyAppDB.dbo.Orders"],
          "type": "incremental",
          "additional-conditions":[
              {"data-collection": "MyAppDB.dbo.Orders", "filter": "Status='Pending'"}
          ]}');
```

- قالب نام `data-collections` برای SQL Server به‌صورت **`database.schema.table`** است (`MyAppDB.dbo.Orders`).
- `additional-conditions` اختیاری است و برای فیلتر ردیف‌ها کار می‌کند.
- می‌توانی به‌جای نام جدول، regex هم بدهی.
- `incremental.snapshot.chunk.size` (پیش‌فرض ۱۰۲۴) اندازه‌ی هر chunk را مشخص می‌کند؛ افزایشش کارآمدتر است ولی حافظه‌ی بیشتری می‌طلبد.

**توقف اسنپ‌شات:**

```sql
INSERT INTO dbo.debezium_signal (id, type, data)
VALUES ('stop-1',
        'stop-snapshot',
        '{"data-collections": ["MyAppDB.dbo.Orders"], "type": "incremental"}');
```

اگر `data-collections` را حذف کنی، کل اسنپ‌شات در حال اجرا متوقف می‌شود. در حالت کانال Kafka، این سیگنال با key = `topic.prefix` و value به شکل JSON مشابه فرستاده می‌شود.

---

## بخش ۷: پاک‌سازی envelope با SMT (اختیاری ولی پرکاربرد)

Transform استاندارد `ExtractNewRecordState` (نام قدیمی‌تر: `UnwrapFromEnvelope`) پاکت `before/after` را باز می‌کند و مستقیماً مقدار `after` را روی پیام می‌گذارد. مصرف‌کننده‌ی ساده‌تر، راحت‌تر می‌فهمد.

```json
{
  "transforms": "unwrap",
  "transforms.unwrap.type": "io.debezium.transforms.ExtractNewRecordState",
  "transforms.unwrap.add.fields": "op,table,lsn,source.ts_ms",
  "transforms.unwrap.add.headers": "db",
  "transforms.unwrap.delete.tombstone.handling.mode": "rewrite"
}
```

نکات دقیق:

- در `add.fields` و `add.headers` **فاصله نگذار** (با کاما جدا کن). برای فیلدهای تکراری، نام struct را هم بیاور (مثل `source.ts_ms`).
- پیش‌فرض Debezium برای delete این است که هم یک پیام delete و هم یک **tombstone** (value تهی) منتشر کند (`tombstones.on.delete=true`).
- اگر می‌خواهی برای delete هم متادیتا داشته باشی، باید `delete.tombstone.handling.mode=rewrite` بگذاری. در این حالت tombstoneها حذف و به‌جای آن مقدار flatten شده با فیلد `__deleted=true` می‌آید:

```json
{
  "value": {
    "id": 1001,
    "name": null,
    "__deleted": "true"
  }
}
```

مقادیر `delete.tombstone.handling.mode`:

- `none` (پیش‌فرض): بدون rewrite؛ tombstoneهای Debezium حفظ می‌شوند.
- `tombstone`: پیام delete به یک tombstone تبدیل می‌شود.
- `rewrite`: tombstoneها حذف و فیلد `__deleted` اضافه می‌شود.

اگر SMT را نگذاری و کانکتور را خام مصرف کنی، باید خودت `op` را تفسیر کنی و tombstoneها را مدیریت کنی. ما در ادامه‌ی `.NET` هر دو حالت را پوشش می‌دهیم.

### Dead Letter Queue

برای اینکه یک پیام خراب، connector را از کار نیندازد:

```json
{
  "errors.tolerance": "all",
  "errors.deadletterqueue.topic.name": "debezium-dlq",
  "errors.deadletterqueue.context.headers.enable": "true"
}
```

با این تنظیم، پیام‌های خطادار به topic DLQ می‌روند و شامل هدرهای زمینه (context) برای عیب‌یابی هستند. این را روی topic جدا و با آلارم بگذار تا پیام‌ها بی‌صدا گم نشوند.

---

## بخش ۸: مصرف تغییرات در .NET Core

### پکیج لازم

```
dotnet add package Confluent.Kafka
```

### مدل پاکت Debezium

```csharp
using System.Text.Json.Serialization;

public sealed class DebeziumEnvelope<T>
{
    [JsonPropertyName("before")] public T? Before { get; set; }
    [JsonPropertyName("after")]  public T? After  { get; set; }

    // "r" | "c" | "u" | "d"
    [JsonPropertyName("op")]     public string Op { get; set; } = string.Empty;

    [JsonPropertyName("ts_ms")]  public long TsMs { get; set; }
    [JsonPropertyName("source")] public SourceInfo Source { get; set; } = new();
}

public sealed class SourceInfo
{
    [JsonPropertyName("db")]     public string Db     { get; set; } = string.Empty;
    [JsonPropertyName("schema")] public string Schema { get; set; } = string.Empty;
    [JsonPropertyName("table")]  public string Table  { get; set; } = string.Empty;
    [JsonPropertyName("lsn")]    public long?  Lsn    { get; set; }
}

public sealed class CustomerRow
{
    [JsonPropertyName("id")]   public long Id { get; set; }
    [JsonPropertyName("name")] public string? Name { get; set; }
    // با decimal.handling.mode=string مقدار به‌صورت رشته‌ی عددی می‌آید
    [JsonPropertyName("balance")] public string? Balance { get; set; }
}
```

> چون `schemas.enable=false` گذاشته‌ایم، JSON فقط داده دارد و schema جدا نمی‌آید؛ پس مدل‌ها همان نام فیلدها را دنبال می‌کنند.

### سرویس مصرف‌کننده با مدیریت offset

```csharp
using Confluent.Kafka;
using System.Text.Json;

public sealed class CdcConsumerService : BackgroundService
{
    private const string Topic = "fulfillment.MyAppDB.dbo.Customers";

    private readonly ILogger<CdcConsumerService> _logger;
    private readonly ICustomerRepository _repository;

    public CdcConsumerService(
        ILogger<CdcConsumerService> logger,
        ICustomerRepository repository)
    {
        _logger = logger;
        _repository = repository;
    }

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        var config = new ConsumerConfig
        {
            BootstrapServers = "kafka1:9092,kafka2:9092,kafka3:9092",
            GroupId = "myapp-cdc-consumer",
            EnableAutoCommit = false,
            AutoOffsetReset = AutoOffsetReset.Earliest,
            SessionTimeoutMs = 45000,
            MaxPollIntervalMs = 300000
        };

        using var consumer = new ConsumerBuilder<string, string>(config)
            .SetErrorHandler((_, e) =>
                _logger.LogError("Kafka error {Code}: {Reason}", e.Code, e.Reason))
            .Build();

        consumer.Subscribe(Topic);

        // حداکثر رویدادهایی که بین دو commit پردازش می‌کنیم
        const int batchSize = 500;

        try
        {
            while (!stoppingToken.IsCancellationRequested)
            {
                var batch = new List<DebeziumEnvelope<CustomerRow>>(batchSize);
                ConsumeResult<string, string>? last = null;

                for (var i = 0; i < batchSize && !stoppingToken.IsCancellationRequested; i++)
                {
                    ConsumeResult<string, string>? result;
                    try
                    {
                        result = consumer.Consume(TimeSpan.FromMilliseconds(100));
                    }
                    catch (ConsumeException ex)
                    {
                        _logger.LogError(ex, "خطا در خواندن پیام از Kafka");
                        continue;
                    }

                    if (result is null || result.Message is null)
                        continue;

                    // tombstone: در حالت خام، delete یک پیام با value تهی هم می‌دهد
                    if (result.Message.Value is null)
                    {
                        _logger.LogDebug("tombstone دریافت شد برای key {Key}", result.Message.Key);
                        // در اینجا اگر طرح delete داری، اینجا اعمال کن
                        continue;
                    }

                    var envelope = JsonSerializer.Deserialize<DebeziumEnvelope<CustomerRow>>(
                        result.Message.Value);

                    if (envelope is null)
                    {
                        _logger.LogWarning("پیام غیرقابل‌خواندن: {Payload}", result.Message.Value);
                        continue;
                    }

                    batch.Add(envelope);
                    last = result;   // آخرین offset برای commit
                }

                if (batch.Count > 0)
                {
                    await ApplyBatchAsync(batch, stoppingToken);

                    // فقط بعد از پردازش موفق، offset را commit کن
                    if (last is not null)
                        consumer.Commit(last);
                }
                else
                {
                    // حتی بدون رویداد هم برای keep-alive poll لازم است
                }
            }
        }
        catch (OperationCanceledException)
        {
            // خروج نرم
        }
        finally
        {
            consumer.Close();
        }
    }
}
```

### اعمال تغییرات به‌صورت idempotent

مهم‌ترین اصل: مدل تحویل **at-least-once** است؛ پس هر رویداد ممکن است بیش از یک‌بار برسد. مصرف باید idempotent باشد، یعنی اجرای دوباره‌ی یک رویداد، نتیجه را خراب نکند.

```csharp
private static string MapOp(string op) => op switch
{
    "c" => "INSERT",
    "u" => "UPDATE",
    "d" => "DELETE",
    "r" => "SNAPSHOT",
    _   => "UNKNOWN"
};

private async Task ApplyBatchAsync(
    IReadOnlyList<DebeziumEnvelope<CustomerRow>> batch,
    CancellationToken ct)
{
    foreach (var envelope in batch)
    {
        switch (envelope.Op)
        {
            case "c":
            case "u":
            case "r":
                if (envelope.After is null) break;
                // upsert idempotent
                await _repository.UpsertAsync(envelope.After, ct);
                break;

            case "d":
                if (envelope.Before is null) break;
                await _repository.DeleteAsync(envelope.Before.Id, ct);
                break;

            default:
                _logger.LogWarning("نوع عملیات ناشناخته: {Op}", envelope.Op);
                break;
        }
    }
}
```

Upsert idempotent با SQL Server:

```sql
MERGE dbo.ReplicaCustomers AS target
USING (SELECT @Id AS Id, @Name AS Name, @Balance AS Balance) AS source
    ON target.Id = source.Id
WHEN MATCHED THEN
    UPDATE SET Name = source.Name, Balance = source.Balance
WHEN NOT MATCHED THEN
    INSERT (Id, Name, Balance)
    VALUES (source.Id, source.Name, source.Balance);
```

نکات مصرف در پروداکشن:

- **ترتیب:** فقط در سطح هر key تضمین شده است. اگر منطق کسب‌وکارت به ترتیب بین کلیدهای مختلف حساس است، نباید به ترتیب بین‌کلیدی تکیه کنی؛ باید با version/`lsn` کار کنی.
- **کلید:** برای SQL Server، key پیام ساختاری با ستون‌های PK است؛ در مصرف‌کننده به‌صورت JSON می‌آید. با deserializer رشته‌ای و دسترسی به `ConsumerConfig` می‌توانی خواندش کنی.
- **commit offset:** با `EnableAutoCommit=false` خودت مالک offset هستی؛ فقط پس از ذخیره‌ی موفق commit کن تا در صورت افتادن بین راه، دوباره پردازش شود (و idempotency نجاتت بدهد).
- **tombstone:** اگر value تهی آمد، یعنی delete نهایی روی topic جمع‌شده (`log compaction`). آن را به delete نهایی معنی کن.
- **change schema:** چون `schemas.enable=false` است، در پیام فقط داده می‌آید و schema جدا نیست؛ اگر تکامل فیلدها برایت مهم است، مدل‌ها را با `JsonPropertyName` صریح تعریف کن.

### مصرف در حالت SMT (مقدار flatten شده)

اگر `ExtractNewRecordState` را فعال کرده‌ای، `after` دیگر داخل پاکت نیست؛ خود پیام مقدار ردیف است و برای delete، `__deleted=true` می‌آید. آنگاه deserialization ساده‌تر می‌شود:

```csharp
public sealed class CustomerFlat
{
    [JsonPropertyName("id")]        public long Id { get; set; }
    [JsonPropertyName("name")]      public string? Name { get; set; }
    [JsonPropertyName("balance")]   public string? Balance { get; set; }
    [JsonPropertyName("op")]        public string? Op { get; set; }      // از add.fields
    [JsonPropertyName("table")]     public string? Table { get; set; }   // از add.fields
    [JsonPropertyName("__deleted")] public string? Deleted { get; set; } // از rewrite
}
```

اگر `delete.tombstone.handling.mode=rewrite` باشد، دیگر tombstone جدا نمی‌آید و به‌جایش `__deleted` می‌آید؛ مدیریتش راحت‌تر است.

---

## بخش ۹: سناریوی Always On (primary / secondary)

### چرا از replica می‌خوانیم

در یک شرکت پربار، خواندن CDC از primary می‌تواند بار و I/O سرور اصلی را بالا ببرد. توصیه‌ی مایکروسافت صریح است: «وقتی از Always On Availability Groups استفاده می‌کنی، شمارش تغییرات باید روی secondary replica انجام شود تا بار دیسک از primary کم شود.» Debezium هم مستقیماً از یک Always On read-only replica پشتیبانی می‌کند.

### پیش‌نیازهای قطعی

- CDC باید روی **primary** فعال شده باشد. SQL Server از CDC مستقیم روی replica پشتیبانی نمی‌کند. (کاربر Debezium فقط تغییرات را از جدول‌های CDC روی secondary می‌خواند.)
- در connector، پراپرتی زیر **الزامی** است:

```json
{ "driver.applicationIntent": "ReadOnly" }
```

وقتی Debezium این پراپرتی را می‌بیند:

- `snapshot.isolation.mode` را به‌طور پیش‌فرض روی `snapshot` می‌گذارد (تنها حالت ایزوله‌ای که برای replicaهای read-only پشتیبانی می‌شود). اگر خودت مقدار داده باشی، همان را استفاده می‌کند. این رفتار کمک می‌کند اگر اتصال read-only بعد از failover به یک primary با `ALLOW_SNAPSHOT_ISOLATION=OFF` برسد، اسنپ‌شات در سطح ایزوله‌ی پشتیبانی‌شده انجام شود.
- **در هر اجرای حلقه‌ی streaming، تراکنش read-only را commit می‌کند** تا آخرین دید از داده‌ی CDC را بگیرد.

### آماده‌سازی read-only routing روی Availability Group

برای اینکه با نام listener به secondary متصل شوی، باید read-only routing و read-only access تنظیم شود.

```sql
-- اجازه‌ی اتصال read-only به secondary
ALTER AVAILABILITY GROUP [MyAg]
MODIFY REPLICA ON N'COMPUTER02'
WITH (SECONDARY_ROLE (ALLOW_CONNECTIONS = READ_ONLY));

-- نشانی read-only برای routing
ALTER AVAILABILITY GROUP [MyAg]
MODIFY REPLICA ON N'COMPUTER02'
WITH (SECONDARY_ROLE (READ_ONLY_ROUTING_URL = N'TCP://COMPUTER02.asa.local:1433'));

-- لیست routing روی role اصلی
ALTER AVAILABILITY GROUP [MyAg]
MODIFY REPLICA ON N'COMPUTER01'
WITH (PRIMARY_ROLE (READ_ONLY_ROUTING_LIST = ('COMPUTER02')));
```

- باید **قبل از** تنظیم read-only routing list، نشانی routing را ست کرده باشی.
- از SQL Server 2016 به بعد می‌توانی بین چند replica توزیع بار انجام دهی با یک سطح پرانتز تودرتو.

رشته‌ی اتصال برای route شدن به secondary باید این شرط‌ها را داشته باشد:

```
Server=tcp:MyAgListener,1433;Database=MyAppDB;IntegratedSecurity=SSPI;ApplicationIntent=ReadOnly;MultiSubnetFailover=True
```

- پروتکل باید `TCP` باشد.
- `ApplicationIntent` باید `ReadOnly` باشد.
- نام باید listener باشد و دیتابیس باید در همان AG باشد.
- توصیه‌ی مایکروسافت: `MultiSubnetFailover=True` را فعال کن تا زمان اتصال مجدد بعد از failover کم شود.
- برای read-only routing، تایم‌اوت ورود را حداقل ۳۰ ثانیه بگذار؛ چون ابتدا به primary وصل می‌شود و بعد secondary مناسب را پیدا می‌کند.

### مانیتورینگ role و سلامت AG

قبل از اجرای connector و بعد از هر failover، وضعیت را از این DMVها بخوان:

```sql
-- نقش و سلامت replicaهای محلی/رمرت
SELECT ag.name,
       ar.replica_server_name,
       ars.role_desc,
       ars.operational_state_desc,
       ars.connected_state_desc,
       ars.synchronization_health_desc
FROM sys.dm_hadr_availability_replica_states AS ars
JOIN sys.availability_replicas AS ar
     ON ar.replica_id = ars.replica_id
JOIN sys.availability_groups AS ag
     ON ag.group_id = ars.group_id;

-- آمادگی failover دیتابیس‌ها
SELECT ar.replica_server_name,
       drs.database_id,
       drs.synchronization_state_desc,
       drcs.is_failover_ready
FROM sys.dm_hadr_database_replica_cluster_states AS drcs
JOIN sys.dm_hadr_database_replica_states AS drs
     ON drs.replica_id = drcs.replica_id
    AND drs.group_database_id = drcs.group_database_id
JOIN sys.availability_replicas AS ar
     ON ar.replica_id = drcs.replica_id;
```

### failover و کارهای بعد از آن (خیلی مهم)

failover دستی بدون از دست رفتن داده (فقط به secondary همگام‌شده):

```sql
-- روی secondary هدف اجرا کن
ALTER AVAILABILITY GROUP [MyAg] FAILOVER;
```

failover اجباری با احتمال از دست رفتن داده (وقتی primary در دسترس نیست):

```sql
ALTER AVAILABILITY GROUP [MyAg] FORCE_FAILOVER_ALLOW_DATA_LOSS;
```

برای read-scale و گروه‌های بدون cluster manager، مراحل مصنوعی‌تر است (offline کردن، promote، بازگرداندن role):

```sql
ALTER AVAILABILITY GROUP [MyAg] OFFLINE;
ALTER AVAILABILITY GROUP [MyAg] FORCE_FAILOVER_ALLOW_DATA_LOSS;
-- روی replica قدیمی که به secondary برمی‌گردد
ALTER AVAILABILITY GROUP [MyAg] SET (ROLE = SECONDARY);
-- از سرگیری حرکت داده روی primary جدید
ALTER DATABASE [MyAppDB] SET HADR RESUME;
```

**کارهای واجب بعد از failover (سمت CDC):**
مایکروسافت می‌گوید بعد از failover، jobهای CDC را روی primary جدید بساز و jobهای روی primary قدیمی را غیرفعال کن:

```sql
-- روی primary جدید: ساخت jobهای capture و cleanup
EXECUTE sys.sp_cdc_add_job @job_type = N'capture';
EXECUTE sys.sp_cdc_add_job @job_type = N'cleanup';

-- غیرفعال کردن jobهای primary قدیم (که حالا secondary شده)
-- با استفاده از گزینه‌ی @enabled در sp_update_job
EXEC sys.sp_update_job
     @job_name = N'cdc.MyAppDB_capture',
     @enabled = 0;

EXEC sys.sp_update_job
     @job_name = N'cdc.MyAppDB_cleanup',
     @enabled = 0;
```

اگر primary قدیمی دوباره primary شد، دوباره jobهایش را enable کن.

### نکات ظریف عملیاتی Always On

- **END تراکنش با تاخیر می‌آید:** وقتی Debezium از read-only replica می‌خواند، «مارکر پایان تراکنش» (`END`) را بلافاصله بعد از تمام‌شدن تراکنش به‌طور قابل‌اعتماد منتشر نمی‌کند. دلیلش این است که Debezium نمی‌تواند DMV `sys.dm_cdc_log_scan_sessions` را روی read-only replica بخواند. در نتیجه `END` را فقط بعد از دیدن اولین رویداد از تراکنش بعدی منتشر می‌کند. در محیط‌های کم‌ترافیک، این یعنی تاخیر در `END`.
- **DMV روی secondary خالی است:** اگر دیتابیس در role **secondary** یک AG باشد، از `sys.dm_cdc_log_scan_sessions` ردیفی برنمی‌گردد؛ این DMVها با ریستارت یا failover صفر می‌شوند.
- **جای خواندن تغییرات:** چون CDC روی secondary فعال نمی‌شود، Debezium فقط جدول‌های CDC را که از primary به secondary منتقل شده می‌خواند. یعنی toggle کردن CDC همیشه روی primary است.
- **غیرفعال‌کردن CDC در AG:** در SQL Server 2016 SP2 به بعد، غیرفعال‌کردن CDC در دیتابیس داخل AG کار اضافه‌ای نیاز ندارد. در نسخه‌های قدیمی‌تر، باید سرویس SQL Server را روی همه‌ی secondaryها ریستارت کنی یا دیتابیس را از همه‌ی replicaها حذف و مجدداً اضافه کنی، تا log truncation بلاک نشود.
- **لاگین‌ها:** برای دسترسی به داده‌ی CDC بعد از failover، توصیه می‌شود از login دامنه استفاده کنی؛ اگر login از نوع SQL Server authentication باشد، فقط روی همان node اولیه کار می‌کند و روی secondaryها/primary جدید قابل استفاده نیست.

---

## بخش ۱۰: مانیتورینگ عملیات

برای یک سیستم پروداکشن، سه لایه‌ی مانیتورینگ لازم است: وضعیت connector، وضعیت CDC در SQL Server، و وضعیت مصرف در Kafka.

### لایه‌ی ۱: Kafka Connect REST API

```bash
# لیست connectorها
curl -s http://connect:8083/connectors | jq

# وضعیت connector و taskها
curl -s http://connect:8083/connectors/sqlserver-cdc-connector/status | jq
```

در پاسخ، `connector.state` باید `RUNNING` باشد و `tasks[].state` برای هر task `RUNNING`. اگر taskی با خطا متوقف شده باشد، در `tasks[].trace` متن خطا را می‌بینی.

- برای دیباگ لحظه‌ای بدون ریستارت، سطح لاگ را بالا ببر (این تنظیم ذخیره نمی‌شود و فقط روی همان worker اثر دارد):

```bash
curl -s -X PUT http://connect:8083/admin/loggers/io.debezium.connector.sqlserver \
  -H "Content-Type: application/json" \
  -d '{"level":"DEBUG"}'
```

- برای restart/pause/resume/delete/config، همان رابط استاندارد Kafka Connect را استفاده کن (`PUT /connectors/{name}/config`، `POST /connectors/{name}/restart`، `DELETE /connectors/{name}`).

### لایه‌ی ۲: متریک‌های JMX

با فعال بودن `JMXPORT`، MBeanهای Debezium در دسترس‌اند:

- snapshot: `debezium.sql_server:type=connector-metrics,server=<topic.prefix>,task=<task.id>,context=snapshot`
- streaming: همان با `context=streaming`
- schema-history: `debezium.sql_server:type=connector-metrics,context=schema-history,server=<topic.prefix>`

> متریک‌های snapshot فقط وقتی فعال یا حداقل یک‌بار از آخرین شروع اجرا شده باشند، منتشر می‌شوند.

مهم‌ترین attributeهای streaming:

| متریک | معنی |
| --- | --- |
| `Connected` | آیا connector به دیتابیس وصل است |
| `LastEvent` | نوع/مقدار آخرین رویداد |
| `MilliSecondsSinceLastEvent` | چند میلی‌ثانیه از آخرین رویداد گذشته |
| `TotalNumberOfEventsSeen` | کل رویدادهای دیده‌شده |
| `TotalNumberOfCreateEventsSeen` / `Update...` / `Delete...` | تفکیک بر اساس نوع عملیات |
| `NumberOfErroneousEvents` | تعداد رویدادهای خطادار |
| `NumberOfEventsFiltered` | رویدادهای فیلترشده |
| `NumberOfUnchangedEventsSkipped` | رویدادهای بدون تغییر ردشده (اگر `skip.messages.without.change=false` باشد مقدار پیش‌فرض -1 است) |
| `CapturedTables` | جدول‌های در حال capture |
| `QueueTotalCapacity` / `QueueRemainingCapacity` | ظرفیت و فضای باقی‌مانده‌ی صف رویدادها |

آلارم‌های پیشنهادی:

- `Connected` غیر از `true` برای بیش از چند ثانیه.
- `MilliSecondsSinceLastEvent` در ساعات کاری از یک حد عبور کند، در حالی که در دیتابیس تغییر وجود دارد.
- `QueueRemainingCapacity` به سمت صفر برود (یعنی مصرف‌کننده عقب افتاده).
- `NumberOfErroneousEvents` صفر نماند.

برای جمع‌آوری این متریک‌ها در کنار بقیه‌ی متریک‌های Kafka و JVM، استاندارد رایج استفاده از `jmx_exporter` (Prometheus) و ساخت داشبورد Grafana است.

### لایه‌ی ۳: متریک‌های CDC در SQL Server

```sql
-- تاخیر آخرین اسکن (برای دیتابیسی که در role primary است)
SELECT latency, command_count, duration
FROM sys.dm_cdc_log_scan_sessions
WHERE session_id = 0;

-- خطاهای CDC
SELECT * FROM sys.dm_cdc_errors;

-- وضعیت jobها
EXEC sys.sp_cdc_help_jobs;
```

- throughput تقریبی = `command_count / duration`.
- اگر دیتابیس در role secondary یک AG باشد، این DMVها ردیفی برنمی‌گردانند.
- این sessionها با ریستارت نمونه یا failover ریست می‌شوند.

### لایه‌ی ۴: Lag مصرف در Kafka

```bash
kafka-consumer-groups.sh --bootstrap-server kafka1:9092 \
  --describe --group myapp-cdc-consumer
```

ستون `LAG` را برای هر partition رصد کن. افزایش پیوسته‌ی lag یعنی مصرف‌کننده از connector عقب می‌افتد و صف رویدادها در connector پر می‌شود.

### ضربان (Heartbeat) برای تشخیص «بی‌تغییر» از «خراب»

اگر `heartbeat.interval.ms` را فعال کنی، حتی وقتی تغییری رخ نمی‌دهد رویداد ضربان منتشر می‌شود. این کمک می‌کند:

- offsetها تازه بمانند و بعد از ریستارت رویداد کمتری دوباره فرستاده شود.
- مانیتور بتواند بین «سکوت به‌خاطر نبود تغییر» و «خرابی connector» تفاوت بگذارد.

---

## بخش ۱۱: چالش‌های پروداکشن و راه‌حل‌ها

### ۱. تحویل at-least-once و تکرار رویداد

Debezium تضمین exactly-once ندارد؛ ممکن است یک رویداد دوباره برسد (مثلاً بعد از failover یا ریستارت task). **راه‌حل:** مصرف idempotent (upsert با MERGE) و commit فقط بعد از پردازش موفق.

### ۲. تغییر schema (تکامل DDL)

تغییر DDL روی جدول‌ها می‌تواند connector و مصرف‌کننده را از هم بپاشد. **راه‌حل:** topic تاریخچه‌ی schema را جدی بگیر، تغییر DDL را در یک فرآیند کنترل‌شده انجام بده و نسخه‌ی مصرف‌کننده را با فیلدهای جدید هماهنگ نگه دار. (کانکتورهای salvage/schema تحول را بررسی کن.)

### ۳. اسنپ‌شات روی جدول بزرگ

اسنپ‌شات اولیه می‌تواند قفل و بار ایجاد کند. **راه‌حل:** از **incremental snapshot** استفاده کن که قفل طولانی نمی‌گیرد، یا اسنپ‌شات را در ساعت کم‌بار اجرا کن. `incremental.snapshot.chunk.size` را با حافظه‌ی در دسترس تنظیم کن.

### ۴. تراکنش‌های بزرگ و صف رویدادها

اگر یک تراکنش خیلی بزرگ commit شود، حجم زیادی رویداد یک‌جا وارد صف می‌شود. **راه‌حل:** `QueueRemainingCapacity` را مانیتور کن، `poll.interval.ms` را منطقی نگه دار و مصرف‌کننده را طوری تنظیم کن که نرخ ماندگار داشته باشد.

### ۵. retention و از دست رفتن رویداد

اگر cleanup job قبل از خواندن، تغییر را پاک کند رویداد گم می‌شود. **راه‌حل:** `retention` را بزرگ‌تر از حداکثر تاخیر مصرف و حداکثر زمان cutoff نگه دار.

### ۶. خطای نوع داده (decimal و زمان)

پیش‌فرض `decimal.handling.mode=precise` و `time.precision.mode=adaptive` است و می‌تواند مصرف را سخت کند. **راه‌حل:** نگاشت را آگاهانه انتخاب کن و در مصرف‌کننده درست deserialize کن. برای decimal خوانا `string` یا `double`، برای زمان خوانا `isostring` یا `connect`.

### ۷. حذف (delete) و tombstone

پیش‌فرض `tombstones.on.delete=true` است؛ پس برای delete دو پیام می‌آید. **راه‌حل:** یا در مصرف‌کننده value تهی را مدیریت کن، یا با SMT و `delete.tombstone.handling.mode=rewrite` آن را یکپارچه کن. (`__deleted=true`.)

### ۸. تغییر `topic.prefix`

عوض کردنش بعد از راه‌اندازی، topic schema history را از کار می‌اندازد و رویدادها به topicهای جدید می‌روند. **راه‌حل:** از ابتدا با دقت انتخابش کن و هرگز عوضش نکن.

### ۹. خرابی job capture یا cleanup

اگر Agent خاموش شود یا job capture متوقف بماند، تغییرات روی هم جمع می‌شوند. **راه‌حل:** `sp_cdc_help_jobs` و `sys.dm_cdc_errors` را مانیتور کن؛ خاموش‌شدن capture داده را از دست نمی‌دهد فقط اسکن را عقب می‌اندازد، ولی تعطیلی طولانی می‌تواند با retention تلاقی کند.

### ۱۰. وابستگی به listener و failover

با failover، jobهای CDC باید روی primary جدید ساخته و روی primary قدیمی غیرفعال شوند. **راه‌حل:** این کارها را در ران‌بوک failover مستند و (در حد امکان) خودکار کن.

### ۱۱. امنیت Credential

رمز خام در JSON یا در image. **راه‌حل:** ConfigProvider (file/K8s secret)، truststore درست، و قطع `driver.trustServerCertificate`.

### ۱۲. فشار بار روی primary

خواندن CDC از primary می‌تواند I/O سرور اصلی را بالا ببرد. **راه‌حل:** از read-only replica استفاده کن و `driver.applicationIntent=ReadOnly`.

---

## بخش ۱۲: ران‌بوک عملیاتی (Runbook)

### راه‌اندازی اولیه

۱. CDC را روی دیتابیس و جدول‌های مورد نظر فعال کن و `sys.sp_cdc_help_change_data_capture` را چک کن.
۲. جدول `debezium_signal` را با ساختار دقیق سه‌ستونه بساز و به کاربر Debezium `INSERT` بده.
۳. کاربر دیتابیس را با دسترسی‌های لازم بساز (`db_datareader` + رول CDC).
۴. topicهای storage را با log compaction بساز (برای پیام‌های internal).
۵. Kafka Connect را با ایمیج pin‌شده بالا بیا و `JMXPORT` را فعال کن.
۶. connector را با REST ثبت کن و `GET /connectors/{name}/status` را چک کن: همه `RUNNING`.
۷. وضعیت `sys.dm_cdc_log_scan_sessions` و lag گروه مصرف در Kafka را ببین.

### روتین روزانه

- وضعیت connector و taskها را از REST بگیر و `RUNNING` نبودن را آلارم کن.
- `MilliSecondsSinceLastEvent` و `QueueRemainingCapacity` را روی داشبورد ببین.
- lag گروه مصرف در Kafka را بررسی کن.
- `sys.dm_cdc_errors` و وضعیت jobهای CDC را ببین.

### روتین فصلی / تغییر اسکیم

- قبل از تغییر DDL روی جدول‌های تحت CDC، برنامه را هماهنگ کن.
- قبل از تغییر primary key، اول CDC را روی آن جدول غیرفعال کن.
- نسخه‌ی افزونه و ایمیج را با هم به‌روز کن (همه‌ی محیط‌ها یکسان).

### ران‌بوک failover

۱. نقش جدید replicaها را از `sys.dm_hadr_availability_replica_states` بخوان.
۲. روی primary جدید jobهای `capture` و `cleanup` را با `sp_cdc_add_job` بساز.
۳. jobهای CDC روی primary قدیمی را با `sp_update_job @enabled=0` غیرفعال کن.
۴. دیتابیس‌ها را با `ALTER DATABASE [MyAppDB] SET HADR RESUME` از سر بگیر.
۵. connector را (در صورت نیاز) از طریق listener به read-only replica وصل نگه دار؛ وضعیت REST را چک کن.
۶. اگر primary قدیم برگشت، jobهایش را دوباره `@enabled=1` کن.

### ران‌بوک عیب‌یابی سریع

- اگر connector `RUNNING` نیست → `tasks[].trace` و سطح لاگ را ببین.
- اگر رویداد می‌آید ولی کار نمی‌کند → log group مصرف را ببین.
- اگر `Connected=false` یا خطای اتصال داری → پورت، firewall، truststore و `applicationIntent` را چک کن.
- اگر lag بالا رفته → `QueueRemainingCapacity` و ظرفیت مصرف‌کننده را ببین.
- اگر change data efficient نیست → `sys.dm_cdc_log_scan_sessions` و تنظیمات job را ببین.

---

## بخش ۱۳: چک‌لیست استقرار در پروداکشن

- [ ] نسخه‌ی SQL Server (Standard/Enterprise/MI) و پارادایم کلاستر (AG) مشخص و مستند شده.
- [ ] SQL Server Agent روی همه‌ی replicaها فعال است.
- [ ] CDC روی دیتابیس و همه‌ی جدول‌های مورد نظر فعال و با `sys.sp_cdc_help_change_data_capture` تأیید شده.
- [ ] `retention` بزرگ‌تر از حداکثر تاخیر مصرف و cutoff برنامه‌ریزی‌شده تنظیم شده.
- [ ] کاربرها با کمترین دسترسی (`db_datareader`) و رول CDC ساخته شده‌اند.
- [ ] `topic.prefix` با دقت انتخاب و برای همیشه ثابت شده.
- [ ] ایمیج Debezium به تگ مشخص pin و در همه‌ی محیط‌ها یکسان شده.
- [ ] topicهای storage با log compaction و replication factor ۳.
- [ ] رمزها از ConfigProvider و گواهی از truststore معتبر؛ `trustServerCertificate` قطع.
- [ ] `driver.applicationIntent=ReadOnly` برای replica.
- [ ] `heartbeat.interval.ms` فعال (حداقل به‌اندازه‌ی `poll.interval.ms`).
- [ ] DLQ با topic جدا و آلارم فعال.
- [ ] متریک‌های JMX و چارچوب چشم‌انداز مانیتورینگ (Prometheus/Grafana) راه‌اندازی شده.
- [ ] مصرف‌کننده idempotent و commit فقط پس از پردازش موفق.
- [ ] ران‌بوک failover شامل ساخت jobهای CDC و غیرفعال‌سازی قبلی نوشته و تست شده.
- [ ] آلارم روی: `Connected`، `MilliSecondsSinceLastEvent`، `QueueRemainingCapacity`، `sys.dm_cdc_errors`، lag مصرف.

---

## جمع‌بندی

Debezium روی SQL Server یعنی گرفتن تغییرات از مکانیزم CDC بومی SQL Server و منتقل‌کردن آنها به Kafka با یک ساختار رویداد استاندارد. مسیر پروداکشن از چند پایه‌ی قابل کنترل می‌گذرد:

- CDC را روی primary فعال کن و retention را با تاخیر مصرف هم‌تراز نگه دار.
- Debezium را روی Kafka Connect با topicهای storage درست و ایمیج pin‌شده بالا بیاور.
- `topic.prefix` را ثابت نگه دار و پاکت رویداد را یا خام مصرف کن یا با SMT تلطیف کن.
- برای جدول‌های بزرگ از incremental snapshot استفاده کن.
- برای بار کمتر و امنیت بیشتر، از read-only replica با `driver.applicationIntent=ReadOnly` بخوان.
- مصرف‌کننده‌ی `.NET` را idempotent و با commit بعد از پردازش بساز.
- مانیتورینگ را در چهار لایه (REST، JMX، DMVهای SQL Server، lag مصرف) جدی بگیر.
- چالش‌های at-least-once، DDL، delete/tombstone، retention و failover را از قبل در ران‌بوک مستند کن.

اگر این چک‌لیست را رعایت کنی، پایپ‌لاین CDC روی SQL Server می‌تواند در پروداکشن پربار و بدون قطعی، قابل‌اعتماد کار کند.
