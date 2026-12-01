# SmashSet Forever：日本のフリーゲームとセーブデータを保存する

[← すべてのケースに戻る](../../README.ja.md) · ゲーム

[English](../smashset-forever.md) · [简体中文](../zh-CN/smashset-forever.md) · [繁體中文](../zh-TW/smashset-forever.md) · [日本語](../ja/smashset-forever.md) · [한국어](../ko/smashset-forever.md) · [Español](../es/smashset-forever.md) · [Français](../fr/smashset-forever.md) · [Deutsch](../de/smashset-forever.md) · [Português (Brasil)](../pt-BR/smashset-forever.md) · [Русский](../ru/smashset-forever.md) · [العربية](../ar/smashset-forever.md) · [हिन्दी](../hi/smashset-forever.md)

この版は編集英語版から機械翻訳されたものです。元の引用は原文言語のままです。表現が不明瞭な場合は、英語とリンク先の情報源を参照してください。

- **著者/帰属:** VFansss
- **ソースレビュー日:** 2026-12-01
- **レビュー状況:** 情報源をレビューしました。著者のテストは独立して再実行されません。
- **ターゲット:** 日本の Windows 向けフリーゲーム SmashSet v2.3

## 質問

元のセーブ形式を維持しながら、現行のプラットフォームで動かすには？

## REAがしたこと

開発者は REA と Ghidra を使って SmashSet.exe を調査し、タイミング処理、入力、ゲームモードの仕様を記録した。

## 著者が報告した結果

C++20/SDL3 製のエンジンと元のセーブ形式の仕様が公開されている。v1.1.0 は Windows、macOS、Android 向けに配布され、追加設定は Forever.dat に保存される。

## 制限と未検証の主張

実行には元のゲーム素材が必要。資料は両ツールの貢献をまとめて記載している。今回の確認は公開資料に限り、配布版の実行やセーブ互換性のテストは行っていない。

## 何を学ぶか

元の動作とセーブ形式を文書化し、追加設定は別に保存する。

## ソース内の REA 使用の証拠

抜粋の書式設定が簡素化されています。完全な文脈については、元のソースを読んでください。

> used, alongside Ghidra, to study `SmashSet.exe` and write the behavioral specifications

## オリジナルの情報源

- [一次情報源/固定された証拠](https://github.com/VFansss/smashset-forever/blob/5a2d381219b9c7277e14afefa71883a00b0d4f72/README.md#development-tools)
- [プロジェクト/デモ](https://github.com/VFansss/smashset-forever)
- [追加ソース 1](https://github.com/VFansss/smashset-forever/blob/5a2d381219b9c7277e14afefa71883a00b0d4f72/docs/re/README.md)
- [追加ソース 2](https://github.com/VFansss/smashset-forever/blob/5a2d381219b9c7277e14afefa71883a00b0d4f72/docs/SAVEDATA.md)
- [追加ソース 3](https://github.com/VFansss/smashset-forever/releases/tag/v1.1.0)

独立した編集者の要約。クレジットは原作者に帰属します。ターゲット ソフトウェア、インストーラー、および完全な逆コンパイラー出力は、ここでは再配布されません。

<!-- カタログデータから生成。データ ファイルを編集してこのメ​​モを更新してください。 -->
