# 網頁版恐龍遊戲的加速規則

[← 返回全部案例](../../README.zh-TW.md) · 官方案例

[English](../dino-speed.md) · [简体中文](../zh-CN/dino-speed.md) · [繁體中文](../zh-TW/dino-speed.md) · [日本語](../ja/dino-speed.md) · [한국어](../ko/dino-speed.md) · [Español](../es/dino-speed.md) · [Français](../fr/dino-speed.md) · [Deutsch](../de/dino-speed.md) · [Português (Brasil)](../pt-BR/dino-speed.md) · [Русский](../ru/dino-speed.md) · [العربية](../ar/dino-speed.md) · [हिन्दी](../hi/dino-speed.md)

本語言版本由簡體中文編輯稿自動轉換為繁體中文；引文保留原文語言。措辭不明時請參考英文主版本及原始來源。

- **作者 / 歸屬:** REA (morluto/rea)
- **核對日期:** 2026-12-23
- **收錄狀態:** 已閱讀公開原文，未獨立復跑作者測試。
- **分析目標:** wayou/t-rex-runner (HTTP, Chrome 150.0.7871.124)

## 想解決什麼問題

速度能超過 13 嗎？

## REA 具體做了什麼

REA 4.1.0 從執行中的 HTTP 網頁讀取 index.js。

## 原作者報告的成果

初速為 6。每次更新時，若未碰撞且速度低於 13，就加 0.001。團隊另用 Playwright 測得，更新 10,000 次後速度約為 13.001。

## 侷限與未驗證項

僅重現 wayou 網頁版的速度規則，未分析 chrome://dino/。

## 可以借鑑什麼

留意程式是在加速前還是加速後判斷門檻。

## 原文中的 REA 使用證據

短摘錄簡化了排版，完整上下文以原文為準。

> REA inspected the HTTP page
<https://wayou.github.io/t-rex-runner/> in an owned Chrome 150.0.7871.124
session through a loopback debugging connection.

## 原始來源

- [公開原文 / 固定版本證據](https://github.com/morluto/rea/blob/1b9528dabe6b4bf7c3cfa27035b1f37867e65840/website/evidence/calculator-and-dino.md#dinosaur-speed)
- [專案 / 演示](https://rea.tools/examples/dino-lab/)
- [補充來源 1](https://github.com/wayou/t-rex-runner/blob/5455bfa408ec6b707c7300ff194b7390733a766d/index.js#L106-L135)
- [補充來源 2](https://github.com/wayou/t-rex-runner/blob/5455bfa408ec6b707c7300ff194b7390733a766d/index.js#L565-L571)

本頁為獨立整理，成果歸原作者。目標軟體、安裝包和完整反編譯輸出不在此分發。

<!-- 由案例資料生成；如需更新，請編輯資料檔案。 -->
