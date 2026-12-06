# Sonic 1 网页移植记录了一次 REA 连接测试

[← 返回全部案例](../../README.zh-CN.md) · 游戏实践

[English](../sonic1-web-recomp.md) · [简体中文](../zh-CN/sonic1-web-recomp.md) · [繁體中文](../zh-TW/sonic1-web-recomp.md) · [日本語](../ja/sonic1-web-recomp.md) · [한국어](../ko/sonic1-web-recomp.md) · [Español](../es/sonic1-web-recomp.md) · [Français](../fr/sonic1-web-recomp.md) · [Deutsch](../de/sonic1-web-recomp.md) · [Português (Brasil)](../pt-BR/sonic1-web-recomp.md) · [Русский](../ru/sonic1-web-recomp.md) · [العربية](../ar/sonic1-web-recomp.md) · [हिन्दी](../hi/sonic1-web-recomp.md)

- **作者 / 归属:** lochesystem
- **核对日期:** 2026-12-06
- **收录状态:** 已阅读公开原文，未独立复跑作者测试。
- **分析目标:** Mega Drive 和 Genesis 版《索尼克》

## 想解决什么问题

用 REA 研究 Sonic 1 网页移植时，能否连接 Ghidra？

## REA 具体做了什么

作者测试了 REA 7.0.0。MCP 检查找到了预期的全部 274 个工具，主机拒绝了 Ghidra 桥接所需的本地 Unix 套接字。

## 原作者报告的成果

项目公开了检查结果与浏览器原型。作者直接用 Ghidra 检查 ROM，再用 Unicorn 对照验证部分例程。

## 局限与未验证项

测试主机上的 REA 原生连接失败。对照只覆盖部分例程。本目录核查了公开资料。

## 可以借鉴什么

分别记录 MCP 可用性、原生连接结果和例程验证。

## 原文中的 REA 使用证据

短摘录简化了排版，完整上下文以原文为准。

> O REA 7.0.0 foi instalado e seu transporte MCP foi testado neste ambiente.

## 原始来源

- [公开原文 / 固定版本证据](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/README.md#rea)
- [项目 / 演示](https://github.com/lochesystem/sonic1-web-recomp)
- [补充来源 1](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/evidence/rea-status.json)
- [补充来源 2](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/docs/GHIDRA.md)
- [补充来源 3](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/docs/CALCSINE.md)

本页为独立整理，成果归原作者。目标软件、安装包和完整反编译输出不在此分发。

<!-- 由案例数据生成；如需更新，请编辑数据文件。 -->
