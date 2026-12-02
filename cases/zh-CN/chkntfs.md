# chkntfs：核实 Linux 下的 NTFS 修复行为

[← 返回全部案例](../../README.zh-CN.md) · 应用实践

[English](../chkntfs.md) · [简体中文](../zh-CN/chkntfs.md) · [繁體中文](../zh-TW/chkntfs.md) · [日本語](../ja/chkntfs.md) · [한국어](../ko/chkntfs.md) · [Español](../es/chkntfs.md) · [Français](../fr/chkntfs.md) · [Deutsch](../de/chkntfs.md) · [Português (Brasil)](../pt-BR/chkntfs.md) · [Русский](../ru/chkntfs.md) · [العربية](../ar/chkntfs.md) · [हिन्दी](../hi/chkntfs.md)

- **作者 / 归属:** aperkins81
- **核对日期:** 2026-12-02
- **收录状态:** 已阅读公开原文，未独立复跑作者测试。
- **分析目标:** ntfsfix 和 libntfs-3g.so.91

## 想解决什么问题

Linux 上的 NTFS 检查工具怎样核实修复操作的预期行为？

## REA 具体做了什么

作者用 REA 6.10.1 和 Ghidra 查看已安装库如何处理卷标志和重置日志，再与上游源代码对照。

## 原作者报告的成果

作者公开了支持只读诊断的 Rust 检查工具，并报告了在测试镜像上进行的验证。

## 局限与未验证项

结论适用于已检查的构建和公开的测试场景。本目录审阅了公开资料。

## 可以借鉴什么

对照已安装的实现和上游源代码，用测试镜像验证修复行为。

## 原文中的 REA 使用证据

短摘录简化了排版，完整上下文以原文为准。

> REA (github.com/morluto/rea) + Ghidra decompiled
`ntfs_volume_write_flags` and `ntfs_logfile_reset` from the installed
`libntfs-3g.so.91`

## 原始来源

- [公开原文 / 固定版本证据](https://github.com/aperkins81/chkntfs/blob/d2cec5e55b194cd0e26955e0922008f3aead9083/README.md#why-the-fix-semantics-are-trustworthy)
- [项目 / 演示](https://github.com/aperkins81/chkntfs)
- [补充来源 1](https://github.com/aperkins81/chkntfs/blob/d2cec5e55b194cd0e26955e0922008f3aead9083/docs/rea-findings.md)
- [补充来源 2](https://github.com/aperkins81/chkntfs/blob/d2cec5e55b194cd0e26955e0922008f3aead9083/README.md#build-and-test)

本页为独立整理，成果归原作者。目标软件、安装包和完整反编译输出不在此分发。

<!-- 由案例数据生成；如需更新，请编辑数据文件。 -->
