# Solar Realms Elite：保存 DOS 电子公告板游戏

[← 返回全部案例](../../README.zh-CN.md) · 游戏实践

[English](../solar-realms-elite.md) · [简体中文](../zh-CN/solar-realms-elite.md) · [繁體中文](../zh-TW/solar-realms-elite.md) · [日本語](../ja/solar-realms-elite.md) · [한국어](../ko/solar-realms-elite.md) · [Español](../es/solar-realms-elite.md) · [Français](../fr/solar-realms-elite.md) · [Deutsch](../de/solar-realms-elite.md) · [Português (Brasil)](../pt-BR/solar-realms-elite.md) · [Русский](../ru/solar-realms-elite.md) · [العربية](../ar/solar-realms-elite.md) · [हिन्दी](../hi/solar-realms-elite.md)

- **作者 / 归属:** formix
- **核对日期:** 2026-12-02
- **收录状态:** 已阅读公开原文，未独立复跑作者测试。
- **分析目标:** DOS 游戏 Solar Realms Elite 0.994b

## 想解决什么问题

源代码丢失后，怎样在 Linux 上保存这款电子公告板游戏？

## REA 具体做了什么

REA 通过其 Ghidra 后端初步分析 SRE.EXE，完整导出由 Ghidra 直接完成。

## 原作者报告的成果

维护者公开了 Rust 重制版、存档格式说明，以及与部分 DOSBox 原版运行结果的对照。

## 局限与未验证项

部分还原数值仍待确认。维护者尚未进行多人连续多天的共享对局测试。本目录审阅了公开资料。

## 可以借鉴什么

把规则写成文档，再用原版存档验证。

## 原文中的 REA 使用证据

短摘录简化了排版，完整上下文以原文为准。

> REA ran the first analysis of `SRE.EXE` through its Ghidra provider

## 原始来源

- [公开原文 / 固定版本证据](https://github.com/formix/sre/blob/a246564d1a4420395da5ef02e3b24f4f67779069/README.md#history)
- [项目 / 演示](https://github.com/formix/sre)
- [补充来源 1](https://github.com/formix/sre/blob/a246564d1a4420395da5ef02e3b24f4f67779069/docs/game/verification.md)
- [补充来源 2](https://github.com/formix/sre/blob/a246564d1a4420395da5ef02e3b24f4f67779069/TESTING.md)

本页为独立整理，成果归原作者。目标软件、安装包和完整反编译输出不在此分发。

<!-- 由案例数据生成；如需更新，请编辑数据文件。 -->
