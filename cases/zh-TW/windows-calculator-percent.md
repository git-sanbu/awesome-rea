# Windows 小算盤的百分比規則

[← 返回全部案例](../../README.zh-TW.md) · 官方案例

[English](../windows-calculator-percent.md) · [简体中文](../zh-CN/windows-calculator-percent.md) · [繁體中文](../zh-TW/windows-calculator-percent.md) · [日本語](../ja/windows-calculator-percent.md) · [한국어](../ko/windows-calculator-percent.md) · [Español](../es/windows-calculator-percent.md) · [Français](../fr/windows-calculator-percent.md) · [Deutsch](../de/windows-calculator-percent.md) · [Português (Brasil)](../pt-BR/windows-calculator-percent.md) · [Русский](../ru/windows-calculator-percent.md) · [العربية](../ar/windows-calculator-percent.md) · [हिन्दी](../hi/windows-calculator-percent.md)

本語言版本由簡體中文編輯稿自動轉換為繁體中文；引文保留原文語言。措辭不明時請參考英文主版本及原始來源。

- **作者 / 歸屬:** REA (morluto/rea)
- **核對日期:** 2026-12-23
- **收錄狀態:** 已閱讀公開原文，未獨立復跑作者測試。
- **分析目標:** Windows Calculator 11.2508.4.0 (x64), CalcViewModel.dll

## 想解決什麼問題

為什麼換個運算子，百分比的算法就變了？

## REA 具體做了什麼

分析人員找出函式後，REA 4.1.0 傳回指令與虛擬碼。

## 原作者報告的成果

乘除時取 x/100，加法時取前一個數的 x%。微軟測試的預期結果為 6 × 6% = 0.36、50 + 20% = 60。

## 侷限與未驗證項

無法確認安裝套件對應的原始碼版本。團隊僅閱讀測試，未完成介面輸入驗證。

## 可以借鑑什麼

對照原始碼核對運算子編號。

## 原文中的 REA 使用證據

短摘錄簡化了排版，完整上下文以原文為準。

> REA supplied pseudocode, original instructions, calls and references.

## 原始來源

- [公開原文 / 固定版本證據](https://github.com/morluto/rea/blob/1b9528dabe6b4bf7c3cfa27035b1f37867e65840/website/evidence/calculator-and-dino.md#windows-calculator)
- [專案 / 演示](https://rea.tools/)
- [補充來源 1](https://github.com/microsoft/calculator/blob/d125246a4e19842ce1332e6c7839cf0e110027d8/src/CalcManager/Header%20Files/CCommand.h)
- [補充來源 2](https://github.com/microsoft/calculator/blob/d125246a4e19842ce1332e6c7839cf0e110027d8/src/CalcManager/CEngine/scifunc.cpp#L98-L111)
- [補充來源 3](https://github.com/microsoft/calculator/blob/d125246a4e19842ce1332e6c7839cf0e110027d8/src/CalculatorUnitTests/CalculatorManagerTest.cpp#L350-L370)

本頁為獨立整理，成果歸原作者。目標軟體、安裝包和完整反編譯輸出不在此分發。

<!-- 由案例資料生成；如需更新，請編輯資料檔案。 -->
