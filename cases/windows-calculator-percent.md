# Windows Calculator percentage rules

[← Back to all cases](../README.md) · Official showcases

[English](windows-calculator-percent.md) · [简体中文](zh-CN/windows-calculator-percent.md) · [繁體中文](zh-TW/windows-calculator-percent.md) · [日本語](ja/windows-calculator-percent.md) · [한국어](ko/windows-calculator-percent.md) · [Español](es/windows-calculator-percent.md) · [Français](fr/windows-calculator-percent.md) · [Deutsch](de/windows-calculator-percent.md) · [Português (Brasil)](pt-BR/windows-calculator-percent.md) · [Русский](ru/windows-calculator-percent.md) · [العربية](ar/windows-calculator-percent.md) · [हिन्दी](hi/windows-calculator-percent.md)

- **Author / attribution:** REA (morluto/rea)
- **Source review date:** 2026-12-23
- **Review status:** Sources reviewed; author tests not independently rerun.
- **Target:** Windows Calculator 11.2508.4.0 (x64), CalcViewModel.dll

## The question

Why does % depend on the operator?

## What REA did

An analyst located the function. REA 4.1.0 returned instructions and pseudocode.

## Author-reported results

Multiply and divide use x/100. Addition uses x times the previous value divided by 100. Microsoft tests specify 6 × 6% = 0.36 and 50 + 20% = 60.

## Limitations and unverified claims

The build commit is unknown. Tests were read only and GUI input was unconfirmed.

## What to learn

Check operator IDs against source code.

## REA usage evidence in the source

Excerpt formatting is simplified. Read the original source for full context.

> REA supplied pseudocode, original instructions, calls and references.

## Original sources

- [Primary source / pinned evidence](https://github.com/morluto/rea/blob/1b9528dabe6b4bf7c3cfa27035b1f37867e65840/website/evidence/calculator-and-dino.md#windows-calculator)
- [Project / demo](https://rea.tools/)
- [Additional source 1](https://github.com/microsoft/calculator/blob/d125246a4e19842ce1332e6c7839cf0e110027d8/src/CalcManager/Header%20Files/CCommand.h)
- [Additional source 2](https://github.com/microsoft/calculator/blob/d125246a4e19842ce1332e6c7839cf0e110027d8/src/CalcManager/CEngine/scifunc.cpp#L98-L111)
- [Additional source 3](https://github.com/microsoft/calculator/blob/d125246a4e19842ce1332e6c7839cf0e110027d8/src/CalculatorUnitTests/CalculatorManagerTest.cpp#L350-L370)

Independent editorial summary. Credit belongs to the original authors. Target software, installers and complete decompiler output are not redistributed here.

<!-- Generated from catalog data; edit the data files to update this note. -->
