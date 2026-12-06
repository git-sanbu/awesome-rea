# Der Sonic-1-Webport dokumentiert einen REA-Verbindungstest

[← Zurück zu allen Fällen](../../README.de.md) · Spiele

[English](../sonic1-web-recomp.md) · [简体中文](../zh-CN/sonic1-web-recomp.md) · [繁體中文](../zh-TW/sonic1-web-recomp.md) · [日本語](../ja/sonic1-web-recomp.md) · [한국어](../ko/sonic1-web-recomp.md) · [Español](../es/sonic1-web-recomp.md) · [Français](../fr/sonic1-web-recomp.md) · [Deutsch](../de/sonic1-web-recomp.md) · [Português (Brasil)](../pt-BR/sonic1-web-recomp.md) · [Русский](../ru/sonic1-web-recomp.md) · [العربية](../ar/sonic1-web-recomp.md) · [हिन्दी](../hi/sonic1-web-recomp.md)

Diese Ausgabe wurde maschinell aus der redaktionellen englischen Version übersetzt. Originalzitate bleiben in ihrer Ausgangssprache. Wenn der Wortlaut unklar ist, konsultieren Sie Englisch und die verlinkten Quellen.

- **Autor / Namensnennung:** lochesystem
- **Datum der Quellenüberprüfung:** 2026-12-06
- **Überprüfungsstatus:** Quellen überprüft; Autorentests werden nicht unabhängig wiederholt.
- **Ziel:** Sonic the Hedgehog für Mega Drive und Genesis

## Die Frage

Kann REA für einen Browser-Port von Sonic 1 eine Verbindung zu Ghidra herstellen?

## Was REA getan hat

Der Autor testete REA 7.0.0. Die MCP-Prüfung erkannte alle 274 erwarteten Werkzeuge. Das System verweigerte den lokalen Unix-Socket für die Ghidra-Brücke.

## Vom Autor gemeldete Ergebnisse

Das Projekt veröffentlicht die Prüfergebnisse und einen Browser-Prototyp. Der Autor untersuchte das ROM direkt in Ghidra und verglich ausgewählte Routinen mit Unicorn.

## Einschränkungen und unbestätigte Ansprüche

Die native REA-Verbindung scheiterte auf dem Testsystem. Die Vergleiche decken ausgewählte Routinen ab. Der Katalog hat die veröffentlichten Belege geprüft.

## Was zu lernen ist

Die Verfügbarkeit von MCP, das Ergebnis der nativen Verbindung und die Prüfung der Routinen getrennt dokumentieren.

## REA Nutzungsnachweis in der Quelle

Die Formatierung von Auszügen wird vereinfacht. Lesen Sie die Originalquelle für den vollständigen Kontext.

> O REA 7.0.0 foi instalado e seu transporte MCP foi testado neste ambiente.

## Originalquellen

- [Primärquelle / angeheftete Beweise](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/README.md#rea)
- [Projekt / Demo](https://github.com/lochesystem/sonic1-web-recomp)
- [Zusätzliche Quelle 1](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/evidence/rea-status.json)
- [Zusätzliche Quelle 2](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/docs/GHIDRA.md)
- [Zusätzliche Quelle 3](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/docs/CALCSINE.md)

Unabhängige redaktionelle Zusammenfassung. Die Urheberschaft liegt bei den Originalautoren. Zielsoftware, Installationsprogramme und die komplette Dekompilerausgabe werden hier nicht weitergegeben.

<!-- Aus Katalogdaten generiert; Bearbeiten Sie die Datendateien, um diesen Hinweis zu aktualisieren. -->
