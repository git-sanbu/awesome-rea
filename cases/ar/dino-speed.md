# سرعة الديناصور في نسخة الويب

[← العودة إلى جميع الحالات](../../README.ar.md) · المعارض الرسمية

[English](../dino-speed.md) · [简体中文](../zh-CN/dino-speed.md) · [繁體中文](../zh-TW/dino-speed.md) · [日本語](../ja/dino-speed.md) · [한국어](../ko/dino-speed.md) · [Español](../es/dino-speed.md) · [Français](../fr/dino-speed.md) · [Deutsch](../de/dino-speed.md) · [Português (Brasil)](../pt-BR/dino-speed.md) · [Русский](../ru/dino-speed.md) · [العربية](../ar/dino-speed.md) · [हिन्दी](../hi/dino-speed.md)

تمت ترجمة هذه الطبعة آليًا من النسخة الإنجليزية التحريرية. تبقى الاقتباسات الأصلية في لغتها المصدر. عندما تكون الصياغة غير واضحة، راجع اللغة الإنجليزية والمصادر المرتبطة.

- **المؤلف / الإسناد:** REA (morluto/rea)
- **تاريخ مراجعة المصدر:** 2026-12-23
- **حالة المراجعة:** تمت مراجعة المصادر؛ لا يتم إعادة تشغيل اختبارات المؤلف بشكل مستقل.
- **الهدف:** wayou/t-rex-runner (HTTP, Chrome 150.0.7871.124)

## السؤال

هل يمكن أن تتجاوز السرعة 13؟

## ما فعله REA

قرأ REA 4.1.0 ملف index.js من صفحة HTTP أثناء تشغيلها.

## النتائج التي أبلغ عنها المؤلف

تبدأ السرعة عند 6. يضيف كل تحديث 0.001 إذا لم يحدث تصادم وكانت السرعة أقل من 13. سجّل قياس منفصل باستخدام Playwright نحو 13.001 بعد 10,000 تحديث.

## القيود والمطالبات التي لم يتم التحقق منها

اقتصر العمل على إعادة بناء قاعدة السرعة في نسخة wayou للويب ولم يشمل ‎chrome://dino/‎.

## ماذا نتعلم

تحقق مما إذا كانت المقارنة تسبق الزيادة.

## دليل استخدام REA في المصدر

تم تبسيط تنسيق المقتطفات. اقرأ المصدر الأصلي للحصول على السياق الكامل.

> REA inspected the HTTP page
<https://wayou.github.io/t-rex-runner/> in an owned Chrome 150.0.7871.124
session through a loopback debugging connection.

## المصادر الأصلية

- [المصدر الأساسي / الأدلة المثبتة](https://github.com/morluto/rea/blob/1b9528dabe6b4bf7c3cfa27035b1f37867e65840/website/evidence/calculator-and-dino.md#dinosaur-speed)
- [المشروع / التجريبي](https://rea.tools/examples/dino-lab/)
- [مصدر إضافي 1](https://github.com/wayou/t-rex-runner/blob/5455bfa408ec6b707c7300ff194b7390733a766d/index.js#L106-L135)
- [مصدر إضافي 2](https://github.com/wayou/t-rex-runner/blob/5455bfa408ec6b707c7300ff194b7390733a766d/index.js#L565-L571)

ملخص التحرير المستقل. الائتمان ينتمي إلى المؤلفين الأصليين. لا يتم إعادة توزيع البرامج المستهدفة والمثبتات ومخرجات برنامج فك التحويل البرمجي الكاملة هنا.

<!-- تم إنشاؤها من بيانات الكتالوج. قم بتحرير ملفات البيانات لتحديث هذه المذكرة. -->
