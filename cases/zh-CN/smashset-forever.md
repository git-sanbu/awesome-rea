# SmashSet Forever：保存日本免费游戏及其存档

[← 返回全部案例](../../README.zh-CN.md) · 游戏实践

[English](../smashset-forever.md) · [简体中文](../zh-CN/smashset-forever.md) · [繁體中文](../zh-TW/smashset-forever.md) · [日本語](../ja/smashset-forever.md) · [한국어](../ko/smashset-forever.md) · [Español](../es/smashset-forever.md) · [Français](../fr/smashset-forever.md) · [Deutsch](../de/smashset-forever.md) · [Português (Brasil)](../pt-BR/smashset-forever.md) · [Русский](../ru/smashset-forever.md) · [العربية](../ar/smashset-forever.md) · [हिन्दी](../hi/smashset-forever.md)

- **作者 / 归属:** VFansss
- **核对日期:** 2026-12-01
- **收录状态:** 已阅读公开原文，未独立复跑作者测试。
- **分析目标:** Windows 平台的日本免费游戏 SmashSet v2.3

## 想解决什么问题

怎样让游戏在现代平台运行，同时保留原版存档格式？

## REA 具体做了什么

维护者使用 REA 和 Ghidra 研究 SmashSet.exe，记录计时、输入和游戏模式的行为。

## 原作者报告的成果

项目公开了 C++20/SDL3 引擎，并记录原版存档格式。v1.1.0 提供 Windows、macOS 和 Android 版本。新增设置存入 Forever.dat。

## 局限与未验证项

运行需要原版游戏素材。来源将这项研究共同归功于两款工具。此次审阅仅核查公开资料，未运行发布版或测试存档兼容性。

## 可以借鉴什么

记录原版行为和存档格式，单独保存新增设置。

## 原文中的 REA 使用证据

短摘录简化了排版，完整上下文以原文为准。

> used, alongside Ghidra, to study `SmashSet.exe` and write the behavioral specifications

## 原始来源

- [公开原文 / 固定版本证据](https://github.com/VFansss/smashset-forever/blob/5a2d381219b9c7277e14afefa71883a00b0d4f72/README.md#development-tools)
- [项目 / 演示](https://github.com/VFansss/smashset-forever)
- [补充来源 1](https://github.com/VFansss/smashset-forever/blob/5a2d381219b9c7277e14afefa71883a00b0d4f72/docs/re/README.md)
- [补充来源 2](https://github.com/VFansss/smashset-forever/blob/5a2d381219b9c7277e14afefa71883a00b0d4f72/docs/SAVEDATA.md)
- [补充来源 3](https://github.com/VFansss/smashset-forever/releases/tag/v1.1.0)

本页为独立整理，成果归原作者。目标软件、安装包和完整反编译输出不在此分发。

<!-- 由案例数据生成；如需更新，请编辑数据文件。 -->
