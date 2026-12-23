# Tempo des Dinosauriers in der Webversion

[← Zurück zu allen Fällen](../../README.de.md) · Offizielle Vitrinen

[English](../dino-speed.md) · [简体中文](../zh-CN/dino-speed.md) · [繁體中文](../zh-TW/dino-speed.md) · [日本語](../ja/dino-speed.md) · [한국어](../ko/dino-speed.md) · [Español](../es/dino-speed.md) · [Français](../fr/dino-speed.md) · [Deutsch](../de/dino-speed.md) · [Português (Brasil)](../pt-BR/dino-speed.md) · [Русский](../ru/dino-speed.md) · [العربية](../ar/dino-speed.md) · [हिन्दी](../hi/dino-speed.md)

Diese Ausgabe wurde maschinell aus der redaktionellen englischen Version übersetzt. Originalzitate bleiben in ihrer Ausgangssprache. Wenn der Wortlaut unklar ist, konsultieren Sie Englisch und die verlinkten Quellen.

- **Autor / Namensnennung:** REA (morluto/rea)
- **Datum der Quellenüberprüfung:** 2026-12-23
- **Überprüfungsstatus:** Quellen überprüft; Autorentests werden nicht unabhängig wiederholt.
- **Ziel:** wayou/t-rex-runner (HTTP, Chrome 150.0.7871.124)

## Die Frage

Kann das Tempo 13 überschreiten?

## Was REA getan hat

REA 4.1.0 las index.js aus der laufenden HTTP-Seite.

## Vom Autor gemeldete Ergebnisse

Das Tempo startet bei 6. Ohne Kollision steigt es pro Aktualisierung um 0,001, solange es unter 13 liegt. Ein separater Playwright-Lauf ergab nach 10.000 Aktualisierungen etwa 13,001.

## Einschränkungen und unbestätigte Ansprüche

Rekonstruiert wurde nur die Temporegel von wayous Webversion. chrome://dino/ blieb außen vor.

## Was zu lernen ist

Prüfen, ob der Vergleich vor der Erhöhung erfolgt.

## REA Nutzungsnachweis in der Quelle

Die Formatierung von Auszügen wird vereinfacht. Lesen Sie die Originalquelle für den vollständigen Kontext.

> REA inspected the HTTP page
<https://wayou.github.io/t-rex-runner/> in an owned Chrome 150.0.7871.124
session through a loopback debugging connection.

## Originalquellen

- [Primärquelle / angeheftete Beweise](https://github.com/morluto/rea/blob/1b9528dabe6b4bf7c3cfa27035b1f37867e65840/website/evidence/calculator-and-dino.md#dinosaur-speed)
- [Projekt / Demo](https://rea.tools/examples/dino-lab/)
- [Zusätzliche Quelle 1](https://github.com/wayou/t-rex-runner/blob/5455bfa408ec6b707c7300ff194b7390733a766d/index.js#L106-L135)
- [Zusätzliche Quelle 2](https://github.com/wayou/t-rex-runner/blob/5455bfa408ec6b707c7300ff194b7390733a766d/index.js#L565-L571)

Unabhängige redaktionelle Zusammenfassung. Die Urheberschaft liegt bei den Originalautoren. Zielsoftware, Installationsprogramme und die komplette Dekompilerausgabe werden hier nicht weitergegeben.

<!-- Aus Katalogdaten generiert; Bearbeiten Sie die Datendateien, um diesen Hinweis zu aktualisieren. -->
