# 恐竜ゲームのウェブ版の加速

[← すべてのケースに戻る](../../README.ja.md) · 公式ショーケース

[English](../dino-speed.md) · [简体中文](../zh-CN/dino-speed.md) · [繁體中文](../zh-TW/dino-speed.md) · [日本語](../ja/dino-speed.md) · [한국어](../ko/dino-speed.md) · [Español](../es/dino-speed.md) · [Français](../fr/dino-speed.md) · [Deutsch](../de/dino-speed.md) · [Português (Brasil)](../pt-BR/dino-speed.md) · [Русский](../ru/dino-speed.md) · [العربية](../ar/dino-speed.md) · [हिन्दी](../hi/dino-speed.md)

この版は編集英語版から機械翻訳されたものです。元の引用は原文言語のままです。表現が不明瞭な場合は、英語とリンク先の情報源を参照してください。

- **著者/帰属:** REA (morluto/rea)
- **ソースレビュー日:** 2026-12-23
- **レビュー状況:** 情報源をレビューしました。著者のテストは独立して再実行されません。
- **ターゲット:** wayou/t-rex-runner (HTTP, Chrome 150.0.7871.124)

## 質問

速度は 13 を超えるか？

## REAがしたこと

REA 4.1.0 が動作中の HTTP ページから index.js を取得した。

## 著者が報告した結果

初速は 6。衝突がなく速度が 13 未満なら更新ごとに 0.001 加算する。別途 Playwright で測定したところ、10,000 回更新後の速度は約 13.001 だった。

## 制限と未検証の主張

再現したのは wayou のウェブ版の速度規則のみ。chrome://dino/ は対象外。

## 何を学ぶか

加算前にしきい値を判定するか確認する。

## ソース内の REA 使用の証拠

抜粋の書式設定が簡素化されています。完全な文脈については、元のソースを読んでください。

> REA inspected the HTTP page
<https://wayou.github.io/t-rex-runner/> in an owned Chrome 150.0.7871.124
session through a loopback debugging connection.

## オリジナルの情報源

- [一次情報源/固定された証拠](https://github.com/morluto/rea/blob/1b9528dabe6b4bf7c3cfa27035b1f37867e65840/website/evidence/calculator-and-dino.md#dinosaur-speed)
- [プロジェクト/デモ](https://rea.tools/examples/dino-lab/)
- [追加ソース 1](https://github.com/wayou/t-rex-runner/blob/5455bfa408ec6b707c7300ff194b7390733a766d/index.js#L106-L135)
- [追加ソース 2](https://github.com/wayou/t-rex-runner/blob/5455bfa408ec6b707c7300ff194b7390733a766d/index.js#L565-L571)

独立した編集者の要約。クレジットは原作者に帰属します。ターゲット ソフトウェア、インストーラー、および完全な逆コンパイラー出力は、ここでは再配布されません。

<!-- カタログデータから生成。データ ファイルを編集してこのメ​​モを更新してください。 -->
