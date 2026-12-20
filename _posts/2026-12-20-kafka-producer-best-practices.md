---
title: "پیام گم شد، تکراری آمد، ترتیب به‌هم خورد بهترین روش‌های Producer در کافکا با .NET"
description: "راهنمای عملی نوشتن Producer قابل‌اعتماد و سریع در کافکا با .NET انتخاب Produce یا ProduceAsync، batching و compression، idempotence و acks، مدیریت خطا و Queue Full، الگوی Outbox با SQL Server، serialization بهینه و خاموش‌شدن امن."
categories: [kafka]
tags: [kafka, producer, outbox-pattern, idempotence, batching, compression, dotnet, csharp, confluent-kafka, sql-server]
---

## چهار باگ، یک producer

وقتی سیستم سفارش‌مان را به کافکا وصل کردیم، producer را در یک ساعت نوشتیم: یک `ProduceAsync` داخل کنترلر و تمام. چند هفته بعد، در فاصله‌ای کوتاه با این چهار مشکل روبه‌رو شدیم:

1. **کندی API.** هر درخواست منتظر تأیید کافکا می‌ماند و در اوج ترافیک زمان پاسخ بالا می‌رفت.
2. **پیام گم‌شده.** سفارش در DB ثبت شده بود ولی رویدادش هیچ‌وقت به کافکا نرسیده بود (broker لحظه‌ای در دسترس نبود).
3. **پیام تکراری و جابه‌جاشده.** بعد از یک قطعی شبکه، بعضی رویدادها دوبار آمدند و یک‌جا ترتیب دو رویداد یک سفارش عوض شد.
4. **از دست رفتن پیام هنگام deploy.** با هر استقرار، چند پیام آخر در حافظه producer مانده بود و پروسه بسته می‌شد.

هر کدام از این‌ها یک قاعده طراحی را به ما یاد داد. این مقاله مجموعه همان قاعده‌هاست.

> **نکته برای انتشار:** سناریو بالا برای روایت است. اگر بخشی با تجربه واقعی پروژه‌تان فرق دارد، قبل از انتشار آن را اصلاح کنید.

## قاعده ۱: یک Producer برای کل برنامه

`IProducer` ساخت سنگینی دارد (اتصال به brokerها، thread پس‌زمینه، صف داخلی) و **thread-safe** است. قاعده: یک instance در کل عمر برنامه، نه یکی برای هر درخواست.

```csharp
public sealed class EventJsonContextRegistration
{
    public static IServiceCollection AddKafkaProducer(IServiceCollection services, ProducerConfig config)
    {
        services.AddSingleton<IProducer<string, byte[]>>(_ =>
            new ProducerBuilder<string, byte[]>(config)
                .SetErrorHandler(KafkaErrorLogger.Handle)
                .Build());

        services.AddHostedService<KafkaProducerLifetime>();

        return services;
    }
}
```

ساخت producer به‌ازای هر پیام یا هر درخواست HTTP، هم کند است و هم باعث می‌شود batching عملاً کار نکند، چون batching درون یک producer انجام می‌شود.

## قاعده ۲: `Produce` یا `ProduceAsync`؟

مستندات رسمی کلاینت Confluent صریح است: `await` کردن `ProduceAsync` برای هر پیام، جز در برنامه‌های بسیار هم‌زمان (مثل handlerهای ASP.NET)، throughput بسیار پایینی دارد، چون هر فراخوانی تا مشخص‌شدن نتیجه منتظر می‌ماند. متد `Produce` ارتباط مستقیم‌تری با API زیرین librdkafka دارد و سربار کمتری دارد، اگرچه `ProduceAsync` هم همچنان سریع است.

| روش | کجا مناسب است |
|---|---|
| `Produce` + delivery handler | حجم بالا، نیاز به throughput، fire-and-track |
| `ProduceAsync` + `Task.WhenAll` روی یک دسته | وقتی باید بدانید کل دسته تحویل شد (مثل Outbox) |
| `await ProduceAsync` تکی | کم‌حجم، یا وقتی تأیید لحظه‌ای لازم است |

### Produce با کنترل صف پر

صف داخلی producer محدود است. وقتی از ظرفیتش بیشتر تولید کنید، `Produce` استثنای `ProduceException` با کد `Local_QueueFull` می‌دهد. نباید آن را فرو بدهید یا بی‌نهایت retry کنید؛ باید **فشار برگشتی (backpressure)** اعمال کنید:

```csharp
public interface IEventProducer
{
    ValueTask PublishAsync(string topic, string key, byte[] payload, Headers? headers, CancellationToken cancellationToken);
}

public sealed class KafkaEventProducer : IEventProducer
{
    private static readonly TimeSpan QueueFullTimeout = TimeSpan.FromSeconds(5);

    private readonly IProducer<string, byte[]> _producer;
    private readonly ILogger<KafkaEventProducer> _logger;

    public KafkaEventProducer(IProducer<string, byte[]> producer, ILogger<KafkaEventProducer> logger)
    {
        _producer = producer;
        _logger = logger;
    }

    public async ValueTask PublishAsync(
        string topic, string key, byte[] payload, Headers? headers, CancellationToken cancellationToken)
    {
        var message = new Message<string, byte[]> { Key = key, Value = payload, Headers = headers };
        var deadline = DateTime.UtcNow + QueueFullTimeout;

        while (true)
        {
            try
            {
                _producer.Produce(topic, message, OnDelivered);
                return;
            }
            catch (ProduceException<string, byte[]> exception)
                when (exception.Error.Code == ErrorCode.Local_QueueFull && DateTime.UtcNow < deadline)
            {
                await Task.Delay(TimeSpan.FromMilliseconds(20), cancellationToken);
            }
        }
    }

    private void OnDelivered(DeliveryReport<string, byte[]> report)
    {
        if (report.Error.IsError)
        {
            _logger.LogError("Delivery failed for {Topic}/{Key}: {Reason}",
                report.Topic, report.Key, report.Error.Reason);
        }
    }
}
```

نکات این کد:

- delivery handler روی thread پس‌زمینه producer اجرا می‌شود. باید **سریع** باشد و نباید روی آن کار سنگین یا blocking انجام دهید.
- وقتی `Local_QueueFull` تا پایان مهلت ادامه پیدا کند، استثنا به بالا می‌رسد و صاحب فراخوانی تصمیم می‌گیرد (ردکردن درخواست، نوشتن در Outbox و ...).
- اگر فقط لاگ می‌کنید ولی منطق جبرانی ندارید، تحویل ناموفق عملاً «گم‌شدن بی‌صدا» است. برای رویدادهای مهم در قاعده ۶ (Outbox) راه حل را می‌بینید.

## قاعده ۳: Batching و Compression

throughput در کافکا از **دسته‌ای فرستادن** می‌آید، نه از فرستادن سریع تک‌پیام‌ها. مستندات librdkafka می‌گوید مهم‌ترین تنظیم برای تنظیم کارایی `linger.ms` است: مدت زمانی که producer منتظر می‌ماند تا یک batch پر شود. نکات مهم همان مستندات:

- مقدار پیش‌فرض `linger.ms=5` برای throughput بالا مناسب نیست؛ توصیه شده برای حجم بالا بیشتر از ۵۰ میلی‌ثانیه تنظیم شود و بهبود throughput معمولاً بین ۱۰۰ تا ۱۰۰۰ میلی‌ثانیه (بسته به الگوی ارسال و اندازه پیام) به سقف می‌رسد.
- مقدار پایین‌تر یعنی batch کوچک‌تر و هزینه بیشتر به ازای هر پیام در شبکه، CPU و حافظه.
- فشرده‌سازی روی کل batch انجام می‌شود، پس batch بزرگ‌تر معمولاً نسبت فشرده‌سازی بهتری می‌دهد.

دو پروفایل پیشنهادی (نقطه شروع، نه عدد نهایی):

```csharp
public static class ProducerProfiles
{
    public static ProducerConfig Throughput(string bootstrapServers) => new()
    {
        BootstrapServers = bootstrapServers,
        Acks = Acks.All,
        EnableIdempotence = true,
        LingerMs = 100,
        BatchNumMessages = 10_000,
        CompressionType = CompressionType.Zstd,
        MessageTimeoutMs = 120_000
    };

    public static ProducerConfig LowLatency(string bootstrapServers) => new()
    {
        BootstrapServers = bootstrapServers,
        Acks = Acks.All,
        EnableIdempotence = true,
        LingerMs = 1,
        CompressionType = CompressionType.Lz4,
        MessageTimeoutMs = 30_000
    };
}
```

نکات انتخاب:

- **Compression:** `zstd` معمولاً نسبت فشرده‌سازی بهتر و `lz4` CPU کمتر می‌گیرد. برای JSON و متن، فشرده‌سازی تقریباً همیشه ارزش دارد؛ برای payloadهای از قبل فشرده (تصویر، zip) فایده‌ای ندارد. روی داده واقعی خودتان آزمایش کنید.
- **اندازه پیام:** سقف پیش‌فرض اندازه پیام در librdkafka حدود یک مگابایت است و broker هم سقف خودش را دارد (`message.max.bytes` روی broker و `max.message.bytes` روی topic). payload بزرگ را در object storage بگذارید و فقط **ارجاع** آن را بفرستید (الگوی Claim Check).
- `linger.ms` بالا یعنی هر پیام تا آن مقدار تأخیر دارد. این برای سیستم‌های real-time ممکن است غیرقابل‌قبول باشد، پس بر اساس **حداکثر تأخیر مجاز تولید**، نه سلیقه، تنظیمش کنید.

## قاعده ۴: قابلیت اطمینان: `acks`، idempotence و timeout

### Acks.All

با `Acks.All`، leader پس از دریافت تأیید از replicaهای in-sync جواب می‌دهد. به‌تنهایی کافی نیست؛ باید سمت topic هم تنظیم شود:

```bash
kafka-topics.sh --bootstrap-server broker:9092 --create \
  --topic order-events --partitions 12 --replication-factor 3 \
  --config min.insync.replicas=2
```

با `replication-factor=3` و `min.insync.replicas=2`، اگر یک broker بیفتد نوشتن ادامه می‌یابد و داده در حداقل دو کپی است. اگر `min.insync.replicas` را روی ۱ بگذارید، `Acks.All` عملاً حفاظت کمتری می‌دهد.

### EnableIdempotence

مستندات Confluent می‌گوید با `EnableIdempotence = true` تحویل «دقیقاً یک بار و به ترتیب» (در محدوده یک نمونه producer) تضمین می‌شود. در مشکل ۳ ما، retryهای producer بعد از قطعی شبکه باعث تکرار و جابه‌جایی شده بودند. idempotence دقیقاً همین را حل می‌کند: broker پیام‌های تکراری ناشی از retry را تشخیص می‌دهد و ترتیب هر پارتیشن را حفظ می‌کند.

چند نکته مهم:

- در librdkafka این گزینه به‌صورت پیش‌فرض فعال نیست (در Java client جدید فعال است)؛ **صریحاً روشنش کنید**. پیش‌فرض نسخه‌تان را در `CONFIGURATION.md` بررسی کنید.
- idempotence جلوی تکرار ناشی از **retry داخلی producer** را می‌گیرد، نه تکرار ناشی از منطق برنامه. اگر برنامه پیام را دوباره بفرستد (مثلاً بعد از restart، چون نمی‌دانست دفعه قبل تحویل شد یا نه)، broker نمی‌تواند تشخیص دهد. پس **consumer باید idempotent باشد**.
- با idempotence، تنظیم‌های retry و timeout به‌شکل ایمن‌تری کار می‌کنند. به‌جای حلقه retry دستی روی `Produce`، از `MessageTimeoutMs` (سقف زمانی تحویل) و retry داخلی librdkafka استفاده کنید. مستندات librdkafka هم توصیه می‌کند برنامه معمولاً خودش پیام را retry نکند و این کار را به کتابخانه بسپارد.

### خطاهای مرگبار (Fatal)

اگر خطا `IsFatal` باشد (مثلاً idempotence دیگر قابل حفظ نیست)، producer دیگر قابل‌اعتماد نیست و باید ساخته و جایگزین شود. چنین خطایی را حداقل با سطح Critical لاگ کنید و به health check بدهید:

```csharp
public static class KafkaErrorLogger
{
    public static void Handle(IProducer<string, byte[]> producer, Error error)
    {
        if (error.IsFatal)
        {
            Console.Error.WriteLine($"FATAL Kafka error: {error.Code} - {error.Reason}");
            return;
        }

        Console.Error.WriteLine($"Kafka warning: {error.Code} - {error.Reason}");
    }
}
```

(در پروژه واقعی به‌جای `Console` از `ILogger` استفاده کنید.)

## قاعده ۵: کلید و ساختار پیام

- **کلید** تعیین‌کننده پارتیشن و ترتیب است. کلید را بر اساس سطح ترتیب مورد نیاز انتخاب کنید و مراقب Hot Key باشید (مقاله «مقابله با Hot Key» همین مجموعه).
- **Envelope ثابت** بسازید و متادیتا را در **header** بگذارید، نه داخل payload:

```csharp
public static class EventHeaders
{
    public static Headers Create(string eventType, int schemaVersion, string correlationId)
    {
        var headers = new Headers();
        headers.Add("event-type", Encoding.UTF8.GetBytes(eventType));
        headers.Add("schema-version", Encoding.UTF8.GetBytes(schemaVersion.ToString()));
        headers.Add("correlation-id", Encoding.UTF8.GetBytes(correlationId));
        return headers;
    }
}
```

`correlation-id` در عیب‌یابی بین سرویس‌ها نجات‌دهنده است و `schema-version` به consumerها اجازه می‌دهد تغییر قالب را مرحله‌ای مدیریت کنند.

- **Schema را قرارداد کنید.** JSON ساده شروع خوبی است، اما برای تیم‌های متعدد، Avro یا Protobuf با Schema Registry جلوی شکستن ناخواسته قرارداد را می‌گیرد. Confluent برای .NET پکیج‌های `Confluent.SchemaRegistry.Serdes.*` را ارائه می‌دهد.

### Serializer بهینه (JSON با Source Generator)

serialization روی مسیر داغ است. استفاده از source generator سیستم `System.Text.Json`، reflection را حذف و allocation را کم می‌کند:

```csharp
[JsonSerializable(typeof(OrderCreated))]
[JsonSerializable(typeof(OrderStatusChanged))]
internal partial class EventJsonContext : JsonSerializerContext;

public sealed class JsonEventSerializer<T> : ISerializer<T>
{
    private readonly JsonTypeInfo<T> _typeInfo;

    public JsonEventSerializer(JsonTypeInfo<T> typeInfo)
    {
        _typeInfo = typeInfo;
    }

    public byte[] Serialize(T data, SerializationContext context)
    {
        return JsonSerializer.SerializeToUtf8Bytes(data, _typeInfo);
    }
}
```

و ثبت آن روی producer:

```csharp
var producer = new ProducerBuilder<string, OrderCreated>(config)
    .SetValueSerializer(new JsonEventSerializer<OrderCreated>(EventJsonContext.Default.OrderCreated))
    .Build();
```

## قاعده ۶: مشکل «نوشتن دوگانه» و الگوی Outbox

مشکل ۲ ما کلاسیک بود. کد اولیه این بود:

```csharp
await _orders.SaveAsync(order, cancellationToken);
await _producer.ProduceAsync("order-events", message, cancellationToken);
```

دو سیستم مستقل، بدون تراکنش مشترک. اگر پروسه بین دو خط بمیرد یا کافکا در دسترس نباشد، سفارش ثبت شده ولی رویدادش هرگز منتشر نمی‌شود. برعکسش (اول Kafka بعد DB) هم رویداد «فانتوم» می‌سازد.

راه‌حل استاندارد، **Transactional Outbox** است: رویداد را **در همان تراکنش DB** در یک جدول `Outbox` می‌نویسیم و یک پروسه جدا آن‌ها را به کافکا می‌فرستد.

```
 تراکنش DB:  UPDATE Orders  +  INSERT Outbox   (اتمیک)
                                  │
                         OutboxRelay (BackgroundService)
                                  │  می‌خواند، به Kafka می‌فرستد، علامت می‌زند
                                  ▼
                                Kafka
```

### جدول

```sql
CREATE TABLE dbo.Outbox
(
    Id         BIGINT IDENTITY(1,1) NOT NULL PRIMARY KEY,
    Topic      NVARCHAR(200)  NOT NULL,
    MessageKey NVARCHAR(200)  NOT NULL,
    Payload    VARBINARY(MAX) NOT NULL,
    CreatedAt  DATETIME2(3)   NOT NULL DEFAULT SYSUTCDATETIME(),
    SentAt     DATETIME2(3)   NULL
);

CREATE INDEX IX_Outbox_Pending ON dbo.Outbox (Id) WHERE SentAt IS NULL;
```

### نوشتن در همان تراکنش

```csharp
public sealed class OrderService
{
    private readonly string _connectionString;

    public OrderService(string connectionString)
    {
        _connectionString = connectionString;
    }

    public async Task ConfirmAsync(long orderId, byte[] eventPayload, CancellationToken cancellationToken)
    {
        await using var connection = new SqlConnection(_connectionString);
        await connection.OpenAsync(cancellationToken);
        await using var transaction = (SqlTransaction)await connection.BeginTransactionAsync(cancellationToken);

        await using (var update = new SqlCommand(
            "UPDATE dbo.Orders SET Status = 2 WHERE OrderId = @OrderId", connection, transaction))
        {
            update.Parameters.AddWithValue("@OrderId", orderId);
            await update.ExecuteNonQueryAsync(cancellationToken);
        }

        await using (var insert = new SqlCommand(
            "INSERT INTO dbo.Outbox (Topic, MessageKey, Payload) VALUES (@Topic, @Key, @Payload)",
            connection, transaction))
        {
            insert.Parameters.AddWithValue("@Topic", "order-events");
            insert.Parameters.AddWithValue("@Key", orderId.ToString());
            insert.Parameters.AddWithValue("@Payload", eventPayload);
            await insert.ExecuteNonQueryAsync(cancellationToken);
        }

        await transaction.CommitAsync(cancellationToken);
    }
}
```

### Relay

```csharp
public sealed record OutboxRow(long Id, string Topic, string Key, byte[] Payload);

public interface IOutboxStore
{
    Task<IReadOnlyList<OutboxRow>> FetchPendingAsync(int batchSize, CancellationToken cancellationToken);
    Task MarkSentAsync(IReadOnlyCollection<long> ids, CancellationToken cancellationToken);
}

public sealed class OutboxRelay : BackgroundService
{
    private const int BatchSize = 500;

    private readonly IOutboxStore _store;
    private readonly IProducer<string, byte[]> _producer;

    public OutboxRelay(IOutboxStore store, IProducer<string, byte[]> producer)
    {
        _store = store;
        _producer = producer;
    }

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            var rows = await _store.FetchPendingAsync(BatchSize, stoppingToken);

            if (rows.Count == 0)
            {
                await Task.Delay(TimeSpan.FromMilliseconds(200), stoppingToken);
                continue;
            }

            var deliveries = rows
                .Select(row => _producer.ProduceAsync(
                    row.Topic,
                    new Message<string, byte[]> { Key = row.Key, Value = row.Payload },
                    stoppingToken))
                .ToArray();

            await Task.WhenAll(deliveries);
            await _store.MarkSentAsync(rows.Select(row => row.Id).ToList(), stoppingToken);
        }
    }
}
```

دسته‌ای از `ProduceAsync` را هم‌زمان شروع می‌کنیم و با `Task.WhenAll` منتظر می‌مانیم؛ این همان الگویی است که مستندات Confluent برای throughput بالا توصیه می‌کند و با batching داخلی producer هم‌خوان است.

پیاده‌سازی `FetchPendingAsync` یک `SELECT TOP (@batchSize) ... WHERE SentAt IS NULL ORDER BY Id` است و `MarkSentAsync` یک `UPDATE` به شکل زیر:

```sql
UPDATE dbo.Outbox
SET SentAt = SYSUTCDATETIME()
WHERE Id IN (SELECT CAST(value AS BIGINT) FROM STRING_SPLIT(@Ids, ','));
```

### آنچه باید درباره Outbox بدانید

- **تحویل at-least-once است.** اگر relay بعد از ارسال و قبل از `MarkSent` بمیرد، همان ردیف‌ها دوباره فرستاده می‌شوند. این تکرار از سطح producer نیست، پس idempotence کافکا جلویش را نمی‌گیرد؛ **consumer باید idempotent باشد** (مثلاً با شناسه یکتای رویداد یا نسخه).
- **ترتیب سخت‌گیرانه:** مقدار identity ممکن است با تراکنش‌های هم‌زمان خارج از ترتیب commit شود. اگر ترتیب per-key خیلی حیاتی است، relay را تک‌instance اجرا کنید و/یا ترتیب را با version داخل رویداد در consumer کنترل کنید. اجرای چند relay هم‌زمان بدون هماهنگی ترتیب را می‌شکند.
- **پاکسازی:** ردیف‌های `SentAt` قدیمی را با یک job دوره‌ای حذف یا آرشیو کنید تا جدول بزرگ نشود.
- **جایگزین:** ابزارهایی مثل CDC (Debezium) می‌توانند تغییرات جدول Outbox را مستقیم از لاگ دیتابیس بخوانند. این کار relay دستی را حذف می‌کند ولی زیرساخت بیشتری می‌خواهد.

## قاعده ۷: خاموش‌شدن امن (Flush)

مشکل ۴: پیام‌ها در صف داخلی producer منتظر batch بودند و برنامه قبل از ارسال بسته شد. مستندات Confluent و NuGet هر دو تأکید می‌کنند قبل از بستن، `Flush` صدا بزنید:

```csharp
public sealed class KafkaProducerLifetime : IHostedService
{
    private readonly IProducer<string, byte[]> _producer;
    private readonly ILogger<KafkaProducerLifetime> _logger;

    public KafkaProducerLifetime(IProducer<string, byte[]> producer, ILogger<KafkaProducerLifetime> logger)
    {
        _producer = producer;
        _logger = logger;
    }

    public Task StartAsync(CancellationToken cancellationToken) => Task.CompletedTask;

    public Task StopAsync(CancellationToken cancellationToken)
    {
        var remaining = _producer.Flush(TimeSpan.FromSeconds(10));

        if (remaining > 0)
        {
            _logger.LogWarning("{Count} Kafka messages were not delivered before shutdown", remaining);
        }

        return Task.CompletedTask;
    }
}
```

دو نکته:

- در Kubernetes، مقدار `terminationGracePeriodSeconds` باید بزرگ‌تر از زمان flush باشد، وگرنه پروسه قبل از اتمام flush کشته می‌شود.
- `HostOptions.ShutdownTimeout` در .NET را هم متناسب تنظیم کنید.

## قاعده ۸: مانیتورینگ

بدون مانیتورینگ producer، مشکل را مشتری‌ها به شما می‌گویند. حداقل‌ها:

- نرخ و تعداد **خطای تحویل** (delivery report با `Error.IsError`)
- **تأخیر تحویل** (زمان بین `Produce` و delivery report)
- **طول صف داخلی** و تعداد دفعات `Local_QueueFull`
- **اندازه batch** و نسبت فشرده‌سازی (از آمار librdkafka با `StatisticsIntervalMs`)
- اندازه جدول **Outbox** و سن قدیمی‌ترین ردیف ارسال‌نشده (این عدد مستقیماً «چقدر عقبیم» را می‌گوید)

## وقتی «دقیقاً یک بار» (Transactions) لازم است

idempotence برای تولید ایمن به یک topic کافی است. اگر الگوی شما «بخوان از topic A، پردازش کن، بنویس در topic B و offset را اتمیک commit کن» است، کافکا **transactional producer** دارد. کلاینت .NET این API را دارد و نمونه `ExactlyOnce` در مخزن Confluent مثال کامل آن است. هزینه‌اش پیچیدگی و کاهش throughput است، پس فقط برای این الگوی مشخص استفاده کنید و برای بقیه از idempotence + consumer idempotent بهره ببرید.

## چک‌لیست قبل از Production

1. یک producer singleton، با `Flush` هنگام خاموش‌شدن؟
2. `Acks.All` + `EnableIdempotence = true` + `min.insync.replicas` مناسب روی topic؟
3. `linger.ms`، compression و اندازه batch بر اساس تأخیر مجاز و داده واقعی تنظیم و benchmark شده‌اند؟
4. مسیر `Local_QueueFull` و خطای تحویل مدیریت شده (نه فقط لاگ)؟
5. رویدادهای حیاتی با Outbox منتشر می‌شوند، نه نوشتن دوگانه؟
6. consumerها در برابر پیام تکراری idempotent هستند؟
7. کلید پیام با نیاز ترتیب هماهنگ است و Hot Key ندارد؟
8. serialization با source generator یا Protobuf/Avro و قرارداد schema مشخص؟
9. header‌های `event-type`، `schema-version` و `correlation-id` گذاشته می‌شوند؟
10. متریک‌های تحویل، صف و Outbox مانیتور می‌شوند؟

## جمع‌بندی

- throughput از **batching** می‌آید؛ هر پیام را جداگانه `await` نکنید.
- قابلیت اطمینان از ترکیب `Acks.All`، idempotence و تنظیم درست topic می‌آید.
- پیام‌های مهم را با **Outbox** منتشر کنید و فرض کنید تحویل **at-least-once** است؛ consumer باید idempotent باشد.
- قبل از بستن برنامه `Flush` کنید.
- هر تنظیمی که در این مقاله عدد دارد نقطه شروع است. قبل از Production با داده و زیرساخت خودتان benchmark کنید.
