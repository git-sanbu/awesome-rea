# SmashSet Forever：保存日本免費遊戲與原版存檔

[← 返回全部案例](../../README.zh-TW.md) · 遊戲實踐

[English](../smashset-forever.md) · [简体中文](../zh-CN/smashset-forever.md) · [繁體中文](../zh-TW/smashset-forever.md) · [日本語](../ja/smashset-forever.md) · [한국어](../ko/smashset-forever.md) · [Español](../es/smashset-forever.md) · [Français](../fr/smashset-forever.md) · [Deutsch](../de/smashset-forever.md) · [Português (Brasil)](../pt-BR/smashset-forever.md) · [Русский](../ru/smashset-forever.md) · [العربية](../ar/smashset-forever.md) · [हिन्दी](../hi/smashset-forever.md)

本語言版本由簡體中文編輯稿自動轉換為繁體中文；引文保留原文語言。措辭不明時請參考英文主版本及原始來源。

- **作者 / 歸屬:** VFansss
- **核對日期:** 2026-12-01
- **收錄狀態:** 已閱讀公開原文，未獨立復跑作者測試。
- **分析目標:** Windows 平台的日本免費遊戲 SmashSet v2.3

## 想解決什麼問題

如何讓遊戲在現代平台執行，同時保留原版存檔格式？

## REA 具體做了什麼

維護者使用 REA 和 Ghidra 研究 SmashSet.exe，記錄計時、輸入和遊戲模式的行為。

## 原作者報告的成果

專案公開了 C++20/SDL3 引擎，並記錄原版存檔格式。v1.1.0 提供 Windows、macOS 和 Android 版本。新增設定儲存在 Forever.dat。

## 侷限與未驗證項

執行時需要原版遊戲素材。來源將這項研究歸功於兩款工具。此次審閱僅查核公開資料，未執行發布版本或測試存檔相容性。

## 可以借鑑什麼

記錄原版行為和存檔格式，另行儲存新增設定。

## 原文中的 REA 使用證據

短摘錄簡化了排版，完整上下文以原文為準。

> used, alongside Ghidra, to study `SmashSet.exe` and write the behavioral specifications

## 原始來源

- [公開原文 / 固定版本證據](https://github.com/VFansss/smashset-forever/blob/5a2d381219b9c7277e14afefa71883a00b0d4f72/README.md#development-tools)
- [專案 / 演示](https://github.com/VFansss/smashset-forever)
- [補充來源 1](https://github.com/VFansss/smashset-forever/blob/5a2d381219b9c7277e14afefa71883a00b0d4f72/docs/re/README.md)
- [補充來源 2](https://github.com/VFansss/smashset-forever/blob/5a2d381219b9c7277e14afefa71883a00b0d4f72/docs/SAVEDATA.md)
- [補充來源 3](https://github.com/VFansss/smashset-forever/releases/tag/v1.1.0)

本頁為獨立整理，成果歸原作者。目標軟體、安裝包和完整反編譯輸出不在此分發。

<!-- 由案例資料生成；如需更新，請編輯資料檔案。 -->
