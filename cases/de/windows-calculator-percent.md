# Prozentrechnung im Windows-Rechner

[← Zurück zu allen Fällen](../../README.de.md) · Offizielle Vitrinen

[English](../windows-calculator-percent.md) · [简体中文](../zh-CN/windows-calculator-percent.md) · [繁體中文](../zh-TW/windows-calculator-percent.md) · [日本語](../ja/windows-calculator-percent.md) · [한국어](../ko/windows-calculator-percent.md) · [Español](../es/windows-calculator-percent.md) · [Français](../fr/windows-calculator-percent.md) · [Deutsch](../de/windows-calculator-percent.md) · [Português (Brasil)](../pt-BR/windows-calculator-percent.md) · [Русский](../ru/windows-calculator-percent.md) · [العربية](../ar/windows-calculator-percent.md) · [हिन्दी](../hi/windows-calculator-percent.md)

Diese Ausgabe wurde maschinell aus der redaktionellen englischen Version übersetzt. Originalzitate bleiben in ihrer Ausgangssprache. Wenn der Wortlaut unklar ist, konsultieren Sie Englisch und die verlinkten Quellen.

- **Autor / Namensnennung:** REA (morluto/rea)
- **Datum der Quellenüberprüfung:** 2026-12-23
- **Überprüfungsstatus:** Quellen überprüft; Autorentests werden nicht unabhängig wiederholt.
- **Ziel:** Windows Calculator 11.2508.4.0 (x64), CalcViewModel.dll

## Die Frage

Warum hängt die Wirkung von % vom Operator ab?

## Was REA getan hat

Ein Analyst fand die Funktion. REA 4.1.0 lieferte Anweisungen und Pseudocode.

## Vom Autor gemeldete Ergebnisse

Multiplikation und Division verwenden x/100, die Addition x % des vorherigen Werts. Microsofts Tests erwarten 6 × 6 % = 0,36 und 50 + 20 % = 60.

## Einschränkungen und unbestätigte Ansprüche

Der Build-Commit ist unbekannt. Die Tests wurden nur gelesen, die GUI-Eingabe blieb ungeprüft.

## Was zu lernen ist

Operator-IDs mit dem Quellcode abgleichen.

## REA Nutzungsnachweis in der Quelle

Die Formatierung von Auszügen wird vereinfacht. Lesen Sie die Originalquelle für den vollständigen Kontext.

> REA supplied pseudocode, original instructions, calls and references.

## Originalquellen

- [Primärquelle / angeheftete Beweise](https://github.com/morluto/rea/blob/1b9528dabe6b4bf7c3cfa27035b1f37867e65840/website/evidence/calculator-and-dino.md#windows-calculator)
- [Projekt / Demo](https://rea.tools/)
- [Zusätzliche Quelle 1](https://github.com/microsoft/calculator/blob/d125246a4e19842ce1332e6c7839cf0e110027d8/src/CalcManager/Header%20Files/CCommand.h)
- [Zusätzliche Quelle 2](https://github.com/microsoft/calculator/blob/d125246a4e19842ce1332e6c7839cf0e110027d8/src/CalcManager/CEngine/scifunc.cpp#L98-L111)
- [Zusätzliche Quelle 3](https://github.com/microsoft/calculator/blob/d125246a4e19842ce1332e6c7839cf0e110027d8/src/CalculatorUnitTests/CalculatorManagerTest.cpp#L350-L370)

Unabhängige redaktionelle Zusammenfassung. Die Urheberschaft liegt bei den Originalautoren. Zielsoftware, Installationsprogramme und die komplette Dekompilerausgabe werden hier nicht weitergegeben.

<!-- Aus Katalogdaten generiert; Bearbeiten Sie die Datendateien, um diesen Hinweis zu aktualisieren. -->
