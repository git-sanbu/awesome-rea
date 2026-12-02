# chkntfs：Linux で NTFS の修復処理を確認する

[← すべてのケースに戻る](../../README.ja.md) · アプリケーション

[English](../chkntfs.md) · [简体中文](../zh-CN/chkntfs.md) · [繁體中文](../zh-TW/chkntfs.md) · [日本語](../ja/chkntfs.md) · [한국어](../ko/chkntfs.md) · [Español](../es/chkntfs.md) · [Français](../fr/chkntfs.md) · [Deutsch](../de/chkntfs.md) · [Português (Brasil)](../pt-BR/chkntfs.md) · [Русский](../ru/chkntfs.md) · [العربية](../ar/chkntfs.md) · [हिन्दी](../hi/chkntfs.md)

この版は編集英語版から機械翻訳されたものです。元の引用は原文言語のままです。表現が不明瞭な場合は、英語とリンク先の情報源を参照してください。

- **著者/帰属:** aperkins81
- **ソースレビュー日:** 2026-12-02
- **レビュー状況:** 情報源をレビューしました。著者のテストは独立して再実行されません。
- **ターゲット:** ntfsfix と libntfs-3g.so.91

## 質問

Linux の NTFS 検査ツールで修復処理の仕様をどう確かめるか？

## REAがしたこと

作者は REA 6.10.1 と Ghidra で、インストール済みライブラリのボリュームフラグとジャーナルのリセット処理を調べ、上流のソースと照合した。

## 著者が報告した結果

作者は読み取り専用の診断を備えた Rust 製の検査ツールを公開し、テストイメージの検証を報告した。

## 制限と未検証の主張

確認範囲は調査対象のビルドと公開されたテストに限られる。本カタログは公開資料を確認した。

## 何を学ぶか

インストール済みの実装を上流のソースと照合し、テストイメージで修復処理を検証する。

## ソース内の REA 使用の証拠

抜粋の書式設定が簡素化されています。完全な文脈については、元のソースを読んでください。

> REA (github.com/morluto/rea) + Ghidra decompiled
`ntfs_volume_write_flags` and `ntfs_logfile_reset` from the installed
`libntfs-3g.so.91`

## オリジナルの情報源

- [一次情報源/固定された証拠](https://github.com/aperkins81/chkntfs/blob/d2cec5e55b194cd0e26955e0922008f3aead9083/README.md#why-the-fix-semantics-are-trustworthy)
- [プロジェクト/デモ](https://github.com/aperkins81/chkntfs)
- [追加ソース 1](https://github.com/aperkins81/chkntfs/blob/d2cec5e55b194cd0e26955e0922008f3aead9083/docs/rea-findings.md)
- [追加ソース 2](https://github.com/aperkins81/chkntfs/blob/d2cec5e55b194cd0e26955e0922008f3aead9083/README.md#build-and-test)

独立した編集者の要約。クレジットは原作者に帰属します。ターゲット ソフトウェア、インストーラー、および完全な逆コンパイラー出力は、ここでは再配布されません。

<!-- カタログデータから生成。データ ファイルを編集してこのメ​​モを更新してください。 -->
