# Sonic 1 網頁移植記錄了一次 REA 連線測試

[← 返回全部案例](../../README.zh-TW.md) · 遊戲實踐

[English](../sonic1-web-recomp.md) · [简体中文](../zh-CN/sonic1-web-recomp.md) · [繁體中文](../zh-TW/sonic1-web-recomp.md) · [日本語](../ja/sonic1-web-recomp.md) · [한국어](../ko/sonic1-web-recomp.md) · [Español](../es/sonic1-web-recomp.md) · [Français](../fr/sonic1-web-recomp.md) · [Deutsch](../de/sonic1-web-recomp.md) · [Português (Brasil)](../pt-BR/sonic1-web-recomp.md) · [Русский](../ru/sonic1-web-recomp.md) · [العربية](../ar/sonic1-web-recomp.md) · [हिन्दी](../hi/sonic1-web-recomp.md)

本語言版本由簡體中文編輯稿自動轉換為繁體中文；引文保留原文語言。措辭不明時請參考英文主版本及原始來源。

- **作者 / 歸屬:** lochesystem
- **核對日期:** 2026-12-06
- **收錄狀態:** 已閱讀公開原文，未獨立復跑作者測試。
- **分析目標:** Mega Drive 和 Genesis 版 Sonic the Hedgehog

## 想解決什麼問題

用 REA 研究 Sonic 1 網頁移植時，能否連上 Ghidra？

## REA 具體做了什麼

作者測試了 REA 7.0.0。MCP 檢查找到了預期的全部 274 個工具，主機拒絕建立 Ghidra 橋接所需的本機 Unix 通訊端。

## 原作者報告的成果

專案公開了檢查結果與瀏覽器原型。作者直接用 Ghidra 檢查 ROM，再用 Unicorn 比對部分常式。

## 侷限與未驗證項

測試主機上的 REA 原生連線失敗。比對僅涵蓋部分常式。本目錄查核了公開資料。

## 可以借鑑什麼

分別記錄 MCP 可用性、原生連線結果和常式驗證。

## 原文中的 REA 使用證據

短摘錄簡化了排版，完整上下文以原文為準。

> O REA 7.0.0 foi instalado e seu transporte MCP foi testado neste ambiente.

## 原始來源

- [公開原文 / 固定版本證據](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/README.md#rea)
- [專案 / 演示](https://github.com/lochesystem/sonic1-web-recomp)
- [補充來源 1](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/evidence/rea-status.json)
- [補充來源 2](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/docs/GHIDRA.md)
- [補充來源 3](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/docs/CALCSINE.md)

本頁為獨立整理，成果歸原作者。目標軟體、安裝包和完整反編譯輸出不在此分發。

<!-- 由案例資料生成；如需更新，請編輯資料檔案。 -->
