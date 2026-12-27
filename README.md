# LAB 37 — مختبر هندسة التصنيع والتشغيل المتقدم | Manufacturing & Advanced Machining Engineering Lab

مختبر جامعي تفاعلي ضمن **MURTAZA ENGINEERING & TECHNOLOGY LABS** — حسابات حقيقية في المتصفح، ثنائي اللغة عربي RTL/إنجليزي، مع مساعد صابونة AI ولوحة تحكم بـ14 مؤشراً حياً.

An interactive university lab in **MURTAZA ENGINEERING & TECHNOLOGY LABS** — real in-browser calculations, bilingual Arabic RTL/English, with Sabouna AI assistant and a 14-indicator live dashboard.

**المطور مرتضى / Developer Mortada** · Developer: MURTAZA

- 🔗 المعاينة Live preview: https://murtaza-omr.github.io/lab-manufacturing-machining/
- 📦 المستودع Repository: https://github.com/Murtaza-omr/lab-manufacturing-machining
- 🏛️ المنصة الموحدة Unified labs: https://murtaza-omr.github.io/murtaza-engineering-labs/
- 🌐 منصة المطور مرتضى Mortada Platform: https://murtaza-omr.github.io/

## الوحدات | Modules

1. **التشغيل (خراطة/تفريز/ثقب)** — N=1000·Vc/(π·D)، تغذية f·N أو fz·z·N، MRR لكل عملية (خراطة Vc·1000·f·ap، تفريز ae·ap·vf، ثقب (πD²/4)·vf) بـmm³/min، Pc=kc·MRR/60,000,000 kW (kc ثابت مدخل)، عزم، زمن قطع، Ra نظرية f²/(32·rε) للخراطة فقط موسومة، قدرة مدخلة بالكفاءة.
2. **عمر أداة Taylor** — V·T^n=C: عمر عند سرعة، سرعة لعمر مستهدف، قطع لكل حدّ، كلفة أداة وتشغيل لكل قطعة، حساسية مضاعفة السرعة 2^(−1/n). تحقق n∈(0,1).
3. **سماحيات وقدرة عملية** — سلسلة 4 مكوّنات: اسمي، أسوأ حالة ±Σt، RSS ±√Σt² (افتراض استقلال/طبيعية موسوم)، Cp/Cpk وعائد Φ وPPM بافتراض عملية طبيعية مستقرة.
4. **تصنيع إضافي FDM (تقدير موسوم)** — Q=v·w·h، زمن من طول مسار مدخل × عامل تنقّل موسوم، كتلة حجم×كثافة×حشو فعّال مبسّط، طول فتيل، طبقات، كلفة. لا يقرأ G-code ولا شرائح حقيقية.
5. **حقن بلاستيك (مبسّط موسوم)** — قوة إغلاق ضغط×مساحة×تجاويف (kN وtonne-force، بلا هامش أمان)، حجم حقنة، تبريد صفيحة t=s²/(π²α)·ln[(8/π²)(Tm−Tw)/(Te−Tw)] بتحقق Tm>Te>Tw، دورة وقطع/ساعة. ليس Moldflow.
6. **لحام وثني صاج (تعليمي)** — حرارة مدخلة q=η·V·I/(1000·v) kJ/mm (v بـmm/s؛ المدخل بـmm/min ويُحوَّل)، بدل/خصم ثني BA/BD وOSSB، قوة ثني هوائي تقريبية موسومة P≈1.42·UTS·t²·L/فتحة القالب. لا WPS ولا سلامة.
7. **CSV صارم** — ترويسة دقيقة `speed_m_min,tool_life_min` فقط، ≥3 صفوف موجبة بسرعات متميزة، رفض أعمدة/صفوف زائدة وفراغات ونصوص وNaN، انحدار log-log lnT=a+b·lnV ← n=−1/b وC=exp(a·n) مع R² وبواقٍ وRMSE وتنبؤ مع تحذير استقراء. العيّنة الافتراضية اصطناعية موسومة، مع رفع ملف وجدول ورسم log-log.

تصدير CSV/JSON من لوحة التحكم: مدخلات ونتائج ونقاط CSV مع وحدة لكل قيمة، مصدر بيانات موسوم (مدخلات مستخدم قد تشمل قيم بداية تعليمية غير معدّلة/عيّنة اصطناعية)، حدود نماذج، علم صحة لكل قسم ومدخل، أرقام سالبة تبقى رقمية والفواصل/الاقتباس آمنة مع تحييد حقن الصيغ للنصوص. القيم الظاهرة عند فتح الصفحة قيم بداية تعليمية.

**Modules (English):** 1) Machining (turning/milling/drilling): N, feed, per-operation MRR, Pc from entered kc, torque, cutting time, theoretical turning Ra. 2) Taylor tool life and partial cost. 3) 4-component tolerance stack-up (worst case/RSS labelled) and Cp/Cpk/Φ-yield/PPM. 4) Labelled FDM estimate (Q, path-based time, simplified mass/filament). 5) Labelled simplified injection moulding (clamp, shot, 1-D plate cooling, cycle). 6) Weld heat input and sheet bending (BA/BD, labelled air-bending force). 7) Strict CSV log-log tool-life regression with R²/residuals/RMSE/extrapolation warning.

## طريقة الاستخدام | How to use

1. افتح رابط المعاينة — لوحة التحكم والعيّنة الاصطناعية الموسومة تعمل فوراً. / Open the preview — dashboard and labelled synthetic sample work immediately.
2. اختر عملية التشغيل وغيّر أي مدخل؛ المؤشرات الأربعة عشر والرسوم تتحدث فوراً، والمدخل غير الصالح يظهر خطأً ثنائي اللغة وقيمة «—» دون انهيار. / Pick the machining operation and change any input; the 14 indicators and charts update instantly, invalid input shows a bilingual error and “—”.
3. الصق CSV بالصيغة المعلنة أو ارفع ملفاً (يبقى على جهازك) لتحليل بيانات عمر أداتك. / Paste CSV in the declared format or upload a file (stays on your device) to analyse your tool-life data.
4. صدّر النتائج CSV/JSON من اللوحة، بدّل اللغة من الأعلى، واسأل صابونة AI (الكرة الحمراء) عن أي قسم — أسئلة المختبر تُجاب من بياناتك الحية. / Export CSV/JSON, switch language, and ask Sabouna AI (red ball) about any section — lab questions are answered from your live data.

## حدود النموذج | Model limits

نماذج تعليمية مبسّطة موسومة صراحة وحدودها موثقة داخل الصفحة — **تعليمي فقط: ليس برمجة CNC، ولا اختيار أدوات/سرعات إنتاج، ولا سلامة ماكينات، ولا مطابقة أي كود.** لا G-code قابل للتشغيل هنا. kc وη وn وC وضغط التجويف قيم تدخلها أنت؛ Ra نظرية؛ RSS/Cp/Cpk بافتراضات طبيعية موسومة؛ FDM والحقن والثني تقريبات موسومة.

Labelled simplified educational models with limits documented on the page — **educational only: not CNC programming, not production tool/speed selection, not machine safety, not code compliance.** No runnable G-code. kc, η, n, C and cavity pressure are your inputs; Ra is theoretical; RSS/Cp/Cpk carry labelled normality assumptions; FDM, injection and bending are labelled approximations.

المراجع في `docs/REFERENCES.md` (Groover، Kalpakjian & Schmid، Boothroyd، Taylor 1907، مفاهيم ISO 3685/4287 فقط).

## التواصل | Contact

Instagram: [@hd34](https://instagram.com/hd34) · Phone/WhatsApp: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

**المطور مرتضى / Developer Mortada** — رخصة MIT، انظر `LICENSE`.
