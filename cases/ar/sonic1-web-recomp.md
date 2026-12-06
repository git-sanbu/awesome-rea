# توثيق اختبار اتصال REA في نسخة Sonic 1 للمتصفح

[← العودة إلى جميع الحالات](../../README.ar.md) · العاب

[English](../sonic1-web-recomp.md) · [简体中文](../zh-CN/sonic1-web-recomp.md) · [繁體中文](../zh-TW/sonic1-web-recomp.md) · [日本語](../ja/sonic1-web-recomp.md) · [한국어](../ko/sonic1-web-recomp.md) · [Español](../es/sonic1-web-recomp.md) · [Français](../fr/sonic1-web-recomp.md) · [Deutsch](../de/sonic1-web-recomp.md) · [Português (Brasil)](../pt-BR/sonic1-web-recomp.md) · [Русский](../ru/sonic1-web-recomp.md) · [العربية](../ar/sonic1-web-recomp.md) · [हिन्दी](../hi/sonic1-web-recomp.md)

تمت ترجمة هذه الطبعة آليًا من النسخة الإنجليزية التحريرية. تبقى الاقتباسات الأصلية في لغتها المصدر. عندما تكون الصياغة غير واضحة، راجع اللغة الإنجليزية والمصادر المرتبطة.

- **المؤلف / الإسناد:** lochesystem
- **تاريخ مراجعة المصدر:** 2026-12-06
- **حالة المراجعة:** تمت مراجعة المصادر؛ لا يتم إعادة تشغيل اختبارات المؤلف بشكل مستقل.
- **الهدف:** Sonic the Hedgehog لمنصتي Mega Drive وGenesis

## السؤال

هل يمكن لـ REA الاتصال بـ Ghidra أثناء نقل Sonic 1 إلى المتصفح؟

## ما فعله REA

اختبر المؤلف REA 7.0.0. رصد فحص MCP الأدوات المتوقعة وعددها 274. رفض النظام إنشاء مقبس Unix محلي لجسر Ghidra.

## النتائج التي أبلغ عنها المؤلف

نشر المشروع نتائج الفحص ونموذجًا أوليًا للمتصفح. فحص المؤلف ملف ROM مباشرةً في Ghidra وقارن إجراءات محددة باستخدام Unicorn.

## القيود والمطالبات التي لم يتم التحقق منها

تعذّر اتصال REA الأصلي على النظام المختبَر. شملت المقارنات إجراءات محددة. راجع الفهرس الأدلة المنشورة.

## ماذا نتعلم

وثّق توفر MCP ونتيجة الاتصال الأصلي والتحقق من الإجراءات كلًا على حدة.

## دليل استخدام REA في المصدر

تم تبسيط تنسيق المقتطفات. اقرأ المصدر الأصلي للحصول على السياق الكامل.

> O REA 7.0.0 foi instalado e seu transporte MCP foi testado neste ambiente.

## المصادر الأصلية

- [المصدر الأساسي / الأدلة المثبتة](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/README.md#rea)
- [المشروع / التجريبي](https://github.com/lochesystem/sonic1-web-recomp)
- [مصدر إضافي 1](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/evidence/rea-status.json)
- [مصدر إضافي 2](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/docs/GHIDRA.md)
- [مصدر إضافي 3](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/docs/CALCSINE.md)

ملخص التحرير المستقل. الائتمان ينتمي إلى المؤلفين الأصليين. لا يتم إعادة توزيع البرامج المستهدفة والمثبتات ومخرجات برنامج فك التحويل البرمجي الكاملة هنا.

<!-- تم إنشاؤها من بيانات الكتالوج. قم بتحرير ملفات البيانات لتحديث هذه المذكرة. -->
