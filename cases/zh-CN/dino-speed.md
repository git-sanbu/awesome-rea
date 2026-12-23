# 网页版恐龙游戏的加速规则

[← 返回全部案例](../../README.zh-CN.md) · 官方案例

[English](../dino-speed.md) · [简体中文](../zh-CN/dino-speed.md) · [繁體中文](../zh-TW/dino-speed.md) · [日本語](../ja/dino-speed.md) · [한국어](../ko/dino-speed.md) · [Español](../es/dino-speed.md) · [Français](../fr/dino-speed.md) · [Deutsch](../de/dino-speed.md) · [Português (Brasil)](../pt-BR/dino-speed.md) · [Русский](../ru/dino-speed.md) · [العربية](../ar/dino-speed.md) · [हिन्दी](../hi/dino-speed.md)

- **作者 / 归属:** REA (morluto/rea)
- **核对日期:** 2026-12-23
- **收录状态:** 已阅读公开原文，未独立复跑作者测试。
- **分析目标:** wayou/t-rex-runner (HTTP, Chrome 150.0.7871.124)

## 想解决什么问题

速度能超过 13 吗？

## REA 具体做了什么

REA 4.1.0 从运行中的 HTTP 页面读取 index.js。

## 原作者报告的成果

初速为 6。每次更新时，若没有碰撞且速度低于 13，就加 0.001。团队另用 Playwright 测得，更新 10,000 次后速度约为 13.001。

## 局限与未验证项

仅还原了 wayou 网页版的速度规则，未分析 chrome://dino/。

## 可以借鉴什么

留意程序是在加速前还是加速后判断阈值。

## 原文中的 REA 使用证据

短摘录简化了排版，完整上下文以原文为准。

> REA inspected the HTTP page
<https://wayou.github.io/t-rex-runner/> in an owned Chrome 150.0.7871.124
session through a loopback debugging connection.

## 原始来源

- [公开原文 / 固定版本证据](https://github.com/morluto/rea/blob/1b9528dabe6b4bf7c3cfa27035b1f37867e65840/website/evidence/calculator-and-dino.md#dinosaur-speed)
- [项目 / 演示](https://rea.tools/examples/dino-lab/)
- [补充来源 1](https://github.com/wayou/t-rex-runner/blob/5455bfa408ec6b707c7300ff194b7390733a766d/index.js#L106-L135)
- [补充来源 2](https://github.com/wayou/t-rex-runner/blob/5455bfa408ec6b707c7300ff194b7390733a766d/index.js#L565-L571)

本页为独立整理，成果归原作者。目标软件、安装包和完整反编译输出不在此分发。

<!-- 由案例数据生成；如需更新，请编辑数据文件。 -->
