# nTest — سند اولیه چشم‌انداز و کلیات محصول

**وضعیت سند:** پیش‌نویس کاری — مبتنی بر گفت‌وگوی نیازمندی‌ها  
**نسخه:** 0.1  
**هدف:** ثبت تصمیم‌ها و برداشت‌های تأییدشده تا این مرحله، برای جلوگیری از گم‌شدن اطلاعات و فراهم‌کردن مبنای ادامه تحلیل نیازمندی‌ها.

> این سند مشخصات فنی نهایی یا تعهد به پیاده‌سازی همه قابلیت‌ها نیست. مواردی که هنوز درباره آن‌ها جزئیات کافی نداریم، به‌عنوان موضوع باز نگه داشته شده‌اند.

---

## ۱. هدف و فلسفه وجودی

هدف اصلی nTest ساده‌تر و سریع‌تر کردن کار تیم‌های توسعه، تست و پشتیبانی Neurofy است؛ به‌ویژه با جلوگیری از متوقف‌شدن کار به دلیل وابستگی به تیم‌های دیگر، اپلیکیشن‌های جانبی، سرویس‌های بیرونی یا ابزارهای عملیاتی.

nTest باید کمک کند کاربران بتوانند کارها و سناریوهای موردنیاز خود را در یک محیط یکپارچه پیش ببرند، بدون اینکه برای هر مرحله مجبور باشند ابزار دیگری را باز کنند، عملیات دستی تکراری انجام دهند یا منتظر آماده‌شدن یک وابستگی بمانند.

### ارزش‌های اصلی

1. **کاهش وابستگی و جلوگیری از توقف کار:** توسعه و تست به دلیل در دسترس نبودن سرویس‌ها، اپلیکیشن‌ها یا ابزارهای جانبی متوقف نشود.
2. **یکپارچه‌کردن اجرای عملیات:** مراحل موردنیاز یک فرایند تا حد امکان از داخل nTest و به‌صورت یکپارچه اجرا یا کنترل شوند.
3. **امکان شبیه‌سازی و ادامه کار در شرایط محدودیت دسترسی:** برای نمونه، در زمان قطع اینترنت یا عدم دسترسی به سرویس بیرونی، کار توسعه و تست بتواند با رفتار یا داده جایگزین ادامه پیدا کند.
4. **بهبود تست و اعتبارسنجی:** اجرای سناریوها و بررسی رفتار سیستم ساده‌تر و قابل تکرارتر شود.
5. **کمک به پشتیبانی و عیب‌یابی:** بررسی وضعیت سیستم و پیدا کردن علت مشکلات برای تیم پشتیبانی آسان‌تر شود.

## ۲. کاربران و گروه‌های استفاده‌کننده

گروه‌های استفاده‌کننده‌ای که تاکنون مطرح شده‌اند:

- برنامه‌نویسان و تیم توسعه Neurofy
- تسترها و افرادی که سناریوهای سیستم را بررسی می‌کنند
- تیم پشتیبانی سیستم

جزئیات نقش‌ها، سطح دسترسی‌ها و تفاوت نیازهای هر گروه هنوز بررسی نشده است.

## ۳. ساختار قابلیت‌های اصلی

در حال حاضر هفت حوزه قابلیت اصلی برای nTest مطرح شده است. این فهرست نقشه اولیه محصول است و به معنی کامل‌بودن تعریف یا طراحی هر ماژول نیست.

### ۳.۱. Third-Party Applications

هدف این بخش جلوگیری از متوقف‌شدن یک فرایند به دلیل نیاز به اپلیکیشن یا ابزار جانبی است.

گاهی یک Flow در Neurofy برای ادامه به انجام کاری در یک سیستم یا ابزار دیگر وابسته است. برای مثال:
- در یک فرایند ارسال Notification، لازم است مرحله ارسال پیامک انجام شود تا Flow بتواند ادامه پیدا کند.
- برای آماده‌سازی یک Device، لازم است بررسی یا عملیاتی مانند نصب Firmware انجام شده باشد.

انتظار کلی این است که کاربر بتواند این عملیات یا تأیید انجام آن را از داخل جریان کاری nTest مدیریت کند و برای ادامه فرایند مجبور به بازکردن ابزار دیگر و انجام دستی مراحل در آن نباشد.

**نکته مهم درباره مفهوم این ماژول:** هدف صرفاً ساخت Mock برای سرویس‌ها نیست. گاهی ابزار جانبی از قبل وجود دارد، اما وابستگی به اجرای دستی آن یا در دسترس بودنش باعث توقف کار می‌شود. nTest باید امکان عبور کنترل‌شده از این وابستگی و ادامه فرایند را فراهم کند. روش دقیق انجام این کار هنوز تعیین نشده است.

### ۳.۲. Mock System

این ماژول برای فراهم‌کردن رفتار جایگزین سرویس‌ها یا اپلیکیشن‌هایی مطرح شده که هنوز در Neurofy توسعه داده نشده‌اند، اما بخش‌های دیگر سیستم برای توسعه یا تست به آن‌ها نیاز دارند.

این قابلیت از Third-Party Applications متمایز است:
- Third-Party Applications به وابستگی به ابزارها یا سرویس‌های جانبی موجود و عملیات مرتبط با آن‌ها می‌پردازد.
- Mock System برای شبیه‌سازی رفتار قابلیت‌ها یا سرویس‌هایی است که هنوز آماده یا پیاده‌سازی نشده‌اند.

ممکن است بعضی Mockها موقت باشند و پس از آماده‌شدن قابلیت اصلی دیگر لازم نباشند و حذف شوند.

### ۳.۳. Device Data Simulator

هدف این بخش شبیه‌سازی Deviceهایی است که در دسترس نیستند یا فعلاً امکان دریافت داده واقعی از آن‌ها وجود ندارد؛ تا بتوان داده تولید کرد، به سیستم فرستاد و رفتار Neurofy را بررسی کرد.

مواردی که تاکنون برای این قابلیت مطرح شده‌اند:
- تولید و ارسال دستی داده
- ارسال گروهی یا Batch
- ارسال دوره‌ای در پس‌زمینه، حتی برای بازه‌های طولانی
- تولید داده تصادفی در محدوده‌های واقع‌گرایانه
- تولید داده هوشمند و منطقی با حفظ پیوستگی زمانی و ارتباط بین مقادیر؛ برای مثال سطح باتری در طول زمان به‌شکل معقول کاهش پیدا کند، نه اینکه به‌صورت تصادفی و نامنظم بالا و پایین برود.

جزئیات قالب داده، انواع Device، پروتکل ارسال و کنترل اجرای طولانی‌مدت هنوز مشخص نشده‌اند.

### ۳.۴. API / Component Testing

این حوزه برای اجرای تست‌هایی در سطح API و اجزای سیستم مطرح شده است؛ فراتر از Unit Testهایی که برنامه‌نویس داخل کد می‌نویسد.

نمونه سناریوی مطرح‌شده:
1. ایجاد Company
2. ایجاد Assetها
3. ایجاد Deviceها
4. ارسال داده سنسورها
5. بررسی ادامه فرایندها و رفتار مورد انتظار سیستم

هدف، امکان اجرای سناریوهای کامل‌تر و بررسی نتیجه رفتار سیستم از طریق API و هماهنگ‌سازی چند مرحله است.

### ۳.۵. Browser Automation Testing

قابلیتی مشابه ابزارهایی مانند Selenium برای بازکردن مرورگر و اجرای سناریوهای آماده از طریق رابط کاربری.

این قابلیت جزو نقشه کلی محصول است، اما شروع توسعه آن احتمالاً نسبت به سایر حوزه‌ها به زمان دیرتری موکول می‌شود.

### ۳.۶. Troubleshooting

قابلیت بررسی عمیق یک مشکل یا جزء مشخص از سیستم برای پیدا کردن علت کارنکردن آن.

نمونه‌های مطرح‌شده:
- چرا داده یک Asset دریافت نمی‌شود؟
- چرا سنسورهای یک Device درست کار نمی‌کنند؟

این بخش باید اطلاعات و شرایط مرتبط با مورد بررسی را کنار هم قرار دهد تا به تشخیص علت مشکل کمک کند. موارد عیب‌یابی و چک‌های لازم باید به‌مرور و برای هر جزء یا سناریو تعریف شوند.

### ۳.۷. System Health

قابلیت ارائه نمایی کلی از سلامت سیستم و وضعیت اجزای مهم آن.

نمونه‌های مطرح‌شده:
- بررسی ارتباط با سرویس‌ها و اپلیکیشن‌های جانبی
- بررسی صحیح‌بودن تنظیمات Assetها و Deviceها
- نمایش وضعیت کلی، مانند سالم‌بودن ۹۸ مورد از ۱۰۰ Asset و مشخص‌کردن دو مورد دارای مشکل

System Health نمای کلی و تجمیعی ارائه می‌کند؛ در حالی که Troubleshooting برای بررسی عمیق یک مورد یا مشکل مشخص به کار می‌رود. این دو حوزه مرتبط‌اند، اما یکسان فرض نمی‌شوند.

## ۴. رویکرد توسعه و تکامل محصول

nTest قرار نیست در یک مرحله ساخته شود و سپس محصولی ثابت و تمام‌شده باشد. قرار است هم‌زمان با توسعه Neurofy، به‌صورت تدریجی کامل‌تر شود.

جهت‌گیری فعلی:
- از ابتدا نقشه کلی قابلیت‌ها در نظر گرفته شود.
- لازم نیست همه قابلیت‌ها در MVP با عمق و امکانات کامل ارائه شوند.
- می‌توان نسخه ابتدایی و ساده‌ای از چند حوزه را در کنار هم شروع کرد و در نسخه‌های بعدی آن‌ها را توسعه داد.
- بعضی قابلیت‌ها ممکن است موقت باشند؛ برای مثال یک Mock پس از آماده‌شدن سرویس واقعی می‌تواند حذف شود.
- Browser Automation Testing احتمالاً دیرتر از سایر حوزه‌ها آغاز می‌شود.
- در این مرحله اولویت‌بندی سختی که بعضی ماژول‌ها را کاملاً کنار بگذارد، موردنظر نیست؛ رویکرد موردنظر شروع تدریجی و توسعه مرحله‌ای مجموعه قابلیت‌هاست.

## ۵. اصول و ملاحظات طراحی که از گفتگو به دست آمده‌اند

1. **جلوگیری از توقف کار:** نبود دسترسی به سرویس یا ابزار جانبی نباید بدون راه جایگزین باعث توقف توسعه و تست شود.
2. **توجه به قطع اینترنت و محدودیت دسترسی:** با توجه به احتمال قطع اینترنت یا عدم دسترسی به بعضی سرویس‌ها، امکان ادامه کار در این شرایط یک نیاز واقعی است.
3. **کاهش جابه‌جایی بین ابزارها:** عملیات مرتبط باید تا حد ممکن از یک محیط قابل مدیریت باشند.
4. **تفکیک مفاهیم:** Third-Party Applications و Mock System دو حوزه جدا هستند و نباید یکی فرض شوند.
5. **توسعه تدریجی:** عمق و بلوغ قابلیت‌ها می‌تواند در نسخه‌های بعدی افزایش یابد.
6. **پرهیز از تعهد زودهنگام فنی:** روش دقیق پیاده‌سازی هر قابلیت هنوز تعیین نشده و نباید پیش از تکمیل نیازمندی‌ها درباره فناوری یا معماری آن تصمیم قطعی گرفت.

## ۶. مواردی که هنوز باز هستند

موارد زیر در ادامه گفتگو باید بررسی شوند؛ در حال حاضر تصمیم قطعی درباره آن‌ها ثبت نشده است:

- کاربران، نقش‌ها و سطوح دسترسی دقیق
- محیط اجرای nTest و ارتباط آن با محیط توسعه و تست Neurofy
- نحوه تعریف، ساخت، ذخیره و اجرای Flowها
- جزئیات رفتار مورد انتظار در Third-Party Applications و تفاوت حالت‌های مختلف آن
- چرخه عمر Mockها و نحوه تشخیص موقت یا دائمی‌بودن آن‌ها
- انواع Device و ساختار داده در Device Data Simulator
- مدیریت اجرای طولانی‌مدت، توقف، ادامه و مشاهده وضعیت شبیه‌سازی داده
- تعریف سناریوها، Assertions، نتایج و گزارش‌ها در API / Component Testing
- دامنه و ابزارهای موردنظر برای Browser Automation Testing
- چک‌ها و روش‌های تشخیص در Troubleshooting و System Health
- تاریخچه اجراها، لاگ‌ها، خطاها و امکان بازبینی نتایج
- امنیت، محدودسازی دسترسی و جلوگیری از اثرگذاری ناخواسته روی داده‌ها یا محیط‌های غیرتستی
- نحوه نگهداری و مدیریت نسخه‌های مختلف تنظیمات و سناریوها

## ۷. جمع‌بندی وضعیت فعلی

در این مرحله، هدف کلی nTest و هفت حوزه اصلی آن مشخص شده‌اند. جهت‌گیری مورد توافق این است که nTest به‌تدریج و هم‌زمان با Neurofy رشد کند و با کاهش وابستگی به ابزارها و سرویس‌های جانبی، یکپارچه‌سازی عملیات، شبیه‌سازی داده و فراهم‌کردن امکانات تست و پشتیبانی، کار توسعه‌دهندگان، تسترها و پشتیبانان را آسان‌تر کند.

**گام بعدی:** ادامه کشف نیازمندی‌ها و بررسی دقیق‌تر ساختار Neurofy، کاربران، Flowها و ارتباطات بین اجزای سیستم. پس از روشن‌شدن این موارد، پیشنهادهای فنی و تحلیل فایل اکسل برنامه‌نویسان به سند اضافه خواهند شد.

---

*این سند فقط موارد مطرح‌شده و برداشت‌های تأییدشده تا این مرحله را ثبت می‌کند. پیشنهادهای فنی آینده باید جدا از نیازمندی‌های تأییدشده علامت‌گذاری شوند.*







# nTest
## Product Requirements, Architecture & Implementation Specification

**Document Type:** Product & Technical Specification  
**Project:** Neurofy - nTest  
**Status:** Initial Implementation Specification  
**Version:** 1.0  
**Date:** 2026-12-13

---

# 1. Introduction

## 1.1. Purpose

nTest یک پلتفرم داخلی برای توسعه‌دهندگان، تسترها و تیم پشتیبانی Neurofy است.

هدف آن فراهم‌کردن محیطی یکپارچه برای تعریف، اجرا، مدیریت و بررسی عملیات مرتبط با تست و شبیه‌سازی سیستم Neurofy است.

nTest باید بتواند قابلیت‌های مختلفی را از طریق Definitionهای مستقل و قابل توسعه مدیریت کند.

هر Definition یک فایل استاندارد است که رفتار یک قابلیت یا عملیات را توصیف می‌کند.

برای مثال:

- تعریف یک API Test
- تعریف یک سناریوی تست شامل چند API Test
- تعریف رفتار یک Device Simulator
- تعریف یک Mock
- تعریف یک سناریوی Troubleshooting
- تعریف یک Workflow برای اجرای چند عملیات

nTest فایل‌ها را از Repository پروژه دریافت می‌کند، ساختار آن‌ها را اعتبارسنجی می‌کند، اطلاعاتشان را در رابط کاربری نمایش می‌دهد و با استفاده از Executor مناسب آن‌ها را اجرا می‌کند.

فایل‌های Definition داخل nTest قابل ویرایش نیستند. منبع اصلی آن‌ها Git Repository است.

## 1.2. Main Goals

اهداف اصلی:

1. ایجاد یک محیط یکپارچه برای تست Neurofy.
2. کاهش نیاز به اجرای دستی عملیات تکراری.
3. امکان ساخت سناریوهای تست قابل استفاده مجدد.
4. امکان شبیه‌سازی Deviceها و وابستگی‌های خارجی.
5. فراهم‌کردن امکان اجرای تست‌ها در محیط‌های مختلف Neurofy.
6. نگهداری تاریخچه کامل اجراها و نتایج.
7. امکان اضافه‌کردن قابلیت‌های جدید بدون نیاز به بازطراحی Core.
8. استفاده از ابزارهای خارجی در مواردی که ابزار تخصصی مناسب‌تری وجود دارد.
9. حفظ سادگی معماری و جلوگیری از پیچیدگی غیرضروری.

## 1.3. Non-Goals

موارد زیر هدف nTest نیستند:

- جایگزینی ابزارهای تخصصی توسعه نرم‌افزار.
- پیاده‌سازی مجدد تمام قابلیت‌های Selenium، Playwright یا سایر ابزارهای خارجی.
- تبدیل‌شدن به یک Git Client کامل.
- ویرایش فایل‌های Definition داخل برنامه.
- ایجاد یک سیستم پیچیده مدیریت نقش‌ها و سازمان‌ها.
- تبدیل‌شدن به یک CI/CD Platform کامل.
- ایجاد MQTT Broker یا MQTT Simulator مستقل.
- ایجاد Microserviceهای متعدد بدون نیاز واقعی.

---

# 2. Core Architecture Principles

## 2.1. Lightweight Architecture

nTest باید تا حد امکان ساده و سبک باشد.

اصول معماری:

- Modular Monolith
- Next.js برای Frontend و Backend
- PostgreSQL برای ذخیره اطلاعات
- Docker Compose برای Deployment
- Worker برای اجرای عملیات طولانی
- استفاده از Database Queue در نسخه اولیه
- عدم استفاده از Redis در MVP
- عدم استفاده از Kubernetes
- عدم ایجاد Microserviceهای متعدد
- استفاده از ابزارهای خارجی فقط در صورت نیاز واقعی

## 2.2. Application Architecture

nTest از اجزای منطقی زیر تشکیل می‌شود:

1. Web Application
2. Authentication
3. Environment Manager
4. Definition Manager
5. Definition Registry
6. Definition Validator
7. Executor Registry
8. Execution Manager
9. Execution Worker
10. Runtime Adapters
11. Result Collector
12. Execution History
13. Scheduler
14. Git Repository Integration

این اجزا در MVP می‌توانند در یک Codebase باشند.

جدا بودن مسئولیت‌ها به معنی نیاز به Microservice جداگانه نیست.

## 2.3. High-Level Architecture

```text
                    Users
                      |
                      |
                Next.js App
                      |
          +-----------+-----------+
          |                       |
       Frontend                Backend API
                                  |
          +-----------------------+----------------------+
          |              |              |                |
    Authentication  Environment   Definition        Execution
                     Manager       Manager           Manager
                                      |                 |
                                      |                 |
                               Git Repository      PostgreSQL
                                      |                 |
                                      |                 |
                              Definition Files      Execution Queue
                                                        |
                                                        |
                                                  Worker Process
                                                        |
                                     +------------------+------------------+
                                     |                  |                  |
                                API Executor      Simulator Executor   External Runners
                                     |                  |                  |
                                     +------------------+------------------+
                                                        |
                                                  Result Collector
                                                        |
                                                    PostgreSQL
```

## 2.4. Deployment Architecture

تمام اجزای اصلی روی یک سرور و با Docker Compose اجرا می‌شوند.

Containerهای اولیه:

- ntest-web
- ntest-worker
- ntest-db

در صورت نیاز:

- ntest-runner

تعداد Containerها نباید از ابتدا بیش از نیاز واقعی باشد.

Worker می‌تواند از همان Docker Image برنامه اصلی استفاده کند، ولی با Command متفاوت اجرا شود.

---

# 3. Technology Stack

## 3.1. Main Technologies

| Area | Technology |
|---|---|
| Frontend | Next.js |
| Backend | Next.js API / Server |
| Programming Language | TypeScript |
| Database | PostgreSQL |
| UI | Modern Developer Dashboard |
| Styling | Tailwind CSS |
| File Format | YAML |
| File Validation | JSON Schema |
| Containerization | Docker |
| Deployment | Docker Compose |
| Background Execution | Worker |
| Queue | PostgreSQL-backed Queue |
| Version Control | Git |
| Authentication | Independent nTest Authentication |

نسخه دقیق کتابخانه‌ها و Frameworkها هنگام شروع توسعه انتخاب و در فایل Lock ثبت شود.

## 3.2. Database

پیشنهاد اصلی PostgreSQL است.

دلایل:

- پشتیبانی مناسب از عملیات هم‌زمان
- پایداری در ذخیره تاریخچه اجراها
- پشتیبانی از JSON
- مناسب برای سیستم چندکاربره
- امکان استفاده از دیتابیس برای صف اجرای اولیه

Redis در MVP موردنیاز نیست.

در صورت افزایش حجم اجراها یا نیاز به قابلیت‌های پیشرفته Queue، استفاده از Redis در آینده بررسی شود.

## 3.3. Frontend and Backend

Next.js مسئول هر دو بخش Frontend و Backend است.

Backend مسئول موارد زیر است:

- Authentication
- Authorization
- Environment Resolution
- Definition Discovery
- Definition Validation
- Execution Management
- Execution Scheduling
- Results Management
- History Management
- Git Synchronization

Frontend نباید مستقیماً به PostgreSQL یا Worker دسترسی داشته باشد.

تمام عملیات باید از طریق Backend کنترل شوند.

## 3.4. Worker

اجرای تست‌ها نباید در چرخه درخواست HTTP انجام شود.

Backend فقط درخواست اجرا را ثبت می‌کند و آن را در Queue قرار می‌دهد.

Worker مسئول دریافت و اجرای Jobها است.

Worker باید بتواند:

- Job جدید دریافت کند.
- وضعیت اجرای Job را ثبت کند.
- Stepهای Definition را اجرا کند.
- خروجی هر Step را ذخیره کند.
- خطاها را مدیریت کند.
- وضعیت نهایی را ثبت کند.
- اجرای طولانی‌مدت را مدیریت کند.

در MVP، Worker می‌تواند از همان Codebase و Docker Image برنامه Next.js استفاده کند.

---

# 4. User Authentication and Access

## 4.1. Independent Authentication

nTest دارای سیستم Login مستقل است.

از سیستم Authentication خود Neurofy استفاده نمی‌کند.

کاربران باید بتوانند با حساب کاربری nTest وارد شوند.

## 4.2. User Roles

در MVP سیستم Role-Based Access Control نیاز نیست.

تمام کاربران nTest از نظر قابلیت‌های برنامه دسترسی یکسان دارند.

تنها تفاوت کاربران، محیط‌هایی است که اجازه دسترسی به آن‌ها دارند.

## 4.3. Environment Access

برای هر کاربر سه مجوز مستقل در نظر گرفته می‌شود:

- Develop
- Demo
- Production

در آینده احتمال اضافه‌شدن Test وجود دارد.

نمونه:

```text
User A:
- Develop: Allowed
- Demo: Allowed
- Production: Denied

User B:
- Develop: Allowed
- Demo: Denied
- Production: Allowed
```

کاربر می‌تواند محیط موردنظر را انتخاب کند.

محیط‌های غیرمجاز می‌توانند در فهرست انتخاب باقی بمانند، ولی انتخاب آن‌ها باید با خطای Access Denied مواجه شود.

مخفی‌کردن گزینه‌های غیرمجاز در UI اختیاری است؛ کنترل اصلی باید در Backend انجام شود.

## 4.4. Authentication Requirements

موارد لازم:

- Login
- Logout
- Password Hashing
- Session Management
- Password Change
- User Management
- Active / Disabled User Status

پیشنهاد:

از Session مبتنی بر Cookie امن استفاده شود.

Cookie باید حداقل ویژگی‌های زیر را داشته باشد:

- HttpOnly
- Secure در محیط HTTPS
- SameSite مناسب
- محدودیت عمر Session

Passwordها نباید به‌صورت Plain Text ذخیره شوند.

---

# 5. Environment Management

## 5.1. Supported Environments

محیط‌های فعلی:

1. Develop
2. Demo
3. Production

محیط Test ممکن است در آینده اضافه شود.

ساختار باید اضافه‌کردن محیط جدید را بدون تغییر اساسی در Core امکان‌پذیر کند.

## 5.2. Environment Configuration

اطلاعات هر محیط باید در یک محل مرکزی نگهداری شود.

اطلاعات پیشنهادی:

```yaml
environments:
  develop:
    name: Develop
    frontend_url: https://develop.example.com
    backend_url: https://api-develop.example.com
    mqtt_broker_url: mqtt://develop.example.com

  demo:
    name: Demo
    frontend_url: https://demo.example.com
    backend_url: https://api-demo.example.com
    mqtt_broker_url: mqtt://demo.example.com

  production:
    name: Production
    frontend_url: https://app.example.com
    backend_url: https://api.example.com
    mqtt_broker_url: mqtt://mqtt.example.com
```

این ساختار صرفاً نمونه است.

اطلاعات واقعی و Secretها باید از طریق Configuration امن سرور دریافت شوند.

## 5.3. Environment Selection

محیط انتخاب‌شده باید در بخش بالای رابط کاربری نمایش داده شود.

تمام عملیات اجرایی باید از Environment انتخاب‌شده استفاده کنند.

Backend مسئول Resolve کردن Environment است.

Frontend نباید بتواند با ارسال یک URL دلخواه، محدودیت محیط را دور بزند.

## 5.4. Environment Isolation

هر Execution باید به یک Environment مشخص متصل باشد.

اطلاعات Environment در زمان شروع Execution ثبت شود.

تغییر Environment در UI نباید اجرای در حال انجام را به محیط دیگری منتقل کند.

هر Execution باید Environment خودش را تا پایان حفظ کند.

---

# 6. Production Safety

Production محیط حساس است.

در Production فقط دو بخش زیر قابل دسترسی هستند:

1. System Health
2. Troubleshooting

این دو بخش فقط باید اطلاعات را نمایش دهند و امکان انجام عملیات تغییردهنده نداشته باشند.

## 6.1. Production Restrictions

در Production موارد زیر ممنوع هستند:

- API Test Execution
- Device Simulation
- Mock Activation
- Third-Party Flow Execution
- Data Creation
- Data Update
- Data Deletion
- Retry
- Replay
- Script Execution
- Scheduled Test Execution
- Any Mutation

## 6.2. UI Restrictions

در Production:

- Dashboard کامل نمایش داده نشود.
- بخش Definitions برای اجرای عملیات در دسترس نباشد.
- بخش Executions برای شروع اجرای جدید در دسترس نباشد.
- فقط System Health و Troubleshooting قابل مشاهده باشند.
- محیط انتخاب‌شده نمایش داده شود.
- وضعیت کلی سلامت نمایش داده شود.

## 6.3. Backend Enforcement

محدودیت Production باید در Backend اعمال شود.

مخفی‌کردن گزینه‌ها در Frontend به‌تنهایی کافی نیست.

Backend باید قبل از اجرای هر عملیات بررسی کند:

```text
Selected Environment
        |
        v
Is Production?
        |
   +----+----+
   |         |
  Yes        No
   |         |
Check        Continue
Read-only
Policy
```

تمام APIهای تغییردهنده باید در Production رد شوند.

این محدودیت باید برای موارد زیر نیز اعمال شود:

- Worker
- Scheduled Jobs
- API Trigger
- External Runners
- Nested Definitions

هیچ Definition یا Child Definition نباید بتواند محدودیت Production را دور بزند.

---

# 7. Git Repository Integration

## 7.1. Repository Strategy

تمام کد nTest و Definitionهای آن در یک Git Repository قرار می‌گیرند.

Repository جداگانه‌ای برای Definitionها در نظر گرفته نمی‌شود.

ساختار Repository باید کد برنامه را از فایل‌های Definition جدا کند.

## 7.2. Git as Source of Truth

Git منبع اصلی فایل‌های Definition است.

nTest فقط باید بتواند:

- Repository را بخواند.
- Definitionها را پیدا کند.
- Definitionها را Parse کند.
- Definitionها را Validate کند.
- محتوای آن‌ها را نمایش دهد.
- Definitionها را اجرا کند.

nTest نباید فایل‌های Definition را تغییر دهد یا به Git Push کند.

## 7.3. Suggested Repository Structure

```text
ntest/
│
├── src/
│   ├── app/
│   ├── modules/
│   ├── core/
│   ├── executors/
│   ├── adapters/
│   └── infrastructure/
│
├── definitions/
│   │
│   ├── api-tests/
│   │   ├── assets/
│   │   ├── devices/
│   │   └── services/
│   │
│   ├── scenarios/
│   │   ├── asset-creation/
│   │   └── service-workflow/
│   │
│   ├── device-simulator/
│   │
│   ├── third-party-flow/
│   │
│   ├── mocks/
│   │
│   ├── troubleshooting/
│   │
│   └── system-health/
│
├── scripts/
│
├── schemas/
│
├── docs/
│
├── docker/
│
├── docker-compose.yml
│
├── package.json
│
└── README.md
```

این ساختار پیشنهادی است و در زمان پیاده‌سازی می‌تواند با توجه به نیاز واقعی تغییر کند.

## 7.4. Definition Synchronization

nTest باید بتواند Definitionهای Repository را مجدداً بارگذاری کند.

روش‌های پیشنهادی:

- Sync دستی از UI
- Sync هنگام Startup
- Sync دوره‌ای در صورت نیاز

در زمان Sync:

1. فایل‌های Definition پیدا شوند.
2. فایل‌ها Parse شوند.
3. Schema Validation انجام شود.
4. Dependencyها بررسی شوند.
5. Definition Registry به‌روزرسانی شود.
6. خطاهای Validation ثبت شوند.

Definition نامعتبر نباید اجرا شود.

## 7.5. Git Version Tracking

در زمان شروع Execution باید Git Commit Hash ثبت شود.

همچنین اطلاعات زیر ثبت شوند:

- Definition ID
- Definition Version
- Definition File Path
- Git Commit Hash
- Definition Content Hash
- Environment

هدف این است که بعداً مشخص باشد یک Execution دقیقاً با چه نسخه‌ای از Definition اجرا شده است.

نسخه پیش‌فرض برای اجرای جدید، آخرین نسخه موجود در Repository است.

نسخه دقیق استفاده‌شده باید در Execution ثبت شود.

## 7.6. Git Security

Git Credentials نباید داخل Definitionها ذخیره شوند.

در صورت استفاده از Private Repository، اطلاعات دسترسی باید در Environment Variables یا Secret Storage نگهداری شوند.

---

# 8. Definition-Based Platform

## 8.1. Definition Concept

Definition واحد اصلی تعریف رفتار در nTest است.

هر Definition یک فایل مستقل است.

Definition می‌تواند:

- یک API Test باشد.
- یک Scenario باشد.
- یک Device Simulation باشد.
- یک Mock Configuration باشد.
- یک Troubleshooting Check باشد.
- یک Workflow باشد.
- یک نوع جدید که در آینده به سیستم اضافه می‌شود.

هر Definition باید نوع مشخصی داشته باشد.

## 8.2. Definition Types

انواع اولیه:

| Definition Type | Purpose |
|---|---|
| api-test | اجرای تست در سطح API |
| api-scenario | اجرای مجموعه‌ای از تست‌ها |
| device-simulation | کنترل شبیه‌سازی Device |
| third-party-flow | جایگزینی یا شبیه‌سازی وابستگی بیرونی |
| mock | تعریف Mock برای قابلیت داخلی Neurofy |
| troubleshooting | بررسی وضعیت یا علت مشکل |
| system-health | بررسی سلامت اجزای سیستم |

این فهرست باید قابل توسعه باشد.

اضافه‌کردن Definition Type جدید نباید نیازمند بازنویسی Core باشد.

## 8.3. Definition Manager

Definition Manager مسئول مدیریت Definitionها است.

مسئولیت‌ها:

- Discovery
- Parsing
- Validation
- Metadata Extraction
- Dependency Resolution
- Version Tracking
- Definition Listing
- Definition Detail
- Definition Preview

Definition Manager مسئول اجرای Definition نیست.

اجرای Definition بر عهده Executor مناسب است.

## 8.4. Definition Registry

Registry فهرست Definitionهای شناسایی‌شده را نگهداری می‌کند.

هر Definition باید حداقل اطلاعات زیر را داشته باشد:

- ID
- Name
- Type
- Description
- File Path
- Version
- Inputs
- Outputs
- Dependencies
- Executor
- Validation Status
- Git Commit

Registry می‌تواند در زمان Sync ساخته شود.

اطلاعات اصلی Definition همچنان در Git باقی می‌ماند.

---

# 9. Definition File Standard

## 9.1. File Format

فرمت اصلی Definitionها YAML است.

دلایل:

- خوانایی بهتر نسبت به JSON
- مناسب برای تعریف Workflow
- مناسب برای فایل‌های طولانی
- قابل نگهداری در Git
- قابل استفاده توسط ابزارهای مختلف

برای Validation از JSON Schema استفاده می‌شود.

JSON نیز می‌تواند در آینده به‌عنوان فرمت جایگزین پشتیبانی شود.

## 9.2. General Definition Structure

نمونه ساختار عمومی:

```yaml
kind: api-test
apiVersion: ntest/v1

metadata:
  id: create-asset
  name: Create Asset
  description: Create an asset in Neurofy
  tags:
    - asset
    - api
  version: 1

executor:
  type: api-test

inputs:
  companyId:
    type: string
    required: true
    description: Target Company ID

dependencies: []

steps: []

outputs: {}

execution:
  onFailure: stop
  timeout: 60
```

این ساختار یک قرارداد پیشنهادی اولیه است.

هر Definition Type می‌تواند بخش اختصاصی خودش را نیز داشته باشد.

## 9.3. Required Fields

فیلدهای عمومی:

| Field | Required | Description |
|---|---|---|
| kind | Yes | نوع Definition |
| apiVersion | Yes | نسخه استاندارد Definition |
| metadata.id | Yes | شناسه یکتا |
| metadata.name | Yes | نام نمایشی |
| metadata.description | No | توضیحات |
| metadata.version | No | نسخه Definition |
| executor.type | Yes | Executor موردنیاز |
| inputs | No | ورودی‌ها |
| dependencies | No | وابستگی‌ها |
| steps | Depends | مراحل اجرا |
| outputs | No | خروجی‌ها |
| execution | No | تنظیمات اجرا |

## 9.4. Unique ID

هر Definition باید ID یکتا داشته باشد.

مثال:

```text
create-asset
create-device
create-service
create-asset-and-device
```

ID باید در کل Repository یکتا باشد.

## 9.5. Inputs

Definition می‌تواند ورودی داشته باشد.

هر Input باید مشخصات زیر را داشته باشد:

- Name
- Type
- Required
- Default Value
- Description
- Validation Rules

مثال:

```yaml
inputs:
  companyId:
    type: string
    required: true

  assetName:
    type: string
    required: false
    default: Test Asset
```

## 9.6. Outputs

Definition می‌تواند خروجی تولید کند.

مثال:

```yaml
outputs:
  assetId:
    type: string
    value: "{{ steps.createAsset.outputs.assetId }}"
```

خروجی Definition باید توسط Definition والد قابل استفاده باشد.

## 9.7. Dependencies

Definition می‌تواند به Definitionهای دیگر وابسته باشد.

مثال:

```yaml
dependencies:
  - definition: create-company
  - definition: create-asset
```

وابستگی‌ها باید قبل از Execution بررسی شوند.

وجود Dependency نامعتبر باید باعث خطای Validation شود.

---

# 10. Definition Executor Architecture

## 10.1. Executor Concept

Executor مسئول اجرای یک نوع Definition است.

Definition Manager فقط فایل را می‌شناسد و اعتبارسنجی می‌کند.

Executor مسئول تفسیر رفتار اختصاصی آن Definition است.

## 10.2. Executor Registry

سیستم باید یک Executor Registry داشته باشد.

نمونه:

```text
Executor Registry
│
├── ApiTestExecutor
├── ApiScenarioExecutor
├── DeviceSimulationExecutor
├── ThirdPartyFlowExecutor
├── MockExecutor
├── TroubleshootingExecutor
└── SystemHealthExecutor
```

این فهرست اولیه است.

## 10.3. Extensibility

اضافه‌کردن Definition Type جدید باید از طریق اضافه‌کردن Executor جدید امکان‌پذیر باشد.

Core نباید برای هر Definition Type جدید تغییر اساسی کند.

Executor جدید باید قرارداد عمومی nTest را رعایت کند.

## 10.4. Executor Contract

هر Executor باید حداقل عملیات زیر را پشتیبانی کند:

```typescript
interface DefinitionExecutor {
  type: string;

  validate(definition: unknown): ValidationResult;

  execute(
    definition: Definition,
    context: ExecutionContext
  ): Promise<ExecutionResult>;
}
```

ساختار دقیق Interface در زمان پیاده‌سازی می‌تواند تکمیل شود.

## 10.5. External Executors

برخی Definitionها ممکن است توسط ابزارهای خارجی اجرا شوند.

مثال:

- Selenium
- Playwright
- Bruno
- WireMock
- ابزارهای تخصصی دیگر

در این موارد nTest باید مسئول Orchestration باشد، نه پیاده‌سازی مجدد ابزار خارجی.

کاربر باید بتواند از nTest اجرا را آغاز کند و نتیجه را در همان محیط مشاهده کند.

در صورت نیاز، اجرای ابزار خارجی در Container جداگانه انجام شود.

---

# 11. Reusable Definitions

## 11.1. General Concept

هر Definition که قابلیت Callable داشته باشد، می‌تواند توسط Definition دیگری فراخوانی شود.

این قابلیت نباید فقط به API Test محدود باشد.

مثال:

- Create Asset
- Create Device
- Create Company
- Simulate Device Data
- Activate Mock
- Run Troubleshooting Check

هرکدام می‌توانند در سناریوهای بزرگ‌تر استفاده شوند.

## 11.2. Definition Composition

یک Definition می‌تواند شامل Stepهایی باشد که Definitionهای دیگر را اجرا می‌کنند.

مثال:

```yaml
kind: api-scenario
apiVersion: ntest/v1

metadata:
  id: create-asset-and-device
  name: Create Asset and Device

inputs:
  companyId:
    type: string
    required: true

steps:

  - id: createAsset
    call:
      definition: create-asset
      version: latest
      inputs:
        companyId: "{{ inputs.companyId }}"

  - id: createDevice
    call:
      definition: create-device
      version: latest
      inputs:
        assetId: "{{ steps.createAsset.outputs.assetId }}"
```

## 11.3. Shared Execution Context

Definition والد و فرزند از یک Execution Context مشترک استفاده می‌کنند.

موارد مشترک:

- Environment
- Execution ID
- Parent Execution ID
- Correlation ID
- Runtime Resources
- Execution Metadata

اما دسترسی به Inputs و Outputs باید صریح و کنترل‌شده باشد.

Child Definition نباید بدون قرارداد مشخص به تمام متغیرهای داخلی Parent دسترسی داشته باشد.

## 11.4. Parent and Child Execution

هر Definition فراخوانی‌شده باید Execution Record مستقل داشته باشد.

رابطه:

```text
Parent Execution
       |
       +---- Child Execution A
       |
       +---- Child Execution B
       |
       +---- Child Execution C
```

اطلاعات زیر باید ثبت شوند:

- Parent Execution ID
- Child Execution ID
- Definition ID
- Definition Version
- Inputs
- Outputs
- Status
- Start Time
- End Time

## 11.5. Version Strategy

نسخه پیش‌فرض Definition برای اجرای جدید، Latest است.

اما در زمان شروع Execution باید نسخه دقیق Child Definition ثبت شود.

در نتیجه تغییر Definition در Git نباید باعث تغییر اطلاعات اجرای قبلی شود.

## 11.6. Error Handling

اگر Child Definition شکست بخورد، رفتار Parent باید مشخص باشد.

سیاست‌های پیشنهادی:

```yaml
onFailure: stop
```

یا:

```yaml
onFailure: continue
```

این سیاست می‌تواند برای هر Step تنظیم شود.

## 11.7. Cycle Prevention

فراخوانی بازگشتی و چرخه Dependency باید کنترل شود.

مثال نامعتبر:

```text
Definition A
    |
    v
Definition B
    |
    v
Definition C
    |
    v
Definition A
```

سیستم باید قبل از اجرا این چرخه را تشخیص دهد.

همچنین محدودیت عمق فراخوانی Definitionها باید وجود داشته باشد.

---

# 12. Execution Context

## 12.1. Execution Context Definition

Execution Context محیطی است که در طول اجرای یک Definition و Child Definitionهای آن استفاده می‌شود.

اطلاعات پیشنهادی:

```typescript
interface ExecutionContext {
  executionId: string;
  parentExecutionId?: string;

  environmentId: string;

  correlationId: string;

  inputs: Record<string, unknown>;

  outputs: Record<string, unknown>;

  variables: Record<string, unknown>;

  startedAt: string;
}
```

این ساختار اولیه است.

## 12.2. Context Rules

- Parent و Child محیط اجرایی یکسان دارند.
- Environment در طول Execution ثابت است.
- Inputs و Outputs باید صریح باشند.
- هر Child Execution تاریخچه مستقل دارد.
- اطلاعات حساس نباید در Logها نمایش داده شوند.
- Definition نباید بتواند محدودیت‌های امنیتی Environment را دور بزند.

---

# 13. Step Execution Model

## 13.1. Step Structure

هر Definition می‌تواند شامل چند Step باشد.

هر Step باید ID یکتا داشته باشد.

نمونه:

```yaml
steps:

  - id: createAsset
    action: http.request

  - id: verifyAsset
    action: assert

  - id: createDevice
    call:
      definition: create-device
```

## 13.2. Step Types

نمونه Stepها:

- HTTP Request
- Assertion
- Definition Call
- Delay
- Script
- External Tool
- Simulator Command
- Mock Command

این فهرست قابل توسعه است.

## 13.3. Step Failure Policy

برای هر Step باید امکان تعیین رفتار هنگام شکست وجود داشته باشد.

مقادیر اولیه:

- stop
- continue

نمونه:

```yaml
steps:

  - id: createAsset
    action: http.request
    onFailure: stop

  - id: optionalCheck
    action: assert
    onFailure: continue
```

## 13.4. Timeout

برای Step و کل Execution باید Timeout قابل تنظیم باشد.

در صورت پایان زمان:

- Step باید Failed یا Timed Out شود.
- وضعیت Execution به‌روزرسانی شود.
- عملیات قابل توقف باید Stop شوند.
- اطلاعات خطا ذخیره شود.

## 13.5. Parallel Execution

اجرای موازی Stepها در MVP ضروری نیست.

ساختار باید امکان اضافه‌شدن آن در آینده را داشته باشد.

---

# 14. Execution Management

## 14.1. Execution Modes

سه روش اجرای اصلی:

1. Manual
2. Scheduled
3. API Trigger

## 14.2. Manual Execution

کاربر از UI یک Definition را انتخاب می‌کند و اجرای آن را آغاز می‌کند.

مراحل:

1. انتخاب Environment
2. انتخاب Definition
3. نمایش Inputs
4. اعتبارسنجی Inputs
5. بررسی Production Restrictions
6. ایجاد Execution
7. قرار دادن Job در Queue
8. اجرای Worker
9. نمایش Result

## 14.3. Scheduled Execution

در آینده، امکان اجرای زمان‌بندی‌شده وجود دارد.

Scheduler باید بتواند Definition مشخصی را در زمان مشخص اجرا کند.

اطلاعات لازم:

- Definition ID
- Environment
- Schedule
- Inputs
- Enabled / Disabled
- Last Execution
- Next Execution

در MVP می‌توان زیرساخت را ساده نگه داشت و قابلیت Scheduling را مرحله بعد تکمیل کرد.

## 14.4. API Trigger

امکان شروع Execution از طریق API وجود داشته باشد.

نمونه مفهومی:

```http
POST /api/executions
```

Request:

```json
{
  "definitionId": "create-asset",
  "environment": "develop",
  "inputs": {
    "companyId": "123"
  }
}
```

API باید Authentication داشته باشد.

API Trigger نیز باید محدودیت Environment را رعایت کند.

## 14.5. Execution Status

وضعیت‌های پیشنهادی:

- queued
- running
- passed
- failed
- cancelled
- timed_out

در صورت نیاز می‌توان وضعیت‌های دیگری اضافه کرد.

## 14.6. Execution Cancellation

کاربر باید بتواند Execution در حال اجرا را متوقف کند.

در زمان Cancel:

- وضعیت Execution تغییر کند.
- Worker سیگنال توقف دریافت کند.
- Stepهای بعدی اجرا نشوند.
- ابزارهای خارجی در صورت امکان متوقف شوند.
- منابع Runtime آزاد شوند.

لغو Execution نباید باعث باقی‌ماندن Processهای بدون کنترل شود.

---

# 15. Execution Queue and Worker

## 15.1. Queue

در MVP از PostgreSQL برای نگهداری Job Queue استفاده شود.

Redis لازم نیست.

## 15.2. Queue Responsibilities

- ذخیره Jobهای جدید
- جلوگیری از دریافت هم‌زمان یک Job توسط چند Worker
- مدیریت وضعیت Job
- نگهداری زمان ایجاد و شروع
- ثبت خطا
- امکان Retry محدود برای خطاهای زیرساختی

Retry مربوط به اجرای یک Step با Retry زیرساختی Worker یکسان نیست.

سیاست Retry باید مشخص باشد.

## 15.3. Worker Lifecycle

```text
Worker Starts
     |
     v
Find Available Job
     |
     v
Lock Job
     |
     v
Load Definition
     |
     v
Resolve Environment
     |
     v
Create Execution Context
     |
     v
Execute Steps
     |
     v
Collect Results
     |
     v
Update Execution Status
     |
     v
Release Resources
     |
     v
Find Next Job
```

## 15.4. Long-Running Jobs

برای Simulation یا سایر عملیات طولانی:

- Worker باید وضعیت اجرا را به‌صورت دوره‌ای به‌روزرسانی کند.
- امکان Stop وجود داشته باشد.
- Heartbeat ثبت شود.
- Jobهای متوقف‌شده یا Workerهای ازکارافتاده قابل شناسایی باشند.

---

# 16. Main Application Modules

## 16.1. Main Navigation

منوی اصلی:

1. Dashboard
2. Testing
   - API Testing
   - Selenium / UI Testing (Future)
3. Definitions
4. Device Simulator
5. Third-Party Flow
6. Mock System
7. System Health
8. Troubleshooting
9. Executions
10. Settings

این ساختار پیشنهادی است.

برخی صفحات می‌توانند از Definitionهای مشترک استفاده کنند.

## 16.2. Definitions

هدف:

نمایش تمام Definitionهای موجود در Git Repository.

قابلیت‌ها:

- مشاهده فهرست
- جستجو
- فیلتر بر اساس Type
- مشاهده جزئیات
- مشاهده محتوای فایل
- مشاهده Inputs و Outputs
- مشاهده Dependencies
- مشاهده Executor
- مشاهده Validation Status
- مشاهده Git Version
- مشاهده Definitionهای وابسته

قابلیت ویرایش فایل در nTest وجود ندارد.

## 16.3. Testing

Testing شامل دو بخش منطقی است:

### API Testing

در MVP پیاده‌سازی می‌شود.

قابلیت‌ها:

- اجرای API Test
- اجرای API Scenario
- تعریف Request
- تعریف Assertions
- استفاده از Variables
- استفاده از Outputs
- فراخوانی Definitionهای دیگر
- اجرای Test Suite
- مشاهده نتایج
- مشاهده Response
- مشاهده زمان پاسخ

### Selenium / UI Testing

در MVP اولویت ندارد.

در آینده می‌تواند از Selenium یا Playwright استفاده کند.

سناریوهای UI Testing مستقل از API Scenarioها باقی می‌مانند، ولی هر دو می‌توانند از Definition Composition استفاده کنند.

## 16.4. Device Simulator

Device Simulator برای تولید داده شبیه‌سازی‌شده از طرف یک Device استفاده می‌شود.

نکته مهم:

در MVP هر Simulation فقط یک Device را شبیه‌سازی می‌کند.

این بخش برای شبیه‌سازی مستقیم Sensor طراحی نشده است.

### Capabilities

- ارسال دستی داده
- ارسال Batch
- تولید داده تصادفی
- تولید داده هوشمند
- اجرای دوره‌ای
- اجرای Background
- Pause
- Resume
- Stop
- تعیین تعداد پیام
- تعیین مدت زمان
- مشاهده وضعیت اجرا
- مشاهده تاریخچه
- تعریف سناریوهای Simulation از طریق Definition

تولید داده هوشمند در اولویت بعدی قرار دارد.

### MQTT

nTest نباید MQTT Simulator مستقل بسازد.

یک MQTT Simulator جداگانه وجود دارد که API در اختیار nTest قرار می‌دهد.

Device Simulator در nTest باید از طریق Adapter به API آن سیستم متصل شود.

این Adapter باید بتواند:

- Simulation را شروع کند.
- وضعیت Simulation را دریافت کند.
- Simulation را متوقف کند.
- در صورت پشتیبانی، Pause و Resume انجام دهد.
- نتیجه و خطاها را دریافت کند.

### Data Ingestion

داده شبیه‌سازی‌شده باید از مسیر واقعی ورود داده Neurofy عبور کند.

مسیر:

```text
Device Simulator
       |
       v
External MQTT Simulator API
       |
       v
MQTT Broker
       |
       v
Neurofy Gateway Engine
       |
       v
Device Log
       |
       v
Decode / Process
       |
       v
Relevant Neurofy Entity
```

Simulator نباید مستقیماً در Entityهای Neurofy داده بنویسد یا Gateway Engine را دور بزند.

## 16.5. Third-Party Flow

هدف:

شبیه‌سازی یا جایگزین‌کردن وابستگی‌های Neurofy به سرویس‌ها و ابزارهای بیرونی.

گاهی یک فرایند Neurofy به یک سرویس یا ابزار خارجی نیاز دارد، اما آن سرویس در دسترس نیست یا اجرای واقعی آن زمان‌بر است.

Third-Party Flow باید امکان اجرای جایگزین کنترل‌شده را فراهم کند.

### Responsibilities

- شناسایی مراحل وابسته به سرویس خارجی
- اجرای رفتار شبیه‌سازی‌شده
- جایگزینی مرحله واقعی با مرحله Mock یا Skip
- فراهم‌کردن خروجی مورد انتظار برای ادامه فرایند
- ثبت وضعیت و نتیجه عملیات

### Important Rule

Third-Party Flow برای تست‌کردن خود سرویس خارجی نیست.

هدف آن فراهم‌کردن جایگزین برای وابستگی خارجی است.

این قابلیت باید امکان استفاده در Workflowهای دیگر را نیز داشته باشد.

## 16.6. Mock System

Mock System برای شبیه‌سازی APIها یا قابلیت‌های داخلی Neurofy است که هنوز آماده یا پیاده‌سازی نشده‌اند.

تفاوت اصلی:

- Third-Party Flow: وابستگی به سیستم‌ها و ابزارهای بیرونی
- Mock System: قابلیت‌های داخلی Neurofy که هنوز آماده نیستند

### MVP Scope

شروع با Mock API کافی است.

قابلیت‌های اولیه:

- تعریف Mock
- تعیین Endpoint
- تعیین Method
- تعیین Response
- تعیین Status Code
- تعیین Delay
- تعیین Error Response
- Enable / Disable
- مشاهده Requestها
- مشاهده Responseها
- پاک‌کردن داده‌های Mock در صورت نیاز

پشتیبانی از Email، SMS و Webhook Mock می‌تواند در مراحل بعد اضافه شود.

## 16.7. System Health

System Health نمای کلی سلامت اجزای Neurofy است.

این بخش باید تمام وضعیت‌های مهم سیستم را در یک محل نمایش دهد.

موارد پیشنهادی:

- Backend Availability
- Frontend Availability
- API Availability
- Database Connectivity
- MQTT Broker Status
- Gateway Engine Status
- Device Health
- Device Lifecycle
- Queue Status
- Job Processing
- Scheduled Job Status
- Notification Dispatch
- External Service Availability
- Latest Deployment Version
- Commit Hash
- Last Successful Health Check

مواردی که در MVP پیاده‌سازی می‌شوند باید بر اساس APIها و اطلاعات واقعی Neurofy تعیین شوند.

System Health باید Global باشد.

هدف آن ارائه وضعیت کلی است، نه تشخیص عمیق علت یک مشکل خاص.

## 16.8. Troubleshooting

Troubleshooting برای بررسی عمیق یک مشکل مشخص است.

موارد پیشنهادی:

- Device Troubleshooting
- Asset Troubleshooting
- Truck Troubleshooting
- Service Troubleshooting
- Notification Troubleshooting
- Routing Troubleshooting
- Event / Alert Troubleshooting
- Message Trace
- Decoder Preview
- Duplicate Message Detection
- Out-of-Order Message Detection
- Callback Processing
- Service Read Diagnosis
- Historical Data Inspection

در Troubleshooting باید امکان مشاهده اطلاعات مرتبط و دنبال‌کردن مسیر پردازش وجود داشته باشد.

Decoder Preview نباید بدون درخواست صریح کاربر داده اصلی را تغییر دهد.

در Production تمام عملیات Troubleshooting فقط Read-only هستند.

---

# 17. Execution History and Results

## 17.1. General History

تمام اجراها باید در یک محل مشترک ثبت شوند.

History نباید فقط به API Testing محدود باشد.

هر Executor باید بتواند نتیجه را با فرمت استاندارد به Result Collector تحویل دهد.

## 17.2. History Information

برای هر Execution:

- Execution ID
- Definition ID
- Definition Name
- Definition Type
- Environment
- User
- Status
- Start Time
- End Time
- Duration
- Git Commit
- Definition Version
- Inputs
- Outputs
- Error Summary

## 17.3. Step History

برای هر Step:

- Step ID
- Step Name
- Status
- Start Time
- End Time
- Duration
- Input
- Output
- Error
- Logs

## 17.4. Parent / Child History

در صورت استفاده از Reusable Definitions:

- Parent Execution
- Child Executions
- Execution Tree
- Child Inputs
- Child Outputs
- Child Status

باید قابل مشاهده باشند.

## 17.5. Retention

در حال حاضر محدودیت زمانی برای نگهداری Execution History در نظر گرفته نشده است.

اطلاعات باید بدون حذف خودکار نگهداری شوند.

با این حال برای جلوگیری از رشد نامحدود فایل‌های حجیم، Logها و Artifactها باید امکان سیاست نگهداری جداگانه داشته باشند.

---

# 18. Dashboard

## 18.1. Dashboard Purpose

Dashboard باید نمای سریع و کاربردی از وضعیت nTest و محیط انتخاب‌شده ارائه دهد.

## 18.2. Dashboard Components

- Selected Environment
- Overall System Health
- Latest Executions
- Failed Executions
- Running Executions
- Active Simulations
- Recent Troubleshooting Reports
- Definition Validation Errors

## 18.3. Production Dashboard

در Production داشبورد کامل نمایش داده نمی‌شود.

فقط موارد زیر در Header یا نمای محدود قابل مشاهده هستند:

- Selected Environment
- Overall System Health

صفحات System Health و Troubleshooting در Production فعال می‌مانند.

---

# 19. UI / UX Requirements

## 19.1. Design Direction

ظاهر برنامه باید مدرن، ساده و شبیه ابزارهای توسعه‌دهندگان باشد.

ویژگی‌ها:

- Clean Dashboard
- Dark / Light Theme
- Sidebar Navigation
- Top Environment Selector
- Tables
- Search
- Filters
- Status Indicators
- Execution Timeline
- Code Viewer
- YAML Syntax Highlighting

## 19.2. Main Layout

```text
+------------------------------------------------------------+
| nTest                     Environment: DEVELOP    User     |
+------------------+-----------------------------------------+
|                  |                                         |
| Dashboard        |             Main Content                |
|                  |                                         |
| Testing          |                                         |
|  - API Testing   |                                         |
|  - UI Testing    |                                         |
|                  |                                         |
| Definitions      |                                         |
|                  |                                         |
| Device Simulator|                                         |
|                  |                                         |
| Third-Party Flow|                                         |
|                  |                                         |
| Mock System      |                                         |
|                  |                                         |
| System Health    |                                         |
|                  |                                         |
| Troubleshooting  |                                         |
|                  |                                         |
| Executions       |                                         |
|                  |                                         |
| Settings         |                                         |
|                  |                                         |
+------------------+-----------------------------------------+
```

## 19.3. Definition List Page

```text
+------------------------------------------------------------+
| Definitions                                                |
+------------------------------------------------------------+
| Search...              Type: All          Validation: All |
+------------------------------------------------------------+
| ID                  Type            Version     Status      |
|------------------------------------------------------------|
| create-asset        API Test        1           Valid       |
| create-device       API Test        1           Valid       |
| asset-workflow      Scenario        2           Valid       |
| device-simulation   Simulator       1           Valid       |
+------------------------------------------------------------+
```

## 19.4. Definition Detail Page

```text
+------------------------------------------------------------+
| Create Asset                                               |
+------------------------------------------------------------+
| Type: API Test                                              |
| Version: 1                                                  |
| Status: Valid                                               |
| Git Commit: abc123                                          |
+------------------------------------------------------------+
| Description                                                 |
| Inputs                                                      |
| Outputs                                                     |
| Dependencies                                                |
| Executor                                                    |
+------------------------------------------------------------+
| Definition File                                             |
|                                                            |
| YAML Content Viewer                                         |
|                                                            |
+------------------------------------------------------------+
| [Run]                                                       |
+------------------------------------------------------------+
```

فایل فقط قابل مشاهده است.

امکان Edit وجود ندارد.

## 19.5. Execution Detail Page

```text
+------------------------------------------------------------+
| Execution #12345                                            |
+------------------------------------------------------------+
| Definition: Create Asset                                    |
| Environment: Develop                                        |
| Status: Failed                                               |
| Duration: 12 seconds                                        |
+------------------------------------------------------------+
| Steps                                                      |
|                                                            |
| 1. Create Asset           Passed                            |
| 2. Verify Asset           Failed                            |
| 3. Create Device          Skipped                            |
+------------------------------------------------------------+
| Logs                                                       |
| Inputs                                                     |
| Outputs                                                    |
| Error Details                                              |
+------------------------------------------------------------+
```

---

# 20. API Design

APIهای داخلی nTest باید ساختار مشخص و یکپارچه داشته باشند.

مسیرهای پیشنهادی:

## 20.1. Authentication

```text
POST   /api/auth/login
POST   /api/auth/logout
GET    /api/auth/me
POST   /api/auth/change-password
```

## 20.2. Users

```text
GET    /api/users
POST   /api/users
GET    /api/users/:id
PATCH  /api/users/:id
DELETE /api/users/:id
```

## 20.3. Environments

```text
GET    /api/environments
GET    /api/environments/:id
POST   /api/environments/:id/select
GET    /api/environments/:id/health
```

## 20.4. Definitions

```text
GET    /api/definitions
GET    /api/definitions/:id
GET    /api/definitions/:id/content
GET    /api/definitions/:id/dependencies
POST   /api/definitions/sync
POST   /api/definitions/:id/validate
```

هیچ Endpoint برای ویرایش Definition وجود ندارد.

## 20.5. Executions

```text
GET    /api/executions
POST   /api/executions
GET    /api/executions/:id
POST   /api/executions/:id/cancel
GET    /api/executions/:id/logs
GET    /api/executions/:id/steps
GET    /api/executions/:id/children
```

## 20.6. Device Simulator

```text
GET    /api/simulations
POST   /api/simulations
GET    /api/simulations/:id
POST   /api/simulations/:id/pause
POST   /api/simulations/:id/resume
POST   /api/simulations/:id/stop
```

## 20.7. System Health

```text
GET    /api/system-health
GET    /api/system-health/components
GET    /api/system-health/history
```

## 20.8. Troubleshooting

```text
GET    /api/troubleshooting
POST   /api/troubleshooting/run
GET    /api/troubleshooting/:id
```

تمام Endpointها باید Authentication و Environment Access را بررسی کنند.

---

# 21. Suggested Database Model

اطلاعات Definitionها در Git نگهداری می‌شوند.

Database مسئول نگهداری اطلاعات عملیاتی nTest است.

## 21.1. users

```text
id
email
password_hash
name
status
created_at
updated_at
```

## 21.2. user_environment_access

```text
id
user_id
environment_id
created_at
```

این جدول مشخص می‌کند هر کاربر به کدام Environment دسترسی دارد.

## 21.3. environments

```text
id
key
name
status
created_at
updated_at
```

اطلاعات حساس و URLهای واقعی محیط‌ها باید از Configuration امن دریافت شوند.

## 21.4. sessions

```text
id
user_id
token_hash
expires_at
created_at
```

## 21.5. executions

```text
id
definition_id
definition_type
environment_id
user_id
parent_execution_id
correlation_id
git_commit
definition_version
definition_hash
status
inputs
outputs
error_summary
started_at
finished_at
created_at
```

## 21.6. execution_steps

```text
id
execution_id
step_id
step_name
status
inputs
outputs
error
started_at
finished_at
duration
```

## 21.7. execution_logs

```text
id
execution_id
step_execution_id
level
message
metadata
created_at
```

## 21.8. execution_jobs

```text
id
execution_id
status
priority
attempts
available_at
locked_at
locked_by
error
created_at
updated_at
```

این جدول می‌تواند Queue اولیه Worker را تأمین کند.

## 21.9. schedules

```text
id
definition_id
environment_id
inputs
cron_expression
enabled
last_execution_at
next_execution_at
created_at
updated_at
```

## 21.10. execution_artifacts

در صورت نیاز برای نگهداری فایل‌های خروجی:

```text
id
execution_id
file_name
storage_path
mime_type
size
created_at
```

فایل‌های بزرگ نباید مستقیماً در execution_logs ذخیره شوند.

---

# 22. Security Requirements

## 22.1. General Security

- تمام APIها باید Authentication داشته باشند.
- Environment Access باید در Backend بررسی شود.
- Production Restrictions باید در Backend اعمال شوند.
- Secretها نباید در Git Definitionها ذخیره شوند.
- Secretها نباید در Logها نمایش داده شوند.
- ورودی Definitionها باید Validate شود.
- اجرای Script باید کنترل‌شده باشد.
- دسترسی شبکه Runner باید محدود و قابل کنترل باشد.

## 22.2. Script Execution

اجرای Script دلخواه ریسک امنیتی دارد.

بنابراین:

- Scriptها نباید مستقیماً در Process اصلی Next.js اجرا شوند.
- در صورت نیاز از Container جداگانه استفاده شود.
- CPU و Memory محدود شوند.
- Timeout اجباری باشد.
- دسترسی فایل محدود باشد.
- دسترسی شبکه کنترل شود.
- Secretهای غیرضروری در اختیار Script قرار نگیرند.

## 22.3. Trusted Repository

چون Definitionها در همان Repository کد برنامه هستند، Repository باید منبع مورداعتماد تلقی شود.

با این حال هر Script همچنان باید در Runtime کنترل‌شده اجرا شود.

---

# 23. External Tool Integration

nTest نباید قابلیت تمام ابزارهای خارجی را دوباره پیاده‌سازی کند.

هدف، ایجاد یک لایه یکپارچه برای استفاده از آن‌هاست.

## 23.1. External Tool Adapter

هر ابزار خارجی از طریق Adapter مناسب در دسترس nTest قرار می‌گیرد.

نمونه:

```text
nTest
  |
  +-- Playwright Adapter
  |
  +-- Selenium Adapter
  |
  +-- Bruno Adapter
  |
  +-- WireMock Adapter
  |
  +-- Device Simulator API Adapter
```

این موارد گزینه‌های قابل بررسی هستند، نه الزام استفاده از همه آن‌ها.

## 23.2. Tool Execution

برای اجرای ابزار خارجی:

1. Definition شناسایی شود.
2. Adapter مناسب انتخاب شود.
3. ورودی‌ها آماده شوند.
4. Runtime مناسب راه‌اندازی شود.
5. ابزار اجرا شود.
6. نتیجه جمع‌آوری شود.
7. نتیجه به فرمت استاندارد nTest تبدیل شود.
8. Execution History ثبت شود.

## 23.3. User Experience

کاربر نباید مجبور باشد برای عملیات معمول بین چند ابزار جابه‌جا شود.

حتی اگر اجرای واقعی توسط ابزار خارجی انجام شود، آغاز اجرا و مشاهده نتیجه باید تا حد ممکن از داخل nTest امکان‌پذیر باشد.

در مواردی که رابط اختصاصی ابزار خارجی ضروری است، nTest می‌تواند کاربر را به آن ابزار هدایت کند.

---

# 24. Logging and Monitoring

## 24.1. Application Logs

لاگ‌های برنامه باید شامل موارد زیر باشند:

- Timestamp
- Level
- Module
- Message
- Correlation ID
- Execution ID
- User ID در صورت نیاز

## 24.2. Execution Logs

Logهای هر Execution باید از Logهای عمومی برنامه جدا باشند.

کاربر باید بتواند Logهای مربوط به یک Execution را مشاهده کند.

## 24.3. Sensitive Data

اطلاعات زیر نباید بدون Masking در Log ذخیره شوند:

- Password
- Access Token
- API Key
- Secret
- Session Token

## 24.4. Worker Monitoring

Worker باید Heartbeat داشته باشد.

در صورت ازکارافتادن Worker، Jobهای Lockشده نباید برای همیشه در وضعیت Running باقی بمانند.

---

# 25. Docker Deployment

## 25.1. Deployment Target

یک سرور با Docker Compose.

## 25.2. Initial Services

```yaml
services:

  web:
    build: .
    command: npm run start
    ports:
      - "3000:3000"
    depends_on:
      - db

  worker:
    build: .
    command: npm run worker
    depends_on:
      - db

  db:
    image: postgres
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

این فایل نمونه اولیه است و باید در پیاده‌سازی نهایی موارد امنیتی، Health Check، Environment Variables و نسخه ثابت Imageها تکمیل شوند.

## 25.3. Environment Variables

نمونه:

```text
DATABASE_URL=
SESSION_SECRET=

GIT_REPOSITORY_URL=
GIT_BRANCH=

DEVELOP_FRONTEND_URL=
DEVELOP_BACKEND_URL=

DEMO_FRONTEND_URL=
DEMO_BACKEND_URL=

PRODUCTION_FRONTEND_URL=
PRODUCTION_BACKEND_URL=

SIMULATOR_API_URL=
```

اطلاعات حساس باید در Secretهای سرور نگهداری شوند.

## 25.4. Persistence

داده‌های PostgreSQL باید در Docker Volume پایدار ذخیره شوند.

برای Definitionها، Git Repository منبع اصلی است.

برای Execution History و اطلاعات عملیاتی، Backup دیتابیس لازم است.

---

# 26. MVP Scope and Priorities

هدف MVP این است که یک نسخه قابل استفاده و ساده از nTest ساخته شود.

## P0 - Core Platform

- Next.js Application
- PostgreSQL
- Independent Login
- User Management
- Environment Management
- Environment Access
- Production Restrictions
- Git Repository Integration
- Definition Discovery
- YAML Parsing
- Definition Validation
- Definition Registry
- Definition Detail Viewer
- Executor Registry
- Execution Manager
- PostgreSQL Queue
- Worker
- Execution History
- Parent / Child Execution
- Shared Execution Context
- API Testing
- API Scenario Execution
- Reusable Definitions
- Inputs / Outputs
- Step Failure Policies
- Basic Dashboard
- Basic System Health

## P0 - Device Simulator

- Integration with Existing Simulator API
- Single Device Simulation
- Manual Execution
- Periodic Execution
- Stop
- Status Monitoring
- Execution History

## P0 - Third-Party Flow

- Basic Definition Support
- Controlled Replacement of External Dependencies
- Simulated Outputs
- Skip / Replace Behavior
- Integration with Other Definitions

## P1 - Additional Capabilities

- Mock System
- Advanced Device Simulation
- Intelligent Data Generation
- Pause / Resume
- Advanced Troubleshooting
- Advanced System Health
- Scheduled Execution
- Advanced Reporting
- Additional External Tool Adapters

## P2 - Future

- Selenium / UI Testing
- Parallel Step Execution
- Advanced Workflow Visualization
- Advanced Dependency Management
- Advanced Retry Policies
- More External Executors
- Advanced Analytics

---

# 27. Acceptance Criteria

## 27.1. Authentication

- User can log in.
- User can log out.
- User can change password.
- Unauthorized users cannot access the application.

## 27.2. Environment

- User can select an Environment.
- Backend validates Environment access.
- Execution uses the selected Environment.
- Execution Environment remains fixed after start.
- Production restrictions cannot be bypassed.

## 27.3. Definitions

- nTest can discover Definition files.
- YAML files can be parsed.
- Invalid files show validation errors.
- Duplicate IDs are detected.
- Definition details can be viewed.
- Definition files cannot be edited in nTest.
- Git Commit is recorded.

## 27.4. Reusable Definitions

- One Definition can call another.
- Inputs are passed explicitly.
- Outputs can be consumed by the parent.
- Parent and Child share Execution Context.
- Parent and Child have separate Execution Records.
- Execution History shows the relationship.
- Circular dependencies are rejected.

## 27.5. Execution

- User can manually execute a Definition.
- Execution is processed by Worker.
- Step results are stored.
- Failure policies work.
- Execution can be cancelled.
- Execution History is available.

## 27.6. Device Simulator

- nTest can communicate with the existing Simulator API.
- Simulation is limited to one Device per Definition in MVP.
- Simulation status is visible.
- Stop is supported.
- Device data uses the actual Neurofy ingestion path.

## 27.7. Production

- Production only exposes System Health and Troubleshooting.
- Both sections are Read-only.
- No execution or mutation can be started.
- Selected Environment and Overall Health remain visible.

---

# 28. Development Roadmap

## Phase 1 - Foundation

1. Initialize Next.js project.
2. Configure PostgreSQL.
3. Configure Docker Compose.
4. Implement Authentication.
5. Implement User Management.
6. Implement Environment Management.
7. Implement Production Restrictions.

## Phase 2 - Definition Platform

1. Define YAML Standard.
2. Create JSON Schema.
3. Implement Git Integration.
4. Implement Definition Discovery.
5. Implement Definition Registry.
6. Implement Definition Viewer.
7. Implement Validation.
8. Implement Executor Registry.

## Phase 3 - Execution Engine

1. Create Execution Data Model.
2. Implement Queue.
3. Implement Worker.
4. Implement Execution Context.
5. Implement Step Runner.
6. Implement Result Collector.
7. Implement Execution History.
8. Implement Parent / Child Execution.

## Phase 4 - API Testing

1. Implement HTTP Request Action.
2. Implement Assertions.
3. Implement Inputs / Outputs.
4. Implement Definition Call.
5. Implement API Scenario Executor.
6. Implement Execution Detail UI.

## Phase 5 - Neurofy Integration

1. Implement Device Simulator Adapter.
2. Implement Third-Party Flow Executor.
3. Implement Mock System.
4. Implement System Health.
5. Implement Troubleshooting.

## Phase 6 - Future Extensions

1. Scheduled Execution
2. Selenium / Playwright
3. Advanced Reporting
4. Advanced Simulation
5. Additional Executors

---

# 29. Important Implementation Rules

1. Do not build Microservices unless a real requirement exists.
2. Do not add Redis in MVP without a demonstrated need.
3. Do not run long tasks inside HTTP requests.
4. Do not execute arbitrary scripts inside the main Next.js process.
5. Do not store Definition content as the source of truth in PostgreSQL.
6. Do not allow editing Definition files inside nTest.
7. Git is the source of truth for Definition files.
8. Every Execution must record the exact Git Commit.
9. Every Execution must have a fixed Environment.
10. Production restrictions must be enforced in Backend.
11. Child Definitions must follow the same security restrictions as Parent Definitions.
12. All Executors must return a standardized result.
13. Every Step must have a unique ID.
14. Definition IDs must be unique.
15. Circular Definition dependencies must be rejected.
16. Inputs and Outputs must be explicit.
17. Parent and Child share Execution Context.
18. Parent and Child maintain separate linked Execution Records.
19. External tools should be integrated through Adapters.
20. Do not reimplement capabilities already provided by suitable external tools.
21. Keep the system easy to understand and maintain.
22. New Definition Types should be addable without redesigning Core.

---

# 30. Open Technical Decisions

The following details are intentionally left open for technical validation during implementation.

They should not block the initial architecture.

1. Final Next.js version.
2. ORM selection.
3. Exact YAML parsing and validation libraries.
4. Exact PostgreSQL Queue implementation.
5. Exact Session implementation.
6. Exact Git synchronization mechanism.
7. Exact external Runner technology.
8. Exact Device Simulator API contract.
9. Exact Mock System implementation.
10. Exact System Health data sources.
11. Exact Troubleshooting integrations.
12. Exact UI automation tool.
13. Exact real-time UI update mechanism.
14. Exact artifact storage strategy.
15. Exact scheduling implementation.

Any decision that materially changes the architecture should be reviewed before implementation.

---

# 31. Final Architecture Summary

nTest is a lightweight, extensible Definition-Based Testing Platform.

Its core is built with Next.js and PostgreSQL and deployed using Docker Compose.

Git is the source of truth for Definition files.

Definition Manager discovers and validates files.

Executor Registry selects the appropriate Executor.

Execution Manager creates and manages executions.

Worker performs long-running operations.

Executors can use internal logic or external tools.

Reusable Definitions allow larger workflows to be composed from smaller reusable units.

Parent and Child Definitions share an Execution Context while keeping explicit Inputs and Outputs and separate linked execution records.

The platform supports multiple Neurofy environments with per-user environment access.

Production is strictly Read-only and limited to System Health and Troubleshooting.

The architecture should remain modular and lightweight, while allowing new Definition Types and Executors to be added in the future.

The primary goal is not to build a complicated testing platform, but to provide a practical and extensible environment that makes development, testing, simulation and troubleshooting of Neurofy easier.

---

**End of Specification**