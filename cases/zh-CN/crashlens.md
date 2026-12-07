# crashlens 用 REA 读取 Linux 崩溃记录

[← 返回全部案例](../../README.zh-CN.md) · 工具与集成

[English](../crashlens.md) · [简体中文](../zh-CN/crashlens.md) · [繁體中文](../zh-TW/crashlens.md) · [日本語](../ja/crashlens.md) · [한국어](../ko/crashlens.md) · [Español](../es/crashlens.md) · [Français](../fr/crashlens.md) · [Deutsch](../de/crashlens.md) · [Português (Brasil)](../pt-BR/crashlens.md) · [Русский](../ru/crashlens.md) · [العربية](../ar/crashlens.md) · [हिन्दी](../hi/crashlens.md)

- **作者 / 归属:** mingleiw
- **核对日期:** 2026-12-07
- **收录状态:** 已阅读公开原文，未独立复跑作者测试。
- **分析目标:** Linux 核心转储及对应的可执行文件

## 想解决什么问题

怎样把已保存的崩溃记录转成可追溯证据的报告？

## REA 具体做了什么

命令行工具调用 REA 读取崩溃记录和二进制布局。

## 原作者报告的成果

作者公开了原生程序崩溃报告示例，区分观察结果、计算结果和推测。

## 局限与未验证项

示例覆盖一次特定崩溃。此次收录核查了源代码和报告。

## 可以借鉴什么

让诊断结论对应原始证据，并标明推测。

## 原文中的 REA 使用证据

短摘录简化了排版，完整上下文以原文为准。

> crashlens is built on [REA](https://github.com/morluto/rea)

## 原始来源

- [公开原文 / 固定版本证据](https://github.com/mingleiw/crashlens/blob/a98175febdbcfdcc507b22a529b36573951dcb1b/README.md#how-it-works)
- [项目 / 演示](https://github.com/mingleiw/crashlens)
- [补充来源 1](https://github.com/mingleiw/crashlens/blob/a98175febdbcfdcc507b22a529b36573951dcb1b/src/rea.ts#L167-L183)
- [补充来源 2](https://github.com/mingleiw/crashlens/blob/a98175febdbcfdcc507b22a529b36573951dcb1b/README.md#whats-in-a-report)
- [补充来源 3](https://github.com/mingleiw/crashlens/blob/a98175febdbcfdcc507b22a529b36573951dcb1b/docs/images/report.png)

本页为独立整理，成果归原作者。目标软件、安装包和完整反编译输出不在此分发。

<!-- 由案例数据生成；如需更新，请编辑数据文件。 -->
