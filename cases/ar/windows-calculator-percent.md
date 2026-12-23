# النسب المئوية في حاسبة Windows

[← العودة إلى جميع الحالات](../../README.ar.md) · المعارض الرسمية

[English](../windows-calculator-percent.md) · [简体中文](../zh-CN/windows-calculator-percent.md) · [繁體中文](../zh-TW/windows-calculator-percent.md) · [日本語](../ja/windows-calculator-percent.md) · [한국어](../ko/windows-calculator-percent.md) · [Español](../es/windows-calculator-percent.md) · [Français](../fr/windows-calculator-percent.md) · [Deutsch](../de/windows-calculator-percent.md) · [Português (Brasil)](../pt-BR/windows-calculator-percent.md) · [Русский](../ru/windows-calculator-percent.md) · [العربية](../ar/windows-calculator-percent.md) · [हिन्दी](../hi/windows-calculator-percent.md)

تمت ترجمة هذه الطبعة آليًا من النسخة الإنجليزية التحريرية. تبقى الاقتباسات الأصلية في لغتها المصدر. عندما تكون الصياغة غير واضحة، راجع اللغة الإنجليزية والمصادر المرتبطة.

- **المؤلف / الإسناد:** REA (morluto/rea)
- **تاريخ مراجعة المصدر:** 2026-12-23
- **حالة المراجعة:** تمت مراجعة المصادر؛ لا يتم إعادة تشغيل اختبارات المؤلف بشكل مستقل.
- **الهدف:** Windows Calculator 11.2508.4.0 (x64), CalcViewModel.dll

## السؤال

لماذا يتغير حساب النسبة حسب العملية؟

## ما فعله REA

حدّد المحلل الدالة وقدّم REA 4.1.0 التعليمات والشيفرة الكاذبة.

## النتائج التي أبلغ عنها المؤلف

يستخدم الضرب والقسمة x/100 ويستخدم الجمع نسبة x% من القيمة السابقة. تتوقع اختبارات Microsoft أن ‎6 × 6% = 0.36‎ وأن ‎50 + 20% = 60‎.

## القيود والمطالبات التي لم يتم التحقق منها

إصدار المصدر المستخدم للبناء مجهول. اكتفى الفريق بقراءة الاختبارات ولم يؤكد الإدخال عبر الواجهة الرسومية.

## ماذا نتعلم

راجع معرّفات العمليات في الشيفرة المصدرية.

## دليل استخدام REA في المصدر

تم تبسيط تنسيق المقتطفات. اقرأ المصدر الأصلي للحصول على السياق الكامل.

> REA supplied pseudocode, original instructions, calls and references.

## المصادر الأصلية

- [المصدر الأساسي / الأدلة المثبتة](https://github.com/morluto/rea/blob/1b9528dabe6b4bf7c3cfa27035b1f37867e65840/website/evidence/calculator-and-dino.md#windows-calculator)
- [المشروع / التجريبي](https://rea.tools/)
- [مصدر إضافي 1](https://github.com/microsoft/calculator/blob/d125246a4e19842ce1332e6c7839cf0e110027d8/src/CalcManager/Header%20Files/CCommand.h)
- [مصدر إضافي 2](https://github.com/microsoft/calculator/blob/d125246a4e19842ce1332e6c7839cf0e110027d8/src/CalcManager/CEngine/scifunc.cpp#L98-L111)
- [مصدر إضافي 3](https://github.com/microsoft/calculator/blob/d125246a4e19842ce1332e6c7839cf0e110027d8/src/CalculatorUnitTests/CalculatorManagerTest.cpp#L350-L370)

ملخص التحرير المستقل. الائتمان ينتمي إلى المؤلفين الأصليين. لا يتم إعادة توزيع البرامج المستهدفة والمثبتات ومخرجات برنامج فك التحويل البرمجي الكاملة هنا.

<!-- تم إنشاؤها من بيانات الكتالوج. قم بتحرير ملفات البيانات لتحديث هذه المذكرة. -->
