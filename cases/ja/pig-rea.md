# pig-rea：バージョンを固定した REA 実行環境を PiG に組み込む

[← すべてのケースに戻る](../../README.ja.md) · ツールと統合

[English](../pig-rea.md) · [简体中文](../zh-CN/pig-rea.md) · [繁體中文](../zh-TW/pig-rea.md) · [日本語](../ja/pig-rea.md) · [한국어](../ko/pig-rea.md) · [Español](../es/pig-rea.md) · [Français](../fr/pig-rea.md) · [Deutsch](../de/pig-rea.md) · [Português (Brasil)](../pt-BR/pig-rea.md) · [Русский](../ru/pig-rea.md) · [العربية](../ar/pig-rea.md) · [हिन्दी](../hi/pig-rea.md)

この版は編集英語版から機械翻訳されたものです。元の引用は原文言語のままです。表現が不明瞭な場合は、英語とリンク先の情報源を参照してください。

- **著者/帰属:** Pi-in-Go
- **ソースレビュー日:** 2026-12-03
- **レビュー状況:** 情報源をレビューしました。著者のテストは独立して再実行されません。
- **ターゲット:** PiG、REA 6.8.0、バージョンを固定した Node.js

## 質問

ローカル連携で REA 実行環境のバージョンをどう揃えるか？

## REAがしたこと

Go 拡張が内蔵の実行環境を展開し、REA のローカル MCP サーバーを登録する。

## 著者が報告した結果

拡張とツールの実行結果を表示するダッシュボードが公開されている。統合テストはスクリプトで模擬したモデルを使い、REA がセッションの状態照会に応答するかを確認する。

## 制限と未検証の主張

分析対象を開かず、接続を確認するテストである。本カタログではソースとテストの定義を確認した。

## 何を学ぶか

実行環境の依存関係を固定し、利用中のバージョンと呼び出し結果を表示する。

## ソース内の REA 使用の証拠

抜粋の書式設定が簡素化されています。完全な文脈については、元のソースを読んでください。

> m.err = ext.RegisterMcpServer(serverName, m.serverConfig())

## オリジナルの情報源

- [一次情報源/固定された証拠](https://github.com/Pi-in-Go/pig-rea/blob/43d6d7c47a19479ed1b5f27daf2b4cbbc7f792f3/components/rea/extensions/rea/extension.go)
- [プロジェクト/デモ](https://github.com/Pi-in-Go/pig-rea)
- [追加ソース 1](https://github.com/Pi-in-Go/pig-rea/blob/43d6d7c47a19479ed1b5f27daf2b4cbbc7f792f3/components/rea/extensions/rea-dashboard/README.md)
- [追加ソース 2](https://github.com/Pi-in-Go/pig-rea/blob/43d6d7c47a19479ed1b5f27daf2b4cbbc7f792f3/components/rea/tests/harness.test.mjs#L91-L115)
- [追加ソース 3](https://github.com/Pi-in-Go/pig-rea/blob/43d6d7c47a19479ed1b5f27daf2b4cbbc7f792f3/components/rea/rea.lock.json)

独立した編集者の要約。クレジットは原作者に帰属します。ターゲット ソフトウェア、インストーラー、および完全な逆コンパイラー出力は、ここでは再配布されません。

<!-- カタログデータから生成。データ ファイルを編集してこのメ​​モを更新してください。 -->
