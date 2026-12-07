# crashlens が REA で Linux のクラッシュ記録を読み取る

[← すべてのケースに戻る](../../README.ja.md) · ツールと統合

[English](../crashlens.md) · [简体中文](../zh-CN/crashlens.md) · [繁體中文](../zh-TW/crashlens.md) · [日本語](../ja/crashlens.md) · [한국어](../ko/crashlens.md) · [Español](../es/crashlens.md) · [Français](../fr/crashlens.md) · [Deutsch](../de/crashlens.md) · [Português (Brasil)](../pt-BR/crashlens.md) · [Русский](../ru/crashlens.md) · [العربية](../ar/crashlens.md) · [हिन्दी](../hi/crashlens.md)

この版は編集英語版から機械翻訳されたものです。元の引用は原文言語のままです。表現が不明瞭な場合は、英語とリンク先の情報源を参照してください。

- **著者/帰属:** mingleiw
- **ソースレビュー日:** 2026-12-07
- **レビュー状況:** 情報源をレビューしました。著者のテストは独立して再実行されません。
- **ターゲット:** Linux のコアダンプと対応する実行ファイル

## 質問

保存されたクラッシュ記録から根拠をたどれる報告を作るには？

## REAがしたこと

CLI は REA を呼び出し、クラッシュ記録とバイナリの構成を読み取る。

## 著者が報告した結果

作者は観測、計算、仮説を区別したネイティブクラッシュの報告例を公開している。

## 制限と未検証の主張

例は特定のクラッシュを対象とする。本カタログではソースと報告を確認した。

## 何を学ぶか

診断を記録された根拠に結び付け、仮説を明記する。

## ソース内の REA 使用の証拠

抜粋の書式設定が簡素化されています。完全な文脈については、元のソースを読んでください。

> crashlens is built on [REA](https://github.com/morluto/rea)

## オリジナルの情報源

- [一次情報源/固定された証拠](https://github.com/mingleiw/crashlens/blob/a98175febdbcfdcc507b22a529b36573951dcb1b/README.md#how-it-works)
- [プロジェクト/デモ](https://github.com/mingleiw/crashlens)
- [追加ソース 1](https://github.com/mingleiw/crashlens/blob/a98175febdbcfdcc507b22a529b36573951dcb1b/src/rea.ts#L167-L183)
- [追加ソース 2](https://github.com/mingleiw/crashlens/blob/a98175febdbcfdcc507b22a529b36573951dcb1b/README.md#whats-in-a-report)
- [追加ソース 3](https://github.com/mingleiw/crashlens/blob/a98175febdbcfdcc507b22a529b36573951dcb1b/docs/images/report.png)

独立した編集者の要約。クレジットは原作者に帰属します。ターゲット ソフトウェア、インストーラー、および完全な逆コンパイラー出力は、ここでは再配布されません。

<!-- カタログデータから生成。データ ファイルを編集してこのメ​​モを更新してください。 -->
