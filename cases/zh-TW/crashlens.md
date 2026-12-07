# crashlens 用 REA 讀取 Linux 當機記錄

[← 返回全部案例](../../README.zh-TW.md) · 工具與整合

[English](../crashlens.md) · [简体中文](../zh-CN/crashlens.md) · [繁體中文](../zh-TW/crashlens.md) · [日本語](../ja/crashlens.md) · [한국어](../ko/crashlens.md) · [Español](../es/crashlens.md) · [Français](../fr/crashlens.md) · [Deutsch](../de/crashlens.md) · [Português (Brasil)](../pt-BR/crashlens.md) · [Русский](../ru/crashlens.md) · [العربية](../ar/crashlens.md) · [हिन्दी](../hi/crashlens.md)

本語言版本由簡體中文編輯稿自動轉換為繁體中文；引文保留原文語言。措辭不明時請參考英文主版本及原始來源。

- **作者 / 歸屬:** mingleiw
- **核對日期:** 2026-12-07
- **收錄狀態:** 已閱讀公開原文，未獨立復跑作者測試。
- **分析目標:** Linux 核心傾印與對應的執行檔

## 想解決什麼問題

如何將已儲存的當機記錄轉成證據可追溯的報告？

## REA 具體做了什麼

命令列工具呼叫 REA 讀取當機記錄與二進位配置。

## 原作者報告的成果

作者公開了原生程式當機報告範例，區分觀察結果、計算結果與推測。

## 侷限與未驗證項

範例涵蓋一次特定當機。本目錄查核了原始碼與報告。

## 可以借鑑什麼

讓診斷結論對應原始證據，並標註推測。

## 原文中的 REA 使用證據

短摘錄簡化了排版，完整上下文以原文為準。

> crashlens is built on [REA](https://github.com/morluto/rea)

## 原始來源

- [公開原文 / 固定版本證據](https://github.com/mingleiw/crashlens/blob/a98175febdbcfdcc507b22a529b36573951dcb1b/README.md#how-it-works)
- [專案 / 演示](https://github.com/mingleiw/crashlens)
- [補充來源 1](https://github.com/mingleiw/crashlens/blob/a98175febdbcfdcc507b22a529b36573951dcb1b/src/rea.ts#L167-L183)
- [補充來源 2](https://github.com/mingleiw/crashlens/blob/a98175febdbcfdcc507b22a529b36573951dcb1b/README.md#whats-in-a-report)
- [補充來源 3](https://github.com/mingleiw/crashlens/blob/a98175febdbcfdcc507b22a529b36573951dcb1b/docs/images/report.png)

本頁為獨立整理，成果歸原作者。目標軟體、安裝包和完整反編譯輸出不在此分發。

<!-- 由案例資料生成；如需更新，請編輯資料檔案。 -->
