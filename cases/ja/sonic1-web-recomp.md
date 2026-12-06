# Sonic 1 のブラウザー移植で REA の接続を検証

[← すべてのケースに戻る](../../README.ja.md) · ゲーム

[English](../sonic1-web-recomp.md) · [简体中文](../zh-CN/sonic1-web-recomp.md) · [繁體中文](../zh-TW/sonic1-web-recomp.md) · [日本語](../ja/sonic1-web-recomp.md) · [한국어](../ko/sonic1-web-recomp.md) · [Español](../es/sonic1-web-recomp.md) · [Français](../fr/sonic1-web-recomp.md) · [Deutsch](../de/sonic1-web-recomp.md) · [Português (Brasil)](../pt-BR/sonic1-web-recomp.md) · [Русский](../ru/sonic1-web-recomp.md) · [العربية](../ar/sonic1-web-recomp.md) · [हिन्दी](../hi/sonic1-web-recomp.md)

この版は編集英語版から機械翻訳されたものです。元の引用は原文言語のままです。表現が不明瞭な場合は、英語とリンク先の情報源を参照してください。

- **著者/帰属:** lochesystem
- **ソースレビュー日:** 2026-12-06
- **レビュー状況:** 情報源をレビューしました。著者のテストは独立して再実行されません。
- **ターゲット:** メガドライブと Genesis 向けのソニック・ザ・ヘッジホッグ

## 質問

Sonic 1 のブラウザー移植で REA を Ghidra に接続できるか？

## REAがしたこと

作者は REA 7.0.0 をテストした。MCP の確認では想定どおり 274 個のツールを検出したが、ホストは Ghidra ブリッジのローカル Unix ソケットの作成を拒否した。

## 著者が報告した結果

検証結果とブラウザー用の試作が公開されている。作者は Ghidra で ROM を直接調べ、Unicorn で一部のルーチンを比較した。

## 制限と未検証の主張

テスト環境では REA のネイティブ接続に失敗した。比較したのは一部のルーチンである。本カタログは公開資料を確認した。

## 何を学ぶか

MCP の可用性、ネイティブ接続の結果、ルーチンの検証をそれぞれ記録する。

## ソース内の REA 使用の証拠

抜粋の書式設定が簡素化されています。完全な文脈については、元のソースを読んでください。

> O REA 7.0.0 foi instalado e seu transporte MCP foi testado neste ambiente.

## オリジナルの情報源

- [一次情報源/固定された証拠](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/README.md#rea)
- [プロジェクト/デモ](https://github.com/lochesystem/sonic1-web-recomp)
- [追加ソース 1](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/evidence/rea-status.json)
- [追加ソース 2](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/docs/GHIDRA.md)
- [追加ソース 3](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/docs/CALCSINE.md)

独立した編集者の要約。クレジットは原作者に帰属します。ターゲット ソフトウェア、インストーラー、および完全な逆コンパイラー出力は、ここでは再配布されません。

<!-- カタログデータから生成。データ ファイルを編集してこのメ​​モを更新してください。 -->
