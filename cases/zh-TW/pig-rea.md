# pig-rea：為 PiG 封裝固定版本的 REA 執行環境

[← 返回全部案例](../../README.zh-TW.md) · 工具與整合

[English](../pig-rea.md) · [简体中文](../zh-CN/pig-rea.md) · [繁體中文](../zh-TW/pig-rea.md) · [日本語](../ja/pig-rea.md) · [한국어](../ko/pig-rea.md) · [Español](../es/pig-rea.md) · [Français](../fr/pig-rea.md) · [Deutsch](../de/pig-rea.md) · [Português (Brasil)](../pt-BR/pig-rea.md) · [Русский](../ru/pig-rea.md) · [العربية](../ar/pig-rea.md) · [हिन्दी](../hi/pig-rea.md)

本語言版本由簡體中文編輯稿自動轉換為繁體中文；引文保留原文語言。措辭不明時請參考英文主版本及原始來源。

- **作者 / 歸屬:** Pi-in-Go
- **核對日期:** 2026-12-03
- **收錄狀態:** 已閱讀公開原文，未獨立復跑作者測試。
- **分析目標:** PiG、REA 6.8.0 和固定版本的 Node.js

## 想解決什麼問題

本機整合如何維持 REA 執行環境的版本一致性？

## REA 具體做了什麼

Go 擴充功能解開內嵌的執行環境，並註冊 REA 的本機 MCP 伺服器。

## 原作者報告的成果

專案公開了擴充功能和顯示工具呼叫結果的面板。整合測試以指令碼模擬模型，檢查 REA 是否回應工作階段狀態查詢。

## 侷限與未驗證項

測試驗證連線，未開啟分析目標。本目錄審閱了原始碼和測試定義。

## 可以借鑑什麼

固定執行環境依賴項目的版本，並顯示目前版本及呼叫結果。

## 原文中的 REA 使用證據

短摘錄簡化了排版，完整上下文以原文為準。

> m.err = ext.RegisterMcpServer(serverName, m.serverConfig())

## 原始來源

- [公開原文 / 固定版本證據](https://github.com/Pi-in-Go/pig-rea/blob/43d6d7c47a19479ed1b5f27daf2b4cbbc7f792f3/components/rea/extensions/rea/extension.go)
- [專案 / 演示](https://github.com/Pi-in-Go/pig-rea)
- [補充來源 1](https://github.com/Pi-in-Go/pig-rea/blob/43d6d7c47a19479ed1b5f27daf2b4cbbc7f792f3/components/rea/extensions/rea-dashboard/README.md)
- [補充來源 2](https://github.com/Pi-in-Go/pig-rea/blob/43d6d7c47a19479ed1b5f27daf2b4cbbc7f792f3/components/rea/tests/harness.test.mjs#L91-L115)
- [補充來源 3](https://github.com/Pi-in-Go/pig-rea/blob/43d6d7c47a19479ed1b5f27daf2b4cbbc7f792f3/components/rea/rea.lock.json)

本頁為獨立整理，成果歸原作者。目標軟體、安裝包和完整反編譯輸出不在此分發。

<!-- 由案例資料生成；如需更新，請編輯資料檔案。 -->
