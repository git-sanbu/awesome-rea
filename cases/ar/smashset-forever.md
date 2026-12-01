# SmashSet Forever: الحفاظ على لعبة يابانية مجانية وملفات حفظها

[← العودة إلى جميع الحالات](../../README.ar.md) · العاب

[English](../smashset-forever.md) · [简体中文](../zh-CN/smashset-forever.md) · [繁體中文](../zh-TW/smashset-forever.md) · [日本語](../ja/smashset-forever.md) · [한국어](../ko/smashset-forever.md) · [Español](../es/smashset-forever.md) · [Français](../fr/smashset-forever.md) · [Deutsch](../de/smashset-forever.md) · [Português (Brasil)](../pt-BR/smashset-forever.md) · [Русский](../ru/smashset-forever.md) · [العربية](../ar/smashset-forever.md) · [हिन्दी](../hi/smashset-forever.md)

تمت ترجمة هذه الطبعة آليًا من النسخة الإنجليزية التحريرية. تبقى الاقتباسات الأصلية في لغتها المصدر. عندما تكون الصياغة غير واضحة، راجع اللغة الإنجليزية والمصادر المرتبطة.

- **المؤلف / الإسناد:** VFansss
- **تاريخ مراجعة المصدر:** 2026-12-01
- **حالة المراجعة:** تمت مراجعة المصادر؛ لا يتم إعادة تشغيل اختبارات المؤلف بشكل مستقل.
- **الهدف:** SmashSet v2.3، لعبة يابانية مجانية لنظام Windows

## السؤال

كيف يمكن تشغيل اللعبة على المنصات الحديثة مع الاحتفاظ بتنسيق ملفات الحفظ الأصلي؟

## ما فعله REA

استخدم القائمون على المشروع REA وGhidra لدراسة SmashSet.exe وتوثيق التوقيت ومعالجة الإدخال وأوضاع اللعب.

## النتائج التي أبلغ عنها المؤلف

نشر المشروع محركًا مبنيًا على C++20 وSDL3 ووثّق تنسيق الحفظ الأصلي. يتوفر الإصدار v1.1.0 لأنظمة Windows وmacOS وAndroid. تُحفظ الإعدادات الجديدة في Forever.dat.

## القيود والمطالبات التي لم يتم التحقق منها

تتطلب الإصدارات الموزعة موارد اللعبة الأصلية. ينسب المصدر العمل إلى الأداتين معًا. اقتصرت المراجعة على المصادر العلنية ولم تشمل تشغيل الإصدارات أو اختبار توافق ملفات الحفظ.

## ماذا نتعلم

وثّق سلوك اللعبة وتنسيق الحفظ الأصليين، وخزّن الإعدادات الجديدة في ملف منفصل.

## دليل استخدام REA في المصدر

تم تبسيط تنسيق المقتطفات. اقرأ المصدر الأصلي للحصول على السياق الكامل.

> used, alongside Ghidra, to study `SmashSet.exe` and write the behavioral specifications

## المصادر الأصلية

- [المصدر الأساسي / الأدلة المثبتة](https://github.com/VFansss/smashset-forever/blob/5a2d381219b9c7277e14afefa71883a00b0d4f72/README.md#development-tools)
- [المشروع / التجريبي](https://github.com/VFansss/smashset-forever)
- [مصدر إضافي 1](https://github.com/VFansss/smashset-forever/blob/5a2d381219b9c7277e14afefa71883a00b0d4f72/docs/re/README.md)
- [مصدر إضافي 2](https://github.com/VFansss/smashset-forever/blob/5a2d381219b9c7277e14afefa71883a00b0d4f72/docs/SAVEDATA.md)
- [مصدر إضافي 3](https://github.com/VFansss/smashset-forever/releases/tag/v1.1.0)

ملخص التحرير المستقل. الائتمان ينتمي إلى المؤلفين الأصليين. لا يتم إعادة توزيع البرامج المستهدفة والمثبتات ومخرجات برنامج فك التحويل البرمجي الكاملة هنا.

<!-- تم إنشاؤها من بيانات الكتالوج. قم بتحرير ملفات البيانات لتحديث هذه المذكرة. -->
