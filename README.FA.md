<div align="center" dir="rtl">

# ♟️ شطرنج — Polaris Chess

**شطرنج سه‌بعدی کامل با موتور اختصاصی، در یک فایل HTML صددرصد آفلاین.**
**فارسی ⇄ English · بدون نصب · بدون شبکه · بدون ردیابی**

[![offline](https://img.shields.io/badge/offline-100%25-0b7d72)](#privacy-fa)
[![one file](https://img.shields.io/badge/file-one%20HTML-2dd4bf)](#run-fa)
[![i18n](https://img.shields.io/badge/i18n-fa%20%C2%B7%20en-d4a72c)](#features-fa)
[![dependencies](https://img.shields.io/badge/dependencies-0-2ea44f)](#privacy-fa)
[![telemetry](https://img.shields.io/badge/telemetry-none-0b7d72)](#privacy-fa)
[![license](https://img.shields.io/badge/license-Apache--2.0-blue)](LICENSE)

`نسخهٔ ۶ · ۳ مجموعه مهره · ۴ تم صفحه · ۷ کنترل زمانی · حدود ۸۱۹ کیلوبایت`

**[▶ بازی آنلاین](https://polaris-void.github.io/Polaris-Chess/#lang=fa)** ·
**[⬇ دانلود Polaris-Chess.html](https://github.com/Polaris-Void/Polaris-Chess/releases/download/V6/Polaris-Chess.html)** ·
[English](README.md)

<img src="PREVIEW.FA.png" alt="شطرنج سه‌بعدی" width="100%">

</div>

<div dir="rtl">

<a name="features-fa"></a>

## قابلیت‌ها

- **موتور اختصاصی داخل خود فایل** — جست‌وجوی نگامکس آلفا-بتا با عمق تکراری،
  جدول ترنس‌پوزیشن، حرکت‌های قاتل، هیوریستیک تاریخچه، جست‌وجوی سکون و
  افزونهٔ کیش؛ ارزیابی با جدول‌های مکان مهره و فاز پایان‌بازی جدا
- **کتاب گشایش داخلی** — ۱۵ خط گشایش (روی لوپز، ایتالیایی، پتروف، سیسیلی،
  فرانسوی، کاروکان، اسکاندیناوی، گامبی وزیر، اسلاو، نیمزو، شاه‌هندی، لندن،
  انگلیسی، رتی و…) با انتخاب تصادفی در هر شاخه
- **سه سطح دشواری** — آسان، معمولی و سخت (عمق جست‌وجو تا ۶ در پایان‌بازی)،
  به‌همراه بازی دونفره روی یک دستگاه و حتی نبرد ربات با ربات
- **قوانین کامل** — قلعه، آن‌پاسان، ترفیع، کیش، کیش‌ومات، پات، درخواست
  مساوی با تکرار سه‌باره و قانون ۵۰ حرکت، مساوی خودکار با تکرار پنج‌باره و
  قانون ۷۵ حرکت، مهرهٔ ناکافی، تسلیم و پیشنهاد مساوی که ربات خودش قضاوت می‌کند
- **۷ کنترل زمانی** — آزاد بدون ساعت، کلاسیک ۳۰+۰، سریع ۱۰+۵، برق‌آسا ۳+۲ و
  ۵+۰، گلوله‌ای ۱+۰ و ۲+۱، با افزایش زمان و قانون تمام‌شدن وقت
- **سه‌بعدی واقعی** — رندر WebGL با Three.js، نگاشت تن سینمایی ACES،
  نورپردازی چندمنبعی و سایه‌های نرم
- **۳ مجموعه مهره** (کلاسیک، ایرانی، مدرن)، **۴ تم صفحه** (گردو و افرا،
  ابسیدین و عاج، لاجورد و مرمر، یشم و برنج) و **۳ پرداخت مهره** (عاج و
  آبنوس، برنج و گردو، مرمر و سنگ لوح)
- **دوربین آزاد** — چرخش با کشیدن، بزرگ‌نمایی با اسکرول و دو انگشت، دوربین
  خودکار پشت شما یا پشت صاحب نوبت، بازنشانی و چرخاندن نما
- **دوزبانه فارسی/انگلیسی** با اعداد فارسی و فونت وزیرمتن نهفته؛ چیدمان در هر
  دو زبان چپ‌به‌راست و ثابت می‌ماند (متن فارسی داخل جایگاه ثابت خودش راست‌به‌چپ
  خوانده می‌شود و هیچ‌چیز آینه‌ای یا جابه‌جا نمی‌شود)
- **ثبت حرکت‌ها با نماد SAN، کپی PGN و کپی FEN**، مهره‌های گرفته‌شده و برتری
  مهره روی کارت بازیکنان، بازگشت و جلو، سرعت بازی ۰٫۵ تا ۶ برابر
- **صدای رویه‌ای WebAudio**، تمام‌صفحه، راهنمای قوانین و میان‌برها داخل بازی،
  میان‌برهای صفحه‌کلید برای دوربین و کنترل‌های بازی (حرکت‌ها با کلیک/لمس‌اند) و
  پشتیبانی از کاهش حرکت
- **بازی‌تان با بستن صفحه از بین نمی‌رود** — زبان، صندلی‌ها، ظاهر، ساعت‌ها و
  خود وضعیت بازی ذخیره و بازیابی می‌شود

<a name="run-fa"></a>

## اجرا

**آنلاین:** [polaris-void.github.io/Polaris-Chess](https://polaris-void.github.io/Polaris-Chess/#lang=fa) را باز کنید.

**آفلاین:** فایل [`Polaris-Chess.html`](https://github.com/Polaris-Void/Polaris-Chess/releases/download/V6/Polaris-Chess.html)
(یا `index.html` همین ریپو) را دانلود و در هر مرورگر مدرنی باز کنید.
نه نصب، نه سرور، نه شبکه — موتور، فونت و گرافیک همه داخل فایل‌اند.

</div>

<div align="center">
<img src="PREVIEW.FA.png" alt="شطرنج به فارسی" width="49%">
<img src="PREVIEW.png" alt="شطرنج به انگلیسی" width="49%">
</div>

<div dir="rtl">

## روش بازی

شما با **مهرهٔ سیاه** در برابر ربات شروع می‌کنید (در تنظیم مسابقه می‌توانید
طرف‌ها را جابه‌جا کنید). با کشیدن، دور تخته بچرخید، با اسکرول بزرگ‌نمایی
کنید و روی مهره و بعد خانهٔ مقصد کلیک کنید. پیش از شروع، کنترل زمانی و سطح
دشواری را انتخاب کنید یا برای بازی دونفره روی یک دستگاه، حالت دوستانه را بزنید.

<table width="100%" dir="rtl">
<tr><th align="right">کلید</th><th align="right">کار</th></tr>
<tr><td align="right"><code>Space</code> / <code>R</code></td><td align="right">بازنشانی دوربین</td></tr>
<tr><td align="right"><code>Z</code></td><td align="right">چرخاندن صفحه</td></tr>
<tr><td align="right">کلیدهای جهت‌دار</td><td align="right">چرخش و شیب دوربین</td></tr>
<tr><td align="right"><code>+</code> / <code>−</code></td><td align="right">بزرگ‌نمایی</td></tr>
<tr><td align="right"><code>U</code> / <code>Y</code></td><td align="right">بازگشت و جلو</td></tr>
<tr><td align="right"><code>L</code></td><td align="right">ثبت حرکت‌ها</td></tr>
<tr><td align="right"><code>S</code></td><td align="right">سرعت بازی</td></tr>
<tr><td align="right"><code>F</code></td><td align="right">تمام‌صفحه</td></tr>
<tr><td align="right"><code>Esc</code></td><td align="right">بستن پنل‌ها</td></tr>
</table>

<a name="privacy-fa"></a>

## حریم خصوصی

همه‌چیز محلی اجرا می‌شود. سیاست امنیتی سخت‌گیرانهٔ محتوا
(<code>default-src 'none'</code> و <code>connect-src 'none'</code>) دسترسی به
شبکه را ناممکن می‌کند؛ نه ردیابی هست و نه حسابی. تنظیمات و بازی نیمه‌تمام شما
فقط در حافظهٔ محلی مرورگرتان می‌ماند (<code>chess3d.save.v1</code>).

## ساختار پروژه

<table width="100%" dir="rtl">
<tr><th align="right">فایل</th><th align="right">چیست</th></tr>
<tr><td align="right"><code>index.html</code></td><td align="right">کل بازی — موتور، سه‌بعدی، فونت و گرافیک در یک فایل</td></tr>
<tr><td align="right"><code>README.md</code> / <code>README.FA.md</code></td><td align="right">همین سند، انگلیسی و فارسی</td></tr>
<tr><td align="right"><code>PREVIEW.png</code> / <code>PREVIEW.FA.png</code></td><td align="right">اسکرین‌شات از رابط واقعی بازی</td></tr>
<tr><td align="right"><code>LICENSE</code> / <code>SECURITY.md</code></td><td align="right">مجوز آپاچی ۲ و سیاست امنیتی</td></tr>
</table>

## سپاسگزاری

[Three.js](https://threejs.org) نسخهٔ r160 با مجوز MIT و
[وزیرمتن](https://github.com/rastikerdar/vazirmatn) از صابر راستی‌کردار، هر دو
داخل فایل نهفته‌اند. موتور شطرنج و همهٔ گرافیک‌ها اثر اصلی پروژه‌اند.

## مجوز

[آپاچی ۲](LICENSE) · [سیاست امنیتی](SECURITY.md)

</div>
