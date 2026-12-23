# Awesome REA — Reverse Engineer Anything

![Awesome REA](assets/cover.svg)

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português (Brasil)](README.pt-BR.md) · [Русский](README.ru.md) · **العربية** · [हिन्दी](README.hi.md)

**فهم البرامج باستخدام REA. ماذا ستبني؟**

بدءًا من منافذ الألعاب القديمة وحتى أداة التقاط الألوان الصغيرة، استكشف المشروعات العامة باستخدام Reverse Engineer Anything. تعرف على ما تم بناؤه، وكيف ساهم REA، وما لم يتم التحقق منه بعد.

[استكشف المجموعة وقم بتمييزها بنجمة على GitHub](https://github.com/git-sanbu/awesome-rea) · [برنامج البحث أو الغرض أو الكلمات الرئيسية](https://awesome-rea-e7l.pages.dev/ar/) · [إرسال حالة](https://github.com/git-sanbu/awesome-rea/issues/new?template=case_submission.yml)

**53 الحالات العامة** — يعرض 7 الرسمي ومشاريع مجتمع 46 أو تجارب المؤلف. تم التحديث: 2026-12-23. تحتفظ كل حالة بتاريخ مراجعة المصدر الخاص بها.

> تمت مراجعة المصادر؛ لا يتم إعادة تشغيل اختبارات المؤلف بشكل مستقل.

[CHANGELOG](CHANGELOG.md) · [Localization (English)](LOCALIZATION.md)

تمت ترجمة هذه الطبعة آليًا من النسخة الإنجليزية التحريرية. تبقى الاقتباسات الأصلية في لغتها المصدر. عندما تكون الصياغة غير واضحة، راجع اللغة الإنجليزية والمصادر المرتبطة.

## مشاريع شعبية

لقطة: 2026-11-03. مشاريع الكتالوج التي تمت مراجعتها من المصدر والتي تحتوي على الأقل على 100 GitHub Stars، مرتبة حسب النجوم. تشير Stars إلى الاهتمام، وليس التكاثر المستقل أو الاستعداد للإنتاج. [مصادر اللقطات](data/popularity.json).

| المشروع / التجريبي | GitHub Stars | العملية والقيود |
| --- | ---: | --- |
| [cranebeaker/coop-anything](https://github.com/cranebeaker/coop-anything) | 1837 | [Co-op Anything: التحقق من نقاط دخول الحملة متعددة اللاعبين](cases/ar/coop-anything.md) |
| [Caho1/open-claude-ui](https://github.com/Caho1/open-claude-ui) | 1666 | [Open Claude UI: توثيق تفاعلات سطح المكتب ونشر مكونات واجهة المستخدم القابلة لإعادة الاستخدام](cases/ar/open-claude-ui.md) |
| [Zfinix/eleven](https://github.com/Zfinix/eleven) | 961 | [Eleven: توصيل طاولة عمل سطح المكتب التي يحركها الوكيل بـ REA](cases/ar/eleven.md) |
| [MiaAI-Lab/sparkDash](https://github.com/MiaAI-Lab/sparkDash) | 816 | [sparkDash: دمج تحليل REA في لوحة معلومات متعددة الأجهزة](cases/ar/sparkdash-rea.md) |
| [michaelshimeles/terminal](https://github.com/michaelshimeles/terminal) | 327 | [Terminal (formerly terminal-rs): محطة سوق مستنيرة بتفاعلات TradingView](cases/ar/terminal-rs.md) |
| [michaelshimeles/rec-rs](https://github.com/michaelshimeles/rec-rs) | 115 | [rec-rs: مسجل macOS أصلي مستوحى من OBS](cases/ar/rec-rs.md) |

## المعارض الرسمية

| المشروع / التجريبي | السؤال | المصدر الأساسي |
| --- | --- | --- |
| [DX-Ball: إعادة بناء صوت الاستريو](cases/ar/dx-ball.md) | كيف يصبح الموضع الذي يظهر على الشاشة بمثابة قيمة صوتية؟ | [المصدر الأساسي](https://github.com/morluto/rea/blob/42fc6c53ae188978deb3bedfe88287b6b316ba22/website/evidence/dx-ball-sound-pan.md) |
| [Notion: تتبع جسر الحافظة ذات النص المنسق Electron](cases/ar/notion-clipboard.md) | كيف يقوم محرر الويب بكتابة نص منسق من خلال حافظة سطح المكتب؟ | [المصدر الأساسي](https://github.com/morluto/rea/blob/42fc6c53ae188978deb3bedfe88287b6b316ba22/website/evidence/notion-clipboard.md) |
| [TH04: استعادة زوايا حلقة الرصاص PC-98](cases/ar/th04.md) | كيف يتم توزيع الرصاص بالتساوي حول الحلقة وتوجيهه نحو اللاعب؟ | [المصدر الأساسي](https://github.com/morluto/rea/blob/42fc6c53ae188978deb3bedfe88287b6b316ba22/website/evidence/th04-bullet-ring.md) |
| [Aegis: العثور على خوارزمية Android TOTP](cases/ar/aegis-totp.md) | كيف يتم حساب رمز تسجيل الدخول المكون من ستة أرقام كل ثانية 30؟ | [المصدر الأساسي](https://github.com/morluto/rea/blob/42fc6c53ae188978deb3bedfe88287b6b316ba22/website/public/showcase/aegis/index.html) |
| [DownUnderCTF: استعادة معادلات فحص العلم](cases/ar/ductf-masked-squares.md) | كيف يمكن استرداد التحقق من صحة الإدخال بدون رموز أو كود المصدر؟ | [المصدر الأساسي](https://github.com/morluto/rea/blob/42fc6c53ae188978deb3bedfe88287b6b316ba22/website/evidence/ctf-masked-squares.md) |
| [النسب المئوية في حاسبة Windows](cases/ar/windows-calculator-percent.md) | لماذا يتغير حساب النسبة حسب العملية؟ | [المصدر الأساسي](https://github.com/morluto/rea/blob/1b9528dabe6b4bf7c3cfa27035b1f37867e65840/website/evidence/calculator-and-dino.md#windows-calculator) |
| [سرعة الديناصور في نسخة الويب](cases/ar/dino-speed.md) | هل يمكن أن تتجاوز السرعة 13؟ | [المصدر الأساسي](https://github.com/morluto/rea/blob/1b9528dabe6b4bf7c3cfa27035b1f37867e65840/website/evidence/calculator-and-dino.md#dinosaur-speed) |

## العاب

| المشروع / التجريبي | السؤال | المصدر الأساسي |
| --- | --- | --- |
| [Desktop Games: نقل لعبة سطح المكتب إلى macOS والمتصفح](cases/ar/desktop-games-nostalgia.md) | كيف يمكن فهم ونقل مترجم بيتر وشجرة البرامج والتفاعلات والأصول؟ | [المصدر الأساسي](https://github.com/ucodia/desktop-games-nostalgia/blob/27946dfe49d4a9b522dfe017c14eefbc0ca40b2a/README.md) |
| [Ski or Die: إعادة بناء Snowball War في Rust](cases/ar/ski-or-die.md) | كيف يمكن استعادة قواعد الرمي والاصطدام والنشر والتسجيل من لعبة DOS؟ | [المصدر الأساسي](https://github.com/tuunanet/rea-ski-or-die-reconstruction/blob/0eac0671c90e21a16e663da7772b60710101ef7f/README.md) |
| [OpenBattlefield2: Evidence على مستوى الوظيفة لعميل Battlefield 2](cases/ar/openbattlefield2.md) | كيف يمكن لأبحاث التقاطع وHUD والسلوك الثنائي أن تفيد في تنفيذ محرك يمكن تتبعه؟ | [المصدر الأساسي](https://github.com/Moxnatiy/OpenBattlefield2/blob/48078865c89ab6c3a98af8ecb06a40349b640e34/docs/functions/hud-crosshair.md) |
| [GunZRs: تحديد حدود التعبئة قبل إعادة البناء من بيانات اللعبة](cases/ar/gunzrs.md) | كيف يمكن أن تستمر إعادة الإعمار عندما يمنع الملف القابل للتنفيذ المعبأ الاسترداد الثابت لمنطق اللعبة؟ | [المصدر الأساسي](https://github.com/OpenRsG/GunZRs/blob/485575b7451912ed1d62661c388663b08dce4faf/docs/formats.md) |
| [Co-op Anything: التحقق من نقاط دخول الحملة متعددة اللاعبين](cases/ar/coop-anything.md) | كيف يمكن للحملة الاحتفاظ بنصوصها وجوانبها مع السماح للاعب آخر بالانضمام؟ | [المصدر الأساسي](https://github.com/cranebeaker/coop-anything/blob/9e972b6d8e8aa62c53ad933cff3b64ae489e4ee3/games/command-and-conquer-3/NOTES.md) |
| [Open Scrantic: إعادة بناء محرك شاشة التوقف Johnny Castaway في Rust](cases/ar/open-scrantic.md) | كيف يمكن تشغيل مترجم نص شاشة التوقف 16-bit وجدول القصة والسلوك العشوائي على الأنظمة الحديثة؟ | [المصدر الأساسي](https://github.com/glauberlima/open-scrantic/blob/8c049614158f2adb09e517ce9e29da89e8a3ac38/README.md) |
| [SmashSet Forever: الحفاظ على لعبة يابانية مجانية وملفات حفظها](cases/ar/smashset-forever.md) | كيف يمكن تشغيل اللعبة على المنصات الحديثة مع الاحتفاظ بتنسيق ملفات الحفظ الأصلي؟ | [المصدر الأساسي](https://github.com/VFansss/smashset-forever/blob/5a2d381219b9c7277e14afefa71883a00b0d4f72/README.md#development-tools) |
| [Solar Realms Elite: الحفاظ على لعبة لنظام لوحات النشرات في DOS](cases/ar/solar-realms-elite.md) | كيف يمكن الحفاظ على لعبة لنظام لوحات النشرات على Linux بعد فقدان شفرتها المصدرية؟ | [المصدر الأساسي](https://github.com/formix/sre/blob/a246564d1a4420395da5ef02e3b24f4f67779069/README.md#history) |
| [توثيق اختبار اتصال REA في نسخة Sonic 1 للمتصفح](cases/ar/sonic1-web-recomp.md) | هل يمكن لـ REA الاتصال بـ Ghidra أثناء نقل Sonic 1 إلى المتصفح؟ | [المصدر الأساسي](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/README.md#rea) |

## التطبيقات

| المشروع / التجريبي | السؤال | المصدر الأساسي |
| --- | --- | --- |
| [Sketch (formerly paper-rs): لوحة قماشية لا نهائية Paper مستوحاة من Rust](cases/ar/paper-rs.md) | كيف يمكن لتفاعلات اللوحة والتخطيط والمحرر أن تفيد أداة تصميم مستقلة؟ | [المصدر الأساسي](https://github.com/michaelshimeles/sketch/blob/af814b7ab2bd77328a906a1986a048c233e25f9c/README.md) |
| [rec-rs: مسجل macOS أصلي مستوحى من OBS](cases/ar/rec-rs.md) | كيف يمكن بناء شاشة مركزة وكاميرا ومسجل صوت؟ | [المصدر الأساسي](https://github.com/michaelshimeles/rec-rs/blob/93dd4948cdc8919e8b444a5af0141cf7c3628e7c/README.md) |
| [Terminal (formerly terminal-rs): محطة سوق مستنيرة بتفاعلات TradingView](cases/ar/terminal-rs.md) | كيف يمكن لأبحاث التفاعل بين الرسوم البيانية أن تفيد واجهة سوق Rust المستقلة؟ | [المصدر الأساسي](https://github.com/michaelshimeles/terminal/blob/0690de8c6c86e1939d9226a482ebe7476cc79156/README.md) |
| [Wispr Flow: تحليل لإدخال الكلام ونموذج أولي محلي صغير](cases/ar/wispr-flow.md) | كيف يتم ربط التسجيل والنسخ والسياق واللصق؟ | [المصدر الأساسي](https://github.com/az9713/wispr-flow-rea-teardown/blob/5edbe6fcf70bbb4594d565212a5ecc7b0c7dfe68/README.md) |
| [hexgrab: التحقيق في منتقي الألوان PowerToys](cases/ar/hexgrab.md) | كيف تعمل مفاتيح التشغيل السريع العالمية وأخذ عينات البكسل والحافظة معًا؟ | [المصدر الأساسي](https://github.com/iammukeshm/hexgrab/blob/511c58078776af4fb0d2e3601e098f98e9f90c9a/README.md) |
| [AdamTerm: فحص هيكل Ghostty وبناء محطة طرفية](cases/ar/adamterm.md) | كيف يتم تقسيم النواة الطرفية والنوافذ الأصلية والقوائم والخدمات؟ | [المصدر الأساسي](https://github.com/AdamLinCodes/AdamTerm/blob/5278f12a7e885c793bbf5aeb567950fa17798ba5/README.md) |
| [Ledger Reborn: دفتر أستاذ محلي مستنير بأبحاث QuickBooks](cases/ar/ledger-reborn.md) | كيف يمكن لسير عمل محاسبة سطح المكتب أن يفيد تطبيقًا محليًا مستقلاً؟ | [المصدر الأساسي](https://github.com/lxistired/ledger-reborn/blob/d7f6b8a1f4ad6c4ae8b10100d1c93cf15940c21d/README.md) |
| [DiskLens: فحص خوارزميات مسح القرص والتخطيط الهيكلي في ملف ثنائي تم إصداره](cases/ar/disklens.md) | كيف يمكن التحقق من فحص القرص والخرائط الهيكلية والكشف عن التكرارات قبل إنشاء واجهة جديدة؟ | [المصدر الأساسي](https://github.com/KarlssonChristoffer/DiskLens/blob/c7d67f4b084b408d9b3e1bb22ee8723727494488/README.md) |
| [Hyper3D: من حزم الويب التي تم التقاطها إلى نموذج 3D الأولي المستقل](cases/ar/hyper3d-clone.md) | كيف يمكن لملاحظات الواجهة وواجهة برمجة التطبيقات (API) إبلاغ النموذج الأولي الذي يصدر نماذج 3D؟ | [المصدر الأساسي](https://github.com/payswapdotorg/hyper3d-clone/blob/b8a3f5fcfb5774c615b1f30372b346274b6e136f/README.md) |
| [Open Claude UI: توثيق تفاعلات سطح المكتب ونشر مكونات واجهة المستخدم القابلة لإعادة الاستخدام](cases/ar/open-claude-ui.md) | كيف يمكن لقواعد تكوين الإدخال والتمرير وتفاعل سطح المكتب إبلاغ مكونات الواجهة القابلة لإعادة الاستخدام؟ | [المصدر الأساسي](https://github.com/Caho1/open-claude-ui/blob/c1f923ae0051a871941b98a0e2e3183a545e6a85/code-examples/RichComposerWithMentions.tsx) |
| [Screen Studio: فصل الفحص الثابت عن أدلة التسجيل والتصدير](cases/ar/screenstudio-research.md) | كيف يمكن فصل نتائج Electron والمساعد الأصلي عن إثبات التسجيل والتصدير والتوافق؟ | [المصدر الأساسي](https://github.com/Royo-Qiao/screenstudio-rea-research/blob/01ef9c96ad7dfc86023fa9254ee96fdfb73d6720/docs/evidence.md) |
| [DESIGN:OS Studio: استوديو سطح مكتب مستقل يقرأ ملفات Figma ذات الامتداد .fig ويكتبها](cases/ar/design-os-studio.md) | كيف يمكن قراءة حاويات Figma .fig وكتابتها، وإعادة تنفيذ سلوك المحرر، في استوديو سطح مكتب مستقل؟ | [المصدر الأساسي](https://github.com/jangtrinh/design-os-studio/blob/df14c593e86edcc039adc2c67067bf8db64e9e84/docs/specs/v0.6/E1-4-styles-hold-variable-aliases.md) |
| [chkntfs: التحقق من سلوك إصلاح NTFS على Linux](cases/ar/chkntfs.md) | كيف تتحقق أداة فحص NTFS على Linux من سلوك عمليات الإصلاح؟ | [المصدر الأساسي](https://github.com/aperkins81/chkntfs/blob/d2cec5e55b194cd0e26955e0922008f3aead9083/README.md#why-the-fix-semantics-are-trustworthy) |

## الأجهزة والتوافق

| المشروع / التجريبي | السؤال | المصدر الأساسي |
| --- | --- | --- |
| [VSL-DSP: تطبيق نتائج مكتبة البائع على أدوات DSP الصوتية](cases/ar/vsl-dsp.md) | كيف تكتشف وحدة تحكم البائع الأجهزة وتسجل المعلمات وتمثل المكاسب؟ | [المصدر الأساسي](https://github.com/grisuno/VSL-DSP/blob/e619f0877ffca3c183be37cdd9474f2d7e348ad5/README.md) |
| [Virtual Desktop Streamer: منفذ Linux من خلال طبقة منصة بديلة](cases/ar/vd-streamer-linux.md) | كيف يمكن نقل الالتقاط والتشفير والصوت والإدخال إلى Linux مع الاحتفاظ بمكتبة البروتوكول؟ | [المصدر الأساسي](https://github.com/cudanexus/vd-streamer-linux/blob/e65c302f13639f044742bdc4951ab1a424c1c929/README.md) |
| [Pixel Watch: أداة مساعدة لتسليم شريحة eSIM مبنية على تحليل APK المصاحب](cases/ar/watch-esim-helper.md) | كيف يمكن لمساعد منفصل العثور على تدفق تنزيل watch-eSIM الحالي للتطبيق المصاحب وفتحه؟ | [المصدر الأساسي](https://github.com/AllMySlop/pixel-watch-esim-writer/blob/a097e819556430bd98c1e7a797016209839c9b1b/README.md) |
| [PicoPrint: توصيل الطابعة الحرارية المحمولة بطباعة Windows](cases/ar/picoprint.md) | عندما يتصل برنامج التشغيل ولكن لا يقوم بالطباعة، كيف يمكن العثور على اختلافات المصافحة؟ | [المصدر الأساسي](https://github.com/bigtower17/picoprint/blob/2a366129ffd21b2c8238608caa060efa957e00d7/README.md) |
| [V5VPN: بحث البروتوكول لبوابة ذات نطاق محدد وعميل النفق](cases/ar/v5vpn-rea-client.md) | كيف يمكن للمصادقة واكتشاف الموارد وأبحاث الاتصال إبلاغ عميل مستقل محدد النطاق؟ | [المصدر الأساسي](https://github.com/hygkui/v5vpn-rea-client/blob/9a82b4029feae8e9c5031197b3a448b723684d36/README.md) |
| [iCSee localmod: تتبع أوامر الكاميرا مع الحفاظ على برامج تشغيل المخزون](cases/ar/icsee-localmod.md) | كيف يمكن لأبحاث الأوامر الأصلية تمكين عناصر التحكم في الكاميرا المحلية مع الحفاظ على برامج التشغيل العاملة وتسجيل SD؟ | [المصدر الأساسي](https://github.com/Vittuu/icsee-localmod/blob/52f0ca06064faa2e62ee6d9c600f048bd1768207/docs/REA-GHIDRA-WORKFLOW.md) |

## التحليل والتقييم

| المشروع / التجريبي | السؤال | المصدر الأساسي |
| --- | --- | --- |
| [OpenBSD netcat: تحليل ثابت لـ ELF المشحون](cases/ar/netcat-analysis.md) | ما هي تطبيقات الشبكة والوكيل والتطبيقات ذات الصلة بالأمان الموجودة في الملف الثنائي netcat الذي تم شحنه؟ | [المصدر الأساسي](https://github.com/NullLabTests/OpenBSD_netcat_REA/blob/cc1870d34e83bad0b8a6ca2489f6fa177efa6a2a/README.md) |
| [REA on REA: التحقق من الأداة واختبار التنبؤات](cases/ar/rea-on-rea.md) | كيف يختار REA موفر التحليل الأصلي ويكتشف موفرًا غير متاح؟ | [المصدر الأساسي](https://github.com/az9713/REA-demo/blob/d01fc8ac812abaddae85e86f7ff116cd8b9b52c3/README.md) |
| [rea-groundtruth: التحقق من النقاط العمياء في التحليل مقابل المصدر المعروف](cases/ar/rea-groundtruth.md) | هل يعكس تقرير صفر مكالمات أو نوافذ IPC التطبيق أو فجوة التحليل؟ | [المصدر الأساسي](https://github.com/UnknownHacker1/rea-groundtruth/blob/5b48f366368c9fbe2abaaab810aba6814c27190b/README.md) |
| [rea-lab: قياس مساهمة REA في الهندسة العكسية لـ Windows](cases/ar/rea-lab.md) | كيف تؤثر إضافة REA على معدل نجاح الوكيل والوقت والتكلفة؟ | [المصدر الأساسي](https://github.com/pablodiazjorge/rea-lab/blob/db3e90f60700cf7ad3d4149ddcc95a9389a63a2b/README.md) |
| [bzip2: التحقق من النتائج الثنائية المجردة مقابل بنية مرمزة](cases/ar/bzip2-groundtruth.md) | كيف يمكن العثور على دالة من سلسلة إخراج والتحقق من علاقات الاتصال الخاصة بها؟ | [المصدر الأساسي](https://github.com/morluto/rea/discussions/2254) |
| [نموذج 27B محلي: قائمة أدوات MCP أصغر تتيح تحليل الوظائف](cases/ar/local-model-mcp.md) | كيف يمكن أن تتناسب أوصاف وتحليلات أداة REA مع سياق 32K للنموذج المحلي؟ | [المصدر الأساسي](https://github.com/morluto/rea/discussions/3098) |
| [Open-source REA Lab: تثبيت قطعة أثرية npm وتحليل شريحة الإدخال الخاصة بها](cases/ar/opensource-rea-lab.md) | كيف يمكن التعرف على قطعة الإصدار قبل الإجابة على سؤال ملف الإدخال المحدود؟ | [المصدر الأساسي](https://github.com/martinlofranodeoliveira/opensource-rea-lab/blob/f1496d87bf196d637ba1a69d33a9fced7774f2df/analyses/rea-agents-6.4.0/README.md) |

## التعلم والتكاثر

| المشروع / التجريبي | السؤال | المصدر الأساسي |
| --- | --- | --- |
| [rea-playbook: تحويل Electron Evidence إلى تقرير وإعادة البناء](cases/ar/rea-playbook.md) | كيف يمكن أن يصبح Evidence JSON الكبير حقائق قابلة للقراءة وإعادة بناء تم التحقق منها؟ | [المصدر الأساسي](https://github.com/jinshi666888/rea-playbook/blob/0ad65a85139025f32402be13ed64c8003e39b00a/README.md) |
| [ReaFuse: الجمع بين مكتبتين بعد التحقق من سلوكهما](cases/ar/reafuse.md) | كيف يمكن لمشروعين أن يصبحا مواصفات سلوكية ومن ثم أداة مشتركة جديدة؟ | [المصدر الأساسي](https://github.com/sickpyramid/ReaFuse/blob/c64502a2827832c042d894ba90dc678a95772cb1/README.md) |
| [REA in Spanish: إعادة بناء أداة التحقق من صحة المفاتيح المملوكة للمؤلف](cases/ar/rea-spanish-lab.md) | كيف يمكن إعادة بناء قاعدة قبول برنامج صغير ومطابقتها مع القاعدة الأصلية؟ | [المصدر الأساسي](https://github.com/harkiventures/rea-muestra-gratuita/blob/210febeb7b43392b3d09147695e7a193c5c4de5d/practica/verificador-reconstruido.py) |

## الأدوات والتكاملات

| المشروع / التجريبي | السؤال | المصدر الأساسي |
| --- | --- | --- |
| [sparkDash: دمج تحليل REA في لوحة معلومات متعددة الأجهزة](cases/ar/sparkdash-rea.md) | كيف يمكن لواجهة الويب إرسال مهام REA عن بعد طويلة الأمد وتحميل نتائج كبيرة عند الطلب؟ | [المصدر الأساسي](https://github.com/MiaAI-Lab/sparkDash/blob/be35be9f594c65a3324f1d97ace58668d3a22068/README.md) |
| [REA Safe Agent: وسيط في التحليل الثابت بين عمليتين مضمنتين](cases/ar/rea-safe-agents.md) | كيف يمكن للوكيل الاستعلام عن REA بينما يظل الوصول إلى المدخلات وأدوات المضيف وطلبات النماذج محدودًا؟ | [المصدر الأساسي](https://github.com/dagoSte/rea-safe-agents/blob/c6f45cd27f1ed8ca774d5438d86d4b4f81c484fe/docs/validation.md) |
| [REA Studio: تقديم أدوات MCP وتسجيل Evidence في واجهة مستخدم الويب المحلية](cases/ar/rea-studio.md) | كيف يمكن للواجهة المحلية كشف أدوات REA المثبتة وجعل الأدلة والقيود الخاصة بها قابلة للقراءة؟ | [المصدر الأساسي](https://github.com/theyishaik-lab/rea-studio/blob/aee05c85c45bbbaf3b50f3527d216702365b8cf2/server/rea.js) |
| [dsh-rea: الحفاظ على عقود MCP مع الكشف عن الأدوات عند الطلب](cases/ar/dsh-rea.md) | كيف يمكن للمحول الحفاظ على عقود الأدوات الأولية مع إبقاء المخططات غير المستخدمة خارج كل طلب وكيل؟ | [المصدر الأساسي](https://github.com/JeremyWangCY/dsh-rea/blob/6f4f0fb52533664baa98adb7bd50f20492bfb7e7/verification/README.md) |
| [App X-Ray: تحويل نتائج REA إلى تقارير تطبيقات قابلة للمشاركة](cases/ar/app-xray.md) | كيف يمكن أن يصبح دليل REA الثابت تقرير مكون قابل للقراءة وفرق من إصدار إلى إصدار؟ | [المصدر الأساسي](https://github.com/Eliot5566/app-xray/blob/66a7b06fb45d99e0e1d1dbcf221856a62639faab/src/core/rea.ts) |
| [Eleven: توصيل طاولة عمل سطح المكتب التي يحركها الوكيل بـ REA](cases/ar/eleven.md) | كيف يمكن للوكيل فحص ملف ثنائي بينما تظل التعليقات التوضيحية القابلة للتحرير مرئية في طاولة العمل المشتركة؟ | [المصدر الأساسي](https://github.com/Zfinix/eleven/blob/9fb1042696a0e0a3387e3c3317b6e697013ae835/app/src/bridge/reaProxy.ts) |
| [pig-rea: تضمين بيئة تشغيل REA بإصدار ثابت في PiG](cases/ar/pig-rea.md) | كيف يمكن تثبيت إصدار بيئة تشغيل REA في تكامل محلي؟ | [المصدر الأساسي](https://github.com/Pi-in-Go/pig-rea/blob/43d6d7c47a19479ed1b5f27daf2b4cbbc7f792f3/components/rea/extensions/rea/extension.go) |
| [يقرأ crashlens سجلات أعطال Linux باستخدام REA](cases/ar/crashlens.md) | كيف يُحوَّل عطل مسجّل إلى تقرير يمكن تتبّع أدلته؟ | [المصدر الأساسي](https://github.com/mingleiw/crashlens/blob/a98175febdbcfdcc507b22a529b36573951dcb1b/README.md#how-it-works) |

## ما هي الحالات المشمولة؟

يجب أن يُظهر المصدر الأساسي العام بوضوح استخدام REA وسؤالًا ملموسًا وعملية ومخرجات. ويعزى التحليل والتنفيذ المستقل والعمل التاريخي بشكل منفصل. نرحب بالتجارب والتقييمات الفاشلة وتكاملات REA. يتم استبعاد مقدمات الأدوات والمرايا والخطط غير المنفذة.

[المساهمة](CONTRIBUTING.md) · [REA FAQ (English)](ABOUT.md) · [سجلات المصدر](SOURCES.md) · [فتح بيانات الحالة](data/cases.json)

[للتعرف على متطلبات التثبيت والإصدار، راجع مشروع REA الأولي.](https://github.com/morluto/rea)

مجموعة مجتمعية مستقلة برعاية Sanbu. غير تابع لمشروع REA المنبع.

ملخص التحرير المستقل. الائتمان ينتمي إلى المؤلفين الأصليين. لا يتم إعادة توزيع البرامج المستهدفة والمثبتات ومخرجات برنامج فك التحويل البرمجي الكاملة هنا. [MIT](LICENSE).
