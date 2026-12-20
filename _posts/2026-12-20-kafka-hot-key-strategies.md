---
title: "وقتی یک پارتیشن کافکا می‌سوزد و بقیه خوابند راهنمای عملی مقابله با Hot Key"
description: "تجربه عملی تشخیص و رفع Hot Partition در کافکا؛ از اصلاح کلید و Salting تا Adaptive Salting، Custom Partitioner و جداسازی Topic، همراه با کد C# برای هر روش."
categories: [kafka]
tags: [kafka, hot-partition, hot-key, partitioning, dotnet, csharp, confluent-kafka, performance]
---

## ماجرا از کجا شروع شد؟
یک سامانه مدیریت سفارش چندمستاجره (Multi-Tenant) داشتیم. همه رویدادهای سفارش در یک topic به نام `order-events` با ۱۲ پارتیشن نوشته می‌شد و کلید پیام `tenantId` بود. دلیلش هم منطقی به نظر می‌رسید: «همه رویدادهای یک فروشگاه کنار هم و به ترتیب پردازش شوند».

تا وقتی تننت‌ها اندازه‌های نزدیک به هم داشتند، همه‌چیز خوب بود. بعد یکی از فروشگاه‌های بزرگ جشنواره شب یلدا راه انداخت و ناگهان بخش بزرگی از ترافیک کل سیستم مال همان یک تننت شد. داشبورد مانیتورینگ این تصویر را نشان می‌داد:

```
Partition   LAG
0           0
1           12
...
7           2,400,000   <-- فقط همین یکی
...
11          0
```

۱۱ consumer بیکار بودند و یکی از آن‌ها با ۱۰۰٪ CPU داشت زیر بار له می‌شد. اضافه کردن consumer هیچ فایده‌ای نداشت، چون در یک consumer group هر پارتیشن در هر لحظه فقط به یک consumer اختصاص دارد.

> این وضعیت اسمش **Hot Partition** است و علتش معمولاً **Hot Key**: کلیدی که سهم نامتناسبی از ترافیک دارد.

> **نکته برای انتشار:** اعداد این مقاله (۱۲ پارتیشن، ۲.۴ میلیون lag و ...) برای روایت سناریو هستند. قبل از انتشار آن‌ها را با عددهای واقعی پروژه‌تان جایگزین کنید.
{: .prompt-info }

## چرا این اتفاق می‌افتد؟

وقتی پیام کلید دارد، producer کلید را سریال‌سازی و هش می‌کند و با باقی‌مانده تقسیم بر تعداد پارتیشن، پارتیشن مقصد را انتخاب می‌کند. نتیجه دو چیز است:

1. یک کلید **همیشه** به یک پارتیشن می‌رود (و ترتیب پیام‌های آن کلید حفظ می‌شود).
2. اگر یک کلید پرترافیک باشد، پارتیشنش هم پرترافیک می‌شود و هیچ تنظیمی روی consumer یا broker نمی‌تواند این عدم‌توازن را جبران کند، چون **واحد موازی‌سازی در کافکا پارتیشن است**.

پس راه‌حل باید در یکی از این سه جا باشد: خود کلید، منطق مسیریابی producer، یا ساختار topic.

## قدم صفر: اول اندازه بگیرید

قبل از هر تغییری باید مطمئن شوید مشکل واقعاً Hot Key است و نه کندی consumer.

### ۱. lag هر پارتیشن

```bash
kafka-consumer-groups.sh --bootstrap-server broker:9092 \
  --describe --group order-processor
```

خروجی برای هر پارتیشن `CURRENT-OFFSET`، `LOG-END-OFFSET` و `LAG` را نشان می‌دهد. اگر lag فقط روی یک یا دو پارتیشن بالاست و بقیه نزدیک صفرند، شک شما به Hot Key درست است. اگر lag روی همه پارتیشن‌ها بالاست، مشکل ظرفیت کلی consumer است (مقاله «خواندن سریع در زمان lag» را ببینید).

### ۲. کدام کلید مقصر است؟

از topic نمونه‌گیری کنید و فرکانس کلیدها را بشمارید:

```bash
kcat -C -b broker:9092 -t order-events -o -100000 -c 100000 -e -f '%k\n' \
  | sort | uniq -c | sort -rn | head -20
```

در پروژه ما خروجی نشان داد یک `tenantId` تنها بیش از نیمی از نمونه را تشکیل می‌دهد.

### ۳. یک سؤال حیاتی

قبل از انتخاب راه‌حل از خودتان بپرسید: **ترتیب واقعاً در چه سطحی لازم است؟** پاسخ این سؤال تعیین می‌کند کدام روش‌ها برای شما مجازند.

## اشتباه اول ما: افزودن پارتیشن

اولین واکنش تیم این بود: «۱۲ پارتیشن را کنیم ۴۸». این کار مشکل را حل نکرد، چون:

- یک کلید همچنان به یک پارتیشن می‌رود. فقط شماره‌اش عوض می‌شود.
- تغییر تعداد پارتیشن، نگاشت کلید به پارتیشن را عوض می‌کند. در دوره گذار، پیام‌های قدیمی یک کلید در پارتیشن قبلی و پیام‌های جدید در پارتیشن جدید هستند و ترتیب به‌هم می‌ریزد.
- پارتیشن بیشتر یعنی فایل، حافظه و زمان rebalance بیشتر.

پارتیشن بیشتر برای **ظرفیت کلی** خوب است، نه برای **عدم‌توازن کلید**.

## روش ۱: کلید را اصلاح کنید (اولین و بهترین گزینه)

وقتی دقیق‌تر بررسی کردیم، دیدیم نیاز واقعی ما ترتیب **در سطح هر سفارش** است، نه در سطح کل تننت. هیچ مصرف‌کننده‌ای به ترتیب رویدادهای دو سفارش مختلف از یک فروشگاه وابسته نبود. پس کلید را عوض کردیم:

```csharp
public readonly record struct OrderEventKey(string TenantId, string OrderId)
{
    public override string ToString() => $"{TenantId}:{OrderId}";
}
```

```csharp
public sealed class OrderEventPublisher
{
    private readonly IProducer<string, string> _producer;
    private readonly string _topic;

    public OrderEventPublisher(IProducer<string, string> producer, string topic)
    {
        _producer = producer;
        _topic = topic;
    }

    public void Publish(OrderEventKey key, string payload)
    {
        var message = new Message<string, string>
        {
            Key = key.ToString(),
            Value = payload,
            Headers = new Headers()
        };

        message.Headers.Add("tenant-id", Encoding.UTF8.GetBytes(key.TenantId));

        _producer.Produce(_topic, message);
    }
}
```

دو نکته مهم:

- اگر جایی در consumer از خود کلید برای فهمیدن تننت استفاده می‌شد، حالا باید از header یا بدنه پیام بخواند. این را قبل از استقرار بررسی کنید.
- کلید هرچه cardinality بالاتری داشته باشد، توزیع بهتری می‌دهد. `tenantId:orderId` میلیون‌ها مقدار متفاوت دارد.

**نتیجه:** lag پارتیشن‌ها یکنواخت شد و بدون هیچ پیچیدگی اضافه‌ای مشکل حل شد. اگر نیاز ترتیب شما اجازه می‌دهد، همین‌جا تمام کنید.

اما همیشه این‌قدر ساده نیست. در یک topic دیگر (تله‌متری دستگاه‌ها) ترتیب واقعاً در سطح `deviceId` لازم بود و یک دستگاه خاص حجم عجیبی داده می‌فرستاد. برای آن‌جا باید سراغ روش‌های بعدی می‌رفتیم.

## روش ۲: Key Salting ثابت (برای کلیدهای مشخص و شناخته‌شده)

ایده: برای کلیدهایی که **می‌دانیم** پرترافیک‌اند، یک پسوند به کلید اضافه می‌کنیم تا ترافیکشان بین چند پارتیشن پخش شود: `device-42#0` تا `device-42#7`.

```csharp
public interface IKeySaltingPolicy
{
    string Resolve(string key);
}

public sealed class StaticSaltingPolicy : IKeySaltingPolicy
{
    private readonly IReadOnlyDictionary<string, int> _bucketsByHotKey;

    public StaticSaltingPolicy(IReadOnlyDictionary<string, int> bucketsByHotKey)
    {
        _bucketsByHotKey = bucketsByHotKey;
    }

    public string Resolve(string key)
    {
        if (!_bucketsByHotKey.TryGetValue(key, out var buckets))
        {
            return key;
        }

        var salt = Random.Shared.Next(buckets);
        return $"{key}#{salt}";
    }
}
```

لیست کلیدهای hot از پیکربندی (مثلاً `appsettings.json` یا یک feature flag) خوانده می‌شود:

```csharp
var hotKeys = new Dictionary<string, int>
{
    ["device-42"] = 8,
    ["device-77"] = 4
};

IKeySaltingPolicy policy = new StaticSaltingPolicy(hotKeys);
```

### هزینه‌ای که باید بپذیرید

پیام‌های `device-42#3` و `device-42#5` در پارتیشن‌های مختلف‌اند، پس **ترتیب سراسری device-42 دیگر تضمین نمی‌شود**. برای جبران:

1. داخل payload یک شماره ترتیب یا نسخه (Sequence/Version) بگذارید.
2. پردازش در consumer را طوری بنویسید که جابه‌جایی ترتیب را تحمل کند، مثلاً با اعمال آخرین نسخه و نادیده‌گرفتن نسخه‌های قدیمی‌تر:

```csharp
public sealed class DeviceStateUpdater
{
    private readonly IDeviceStateStore _store;

    public DeviceStateUpdater(IDeviceStateStore store)
    {
        _store = store;
    }

    public async Task ApplyAsync(DeviceReading reading, CancellationToken cancellationToken)
    {
        var current = await _store.GetVersionAsync(reading.DeviceId, cancellationToken);

        if (reading.Sequence <= current)
        {
            return;
        }

        await _store.SaveAsync(reading, cancellationToken);
    }
}
```

در عمل این بررسی باید اتمیک باشد (مثلاً با `UPDATE ... WHERE Version < @Sequence` در SQL Server) تا دو consumer هم‌زمان همدیگر را overwrite نکنند.

### دو دام مهم

- **Topicهای Compacted:** در topic با `cleanup.policy=compact` کافکا آخرین مقدار **هر کلید** را نگه می‌دارد. با salting، به‌جای یک مقدار نهایی به ازای `device-42`، هشت مقدار نهایی جداگانه خواهید داشت. برای topic فشرده‌شده salting معمولاً غلط است.
- **نگهداری لیست:** لیست دستی کلیدهای hot کهنه می‌شود. امروز `device-42` داغ است و ماه بعد `device-91`. همین ما را به روش بعدی رساند.

## روش ۳: Adaptive Salting (کشف خودکار hot keyها)

به‌جای لیست دستی، producer خودش فرکانس کلیدها را در یک پنجره زمانی می‌شمارد و فقط کلیدهایی را که از آستانه گذشته‌اند salt می‌کند. باقی کلیدها (که معمولاً ۹۹٪ هستند) ترتیب کامل و هزینه صفر دارند.

برای شمارش از **Count-Min Sketch** استفاده می‌کنیم: حافظه ثابت، بدون allocation روی مسیر پیام، و فقط ممکن است شمارش را کمی بیشتر از واقعیت تخمین بزند، که برای تشخیص hot key اشکالی ندارد.

```csharp
public interface IHotKeyDetector
{
    bool RecordAndCheck(string key);
}

public sealed class CountMinSketchHotKeyDetector : IHotKeyDetector
{
    private const int Depth = 4;

    private readonly int[][] _rows;
    private readonly int _mask;
    private readonly int _threshold;
    private readonly long _windowMilliseconds;
    private long _windowStart;

    public CountMinSketchHotKeyDetector(int widthPowerOfTwo, int threshold, TimeSpan window)
    {
        var width = 1 << widthPowerOfTwo;
        _mask = width - 1;
        _threshold = threshold;
        _windowMilliseconds = (long)window.TotalMilliseconds;
        _windowStart = Environment.TickCount64;
        _rows = new int[Depth][];

        for (var i = 0; i < Depth; i++)
        {
            _rows[i] = new int[width];
        }
    }

    public bool RecordAndCheck(string key)
    {
        ResetWindowIfExpired();

        var h1 = key.GetHashCode();
        var h2 = HashCode.Combine(key, 17) | 1;
        var minCount = int.MaxValue;

        for (var i = 0; i < Depth; i++)
        {
            var index = (h1 + i * h2) & _mask;
            var count = Interlocked.Increment(ref _rows[i][index]);
            minCount = Math.Min(minCount, count);
        }

        return minCount > _threshold;
    }

    private void ResetWindowIfExpired()
    {
        var start = Volatile.Read(ref _windowStart);
        var now = Environment.TickCount64;

        if (now - start < _windowMilliseconds)
        {
            return;
        }

        if (Interlocked.CompareExchange(ref _windowStart, now, start) != start)
        {
            return;
        }

        foreach (var row in _rows)
        {
            Array.Clear(row);
        }
    }
}
```

یک مشکل عملی که دیدیم: کلیدی که دور آستانه نوسان می‌کند، مدام بین حالت salted و unsalted می‌پرد و پیام‌هایش پخش و پراکنده می‌شود. راهش یک «دوره خنک‌شدن» است: کلید وقتی hot شد، تا مدتی hot می‌ماند.

```csharp
public sealed class AdaptiveSaltingPolicy : IKeySaltingPolicy
{
    private readonly IHotKeyDetector _detector;
    private readonly int _saltBuckets;
    private readonly long _coolDownMilliseconds;
    private readonly ConcurrentDictionary<string, long> _hotUntil = new();

    public AdaptiveSaltingPolicy(IHotKeyDetector detector, int saltBuckets, TimeSpan coolDown)
    {
        _detector = detector;
        _saltBuckets = saltBuckets;
        _coolDownMilliseconds = (long)coolDown.TotalMilliseconds;
    }

    public string Resolve(string key)
    {
        var now = Environment.TickCount64;

        if (_detector.RecordAndCheck(key))
        {
            _hotUntil[key] = now + _coolDownMilliseconds;
        }

        if (!_hotUntil.TryGetValue(key, out var until) || until < now)
        {
            return key;
        }

        var salt = Random.Shared.Next(_saltBuckets);
        return $"{key}#{salt}";
    }
}
```

استفاده:

```csharp
var detector = new CountMinSketchHotKeyDetector(
    widthPowerOfTwo: 14, threshold: 5_000, window: TimeSpan.FromSeconds(60));

IKeySaltingPolicy policy = new AdaptiveSaltingPolicy(
    detector, saltBuckets: 8, coolDown: TimeSpan.FromMinutes(5));
```

### نکات عملیاتی

- **هر instance مستقل تشخیص می‌دهد.** اگر چند نمونه از producer دارید، آستانه را بر اساس نرخ هر instance تنظیم کنید.
- **در دوره گذار هر دو قالب کلید** (`key` و `key#n`) ممکن است هم‌زمان در topic باشند. consumer باید هر دو را بپذیرد.
- **این کد را benchmark کنید.** قبل از production با BenchmarkDotNet و داده واقعی خودتان آزمایش کنید و `threshold` و `widthPowerOfTwo` را تنظیم کنید.

## روش ۴: Custom Partitioner (پارتیشن اختصاصی برای کلیدهای داغ)

اگر بخواهید کنترل کامل روی مسیریابی داشته باشید، کلاینت Confluent برای .NET اجازه می‌دهد برای هر topic یک partitioner سفارشی بدهید. با `ProducerBuilder.SetPartitioner(topic, partitioner)` و delegate با این امضا:

```csharp
public delegate Partition PartitionerDelegate(
    string topic, int partitionCount, ReadOnlySpan<byte> keyData, bool keyIsNull);
```

طبق مستندات، یک partitioner ممکن است در هر thread و هر زمان صدا زده شود و حتی برای یک پیام چندبار فراخوانی شود. پس باید thread-safe و سبک باشد و **نباید** هیچ متدی از خود producer را صدا بزند.

طرح ما: چند پارتیشن اول را برای کلیدهای hot کنار می‌گذاریم و ترافیک آن‌ها را بینشان round-robin می‌کنیم؛ باقی کلیدها روی پارتیشن‌های باقی‌مانده هش می‌شوند. برای اینکه روی هر پیام string نسازیم (allocation)، هش 64 بیتی کلیدهای hot را از قبل محاسبه می‌کنیم و با هش `ReadOnlySpan<byte>` مقایسه می‌کنیم. پکیج `System.IO.Hashing` برای `XxHash64` لازم است.

```csharp
using System.IO.Hashing;
using Confluent.Kafka;

public sealed class HotKeyAwarePartitioner
{
    private readonly IReadOnlyDictionary<ulong, PartitionRange> _hotRanges;
    private readonly int _reservedPartitions;
    private long _roundRobin;

    public HotKeyAwarePartitioner(
        IEnumerable<string> hotKeys,
        IReadOnlyList<PartitionRange> ranges)
    {
        var map = new Dictionary<ulong, PartitionRange>();
        var index = 0;

        foreach (var hotKey in hotKeys)
        {
            var hash = XxHash64.HashToUInt64(Encoding.UTF8.GetBytes(hotKey));
            map[hash] = ranges[index++];
        }

        _hotRanges = map;
        _reservedPartitions = ranges.Max(r => r.Start + r.Length);
    }

    public Partition Partition(string topic, int partitionCount, ReadOnlySpan<byte> keyData, bool keyIsNull)
    {
        if (keyIsNull)
        {
            return Confluent.Kafka.Partition.Any;
        }

        var hash = XxHash64.HashToUInt64(keyData);

        if (_hotRanges.TryGetValue(hash, out var range))
        {
            var step = (int)(Interlocked.Increment(ref _roundRobin) % range.Length);
            return new Partition(range.Start + step);
        }

        var shared = partitionCount - _reservedPartitions;
        return new Partition(_reservedPartitions + (int)(hash % (ulong)shared));
    }
}

public readonly record struct PartitionRange(int Start, int Length);
```

ثبت در producer:

```csharp
var partitioner = new HotKeyAwarePartitioner(
    hotKeys: new[] { "tenant-yalda-store" },
    ranges: new[] { new PartitionRange(Start: 0, Length: 4) });

var producer = new ProducerBuilder<string, string>(config)
    .SetPartitioner("order-events", partitioner.Partition)
    .Build();
```

### چرا این روش را آخر انتخاب می‌کنم؟

- **نگاشت کلید به پارتیشن عوض می‌شود.** با partitioner پیش‌فرض، کلید X در پارتیشن مثلاً ۵ بود؛ حالا جای دیگری می‌رود. در لحظه استقرار، پیام‌های قدیمی و جدید یک کلید در دو پارتیشن‌اند و ترتیب لحظه‌ای به‌هم می‌ریزد. این استقرار باید با برنامه (مثلاً بعد از تخلیه lag) انجام شود.
- **همه producerها باید همان partitioner را داشته باشند.** اگر یک سرویس دیگر با partitioner پیش‌فرض در همین topic بنویسد، کلیدهای یکسان به پارتیشن‌های متفاوت می‌روند.
- **اگر تعداد پارتیشن عوض شود** منطق شما هم باید به‌روز شود.
- ترتیب برای کلیدهای hot از بین می‌رود (چون پخش می‌شوند).

## روش ۵: Topic جدا برای مستأجران بزرگ

گاهی بهترین راه حل معماری است. تننت‌های بزرگ را به یک topic اختصاصی می‌بریم که تعداد پارتیشن، retention و تعداد consumerهایش را مستقل تنظیم کنیم. این‌طور یک مشتری پرترافیک روی SLA بقیه اثر نمی‌گذارد.

```csharp
public interface ITopicResolver
{
    string Resolve(string tenantId);
}

public sealed class TierTopicResolver : ITopicResolver
{
    private readonly ISet<string> _largeTenants;
    private readonly string _defaultTopic;
    private readonly string _largeTenantsTopic;

    public TierTopicResolver(ISet<string> largeTenants, string defaultTopic, string largeTenantsTopic)
    {
        _largeTenants = largeTenants;
        _defaultTopic = defaultTopic;
        _largeTenantsTopic = largeTenantsTopic;
    }

    public string Resolve(string tenantId)
    {
        return _largeTenants.Contains(tenantId) ? _largeTenantsTopic : _defaultTopic;
    }
}
```

ایجاد topic اختصاصی با تعداد پارتیشن بیشتر:

```bash
kafka-topics.sh --bootstrap-server broker:9092 --create \
  --topic order-events-large-tenants --partitions 48 --replication-factor 3
```

در این حالت می‌توان **همزمان** روش ۱ را هم اعمال کرد (کلید `tenantId:orderId`) تا داخل topic اختصاصی هم توزیع خوب باشد.

هزینه: مدیریت دو topic، مسیریابی در producer، و دو deployment برای consumer. وقتی لیست تننت‌های بزرگ کوچک و پایدار است، ارزشش را دارد.

## روش ۶: اگر هیچ‌کدام ممکن نبود، سمت consumer را موازی کنید

گاهی نه می‌توانید کلید را عوض کنید و نه ترتیب را رها کنید. در این حالت می‌توانید داخل یک consumer، پیام‌های یک پارتیشن را بر اساس کلید موازی پردازش کنید (ترتیب per-key حفظ می‌شود، ترتیب بین کلیدها نه). جزئیات این الگو در مقاله «خواندن سریع در زمان lag» آمده است.

## کدام روش را کی انتخاب کنیم؟

| وضعیت | راه‌حل پیشنهادی |
|---|---|
| ترتیب در سطح کلید فعلی لازم نیست | اصلاح کلید (روش ۱) |
| چند کلید مشخص و ثابت داغ‌اند | Static Salting (روش ۲) یا topic جدا (روش ۵) |
| مجموعه کلیدهای داغ در طول زمان عوض می‌شود | Adaptive Salting (روش ۳) |
| نیاز به کنترل دقیق مسیریابی | Custom Partitioner (روش ۴) |
| ترتیب per-key الزامی است و کلید قابل‌تغییر نیست | پردازش موازی مبتنی بر کلید در consumer (روش ۶) |
| Topic فشرده‌شده (compacted) | Salting نکنید |

## چک‌لیست قبل از استقرار

1. lag به تفکیک پارتیشن و نرخ ورودی هر پارتیشن را مانیتور می‌کنید؟
2. نیاز ترتیب را در سطح دقیق‌اش تعریف کرده‌اید؟
3. consumerها با قالب جدید کلید (`key#n` یا `tenant:order`) کار می‌کنند؟
4. تغییر را در دوره‌ای انجام می‌دهید که lag نزدیک صفر است؟
5. اگر topic compacted است، اثر salting را بررسی کرده‌اید؟
6. تغییر را روی یک topic آزمایشی با داده نمونه واقعی تست کرده‌اید؟

## جمع‌بندی

آنچه ما یاد گرفتیم:

- Hot partition تقریباً همیشه مشکل **کلید** است، نه مشکل تعداد consumer یا پارتیشن.
- ساده‌ترین و ارزان‌ترین راه، اصلاح کلید با توجه به نیاز واقعی ترتیب است.
- Salting و partitioner سفارشی ترتیب را قربانی توزیع بار می‌کنند و باید با طراحی consumer (Idempotency و Sequence) جبران شوند.
- بدون اندازه‌گیری، هر تصمیمی حدسی است.
