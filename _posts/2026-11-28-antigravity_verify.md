---
title: "فعال سازی هوش مصنوعی گوگل Gemini و Antigravity در اشتراک Family"
description: "حل مشکلات فعال سازی اکانت هوش مصنوعی گوگل و فعال سازی antigravity"
categories: [google, ai]
tags: [google, ai, antigravity, gemini]
---

احتمالا اشتراک‌های ارزان هوش مصنوعی گوگل که در اینترنت بفروش می‌رسد را دیده‌اید که با ماه‌های زیاد معمولا 6 یا 12 یا 18 ماهه بفروش می‌رسند.  
در این اکانت‌ها شما یا صاحب family هستید یا عضو یک family می‌شوید.. 
در این مطلب مشکلات رایج و روش فعال سازی را با بررسی می‌کنیم.  

### بسته شدن اکانت
در صورتی که از vpn های مختلف برای اتصال به گوگل استفاده کنید به احتمال زیاد بعد از مدتی pro شما می‌پرد و دیگر امکان استفاده از امکانات داده شده آن را ندارید. البته اکانت شما بسته نمی‌شود و از امکانات رایگان گوگل می‌توانید استفاده کنید اما از Google Ai Pro خارج می‌شوید.  

![mhkarami97](/assets/img/gemini01.jpg)  

به همین دلیل حتما از یک اکانت جدید مخصوص آنتی گرویتی و جمنای استفاده کنید.  

```
Your Google AI Pro trial subscription, which was redeemed through Jio has been canceled due to suspicious activity. 

If you would like to continue using Google One, including expanded cloud storage and advanced AI tools, you can explore and subscribe to our plans at any time.

— The Google One team
```


### عضو شدن به فمیلی
برای عضویت در فمیلی یک فرد دیگر نیاز است کشور شما حتما یکی باشد.  
برای دیدن کشور اکانت خود می‌توانید از لینک‌های زیر استفاده کنید، کشور شما و صاحب فمیلی باید یکی باشد تا بتوانید در آن عضو شوید.  

[https://play.google.com](https://play.google.com/settings?pli=1)  
[https://policies.google.com](https://policies.google.com/terms)  

برای عضویت هم کافی است بر روی لینکی که برای شما ارسال شده است کلیک کنید.  

### جزئیات اکانت فمیلی
برای اضافه کردن یک فرد یا دیدن Benefit های داده شده به اکانت شما کافی است به لینک زیر بروید:  

[myaccount.google.com](https://myaccount.google.com/u/1/family/details)  

در صورتی که فمیلی دارای امکاناتی باشد در این صفحه موردی شبیه به زیر را می‌بینید:  

![mhkarami97](/assets/img/gemini02.jpg)  

### استفاده از Antigravity
برای استفاده از آنتی‌گرویتی علاوه بر داشتن vpn مناسب که تغییر هم نکند نیاز به patch نرم‌افزار در صورتی که اکانت شما ایران باشد است.  
برای این کار از آموزش لینک زیر می‌توانید استفاده کنید:  

[antigravity_patch](https://blog.mhkarami97.ir/posts/antigravity_patch/)  

در صورتی که اکانت شما جدید است و یا تا کنون در آنتی گرویتی یا جمنای از آن استفاده نکرده‌اید پیام زیر را در اولین استفاده مشاهده می‌کنید:  

![mhkarami97](/assets/img/gemini03.jpg)  

```
Please verify your account, then sign in again to continue
```

برای رفع این مورد با همان vpn که متصل هستید بر روی لینک کلیک کنید. دقت کنید حتما از مرورگری استفاده کنید که اکانت دیگری روی آن نیست. اگر با دو اکانت گوگل در مرورگر لاگین باشید ممکن است این مرحله انجام نشود.  
در صفحه باز شده برای ادامه نیاز است اکانت خود را احراز هویت کنید که آن هم توسط موبایل و با اسکن QR Code انجام می‌شود.  
نیاز است موبایل هم به vpn متصل باشد. همچنین اگر اکانت قبلی خود را با همین موبایل احراز هویت کرده باشید و مسدود شده باشد در صورتی که اکانت‌های جدید را نیز با همان موبایل احراز هویت کنید، احراز هویت انجام می‌شود اما امکان استفاده از antigravity را ندارید و با خطا زیر مواجه می‌شوید:  

```
Trajectory ID: 1543c366
Error: HTTP 403 Forbidden
Sherlog: 
TraceID: 0xf58adc87632c0665
Headers: {"Alt-Svc":["h3=\":443\"; ma=2592000,h3-29=\":443\"; ma=2592000"],"Content-Length":["896"],"Content-Type":["text/event-stream"],"Date":["Wed, 25 Nov 2026 06:45:26 GMT"],"Server":["ESF"],"Server-Timing":["gfet4t7; dur=551"],"Vary":["Origin","X-Origin","Referer"],"X-Cloudaicompanion-Trace-Id":["f58adc87632c0665"],"X-Content-Type-Options":["nosniff"],"X-Frame-Options":["SAMEORIGIN"],"X-Xss-Protection":["0"]}

{
  "error": {
    "code": 403,
    "details": [
      {
        "@type": "type.googleapis.com/google.rpc.ErrorInfo",
        "domain": "cloudaicompanion.googleapis.com",
        "metadata": {
          "error_number": "1001",
          "uiMessage": "true"
        },
        "reason": "SUBSCRIPTION_REQUIRED"
      },
      {
        "@type": "type.googleapis.com/google.rpc.Help",
        "links": [
          {
            "description": "Learn more",
            "url": "https://cloud.google.com/gemini/docs/codeassist/request-license"
          }
        ]
      }
    ],
    "message": "You do not have a valid license of this product. Please contact your administrator to request a license. If you are not an enterprise user and believe you are receiving this message as an error, please try using the latest version and logging in again. (#3501)",
    "status": "PERMISSION_DENIED"
  }
}
```

پس حتما نیاز است از یک موبایل تمیز و بلاک نشده استفاده کنید.  
همچنین اگر در موبایل به vpn متصل نباشید برای احراز هویت نیاز به احراز سیم کارت می‌شود که با خطا مواجه می‌شود. اما در صورت اتصال به vpn بدون مشکل با شماره ایران هم می‌توانید این مرحله را انجام بدهید.  

بعد از احراز هویت می‌توانید از آنتی‌گرویتی استفاده کنید.  

### محدودیت های ساخت اکانت جدید
برای ساخت اکانت جدید گوگل نمی‌توان شماره موبایل ایران به اکانت اضافه کرد.  
اگر از یک موبایل بیشتر از 3 اکانت را احراز هویت کنید خطا می‌خورد و دیگر نمی‌توان با آن موبایل اکانتی را احراز هویت کرد.  
اگر از قبل جز یه فمیلی باشید و اکانت شما توسط گوگل تشخیص داده شود و مواردی مثل هوش مصنوعی از آن گرفته شود با رفتن به یک هوش فمیلی دیگر نمی‌توانید از فیچرهای Ai Pro استفاده کنید و فقط دیسک گوگل درایو به شما داده می‌شود.  

### بررسی بنفیت‌های داده شده
از لینک زیر می‌توانید بررسی کنید که آیا benefit های یک اشتراک یا فمیلی به شما داده شده است یا نه:  

[one.google.com](https://one.google.com/u/1/)  

اگر در لینک بالا موارد زیر نبود یعنی اکانت شما محدودیت دریافت بنفیت‌های یک اشتراک فمیلی را دارد و نیاز است یک ایمیل جدید با یک موبایل جدید بسازید:  

![mhkarami97](/assets/img/gemini04.jpg)  