# Windows 计算器的百分比规则

[← 返回全部案例](../../README.zh-CN.md) · 官方案例

[English](../windows-calculator-percent.md) · [简体中文](../zh-CN/windows-calculator-percent.md) · [繁體中文](../zh-TW/windows-calculator-percent.md) · [日本語](../ja/windows-calculator-percent.md) · [한국어](../ko/windows-calculator-percent.md) · [Español](../es/windows-calculator-percent.md) · [Français](../fr/windows-calculator-percent.md) · [Deutsch](../de/windows-calculator-percent.md) · [Português (Brasil)](../pt-BR/windows-calculator-percent.md) · [Русский](../ru/windows-calculator-percent.md) · [العربية](../ar/windows-calculator-percent.md) · [हिन्दी](../hi/windows-calculator-percent.md)

- **作者 / 归属:** REA (morluto/rea)
- **核对日期:** 2026-12-23
- **收录状态:** 已阅读公开原文，未独立复跑作者测试。
- **分析目标:** Windows Calculator 11.2508.4.0 (x64), CalcViewModel.dll

## 想解决什么问题

为什么换个运算符，百分号的算法就变了？

## REA 具体做了什么

分析人员定位函数后，REA 4.1.0 返回了指令和伪代码。

## 原作者报告的成果

乘除时取 x/100，加法时取前一个数的 x%。微软测试中的预期结果为 6 × 6% = 0.36、50 + 20% = 60。

## 局限与未验证项

安装包对应的构建提交未知。团队只阅读了测试，未完成界面输入验证。

## 可以借鉴什么

对照源码核实运算符编号。

## 原文中的 REA 使用证据

短摘录简化了排版，完整上下文以原文为准。

> REA supplied pseudocode, original instructions, calls and references.

## 原始来源

- [公开原文 / 固定版本证据](https://github.com/morluto/rea/blob/1b9528dabe6b4bf7c3cfa27035b1f37867e65840/website/evidence/calculator-and-dino.md#windows-calculator)
- [项目 / 演示](https://rea.tools/)
- [补充来源 1](https://github.com/microsoft/calculator/blob/d125246a4e19842ce1332e6c7839cf0e110027d8/src/CalcManager/Header%20Files/CCommand.h)
- [补充来源 2](https://github.com/microsoft/calculator/blob/d125246a4e19842ce1332e6c7839cf0e110027d8/src/CalcManager/CEngine/scifunc.cpp#L98-L111)
- [补充来源 3](https://github.com/microsoft/calculator/blob/d125246a4e19842ce1332e6c7839cf0e110027d8/src/CalculatorUnitTests/CalculatorManagerTest.cpp#L350-L370)

本页为独立整理，成果归原作者。目标软件、安装包和完整反编译输出不在此分发。

<!-- 由案例数据生成；如需更新，请编辑数据文件。 -->
