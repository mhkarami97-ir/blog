---
title: "Lag به ۴۰ میلیون رسید چطور consumer کافکا را برای رسیدن به لحظه حال سریع کنیم؟"
description: "راهنمای عملی خواندن سریع از کافکا در زمان lag محاسبه زمان رسیدن، تنظیمات fetch، پردازش دسته‌ای، پردازش موازی بر اساس کلید با مدیریت درست offset، کنترل rebalance و کد C# برای هر مورد."
categories: [kafka]
tags: [kafka, consumer, consumer-lag, throughput, batching, dotnet, csharp, confluent-kafka, sql-server]
---

## یک شب بد

ساعت ۲ بامداد پیام هشدار رسید: lag گروه `order-processor` از مرز ۴۰ میلیون پیام گذشته بود. علت ساده بود. پایگاه‌داده ما حدود دو ساعت در حالت محدود کار کرده بود، consumerها دائماً timeout می‌گرفتند و پیام‌ها روی هم انباشته می‌شدند. بعد از اینکه DB سالم شد، تازه مشکل اصلی شروع شد: **چطور ۴۰ میلیون پیام عقب‌افتاده را سریع پردازش کنیم، بدون اینکه سیستم را دوباره بخوابانیم؟**

این مقاله همان چیزی است که در آن شب و روزهای بعدش یاد گرفتیم، به ترتیبی که در عمل به کارمان آمد.

> **نکته برای انتشار:** اعداد این مقاله (۴۰ میلیون، ۱۸ هزار پیام بر ثانیه و ...) برای روایت سناریو هستند. قبل از انتشار آن‌ها را با اعداد واقعی پروژه‌تان جایگزین کنید.

## قدم اول: محاسبه، نه حدس

قبل از تغییر هر تنظیمی، بدانید چقدر طول می‌کشد:

```
زمان رسیدن = Lag / (نرخ مصرف − نرخ تولید)
```

سناریوی ما:

| مورد | مقدار |
|---|---|
| Lag کل | ۴۰٬۰۰۰٬۰۰۰ پیام |
| نرخ مصرف (۱۲ consumer، هرکدام ۱٬۵۰۰ پیام بر ثانیه) | ۱۸٬۰۰۰ پیام بر ثانیه |
| نرخ تولید عادی | ۸٬۰۰۰ پیام بر ثانیه |
| اختلاف (سرعت واقعی کم‌شدن lag) | ۱۰٬۰۰۰ پیام بر ثانیه |
| زمان رسیدن | حدود ۶۷ دقیقه |

این عدد دو درس مهم دارد:

1. **نرخ تولید هم در محاسبه هست.** اگر consumer شما فقط کمی از producer سریع‌تر باشد، lag تقریباً هیچ‌وقت صفر نمی‌شود.
2. اگر سرعت مصرف را ۵ برابر کنیم (۹۰ هزار)، اختلاف می‌شود ۸۲ هزار و زمان رسیدن حدود **۸ دقیقه**. بهبود کوچک در سرعت مصرف، تأثیر نمایی روی زمان رسیدن دارد.

## قدم دوم: گلوگاه کجاست؟

سرعت consumer از چهار مرحله می‌آید و باید بدانید کدام کند است:

```
Broker ──fetch──► Client buffer ──deserialize──► Handler (DB / HTTP / ...) ──► Commit
```

برای اندازه‌گیری، در کلاینت Confluent .NET آمار داخلی librdkafka را فعال کنید:

```csharp
var config = new ConsumerConfig
{
    BootstrapServers = "broker:9092",
    GroupId = "order-processor",
    StatisticsIntervalMs = 5000
};

var consumer = new ConsumerBuilder<string, string>(config)
    .SetStatisticsHandler((_, json) => Console.WriteLine(json))
    .Build();
```

و یک Stopwatch ساده دور handler بگذارید. در پروژه ما نتیجه روشن بود: **۹۰٪ زمان داخل handler بود**، یعنی به ازای هر پیام یک round-trip به SQL Server. fetch و deserialize تقریباً هیچ بودند.

قاعده کلی: اگر handler وابسته به I/O (DB، HTTP، دیسک) است، تنظیمات fetch به‌تنهایی کار زیادی نمی‌کنند؛ بیشترین سود از **دسته‌ای کردن** و **موازی‌سازی** می‌آید.

## روش ۱: Consumer بیشتر (تا سقف تعداد پارتیشن)

ساده‌ترین کار: تعداد instance را زیاد کنید. اما سقف دارد:

- در یک consumer group هر پارتیشن هم‌زمان فقط به یک consumer اختصاص می‌یابد. با ۱۲ پارتیشن، consumer سیزدهم بیکار می‌ماند.
- افزودن پارتیشن **lag فعلی** را سریع‌تر نمی‌کند. پیام‌های قدیمی در همان پارتیشن‌های قبلی‌اند.

پس این روش فقط تا وقتی مفید است که consumer شما از تعداد پارتیشن کمتر باشد. وقتی به سقف رسیدید، باید سرعت **هر consumer** را بالا ببرید.

## روش ۲: تنظیمات fetch

کلاینت Confluent بر پایه librdkafka است و این تنظیمات را به شکل زیر در `ConsumerConfig` در اختیار می‌گذارد:

| تنظیم librdkafka | خاصیت در `ConsumerConfig` | اثر |
|---|---|---|
| `fetch.min.bytes` | `FetchMinBytes` | حداقل حجمی که broker قبل از پاسخ جمع می‌کند |
| `fetch.wait.max.ms` | `FetchWaitMaxMs` | حداکثر انتظار broker برای رسیدن به `fetch.min.bytes` |
| `fetch.message.max.bytes` (هم‌معنی `max.partition.fetch.bytes`) | `MaxPartitionFetchBytes` | حداکثر حجم هر پارتیشن در یک fetch |
| `fetch.max.bytes` | `FetchMaxBytes` | حداکثر حجم کل یک fetch |
| `queued.min.messages` | `QueuedMinMessages` | حداقل پیام آماده در صف محلی هر پارتیشن (پیش‌فرض ۱۰۰٬۰۰۰) |
| `queued.max.messages.kbytes` | `QueuedMaxMessagesKbytes` | سقف حجم صف محلی |

مستندات Kafka توضیح می‌دهد که بزرگ‌کردن `fetch.min.bytes` (پیش‌فرض ۱ بایت) باعث می‌شود broker منتظر جمع‌شدن داده بیشتر بماند؛ این کار throughput را کمی بهتر می‌کند و در عوض کمی latency اضافه می‌کند. در حالت catch-up، latency مهم نیست و throughput مهم است، پس تنظیم زیر منطقی است:

```csharp
var config = new ConsumerConfig
{
    BootstrapServers = "broker:9092",
    GroupId = "order-processor",
    AutoOffsetReset = AutoOffsetReset.Earliest,
    EnableAutoCommit = false,
    FetchMinBytes = 64 * 1024,
    FetchWaitMaxMs = 100,
    MaxPartitionFetchBytes = 4 * 1024 * 1024,
    FetchMaxBytes = 50 * 1024 * 1024
};
```

نکات:

- مقادیر بالا نقطه شروع‌اند، نه عدد جادویی. با آزمایش روی محیط خودتان تنظیم کنید و پیش‌فرض‌های نسخه کلاینتتان را در `CONFIGURATION.md` librdkafka ببینید.
- `MaxPartitionFetchBytes` را بیشتر از بزرگ‌ترین پیام (batch) خود نگه دارید.
- هر چه حافظه صف محلی را بزرگ‌تر کنید، مصرف RAM به ازای هر پارتیشن بیشتر می‌شود. همین مقدار را در محاسبه ظرفیت pod حساب کنید.
- در پروژه ما این تنظیمات تأثیر کمی داشتند، چون گلوگاه DB بود. اگر handler شما سبک است (مثلاً فقط پردازش در حافظه)، اینجا اثر بیشتری می‌بینید.

## روش ۳: پردازش دسته‌ای (بزرگ‌ترین برد ما)

به‌جای اینکه برای هر پیام یک بار به DB بروید، چند صد پیام را جمع کنید و یک بار بنویسید. تفاوت معمولاً چند برابر است، چون هزینه round-trip و commit تراکنش بین پیام‌های دسته تقسیم می‌شود.

### اینترفیس‌ها

```csharp
public interface IBatchHandler<TKey, TValue>
{
    Task HandleAsync(IReadOnlyList<ConsumeResult<TKey, TValue>> batch, CancellationToken cancellationToken);
}

public sealed record BatchOptions(int MaxBatchSize, TimeSpan MaxBatchDelay, TimeSpan PollTimeout);
```

### حلقه مصرف

```csharp
public sealed class BatchConsumerLoop<TKey, TValue>
{
    private readonly IConsumer<TKey, TValue> _consumer;
    private readonly IBatchHandler<TKey, TValue> _handler;
    private readonly BatchOptions _options;
    private readonly string _topic;

    public BatchConsumerLoop(
        IConsumer<TKey, TValue> consumer,
        IBatchHandler<TKey, TValue> handler,
        BatchOptions options,
        string topic)
    {
        _consumer = consumer;
        _handler = handler;
        _options = options;
        _topic = topic;
    }

    public async Task RunAsync(CancellationToken cancellationToken)
    {
        _consumer.Subscribe(_topic);

        var batch = new List<ConsumeResult<TKey, TValue>>(_options.MaxBatchSize);
        var sinceLastFlush = Stopwatch.StartNew();

        while (!cancellationToken.IsCancellationRequested)
        {
            var result = _consumer.Consume(_options.PollTimeout);

            if (result is not null && !result.IsPartitionEOF)
            {
                batch.Add(result);
            }

            var isFull = batch.Count >= _options.MaxBatchSize;
            var isStale = batch.Count > 0 && sinceLastFlush.Elapsed >= _options.MaxBatchDelay;

            if (!isFull && !isStale)
            {
                continue;
            }

            await _handler.HandleAsync(batch, cancellationToken);
            CommitBatch(batch);

            batch.Clear();
            sinceLastFlush.Restart();
        }
    }

    private void CommitBatch(List<ConsumeResult<TKey, TValue>> batch)
    {
        var lastOffsets = new Dictionary<TopicPartition, long>();

        foreach (var item in batch)
        {
            lastOffsets[item.TopicPartition] = item.Offset.Value;
        }

        var offsets = lastOffsets
            .Select(pair => new TopicPartitionOffset(pair.Key, pair.Value + 1))
            .ToList();

        _consumer.Commit(offsets);
    }
}
```

چند تصمیم طراحی مهم:

- **`EnableAutoCommit = false`.** commit فقط بعد از موفقیت handler انجام می‌شود. با auto-commit و پردازش ناتمام، موقع crash پیام از دست می‌رود.
- **offset + 1 commit می‌شود.** offset ذخیره‌شده یعنی «پیام بعدی که باید خوانده شود».
- **سقف زمانی دسته** (`MaxBatchDelay`) لازم است تا در ترافیک کم، پیام‌ها بی‌نهایت منتظر پر شدن دسته نمانند.
- اگر handler استثنا بدهد، commit انجام نمی‌شود و دسته دوباره پردازش می‌شود. پس handler باید **idempotent** باشد (در ادامه).

### Handler برای SQL Server

به‌جای حلقه `INSERT` تکی، کل دسته را با Table-Valued Parameter یک‌جا می‌فرستیم:

```sql
CREATE TYPE dbo.OrderEventTableType AS TABLE
(
    OrderId   BIGINT       NOT NULL PRIMARY KEY,
    Status    TINYINT      NOT NULL,
    Version   BIGINT       NOT NULL,
    UpdatedAt DATETIME2(3) NOT NULL
);
GO

CREATE PROCEDURE dbo.UpsertOrders
    @Orders dbo.OrderEventTableType READONLY
AS
BEGIN
    SET NOCOUNT ON;
    SET XACT_ABORT ON;

    BEGIN TRANSACTION;

    UPDATE target
    SET target.Status = source.Status,
        target.Version = source.Version,
        target.UpdatedAt = source.UpdatedAt
    FROM dbo.Orders AS target WITH (UPDLOCK, HOLDLOCK)
    INNER JOIN @Orders AS source ON source.OrderId = target.OrderId
    WHERE target.Version < source.Version;

    INSERT INTO dbo.Orders (OrderId, Status, Version, UpdatedAt)
    SELECT source.OrderId, source.Status, source.Version, source.UpdatedAt
    FROM @Orders AS source
    WHERE NOT EXISTS (SELECT 1 FROM dbo.Orders WITH (UPDLOCK, HOLDLOCK) WHERE OrderId = source.OrderId);

    COMMIT TRANSACTION;
END
```

شرط `target.Version < source.Version` همان **idempotency** است: اگر دسته‌ای دوباره پردازش شود (بعد از crash)، نسخه‌های قدیمی‌تر یا برابر چیزی را overwrite نمی‌کنند.

```csharp
public sealed class OrderBatchHandler : IBatchHandler<string, OrderEvent>
{
    private readonly string _connectionString;

    public OrderBatchHandler(string connectionString)
    {
        _connectionString = connectionString;
    }

    public async Task HandleAsync(
        IReadOnlyList<ConsumeResult<string, OrderEvent>> batch,
        CancellationToken cancellationToken)
    {
        var latestPerOrder = batch
            .Select(item => item.Message.Value)
            .GroupBy(order => order.OrderId)
            .Select(group => group.MaxBy(order => order.Version)!)
            .ToList();

        var table = BuildTable(latestPerOrder);

        await using var connection = new SqlConnection(_connectionString);
        await connection.OpenAsync(cancellationToken);

        await using var command = connection.CreateCommand();
        command.CommandText = "dbo.UpsertOrders";
        command.CommandType = CommandType.StoredProcedure;

        var parameter = command.Parameters.AddWithValue("@Orders", table);
        parameter.SqlDbType = SqlDbType.Structured;
        parameter.TypeName = "dbo.OrderEventTableType";

        await command.ExecuteNonQueryAsync(cancellationToken);
    }

    private static DataTable BuildTable(IReadOnlyList<OrderEvent> orders)
    {
        var table = new DataTable();
        table.Columns.Add("OrderId", typeof(long));
        table.Columns.Add("Status", typeof(byte));
        table.Columns.Add("Version", typeof(long));
        table.Columns.Add("UpdatedAt", typeof(DateTime));

        foreach (var order in orders)
        {
            table.Rows.Add(order.OrderId, order.Status, order.Version, order.UpdatedAt);
        }

        return table;
    }
}
```

(پکیج: `Microsoft.Data.SqlClient`.)

**Coalescing:** خط `GroupBy ... MaxBy` فقط آخرین نسخه هر سفارش را در دسته نگه می‌دارد. در catch-up، یک سفارش ممکن است ده تغییر وضعیت پشت‌سرهم داشته باشد و فقط وضعیت نهایی مهم باشد. این کار حجم نوشتن را شدیداً کم می‌کند. **فقط وقتی** درست است که مصرف‌کننده به تک‌تک تغییرات (مثل ارسال اعلان برای هر مرحله) نیاز نداشته باشد.

### نتیجه در پروژه ما

تغییر از «یک پیام، یک round-trip» به «دسته ۵۰۰ تایی، یک round-trip» سرعت هر consumer را چند برابر کرد و گلوگاه از DB به CPU و شبکه منتقل شد.

## روش ۴: پردازش موازی داخل هر پارتیشن (بر اساس کلید)

حالا فرض کنید ۱۲ پارتیشن و ۱۲ consumer دارید و باز هم کند است، یا handler شما نمی‌تواند دسته‌ای باشد (مثلاً هر پیام یک فراخوانی HTTP است). تنها راه باقی‌مانده این است که **داخل یک consumer** چند پیام را هم‌زمان پردازش کنید.

اما ترتیب؟ کافکا فقط ترتیب داخل پارتیشن را تضمین می‌کند و معمولاً فقط ترتیب **هر کلید** مهم است. پس:

- پیام‌های یک کلید را همیشه به یک worker بدهید (ترتیب per-key حفظ می‌شود).
- پیام‌های کلیدهای مختلف را موازی پردازش کنید.

```
Partition 3 ──► Consume loop ──hash(key) % N──► Worker 0 (Channel)
                                              ├► Worker 1 (Channel)
                                              ├► Worker 2 (Channel)
                                              └► Worker 3 (Channel)
```

**دشواری اصلی commit است.** پیام‌های ۱۰ تا ۲۰ ممکن است قبل از پیام ۵ تمام شوند. اگر offset ۲۱ را commit کنیم و پیام ۵ در حال پردازش باشد و برنامه crash کند، پیام ۵ برای همیشه گم می‌شود. قاعده: **فقط تا جایی commit کنید که همه پیام‌های قبلش تمام شده‌اند.**

### ردیاب offset

```csharp
public sealed class OffsetTracker
{
    private readonly Dictionary<TopicPartition, PartitionState> _states = new();
    private readonly object _gate = new();

    public void MarkDispatched(TopicPartitionOffset position)
    {
        lock (_gate)
        {
            var state = GetOrAdd(position.TopicPartition);
            state.InFlight.Add(position.Offset.Value);
            state.NextOffset = position.Offset.Value + 1;
        }
    }

    public void MarkCompleted(TopicPartitionOffset position)
    {
        lock (_gate)
        {
            GetOrAdd(position.TopicPartition).InFlight.Remove(position.Offset.Value);
        }
    }

    public IReadOnlyList<TopicPartitionOffset> GetCommittable(IReadOnlyCollection<TopicPartition>? only = null)
    {
        lock (_gate)
        {
            var offsets = new List<TopicPartitionOffset>();

            foreach (var (partition, state) in _states)
            {
                if (only is not null && !only.Contains(partition))
                {
                    continue;
                }

                var safeOffset = state.InFlight.Count == 0 ? state.NextOffset : state.InFlight.Min;

                if (safeOffset <= state.LastCommitted)
                {
                    continue;
                }

                state.LastCommitted = safeOffset;
                offsets.Add(new TopicPartitionOffset(partition, safeOffset));
            }

            return offsets;
        }
    }

    public void WaitUntilIdle(IReadOnlyCollection<TopicPartition> partitions, TimeSpan timeout)
    {
        var deadline = DateTime.UtcNow + timeout;

        while (DateTime.UtcNow < deadline && HasInFlight(partitions))
        {
            Thread.Sleep(10);
        }
    }

    public void Remove(IEnumerable<TopicPartition> partitions)
    {
        lock (_gate)
        {
            foreach (var partition in partitions)
            {
                _states.Remove(partition);
            }
        }
    }

    private bool HasInFlight(IReadOnlyCollection<TopicPartition> partitions)
    {
        lock (_gate)
        {
            return partitions.Any(p => _states.TryGetValue(p, out var state) && state.InFlight.Count > 0);
        }
    }

    private PartitionState GetOrAdd(TopicPartition partition)
    {
        if (!_states.TryGetValue(partition, out var state))
        {
            state = new PartitionState();
            _states[partition] = state;
        }

        return state;
    }

    private sealed class PartitionState
    {
        public SortedSet<long> InFlight { get; } = new();
        public long NextOffset { get; set; }
        public long LastCommitted { get; set; }
    }
}
```

منطق commit خیلی ساده است: اگر چیزی در حال پردازش نیست، همه تا `NextOffset` تمام شده‌اند؛ وگرنه فقط تا کوچک‌ترین offset در حال پردازش (`InFlight.Min`) commit می‌کنیم.

### پردازشگر موازی بر اساس کلید

```csharp
public interface IMessageHandler<TKey, TValue>
{
    Task HandleAsync(ConsumeResult<TKey, TValue> message, CancellationToken cancellationToken);
}

public sealed class KeyedParallelProcessor<TKey, TValue> : IAsyncDisposable
{
    private readonly Channel<ConsumeResult<TKey, TValue>>[] _channels;
    private readonly Task[] _workers;
    private readonly IMessageHandler<TKey, TValue> _handler;
    private readonly OffsetTracker _tracker;

    public KeyedParallelProcessor(
        int degreeOfParallelism,
        int capacityPerWorker,
        IMessageHandler<TKey, TValue> handler,
        OffsetTracker tracker,
        CancellationToken cancellationToken)
    {
        _handler = handler;
        _tracker = tracker;

        _channels = Enumerable.Range(0, degreeOfParallelism)
            .Select(_ => Channel.CreateBounded<ConsumeResult<TKey, TValue>>(
                new BoundedChannelOptions(capacityPerWorker)
                {
                    SingleReader = true,
                    SingleWriter = true,
                    FullMode = BoundedChannelFullMode.Wait
                }))
            .ToArray();

        _workers = _channels
            .Select(channel => Task.Run(() => RunWorkerAsync(channel.Reader, cancellationToken), cancellationToken))
            .ToArray();
    }

    public ValueTask DispatchAsync(ConsumeResult<TKey, TValue> result, CancellationToken cancellationToken)
    {
        _tracker.MarkDispatched(result.TopicPartitionOffset);

        var hash = result.Message.Key is null
            ? result.Partition.Value
            : EqualityComparer<TKey>.Default.GetHashCode(result.Message.Key);

        var index = (int)((uint)hash % (uint)_channels.Length);

        return _channels[index].Writer.WriteAsync(result, cancellationToken);
    }

    public async ValueTask DisposeAsync()
    {
        foreach (var channel in _channels)
        {
            channel.Writer.TryComplete();
        }

        await Task.WhenAll(_workers);
    }

    private async Task RunWorkerAsync(ChannelReader<ConsumeResult<TKey, TValue>> reader, CancellationToken cancellationToken)
    {
        await foreach (var result in reader.ReadAllAsync(cancellationToken))
        {
            await _handler.HandleAsync(result, cancellationToken);
            _tracker.MarkCompleted(result.TopicPartitionOffset);
        }
    }
}
```

نکات این پیاده‌سازی:

- `Channel.CreateBounded` با `FullMode = Wait` به ما **backpressure** می‌دهد: وقتی workerها عقب‌اند، حلقه مصرف خودبه‌خود کند می‌شود و حافظه منفجر نمی‌شود.
- `SingleReader/SingleWriter` به runtime اجازه می‌دهد مسیر سریع‌تری انتخاب کند.
- hash کلید فقط داخل همین process استفاده می‌شود، پس ناپایدار بودن `string.GetHashCode` بین اجراها مشکلی ایجاد نمی‌کند.
- اگر handler استثنا بدهد، worker می‌میرد و آن کلیدها گیر می‌کنند. در عمل handler را با یک decorator برای **retry با backoff و Dead Letter** بپوشانید و هرگز خطا را بی‌صدا نبلعید. اگر پیام «زهری» (poison) را رد نکنید، کل پارتیشن می‌ایستد.

### حلقه اصلی و مدیریت rebalance

```csharp
public sealed class ParallelConsumerLoop
{
    public async Task RunAsync(string topic, ConsumerConfig config, CancellationToken cancellationToken)
    {
        var tracker = new OffsetTracker();

        using var consumer = new ConsumerBuilder<string, string>(config)
            .SetPartitionsRevokedHandler((c, revoked) =>
            {
                var partitions = revoked.Select(r => r.TopicPartition).ToList();

                tracker.WaitUntilIdle(partitions, TimeSpan.FromSeconds(30));

                var offsets = tracker.GetCommittable(partitions);
                if (offsets.Count > 0)
                {
                    c.Commit(offsets);
                }

                tracker.Remove(partitions);
            })
            .Build();

        await using var processor = new KeyedParallelProcessor<string, string>(
            degreeOfParallelism: 16,
            capacityPerWorker: 500,
            handler: new OrderMessageHandler(),
            tracker: tracker,
            cancellationToken: cancellationToken);

        consumer.Subscribe(topic);
        var sinceLastCommit = Stopwatch.StartNew();

        while (!cancellationToken.IsCancellationRequested)
        {
            var result = consumer.Consume(TimeSpan.FromMilliseconds(100));

            if (result is not null && !result.IsPartitionEOF)
            {
                await processor.DispatchAsync(result, cancellationToken);
            }

            if (sinceLastCommit.Elapsed < TimeSpan.FromSeconds(1))
            {
                continue;
            }

            var offsets = tracker.GetCommittable();
            if (offsets.Count > 0)
            {
                consumer.Commit(offsets);
            }

            sinceLastCommit.Restart();
        }
    }
}
```

**چرا commit روی thread مصرف انجام می‌شود؟** چون ساده‌ترین راه برای اینکه تماس‌های مربوط به consumer از یک نقطه انجام شوند. در لحظه revoke هم قبل از آزاد کردن پارتیشن صبر می‌کنیم کارهای در حال انجام تمام شوند و offset نهایی را commit می‌کنیم؛ وگرنه consumer بعدی همان پیام‌ها را دوباره می‌خواند.

دو نکته درباره backpressure:

- اگر channel پر شود، `DispatchAsync` منتظر می‌ماند و `Consume` چند ثانیه صدا زده نمی‌شود. تنظیم `MaxPollIntervalMs` (پیش‌فرض Kafka پنج دقیقه) سقف این تأخیر است. اگر از آن بگذرید، consumer از گروه اخراج می‌شود.
- راه استانداردتر برای backpressure، `consumer.Pause(assignment)` و `Resume` است تا poll ادامه پیدا کند ولی پیام جدید نیاید. اگر handlerهایتان کند هستند، این روش را در نظر بگیرید.

### محدودیت‌های این الگو

- **ترتیب بین کلیدها** دیگر حفظ نمی‌شود. اگر پیام‌های دو کلید مختلف به هم وابسته‌اند، این روش را استفاده نکنید.
- **commit تأخیری** است: بعد از crash ممکن است تعدادی پیام تکراری دوباره پردازش شود (at-least-once). Idempotency لازم است.
- پیچیدگی بیشتری دارد. اگر دسته‌ای کردن (روش ۳) کافی بود، همان را نگه دارید.

## روش ۵: جلوگیری از Rebalance Storm

در شب حادثه یک اتفاق بدتر هم افتاد: چون پردازش هر دسته طولانی شد، بعضی consumerها بیش از `max.poll.interval.ms` بین دو poll فاصله گرفتند. broker آن‌ها را از گروه حذف کرد، rebalance شروع شد، پارتیشن‌ها دست‌به‌دست شدند و تا تمام شدن rebalance هیچ کس پیام پردازش نمی‌کرد. lag بدتر شد و حلقه تکرار شد.

ابزارهای مقابله:

```csharp
var config = new ConsumerConfig
{
    GroupId = "order-processor",
    PartitionAssignmentStrategy = PartitionAssignmentStrategy.CooperativeSticky,
    GroupInstanceId = Environment.MachineName,
    SessionTimeoutMs = 45000,
    MaxPollIntervalMs = 600000
};
```

- **`CooperativeSticky`:** در rebalance فقط پارتیشن‌های جابه‌جاشونده متوقف می‌شوند، نه همه پارتیشن‌ها. مستندات Kafka گزینه‌های `partition.assignment.strategy` را شرح می‌دهد.
- **Static membership (`group.instance.id`):** طبق مستندات، با یک session timeout بزرگ‌تر جلوی rebalance‌های ناشی از قطعی‌های کوتاه (مثل restart) را می‌گیرد. مقدار آن باید برای هر instance یکتا و پایدار باشد (مثلاً نام pod در StatefulSet). اگر دو instance همزمان با یک شناسه بالا بیایند، یکی از آن‌ها رد می‌شود.
- **`MaxPollIntervalMs`:** حداکثر زمانی که شما برای پردازش بین دو poll دارید. با دسته‌های بزرگ یا handlerهای کند باید بالاترش ببرید، یا دسته را کوچک‌تر کنید.
- در حین deploy، pod‌ها را **یکی‌یکی** عوض کنید (rolling update با `maxUnavailable` کم) تا rebalance همزمان نشود.

## روش ۶: «حالت catch-up» برای کارهای غیرضروری

در حالت بحران، همه کارهایی که لازم نیستند را موقتاً خاموش کنید. ما یک feature flag به اسم `CatchUpMode` گذاشتیم:

```csharp
public interface ICatchUpMode
{
    bool IsEnabled { get; }
}

public sealed class OrderMessageHandler : IMessageHandler<string, string>
{
    private readonly IOrderRepository _repository;
    private readonly IOrderNotifier _notifier;
    private readonly ICatchUpMode _catchUp;

    public OrderMessageHandler(IOrderRepository repository, IOrderNotifier notifier, ICatchUpMode catchUp)
    {
        _repository = repository;
        _notifier = notifier;
        _catchUp = catchUp;
    }

    public async Task HandleAsync(ConsumeResult<string, string> message, CancellationToken cancellationToken)
    {
        await _repository.SaveAsync(message.Message.Value, cancellationToken);

        if (_catchUp.IsEnabled)
        {
            return;
        }

        await _notifier.NotifyAsync(message.Message.Value, cancellationToken);
    }
}
```

اعلان‌های لحظه‌ای برای رویدادی که دو ساعت پیش اتفاق افتاده بی‌معناست. آن‌ها را رد کنید یا به یک صف جدا (با اولویت پایین‌تر) بسپارید. همین‌طور لاگ‌های verbose، cache invalidation سنگین و گزارش‌های لحظه‌ای را می‌توان موقتاً کم کرد.

## چیزهایی که کار نمی‌کنند (و ما امتحان کردیم)

1. **افزودن پارتیشن برای تسریع lag موجود.** پیام‌های قدیمی همان‌جا می‌مانند.
2. **اجرای یک consumer group دوم روی همان topic.** کار تکراری می‌کند و فشار روی DB را دو برابر.
3. **`EnableAutoCommit = true` با پردازش async.** commit می‌شود پیش از آنکه پردازش تمام شده باشد و موقع crash پیام گم می‌شود.
4. **بزرگ‌کردن بی‌حد دسته.** دسته خیلی بزرگ باعث timeout تراکنش، قفل طولانی در DB و عبور از `max.poll.interval.ms` می‌شود. اندازه دسته را با آزمایش پیدا کنید (معمولاً صدها پیام، نه صدها هزار).
5. **Logging برای هر پیام.** در سرعت ده‌ها هزار پیام بر ثانیه، خود لاگ گلوگاه می‌شود.

## ران‌بوک حادثه (خلاصه)

1. `kafka-consumer-groups.sh --describe` را بگیرید: lag روی همه پارتیشن‌هاست یا بعضی؟ (بعضی = احتمالاً Hot Key؛ همه = ظرفیت)
2. زمان رسیدن را حساب کنید (lag، نرخ مصرف، نرخ تولید).
3. علت اصلی (DB، شبکه، باگ) را اول برطرف کنید.
4. گلوگاه را اندازه بگیرید: fetch، deserialize، handler یا commit؟
5. تا سقف تعداد پارتیشن consumer اضافه کنید.
6. اگر handler مبتنی بر I/O است: دسته‌ای کنید (و در صورت امکان coalesce).
7. اگر باز هم کم بود: پردازش موازی per-key با commit امن.
8. `CatchUpMode` را روشن کنید.
9. مراقب rebalance باشید: `CooperativeSticky`، static membership و `MaxPollIntervalMs` مناسب.
10. بعد از رسیدن به lag صفر، تنظیمات موقت (دسته بزرگ، حالت catch-up) را برگردانید.

## جمع‌بندی

- سرعت مصرف در کافکا بیشتر از اینکه مسئله fetch باشد، مسئله **handler** است.
- بزرگ‌ترین برد‌ها معمولاً از **دسته‌ای کردن** و **idempotency** می‌آید، نه از تنظیمات broker.
- پردازش موازی در یک پارتیشن ممکن است، به شرطی که **commit را فقط تا آخرین offset پیوسته** انجام دهید.
- rebalance‌ در زمان بحران می‌تواند وضع را بدتر کند؛ از قبل برایش آماده باشید.
- هر عدد و تنظیمی را روی محیط خودتان با داده واقعی benchmark کنید.
