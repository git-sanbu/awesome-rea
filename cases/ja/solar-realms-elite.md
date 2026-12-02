# Solar Realms Elite：DOSの電子掲示板ゲームを保存する

[← すべてのケースに戻る](../../README.ja.md) · ゲーム

[English](../solar-realms-elite.md) · [简体中文](../zh-CN/solar-realms-elite.md) · [繁體中文](../zh-TW/solar-realms-elite.md) · [日本語](../ja/solar-realms-elite.md) · [한국어](../ko/solar-realms-elite.md) · [Español](../es/solar-realms-elite.md) · [Français](../fr/solar-realms-elite.md) · [Deutsch](../de/solar-realms-elite.md) · [Português (Brasil)](../pt-BR/solar-realms-elite.md) · [Русский](../ru/solar-realms-elite.md) · [العربية](../ar/solar-realms-elite.md) · [हिन्दी](../hi/solar-realms-elite.md)

この版は編集英語版から機械翻訳されたものです。元の引用は原文言語のままです。表現が不明瞭な場合は、英語とリンク先の情報源を参照してください。

- **著者/帰属:** formix
- **ソースレビュー日:** 2026-12-02
- **レビュー状況:** 情報源をレビューしました。著者のテストは独立して再実行されません。
- **ターゲット:** DOS版 Solar Realms Elite 0.994b

## 質問

ソースコードが失われた電子掲示板ゲームを Linux でどう保存するか？

## REAがしたこと

REA は Ghidra プロバイダーで SRE.EXE を初期調査し、完全なエクスポートは Ghidra で直接行った。

## 著者が報告した結果

作者は Rust 版、セーブ形式の資料、DOSBox での一部の原版プレイとの比較を公開した。

## 制限と未検証の主張

復元した値には未確認のものがある。複数日にわたる共同プレイのテストは未実施と作者は報告している。本カタログは公開資料を確認した。

## 何を学ぶか

各ルールを文書化し、原版のセーブデータで検証する。

## ソース内の REA 使用の証拠

抜粋の書式設定が簡素化されています。完全な文脈については、元のソースを読んでください。

> REA ran the first analysis of `SRE.EXE` through its Ghidra provider

## オリジナルの情報源

- [一次情報源/固定された証拠](https://github.com/formix/sre/blob/a246564d1a4420395da5ef02e3b24f4f67779069/README.md#history)
- [プロジェクト/デモ](https://github.com/formix/sre)
- [追加ソース 1](https://github.com/formix/sre/blob/a246564d1a4420395da5ef02e3b24f4f67779069/docs/game/verification.md)
- [追加ソース 2](https://github.com/formix/sre/blob/a246564d1a4420395da5ef02e3b24f4f67779069/TESTING.md)

独立した編集者の要約。クレジットは原作者に帰属します。ターゲット ソフトウェア、インストーラー、および完全な逆コンパイラー出力は、ここでは再配布されません。

<!-- カタログデータから生成。データ ファイルを編集してこのメ​​モを更新してください。 -->
