# Windows 電卓のパーセント計算

[← すべてのケースに戻る](../../README.ja.md) · 公式ショーケース

[English](../windows-calculator-percent.md) · [简体中文](../zh-CN/windows-calculator-percent.md) · [繁體中文](../zh-TW/windows-calculator-percent.md) · [日本語](../ja/windows-calculator-percent.md) · [한국어](../ko/windows-calculator-percent.md) · [Español](../es/windows-calculator-percent.md) · [Français](../fr/windows-calculator-percent.md) · [Deutsch](../de/windows-calculator-percent.md) · [Português (Brasil)](../pt-BR/windows-calculator-percent.md) · [Русский](../ru/windows-calculator-percent.md) · [العربية](../ar/windows-calculator-percent.md) · [हिन्दी](../hi/windows-calculator-percent.md)

この版は編集英語版から機械翻訳されたものです。元の引用は原文言語のままです。表現が不明瞭な場合は、英語とリンク先の情報源を参照してください。

- **著者/帰属:** REA (morluto/rea)
- **ソースレビュー日:** 2026-12-23
- **レビュー状況:** 情報源をレビューしました。著者のテストは独立して再実行されません。
- **ターゲット:** Windows Calculator 11.2508.4.0 (x64), CalcViewModel.dll

## 質問

演算子によって % の計算が変わるのはなぜか？

## REAがしたこと

分析者が関数を特定し、REA 4.1.0 が命令と擬似コードを出力した。

## 著者が報告した結果

乗除算では x/100、加算では直前の値の x% を使う。Microsoft のテストの期待値は 6 × 6% = 0.36、50 + 20% = 60。

## 制限と未検証の主張

ビルド元のコミットは不明。テストは閲覧のみで、GUI 入力の確認は未完了。

## 何を学ぶか

ソースで演算子 ID を照合する。

## ソース内の REA 使用の証拠

抜粋の書式設定が簡素化されています。完全な文脈については、元のソースを読んでください。

> REA supplied pseudocode, original instructions, calls and references.

## オリジナルの情報源

- [一次情報源/固定された証拠](https://github.com/morluto/rea/blob/1b9528dabe6b4bf7c3cfa27035b1f37867e65840/website/evidence/calculator-and-dino.md#windows-calculator)
- [プロジェクト/デモ](https://rea.tools/)
- [追加ソース 1](https://github.com/microsoft/calculator/blob/d125246a4e19842ce1332e6c7839cf0e110027d8/src/CalcManager/Header%20Files/CCommand.h)
- [追加ソース 2](https://github.com/microsoft/calculator/blob/d125246a4e19842ce1332e6c7839cf0e110027d8/src/CalcManager/CEngine/scifunc.cpp#L98-L111)
- [追加ソース 3](https://github.com/microsoft/calculator/blob/d125246a4e19842ce1332e6c7839cf0e110027d8/src/CalculatorUnitTests/CalculatorManagerTest.cpp#L350-L370)

独立した編集者の要約。クレジットは原作者に帰属します。ターゲット ソフトウェア、インストーラー、および完全な逆コンパイラー出力は、ここでは再配布されません。

<!-- カタログデータから生成。データ ファイルを編集してこのメ​​モを更新してください。 -->
