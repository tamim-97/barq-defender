<div dir="rtl">

<p align="center" dir="rtl">
<img src="docs/banner.png" width="100%" alt="برق ديفندر: تحكّم بحماية Windows Defender بضغطة زر. لويندوز 10 و11."></p>

<p align="center" dir="rtl">
<a href="https://github.com/tamim-97/barq-defender/releases/latest/download/BarqDefender-Setup.exe"><img src="docs/btn-download.png" height="50" alt="حمّل برق ديفندر"></a>
<a href="https://discord.gg/KgVJQ3M3mH"><img src="docs/btn-discord.png" height="50" alt="انضم للديسكورد"></a>
<a href="https://github.com/tamim-97/barq-defender/releases/latest"><img src="docs/btn-new.png" height="50" alt="شنو الجديد بآخر نسخة"></a>
</p>

<p align="center" dir="rtl">التحميل مجاني وبدون مفتاح. يشتغل على ويندوز 10 و11 (64 بت).</p>

<p align="center" dir="rtl">
<a href="https://github.com/tamim-97/barq-defender/releases/latest"><img src="https://img.shields.io/github/v/release/tamim-97/barq-defender?label=%D8%A7%D9%84%D8%A5%D8%B5%D8%AF%D8%A7%D8%B1&color=22c55e&logo=github" alt="آخر نسخة"></a>
<img src="https://img.shields.io/badge/Windows-10%20%7C%2011%20(64--bit)-22c55e" alt="ويندوز 10 و11">
<img src="https://img.shields.io/badge/license-free-22c55e" alt="مجاني">
</p>

<p align="center" dir="rtl"><a href="#install">التثبيت</a> · <a href="#use">الاستخدام</a> · <a href="#tamper">Tamper Protection</a> · <a href="#faq">أسئلة شائعة</a> · <a href="#contact">تواصل</a> · <a href="#english">English</a></p>

**برق ديفندر** يخليك تتحكم بحماية Windows Defender بضغطة زر. تطفّي الحماية وقت ما تحتاج، وترجّعها فوراً، وتبقى مطفّية حتى تشغّلها أنت بنفسك — بواجهة عصرية بهوية منصة tamim.

> ⚠️ إيقاف الحماية يترك جهازك عرضة للبرمجيات الخبيثة. أوقفها عند الحاجة فقط، وأعد تشغيلها بعدها.

<h2 id="install">التثبيت</h2>

1. **[حمّل الملف](https://github.com/tamim-97/barq-defender/releases/latest/download/BarqDefender-Setup.exe)** وشغّله.
2. إذا طلعت شاشة زرقاء من ويندوز، اضغط **More info** وبعدها **Run anyway**. تطلع لأن البرنامج ما عنده توقيع مدفوع.
3. وافق على طلب صلاحية المسؤول، ويفتح البرنامج بحالة الحماية الحالية.

<p align="center" dir="rtl"><img src="docs/shot-on.png" width="760" alt="برق ديفندر: الحماية تعمل"></p>

> حمّل البرنامج من هذه الصفحة بس. إذا وصلك الملف من مكان ثاني، لا تشغله.

<h2 id="use">الاستخدام</h2>

- **المفتاح** الواحد يطفّي ويشغّل الحماية في الوقت الحقيقي والحماية السحابية.
- **تبقى مطفّية:** سياسة نظام تمنع ويندوز من إعادة تشغيل الحماية تلقائياً حتى تضغط أنت **تشغيل**.
- **مؤشر الحالة:** درع ملوّن وحبة حالة يبيّنون فوراً إذا الحماية تعمل أو متوقفة.

<p align="center" dir="rtl"><img src="docs/shot-off.png" width="760" alt="برق ديفندر: الحماية متوقفة"></p>

<h2 id="tamper">Tamper Protection</h2>

Tamper Protection ميزة من مايكروسوفت تمنع أي **برنامج** من تعطيل الحماية — ما تنطفئ إلا **يدوياً** من إعدادات Windows Security. علشان تگدر توقف الحماية من برق ديفندر، لازم يكون Tamper Protection مطفّي.

برق ديفندر يبيّن حالة Tamper Protection، وعنده زر **فتح الإعدادات** يوديك مباشرة لمكان المفتاح.

<p align="center" dir="rtl"><img src="docs/shot-tamper.png" width="760" alt="مؤشر Tamper Protection وزر فتح الإعدادات"></p>

<h2 id="faq">أسئلة شائعة</h2>

<details><summary><b>الحماية ما تنطفئ؟</b></summary>

تأكد إن **Tamper Protection** مطفّي من Windows Security، وبعدها جرّب مرة ثانية. بالبرنامج زر يفتح إعداداته مباشرة.

</details>
<details><summary><b>تبقى مطفّية بعد إعادة التشغيل؟</b></summary>

نعم. سياسة النظام تخليها مطفّية حتى تضغط **تشغيل** بالبرنامج.

</details>
<details><summary><b>شاشة ويندوز الزرقاء وقت التثبيت؟</b></summary>

اضغط **More info** ثم **Run anyway**. تطلع لأن البرنامج ما عنده توقيع رقمي مدفوع. حمّل من أزرار هذه الصفحة بس.

</details>
<details><summary><b>شلون أتأكد إن الملف أصلي؟</b></summary>

افتح PowerShell واكتب:

```powershell
Get-FileHash "$HOME\Downloads\BarqDefender-Setup.exe"
```

وقارن الناتج ويا SHA-256 المكتوب يمّ الملف [بصفحة النسخة](https://github.com/tamim-97/barq-defender/releases/latest).

</details>
<details><summary><b>شلون أحذف البرنامج؟</b></summary>

من إعدادات ويندوز، قسم **التطبيقات**، أو من اختصار **إزالة برق ديفندر** في قائمة ابدأ.

</details>

<h2 id="contact">تواصل ويا المطور</h2>

عندك مشكلة أو تريد إضافة جديدة؟ راسلني وبخدمتك.

- **المطور:** tamim
- **ديسكورد:** [سيرفر tamim](https://discord.gg/KgVJQ3M3mH)
- **الموقع:** https://tamim-development.github.io/barq-defender.html

</div>

---

<h2 id="english">English</h2>

**Barq Defender** lets you control Windows Defender protection with one click. Turn it off when you need to, turn it back on instantly, and it stays off until you turn it on yourself — with a modern UI in the tamim style. For Windows 10 and 11 (64-bit).

<p align="center">
<a href="https://github.com/tamim-97/barq-defender/releases/latest/download/BarqDefender-Setup.exe"><img src="docs/btn-download-en.png" height="50" alt="Download Barq Defender"></a>
<a href="https://discord.gg/KgVJQ3M3mH"><img src="docs/btn-discord-en.png" height="50" alt="Join Discord"></a>
<a href="https://github.com/tamim-97/barq-defender/releases/latest"><img src="docs/btn-new-en.png" height="50" alt="What is new"></a>
</p>

> ⚠️ Turning protection off leaves your device exposed to malware. Only turn it off when you need to, and turn it back on afterwards.

1. Download the installer and run it. If Windows shows a blue warning, choose **More info**, then **Run anyway**. It appears because the app has no paid signature.
2. Approve the administrator prompt. The window opens with the current protection status.
3. Use the switch to turn protection off or on. A system policy keeps it off until you turn it back on.

**Tamper Protection** must be off (from Windows Security) before protection can be turned off — this is a Microsoft safeguard, and the app includes a button that opens its settings.

For help, message on [Discord](https://discord.gg/KgVJQ3M3mH).
