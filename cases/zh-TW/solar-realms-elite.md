# Solar Realms Elite：保存 DOS 電子布告欄遊戲

[← 返回全部案例](../../README.zh-TW.md) · 遊戲實踐

[English](../solar-realms-elite.md) · [简体中文](../zh-CN/solar-realms-elite.md) · [繁體中文](../zh-TW/solar-realms-elite.md) · [日本語](../ja/solar-realms-elite.md) · [한국어](../ko/solar-realms-elite.md) · [Español](../es/solar-realms-elite.md) · [Français](../fr/solar-realms-elite.md) · [Deutsch](../de/solar-realms-elite.md) · [Português (Brasil)](../pt-BR/solar-realms-elite.md) · [Русский](../ru/solar-realms-elite.md) · [العربية](../ar/solar-realms-elite.md) · [हिन्दी](../hi/solar-realms-elite.md)

本語言版本由簡體中文編輯稿自動轉換為繁體中文；引文保留原文語言。措辭不明時請參考英文主版本及原始來源。

- **作者 / 歸屬:** formix
- **核對日期:** 2026-12-02
- **收錄狀態:** 已閱讀公開原文，未獨立復跑作者測試。
- **分析目標:** DOS 遊戲 Solar Realms Elite 0.994b

## 想解決什麼問題

原始碼遺失後，如何在 Linux 上保存這款電子布告欄遊戲？

## REA 具體做了什麼

REA 透過 Ghidra 後端初步分析 SRE.EXE，完整匯出由 Ghidra 直接完成。

## 原作者報告的成果

維護者公開了 Rust 重製版、存檔格式說明，以及與部分 DOSBox 原版執行結果的比對。

## 侷限與未驗證項

部分還原數值仍待確認。維護者尚未進行多人連續多天的共用對局測試。本目錄審閱了公開資料。

## 可以借鑑什麼

記錄原版規則，再用原版存檔驗證。

## 原文中的 REA 使用證據

短摘錄簡化了排版，完整上下文以原文為準。

> REA ran the first analysis of `SRE.EXE` through its Ghidra provider

## 原始來源

- [公開原文 / 固定版本證據](https://github.com/formix/sre/blob/a246564d1a4420395da5ef02e3b24f4f67779069/README.md#history)
- [專案 / 演示](https://github.com/formix/sre)
- [補充來源 1](https://github.com/formix/sre/blob/a246564d1a4420395da5ef02e3b24f4f67779069/docs/game/verification.md)
- [補充來源 2](https://github.com/formix/sre/blob/a246564d1a4420395da5ef02e3b24f4f67779069/TESTING.md)

本頁為獨立整理，成果歸原作者。目標軟體、安裝包和完整反編譯輸出不在此分發。

<!-- 由案例資料生成；如需更新，請編輯資料檔案。 -->
