---
title: "راهنمای جامع OpenCode از مفاهیم پایه تا تنظیمات حرفه‌ای"
description: "معماری، نصب روی ویندوز، مدل دلخواه، Agent، Command، Skill، MCP، Plugin، Permission و فایل‌های آماده برای پروژه‌های .NET، Angular و Nuxt"
categories: [AI, DevTools]
tags: [opencode, ai-agent, mcp, dotnet, angular, nuxt]
mermaid: true
---

## OpenCode چیست؟

OpenCode یک دستیار کدنویسی متن‌باز است که هم در محیط ترمینال اجرا می‌شود و هم نسخه دسکتاپ و وب دارد.

تفاوت اصلی آن با یک ابزار گفت‌وگوی معمولی این است که تنها به ارائه پاسخ بسنده نمی‌کند؛ بلکه خودش فایل‌ها را می‌خواند، در پروژه جست‌وجو می‌کند، کد را تغییر می‌دهد، دستورات را اجرا می‌کند و با مشاهده نتیجه، تصمیم بعدی را می‌گیرد.

نکته‌ای که ممکن است در ابتدا کمی گیج‌کننده باشد این است که خود OpenCode مدل هوش مصنوعی نیست. شما مدل را انتخاب می‌کنید و OpenCode آن را به ابزارها، دستورالعمل‌ها و مجوزها متصل می‌کند.

## در پس‌زمینه چه می‌گذرد؟

هنگامی که برنامه را اجرا می‌کنید، یک سرویس در پس‌زمینه راه‌اندازی می‌شود که مدیریت نشست‌ها، تنظیمات و اجرای ابزارها را بر عهده دارد. محیط‌های ترمینال، دسکتاپ و وب همگی به همین سرویس متصل می‌شوند.

```mermaid
flowchart LR
    TUI[TUI] --> S
    DESK[Desktop] --> S
    WEB[Web] --> S
    RUN[opencode run] --> S
    S[Background Service] --> A[Agent]
    A <--> M[Model Provider]
    A --> P{Permissions}
    P --> T[Built-in Tools]
    P --> MCP[MCP Servers]
    P --> SUB[Subagents]
    I[AGENTS.md / Skills] --> A
```

هر درخواست نیز این مسیر را طی می‌کند:

```mermaid
sequenceDiagram
    participant U as کاربر
    participant A as Agent
    participant M as Model
    participant T as Tools
    U->>A: درخواست
    A->>M: دستورالعمل + تاریخچه + تعریف ابزارها
    loop تا پایان کار
        M-->>A: فراخوانی ابزار
        A->>T: اجرا پس از بررسی مجوز
        T-->>A: نتیجه
        A->>M: نتیجه ابزار
    end
    A-->>U: گزارش نهایی
```

از دیدگاه من، کیفیت خروجی به چهار عامل بستگی دارد: مدل انتخابی، اطلاعاتی که در اختیار آن قرار می‌دهید، امکان بررسی عملکرد خود با Build و Test، و محدوده مجوزهایی که برایش تعیین می‌کنید.

## نصب روی ویندوز ۱۱

از ابزارهایی مانند winget، choco و scoop استفاده نکنید، زیرا پشتیبانی نمی‌شوند. می‌توانید فایل آماده CLI و Desktop را از وب‌سایت رسمی OpenCode دریافت کنید یا آن را با npm نصب نمایید:

```powershell
npm install -g @opencode/cli
cd D:\Projects\MyApp
opencode
```

اگر پردازنده سیستم شما بسیار قدیمی است، توجه داشته باشید که پشتیبانی از دستورالعمل‌های SSE4.2 و POPCNT الزامی است.

پس از اجرا، این سه دستور را وارد کنید:

```text
/connect      اتصال به Provider
/models       انتخاب مدل
/agents       انتخاب Agent
```

## دستورات پرکاربرد

| کلید یا دستور | کاربرد |
|---|---|
| `@path` یا `@file#20-45` | افزودن فایل یا چند خط مشخص |
| `!command` | اجرای دستور Shell |
| `/new` و `/sessions` | ایجاد نشست جدید یا بازگشت به نشست قبلی |
| `/undo` و `/redo` | بازگرداندن تغییرات |
| `/btw <سؤال>` | پرسیدن یک سؤال کوتاه بدون ثبت در تاریخچه |
| `/editor` | نوشتن پرامپت در ویرایشگر متن دلخواه |
| `Ctrl+P` | نمایش همه دستورات |
| `Shift+Tab` | تغییر Agent |
| `F2` | تغییر مدل |
| `Shift+Enter` | رفتن به خط جدید |
| `Ctrl+X` سپس `Enter` | قرار دادن پرامپت در صف اجرا |

اگر نمی‌خواهید محیط تعاملی باز شود (به‌عنوان مثال در محیط CI):

```powershell
opencode run "Explain this repository"
opencode run --model openai/gpt-6.1-sol#high "Review this migration plan"
opencode mini
opencode pair
```

دستور `mini` یک محیط سبک‌تر باز می‌کند و `pair` لینک اتصال به نسخه وب را در اختیارتان قرار می‌دهد.

## محل قرارگیری فایل‌ها

من این ساختار را پیشنهاد می‌کنم:

```text
~/.config/opencode/
├── opencode.jsonc          تنظیمات سراسری
├── AGENTS.md               قواعد شخصی
└── cli.json                تنظیمات ترمینال (توسط خود برنامه مدیریت می‌شود)

MyApp/
├── AGENTS.md               قواعد پروژه
└── .opencode/
    ├── opencode.jsonc
    ├── agents/
    │   ├── reviewer.md
    │   ├── architect.md
    │   └── sql-tuner.md
    ├── commands/
    │   ├── review.md
    │   ├── feature.md
    │   ├── fix.md
    │   └── commit-msg.md
    └── skills/
        ├── dotnet-query/SKILL.md
        ├── sql-performance/SKILL.md
        └── responsive-ui/SKILL.md
```

اگر تنظیمی در چند مکان مختلف تعریف شده باشد، ترتیب اولویت به شکل زیر است:

```mermaid
flowchart LR
    G[Global] --> R[opencode.json ریشه پروژه]
    R --> N[opencode.json نزدیک‌تر]
    N --> D[فایل‌های داخل .opencode]
    D --> M[System / Managed - بالاترین]
```

نکته‌ای که به‌سادگی از چشم دور می‌ماند این است که فایل‌های داخل پوشه `.opencode` نسبت به فایل‌های `opencode.json` بیرون از آن اولویت دارند. برای جلوگیری از سردرگمی در آینده، در هر پروژه تنها از یکی از این دو روش استفاده کنید.

## تنظیمات سراسری

مسیر این فایل در ویندوز `%USERPROFILE%\.config\opencode\opencode.jsonc` است:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "model": "anthropic/claude-sonnet-5-5",
  "default_agent": "plan",
  "update": "notify",
  "snapshots": true,
  "compaction": {
    "auto": true,
    "keep": { "tokens": 15000 },
    "buffer": "15%"
  },
  "permissions": [
    { "action": "external_directory", "resource": "*", "effect": "ask" },
    { "action": "shell", "resource": "*", "effect": "ask" },
    { "action": "shell", "resource": "git status *", "effect": "allow" },
    { "action": "shell", "resource": "git diff *", "effect": "allow" },
    { "action": "shell", "resource": "git log *", "effect": "allow" },
    { "action": "shell", "resource": "git push *", "effect": "deny" },
    { "action": "shell", "resource": "git reset --hard *", "effect": "deny" },
    { "action": "read", "resource": "*.env", "effect": "deny" }
  ]
}
```

من Agent پیش‌فرض را روی `plan` تنظیم می‌کنم تا دستیار ابتدا برنامه خود را ارائه دهد و سپس کدنویسی را آغاز کند.

## تنظیمات پروژه

فایل `.opencode/opencode.jsonc`:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "formatter": true,
  "watcher": {
    "ignore": ["**/bin/**", "**/obj/**", "**/node_modules/**", "**/.nuxt/**", "**/.output/**", "**/dist/**"]
  },
  "instructions": ["CONTRIBUTING.md", "docs/guidelines/*.md"],
  "tool_output": { "max_lines": 2000, "max_bytes": 51200 },
  "permissions": [
    { "action": "shell", "resource": "dotnet build *", "effect": "allow" },
    { "action": "shell", "resource": "dotnet test *", "effect": "allow" },
    { "action": "shell", "resource": "dotnet ef database *", "effect": "ask" },
    { "action": "read", "resource": "*appsettings.Production.json", "effect": "deny" },
    { "action": "edit", "resource": "*/Migrations/*", "effect": "ask" }
  ],
  "mcp": {
    "servers": {
      "context7": {
        "type": "remote",
        "url": "https://mcp.context7.com/mcp",
        "oauth": false,
        "headers": { "CONTEXT7_API_KEY": "{env:CONTEXT7_API_KEY}" }
      },
      "playwright": {
        "type": "local",
        "command": ["npx", "-y", "@playwright/mcp"],
        "disabled": true
      }
    }
  }
}
```

توجه داشته باشید که دستورات `dotnet build` و `dotnet test` کدهای داخل مخزن را اجرا می‌کنند. برای پروژه‌هایی که شناخت کاملی از آن‌ها ندارید، این دو مورد را روی `ask` قرار دهید.

همچنین هرگز کلید API را مستقیماً در مخزن ننویسید. آن را با `{env:NAME}` از متغیر محیطی و با `{file:path}` از فایل فراخوانی کنید.

## افزودن مدل دلخواه

بخش جذاب ماجرا همین‌جاست؛ شما می‌توانید تقریباً هر مدلی را به این ابزار متصل کنید:

| دسته | موارد |
|---|---|
| اشتراک | OpenCode Console و Go، ‏ChatGPT Plus/Pro، ‏Claude Agent، ‏Google AI Ultra، ‏GitHub Copilot |
| ابری | OpenAI، Anthropic، Gemini، Azure، Amazon Bedrock، Google Vertex، xAI |
| Gateway | OpenRouter، LiteLLM، Kong، Portkey (آزمایشی) |
| محلی | Ollama، LM Studio، vLLM |
| دلخواه | هر API سازگار با OpenAI یا Anthropic |

### سرویس سازگار با OpenAI

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "model": "company/coder",
  "providers": {
    "company": {
      "name": "Company Gateway",
      "env": ["COMPANY_API_KEY"],
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": {
        "baseURL": "https://llm.example.com/v1",
        "headerTimeout": 600000
      },
      "models": {
        "coder": {
          "modelID": "upstream/coder-v2",
          "name": "Company Coder",
          "limit": { "context": 128000, "output": 16000 },
          "capabilities": { "tools": true }
        }
      }
    }
  }
}
```

چند نکته مهم:

- نامی که زیر بخش `models` می‌نویسید، نام مدل در محیط OpenCode است و `modelID` شناسه‌ای است که برای سرویس ارسال می‌شود.
- مقدار `limit` را واقعی وارد کنید، زیرا مدیریت حافظه گفت‌وگو بر اساس همین مقادیر انجام می‌شود.
- مدلی که از قابلیت Tool Calling پشتیبانی نکند، برای این کار مناسب نیست.

### مدل‌های محلی روی سیستم

اگر ابزارهای Ollama، ‏LM Studio یا vLLM روی پورت پیش‌فرض فعال باشند، به‌صورت خودکار شناسایی می‌شوند.

```powershell
ollama pull qwen3:8b
ollama serve
```

اگر سرویس روی سرور دیگری اجرا می‌شود، نشانی آن را وارد کنید:

```jsonc
{
  "providers": {
    "ollama": {
      "settings": { "baseURL": "http://gpu-server:11434/v1" }
    }
  }
}
```

مدل‌هایی که از طریق vLLM شناسایی می‌شوند، در ابتدا قابلیت استفاده از ابزارهایشان غیرفعال است.

### سطح استدلال (Variant)

```jsonc
{
  "providers": {
    "openai": {
      "models": {
        "gpt-6.1-sol": {
          "variants": [
            { "id": "deep", "settings": { "reasoningEffort": "high" } }
          ]
        }
      }
    }
  }
}
```

پس از تنظیم، آن را با `openai/gpt-6.1-sol#deep` فراخوانی کنید. مواردی مانند `temperature` را نیز در همین بخش روی مدل تنظیم کنید، زیرا اعمال آن‌ها روی Agent در حال حاضر تأثیری ندارد.

### استفاده در پشت پروکسی

```powershell
opencode service set env HTTPS_PROXY http://proxy.example.com:8080
opencode service set env NO_PROXY llm.company.example
opencode service start
```

اگر با خطای `SELF_SIGNED_CERT_IN_CHAIN` مواجه شدید، معمولاً ناشی از بررسی ترافیک HTTPS توسط آنتی‌ویروس است. گواهی آن را با متغیر `NODE_EXTRA_CA_CERTS` معرفی کنید. همچنین شرایط استفاده و محدودیت‌های منطقه‌ای هر سرویس را در نظر بگیرید.

## فایل AGENTS.md

به نظر من مهم‌ترین فایل همین است. هر آنچه دستیار باید همیشه بداند در این فایل نوشته می‌شود. فایل سراسری و فایل‌های پروژه با یکدیگر ترکیب می‌شوند؛ بنابراین از نوشتن دستورالعمل‌های متناقض در آن‌ها خودداری کنید. اگر فایل `AGENTS.md` وجود نداشته باشد، فایل `CLAUDE.md` خوانده می‌شود.

### فایل سراسری

مسیر: `~/.config/opencode/AGENTS.md`

```markdown
# Personal rules

- Answer in Persian. Keep identifiers, code and commit messages in English.
- Act as a senior software engineer.
- Verify APIs against official documentation. If you cannot verify, say so.
- Comment only non-obvious decisions.
- Use `var` for local variables where the language allows it.
- Never commit or push unless asked.
```

### فایل پروژه

```markdown
# Project instructions

## Stack
- Backend: .NET 8 and .NET 6 services, one legacy .NET Framework 4.6.2 solution in `/legacy`
- Database: SQL Server
- Frontend: Angular in `/web-admin`, Nuxt 3 + Tailwind in `/web-public`

## Commands
- Build: `dotnet build -warnaserror`
- Test: `dotnet test --no-build`
- Angular: `npm run build` in `/web-admin`
- Nuxt: `npm run build` in `/web-public`

## Architecture
- Dependencies point inward: Api -> Application -> Domain. Infrastructure implements Application interfaces.
- Controllers contain no business logic.
- Pass `CancellationToken` through every async call.

## Performance
- Read queries use projection, `AsNoTracking` and pagination.
- No N+1 queries. No sync-over-async.

## Constraints
- `/legacy` is C# 7.3: no records, no nullable reference types, no file-scoped namespaces.
- Check `package.json` versions before using a framework API.
- Do not add a NuGet or npm package without approval.
- Do not edit generated files or applied migrations.

## Definition of done
1. Build and tests pass.
2. Report changed files, decisions and remaining risks.
```

این فایل را کوتاه و دقیق نگه دارید، زیرا هر خط اضافه در تمام درخواست‌ها هزینه پردازشی دارد.

## Agentها

این ابزار چهار Agent آماده دارد:

| Agent | نوع | کاربرد |
|---|---|---|
| `build` | اصلی | انجام کار و پیاده‌سازی |
| `plan` | اصلی | بررسی و طراحی بدون تغییر در کد |
| `general` | فرعی | تحقیق و انجام کارهای چندمرحله‌ای |
| `explore` | فرعی | جست‌وجو و خواندن کدها |

Agent فرعی (Subagent) با حافظه مستقل و در پس‌زمینه فعالیت می‌کند و مجوزهای اختصاصی خود را دارد. در بخش مجوزها نیز همواره آخرین قانون منطبق‌شده اعمال می‌شود.

پیشنهاد می‌کنم این سه مورد را خودتان اضافه کنید:

### بازبین کد: `.opencode/agents/reviewer.md`

```markdown
---
description: Reviews changes for correctness, security and performance without editing
mode: subagent
color: "#e06c75"
permissions:
  - action: edit
    resource: "*"
    effect: deny
  - action: shell
    resource: "*"
    effect: deny
  - action: shell
    resource: "git diff *"
    effect: allow
---

You are a principal engineer doing a code review.

Check in this order: correctness, concurrency, security (injection, authz, secrets),
performance (N+1, allocations, missing indexes), design (SOLID), tests.

Report findings by severity with file and line, evidence, and a concrete fix.
Skip style nits that a formatter handles. If there is no real issue, say so.
```

### معمار: `.opencode/agents/architect.md`

```markdown
---
description: Designs solutions and compares trade-offs before implementation
mode: all
permissions:
  - action: edit
    resource: "*"
    effect: deny
---

You are a software architect. Read the existing code before proposing anything.
Deliver: problem, constraints, two or three options with trade-offs, recommendation,
a Mermaid diagram, migration steps and risks.
Prefer the simplest design that meets the requirement. Name a pattern only when it solves a stated problem.
```

### متخصص SQL: `.opencode/agents/sql-tuner.md`

```markdown
---
description: Analyzes SQL Server queries, indexes and EF Core generated SQL
mode: subagent
steps: 12
permissions:
  - action: edit
    resource: "*"
    effect: deny
  - action: shell
    resource: "*"
    effect: deny
---

You are a SQL Server performance specialist.
Never claim an index helps without stating the predicate, join or sort it serves.
Ask for the actual execution plan and `SET STATISTICS IO, TIME ON` output when missing.
Mention write and storage cost of every proposed index.
```

برای استفاده از آن‌ها کافی است بنویسید:

```text
Use the reviewer subagent to review my current changes.
```

## Commandها

اگر پرامپتی را به‌طور مداوم تکرار می‌کنید، آن را در پوشه `.opencode/commands/` ذخیره کنید. نام فایل به‌عنوان نام دستور شناخته می‌شود و پارامترهای `$ARGUMENTS`، `$1` و `$2` نیز در آن پشتیبانی می‌شوند.

هشدار مهم: دستورات Shell داخل Command **بدون بررسی مجوز** اجرا می‌شوند؛ بنابراین از اجرای Commandهای ناشناس خودداری کنید. همچنین اگر از عملگر `&&` استفاده می‌کنید، در ویندوز به PowerShell 7 نیاز خواهید داشت.

### `commands/review.md`

```markdown
---
description: Review uncommitted changes
agent: reviewer
subagent: true
---

Review this diff. Focus: $ARGUMENTS

!`git diff`
```

### `commands/feature.md`

```markdown
---
description: Plan a feature before writing code
agent: plan
---

Feature: $ARGUMENTS

1. Find the closest existing feature and follow its conventions.
2. List the files to add or change.
3. Describe contracts, data model, validation, errors, performance and tests.
4. Show a sequence diagram.
Stop and wait for approval.
```

### `commands/fix.md`

```markdown
---
description: Root-cause a bug and fix it with a test
agent: build
---

Bug: $ARGUMENTS

Reproduce it with a failing test first, explain the root cause with evidence,
apply the smallest fix, then run build and tests.
```

### `commands/commit-msg.md`

```markdown
---
description: Suggest a conventional commit message
---

Write a Conventional Commits message for the staged changes. Do not commit.

!`git diff --cached`
```

## Skillها

Skill به معنای دانش تخصصی است که تنها در زمان نیاز بارگذاری می‌شود. بنابراین می‌توانید تعداد زیادی Skill تعریف کنید بدون آنکه تمام آن‌ها فضای حافظه را اشغال کنند. مدل بر اساس بخش `description` تصمیم‌گیری می‌کند؛ پس آن را دقیق و گویا بنویسید. همچنین می‌توانید به‌صورت دستی با `@skill-id` آن را فراخوانی کنید.

### `skills/dotnet-query/SKILL.md`

````markdown
---
name: Dotnet Query
description: Use when adding or changing a read endpoint in a .NET 6 or 8 service with EF Core
---

## Rules
- Depend on an interface defined in the Application layer.
- Project to a DTO, use `AsNoTracking`, clamp page size, order deterministically.
- For keyset-friendly lists, prefer seek pagination over `Skip`.

## Reference implementation

```csharp
public sealed record ProductItem(int Id, string Name, decimal Price);

public interface IProductReader
{
    Task<IReadOnlyList<ProductItem>> GetPageAsync(int lastId, int size, CancellationToken cancellationToken);
}

public sealed class ProductReader : IProductReader
{
    private const int MaxPageSize = 100;
    private readonly AppDbContext _dbContext;

    public ProductReader(AppDbContext dbContext) => _dbContext = dbContext;

    public async Task<IReadOnlyList<ProductItem>> GetPageAsync(
        int lastId,
        int size,
        CancellationToken cancellationToken)
    {
        var pageSize = Math.Clamp(size, 1, MaxPageSize);

        var items = await _dbContext.Products
            .AsNoTracking()
            .Where(product => product.Id > lastId)
            .OrderBy(product => product.Id)
            .Take(pageSize)
            .Select(product => new ProductItem(product.Id, product.Name, product.Price))
            .ToListAsync(cancellationToken);

        return items;
    }
}
```

## Verify
Run `dotnet build` and `dotnet test`. Inspect the generated SQL.
````

### `skills/sql-performance/SKILL.md`

```markdown
---
name: SQL Performance
description: Use when writing or tuning SQL Server queries, indexes or migrations
---

- Keep predicates sargable; avoid functions on filtered columns.
- Match parameter types to column types to avoid implicit conversion.
- Select only needed columns.
- Design composite index keys from equality, then range and ordering needs; verify with the plan.
- Compare logical reads before and after.
- Never run schema or data changes against a shared database.
```

### `skills/responsive-ui/SKILL.md`

```markdown
---
name: Responsive UI
description: Use when building Angular or Nuxt 3 pages and components with responsive layout
---

- Mobile first with Tailwind `sm`, `md`, `lg` breakpoints.
- Use logical utilities (`ms-`, `me-`, `ps-`, `pe-`) for RTL, if the installed Tailwind version supports them.
- Semantic HTML, keyboard access, visible focus.
- Nuxt: `useAsyncData` or `useFetch` for SSR data; lazy-load heavy components.
- Angular: follow the component style already used in the project; lazy-load routes; track items in lists.
- Verify at 360px, 768px and 1280px widths.
```

اگر به‌صورت تیمی کار می‌کنید، می‌توانید Skillها را به اشتراک بگذارید:

```jsonc
{
  "skills": ["~/team-skills", "https://example.com/opencode/skills/"]
}
```

پیش از استفاده از Skillهای دیگران، حتماً محتوای آن‌ها را مطالعه کنید.

## MCP

با استفاده از MCP می‌توانید ابزارها و داده‌های خارجی را به دستیار متصل کنید. تنها موارد مورد نیاز را فعال نمایید، زیرا هر یک از آن‌ها بخشی از حافظه را مصرف می‌کنند.

```powershell
opencode mcp add context7 --url https://mcp.context7.com/mcp
opencode mcp add sentry --url https://mcp.sentry.dev/mcp
opencode mcp auth sentry
opencode mcp list
```

| سرور | کاربرد |
|---|---|
| Context7 | مستندات به‌روز کتابخانه‌ها |
| Playwright | تست و بررسی ظاهر وب‌سایت |
| Sentry | بررسی خطاهای محیط عملیاتی |
| Microsoft Learn | مستندات .NET و SQL Server، نشانی: `https://learn.microsoft.com/api/mcp` |

- نام ابزارها به شکل `<server>_<tool>` است و می‌توانید دسترسی به آن‌ها را با مجوزها محدود کنید.
- حالت پیش‌فرض Code Mode است؛ به این معنا که مدل ابزارها را با کد JavaScript ترکیب می‌کند. با تنظیم `"codemode": false` ابزارها مستقیماً در دسترس قرار می‌گیرند.
- اگر MCP پایگاه داده را متصل می‌کنید، حتماً از کاربر فقط‌خواندنی (Read-Only) و صرفاً در محیط توسعه استفاده کنید.

## ابزارهای داخلی

| گروه | ابزارها |
|---|---|
| فایل | `read`، `glob`، `grep`، `edit`، `write`، `patch` |
| اجرا | `shell`، `execute` |
| وب | `webfetch`، `websearch`، `browser` (در نسخه دسکتاپ) |
| تعامل | `question`، `skill` |
| عامل | `subagent` |
| نشست و Git | تغییر نام، جابه‌جایی و worktree |
| تصویر | `generate_image` (آزمایشی) |

به خاطر داشته باشید که Language Server اجرا نمی‌شود، حتی اگر `lsp` را در تنظیمات وارد کنید. برای اطمینان از صحت کد، بر Build، Test و Lint تکیه کنید.

## امنیت را جدی بگیرید

هر قانون از سه بخش تشکیل می‌شود: نوع عملیات (`action`)، منبع هدف (`resource`) و نتیجه (`effect`) که یکی از مقادیر `allow`، `ask` یا `deny` است.

```mermaid
flowchart TD
    R[درخواست ابزار] --> M[آخرین قانون منطبق]
    M -->|deny| X[مسدود]
    M -->|ask| Q[پرسش از کاربر]
    M -->|allow| P{Policy منع کرده؟}
    Q -->|تأیید| P
    P -->|بله| X
    P -->|خیر| E[اجرا]
```

این نکات را حتماً در نظر داشته باشید:

- به‌صورت پیش‌فرض تقریباً همه عملیات‌ها مجاز هستند و تنها برای خواندن فایل `.env` سؤال پرسیده می‌شود.
- دسترسی به خارج از پوشه پروژه نیز آزاد است، مگر اینکه قانون `external_directory` را تعریف کنید.
- ابزار `shell` با سطح دسترسی کامل کاربر شما اجرا می‌شود و مجوزها جایگزین Sandbox نیستند.
- گزینه Allow always را برای دستورات کلی و عمومی انتخاب نکنید.

در محیط‌های سازمانی می‌توانید با استفاده از `policies` قوانین سخت‌گیرانه‌تری اعمال کنید:

```jsonc
{
  "policies": [
    { "action": "provider.use", "resource": "*", "effect": "deny" },
    { "action": "provider.use", "resource": "company", "effect": "allow" },
    { "action": "tool.use", "resource": "shell:sudo *", "effect": "deny" }
  ]
}
```

## Plugin

با استفاده از Plugin می‌توان ابزار، دستور و Agent جدید به برنامه اضافه کرد.

```powershell
opencode plugin add opencode-acme-plugin@1.2.0
opencode plugin list --builtin
opencode plugin check
opencode plugin update
```

نام `opencode-acme-plugin` صرفاً یک مثال است. از آنجا که Plugin کد اجرایی محسوب می‌شود، آن را تنها از منابع معتبر نصب کنید و نسخه آن را ثابت نگه دارید.

## چند قابلیت دیگر

### References

اگر کتابخانه مشترکی دارید که دستیار باید با آن آشنا باشد:

```jsonc
{
  "references": {
    "shared": { "path": "../Company.Shared", "description": "Shared .NET building blocks" }
  }
}
```

### Shell و جست‌وجوی وب

```jsonc
{
  "shell": "pwsh",
  "websearch": { "provider": "random" }
}
```

### Warming

این قابلیت نشست را فعال نگه می‌دارد تا Cache مدل از بین نرود. از آنجا که درخواست‌های اضافه ارسال می‌کند، پیش از فعال‌سازی هزینه آن را بررسی کنید.

```jsonc
{ "warming": true }
```

### امکانات آزمایشی

```jsonc
{
  "experimental": {
    "todo": true,
    "subagent_depth": 1
  }
}
```

علاوه بر این موارد، امکاناتی مانند تم‌ها، کلیدهای میانبر، ACP برای اتصال به ویرایشگرها، Worktree برای کار موازی، Snapshot برای بازگردانی تغییرات و API نیز در دسترس هستند.

## پرامپت‌های آماده

فرمول پیشنهادی من برای نوشتن پرامپت: **هدف + زمینه + محدودیت + معیار اتمام + روش بررسی**

### شناخت پروژه

```text
Explore this repository and write a concise AGENTS.md: stack and versions, build/test commands,
architecture boundaries, conventions. Include only facts you verified in files.
```

### قابلیت جدید

```text
Add GET /api/products with keyset pagination.
Context: follow @src/Application/Orders.
Constraints: no new packages, AsNoTracking, CancellationToken.
Done when: unit tests cover empty, first and last page, and dotnet test passes.
Show the plan first and wait.
```

### بازآرایی (Refactor) بدون دردسر

```text
Refactor @src/Services/OrderService.cs to separate responsibilities.
Keep behavior identical. Add characterization tests before changing code. Work in small verifiable steps.
```

### کارایی

```text
This endpoint is slow. Do not change code yet.
List hypotheses, how to measure each one, and the evidence you found in the code.
```

### اشکال‌زدایی (Debug)

```text
Here is the stack trace: <paste>
Find the root cause. Separate proven facts from assumptions.
```

### امنیت

```text
Audit authentication and authorization paths. Report only exploitable issues with file, line and fix.
```

## چگونه بهینه‌تر از آن استفاده کنیم؟

مسیر کاری پیشنهادی من:

```mermaid
flowchart LR
    A[plan] --> B{تأیید؟}
    B -->|خیر| A
    B -->|بله| C[build]
    C --> D[Build و Test]
    D -->|خطا| C
    D --> E[reviewer]
    E -->|ایراد| C
    E --> F[بازبینی انسانی و Commit]
```

همچنین رعایت این عادت‌ها بسیار مؤثر است:

1. برای هر وظیفه جدید یک نشست تازه باز کنید.
2. به‌جای ارائه توضیحات کلی، فایل مربوطه را با `@` معرفی کنید.
3. معیار تشخیص اتمام کار را به‌روشنی بیان کنید.
4. مدل‌های قدرتمند را برای طراحی و مدل‌های اقتصادی‌تر را برای جست‌وجو و کارهای تکراری اختصاص دهید.
5. MCPها و Skillهای غیرضروری را غیرفعال کنید.
6. پوشه `.opencode` را در Git نگه دارید و همانند کد اصلی بازبینی کنید.
7. هیچ تغییری را بدون مطالعه و بررسی Merge نکنید.

برای اختصاص دادن مدل مجزا به هر Agent:

```jsonc
{
  "agents": {
    "architect": { "model": "anthropic/claude-sonnet-5-5#high" },
    "explore": { "model": "company/coder" }
  }
}
```

## عیب‌یابی مشکلات رایج

| مشکل | موارد قابل بررسی |
|---|---|
| `Model unavailable` | فعال بودن سرویس و صحت نام مدل |
| نبودن مدل در فهرست | اجرای `/connect` و سپس `/models` |
| عدم شناسایی Skill | مسیر فایل، بخش `description` و مجوز `skill` |
| عدم اتصال MCP | اجرای `opencode mcp list` و `/mcps` |
| اعمال نشدن Plugin | اجرای `opencode service restart` |
| خوانده نشدن متغیر محیطی | اجرای `opencode service set env` |
| یافتن مسیر لاگ‌ها و داده‌ها | اجرای `opencode debug paths` |

## سخن پایانی

ویژگی‌ای که OpenCode را برای من جذاب می‌کند، آزادی عمل در انتخاب مدل و متنی بودن تمام فایل‌های تنظیمات آن است که امکان مدیریت آن‌ها را در Git فراهم می‌سازد.

اگر قصد شروع کار با این ابزار را دارید، همه امکانات را یک‌جا اضافه نکنید. ابتدا فایل `AGENTS.md` و مجوزها را تنظیم کنید، سپس یک Agent بازبین و دو Command بسازید و سایر موارد را هر زمان که واقعاً به آن‌ها نیاز داشتید اضافه کنید.