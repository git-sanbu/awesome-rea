# Solar Realms Elite: Ein DOS-Mailbox-Spiel erhalten

[← Zurück zu allen Fällen](../../README.de.md) · Spiele

[English](../solar-realms-elite.md) · [简体中文](../zh-CN/solar-realms-elite.md) · [繁體中文](../zh-TW/solar-realms-elite.md) · [日本語](../ja/solar-realms-elite.md) · [한국어](../ko/solar-realms-elite.md) · [Español](../es/solar-realms-elite.md) · [Français](../fr/solar-realms-elite.md) · [Deutsch](../de/solar-realms-elite.md) · [Português (Brasil)](../pt-BR/solar-realms-elite.md) · [Русский](../ru/solar-realms-elite.md) · [العربية](../ar/solar-realms-elite.md) · [हिन्दी](../hi/solar-realms-elite.md)

Diese Ausgabe wurde maschinell aus der redaktionellen englischen Version übersetzt. Originalzitate bleiben in ihrer Ausgangssprache. Wenn der Wortlaut unklar ist, konsultieren Sie Englisch und die verlinkten Quellen.

- **Autor / Namensnennung:** formix
- **Datum der Quellenüberprüfung:** 2026-12-02
- **Überprüfungsstatus:** Quellen überprüft; Autorentests werden nicht unabhängig wiederholt.
- **Ziel:** Solar Realms Elite 0.994b für DOS

## Die Frage

Wie lässt sich ein Mailbox-Spiel mit verlorenem Quellcode unter Linux erhalten?

## Was REA getan hat

REA untersuchte SRE.EXE zunächst mit seinem Ghidra-Provider. Der vollständige Export erfolgte direkt mit Ghidra.

## Vom Autor gemeldete Ergebnisse

Der Entwickler veröffentlichte eine Rust-Neuimplementierung, Hinweise zum Speicherformat und Vergleiche mit ausgewählten Durchläufen des Originals in DOSBox.

## Einschränkungen und unbestätigte Ansprüche

Einige rekonstruierte Werte sind noch unbestätigt. Laut Entwickler steht ein mehrtägiges gemeinsames Spiel als Test aus. Der Katalog hat die öffentlichen Quellen geprüft.

## Was zu lernen ist

Jede Spielregel dokumentieren und mit Spielständen des Originals abgleichen.

## REA Nutzungsnachweis in der Quelle

Die Formatierung von Auszügen wird vereinfacht. Lesen Sie die Originalquelle für den vollständigen Kontext.

> REA ran the first analysis of `SRE.EXE` through its Ghidra provider

## Originalquellen

- [Primärquelle / angeheftete Beweise](https://github.com/formix/sre/blob/a246564d1a4420395da5ef02e3b24f4f67779069/README.md#history)
- [Projekt / Demo](https://github.com/formix/sre)
- [Zusätzliche Quelle 1](https://github.com/formix/sre/blob/a246564d1a4420395da5ef02e3b24f4f67779069/docs/game/verification.md)
- [Zusätzliche Quelle 2](https://github.com/formix/sre/blob/a246564d1a4420395da5ef02e3b24f4f67779069/TESTING.md)

Unabhängige redaktionelle Zusammenfassung. Die Urheberschaft liegt bei den Originalautoren. Zielsoftware, Installationsprogramme und die komplette Dekompilerausgabe werden hier nicht weitergegeben.

<!-- Aus Katalogdaten generiert; Bearbeiten Sie die Datendateien, um diesen Hinweis zu aktualisieren. -->
