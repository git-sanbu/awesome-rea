# pig-rea：为 PiG 打包固定版本的 REA 运行环境

[← 返回全部案例](../../README.zh-CN.md) · 工具与集成

[English](../pig-rea.md) · [简体中文](../zh-CN/pig-rea.md) · [繁體中文](../zh-TW/pig-rea.md) · [日本語](../ja/pig-rea.md) · [한국어](../ko/pig-rea.md) · [Español](../es/pig-rea.md) · [Français](../fr/pig-rea.md) · [Deutsch](../de/pig-rea.md) · [Português (Brasil)](../pt-BR/pig-rea.md) · [Русский](../ru/pig-rea.md) · [العربية](../ar/pig-rea.md) · [हिन्दी](../hi/pig-rea.md)

- **作者 / 归属:** Pi-in-Go
- **核对日期:** 2026-12-03
- **收录状态:** 已阅读公开原文，未独立复跑作者测试。
- **分析目标:** PiG、REA 6.8.0 和固定版本的 Node.js

## 想解决什么问题

本地集成怎样保持 REA 运行环境版本一致？

## REA 具体做了什么

Go 扩展解包内置的运行环境，并注册 REA 的本地 MCP 服务。

## 原作者报告的成果

项目公开了扩展和展示工具调用结果的面板。集成测试使用脚本模拟模型，检查 REA 是否响应会话状态查询。

## 局限与未验证项

测试只验证连接，未打开分析目标。本目录审阅了源代码和测试定义。

## 可以借鉴什么

固定运行环境依赖，展示当前版本和调用结果。

## 原文中的 REA 使用证据

短摘录简化了排版，完整上下文以原文为准。

> m.err = ext.RegisterMcpServer(serverName, m.serverConfig())

## 原始来源

- [公开原文 / 固定版本证据](https://github.com/Pi-in-Go/pig-rea/blob/43d6d7c47a19479ed1b5f27daf2b4cbbc7f792f3/components/rea/extensions/rea/extension.go)
- [项目 / 演示](https://github.com/Pi-in-Go/pig-rea)
- [补充来源 1](https://github.com/Pi-in-Go/pig-rea/blob/43d6d7c47a19479ed1b5f27daf2b4cbbc7f792f3/components/rea/extensions/rea-dashboard/README.md)
- [补充来源 2](https://github.com/Pi-in-Go/pig-rea/blob/43d6d7c47a19479ed1b5f27daf2b4cbbc7f792f3/components/rea/tests/harness.test.mjs#L91-L115)
- [补充来源 3](https://github.com/Pi-in-Go/pig-rea/blob/43d6d7c47a19479ed1b5f27daf2b4cbbc7f792f3/components/rea/rea.lock.json)

本页为独立整理，成果归原作者。目标软件、安装包和完整反编译输出不在此分发。

<!-- 由案例数据生成；如需更新，请编辑数据文件。 -->
