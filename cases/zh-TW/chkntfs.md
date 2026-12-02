# chkntfs：查核 Linux 上的 NTFS 修復行為

[← 返回全部案例](../../README.zh-TW.md) · 應用實踐

[English](../chkntfs.md) · [简体中文](../zh-CN/chkntfs.md) · [繁體中文](../zh-TW/chkntfs.md) · [日本語](../ja/chkntfs.md) · [한국어](../ko/chkntfs.md) · [Español](../es/chkntfs.md) · [Français](../fr/chkntfs.md) · [Deutsch](../de/chkntfs.md) · [Português (Brasil)](../pt-BR/chkntfs.md) · [Русский](../ru/chkntfs.md) · [العربية](../ar/chkntfs.md) · [हिन्दी](../hi/chkntfs.md)

本語言版本由簡體中文編輯稿自動轉換為繁體中文；引文保留原文語言。措辭不明時請參考英文主版本及原始來源。

- **作者 / 歸屬:** aperkins81
- **核對日期:** 2026-12-02
- **收錄狀態:** 已閱讀公開原文，未獨立復跑作者測試。
- **分析目標:** ntfsfix 和 libntfs-3g.so.91

## 想解決什麼問題

Linux 上的 NTFS 檢查工具如何查核修復作業的預期行為？

## REA 具體做了什麼

作者用 REA 6.10.1 和 Ghidra 檢查已安裝的函式庫如何處理磁碟區旗標和重設日誌，再與上游原始碼比對。

## 原作者報告的成果

作者公開了支援唯讀診斷的 Rust 檢查工具，並記錄測試映像的驗證情形。

## 侷限與未驗證項

結論涵蓋已檢查的組建與公開的測試情境。本目錄審閱了公開資料。

## 可以借鑑什麼

將已安裝的實作與上游原始碼比對，並用測試映像驗證修復行為。

## 原文中的 REA 使用證據

短摘錄簡化了排版，完整上下文以原文為準。

> REA (github.com/morluto/rea) + Ghidra decompiled
`ntfs_volume_write_flags` and `ntfs_logfile_reset` from the installed
`libntfs-3g.so.91`

## 原始來源

- [公開原文 / 固定版本證據](https://github.com/aperkins81/chkntfs/blob/d2cec5e55b194cd0e26955e0922008f3aead9083/README.md#why-the-fix-semantics-are-trustworthy)
- [專案 / 演示](https://github.com/aperkins81/chkntfs)
- [補充來源 1](https://github.com/aperkins81/chkntfs/blob/d2cec5e55b194cd0e26955e0922008f3aead9083/docs/rea-findings.md)
- [補充來源 2](https://github.com/aperkins81/chkntfs/blob/d2cec5e55b194cd0e26955e0922008f3aead9083/README.md#build-and-test)

本頁為獨立整理，成果歸原作者。目標軟體、安裝包和完整反編譯輸出不在此分發。

<!-- 由案例資料生成；如需更新，請編輯資料檔案。 -->
