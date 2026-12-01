# SmashSet Forever: Ein japanisches Freeware-Spiel und seine Spielstände erhalten

[← Zurück zu allen Fällen](../../README.de.md) · Spiele

[English](../smashset-forever.md) · [简体中文](../zh-CN/smashset-forever.md) · [繁體中文](../zh-TW/smashset-forever.md) · [日本語](../ja/smashset-forever.md) · [한국어](../ko/smashset-forever.md) · [Español](../es/smashset-forever.md) · [Français](../fr/smashset-forever.md) · [Deutsch](../de/smashset-forever.md) · [Português (Brasil)](../pt-BR/smashset-forever.md) · [Русский](../ru/smashset-forever.md) · [العربية](../ar/smashset-forever.md) · [हिन्दी](../hi/smashset-forever.md)

Diese Ausgabe wurde maschinell aus der redaktionellen englischen Version übersetzt. Originalzitate bleiben in ihrer Ausgangssprache. Wenn der Wortlaut unklar ist, konsultieren Sie Englisch und die verlinkten Quellen.

- **Autor / Namensnennung:** VFansss
- **Datum der Quellenüberprüfung:** 2026-12-01
- **Überprüfungsstatus:** Quellen überprüft; Autorentests werden nicht unabhängig wiederholt.
- **Ziel:** SmashSet v2.3, ein japanisches Freeware-Spiel für Windows

## Die Frage

Wie lässt sich das Spiel auf heutigen Plattformen ausführen und das ursprüngliche Speicherformat beibehalten?

## Was REA getan hat

Das Projektteam untersuchte SmashSet.exe mit REA und Ghidra und dokumentierte Zeitverhalten, Eingaben und Spielmodi.

## Vom Autor gemeldete Ergebnisse

Das Projekt veröffentlicht eine Engine auf Basis von C++20 und SDL3 und dokumentiert das ursprüngliche Speicherformat. Version v1.1.0 bietet Pakete für Windows, macOS und Android. Neue Einstellungen landen in Forever.dat.

## Einschränkungen und unbestätigte Ansprüche

Die Pakete benötigen die Originalressourcen des Spiels. Die Quelle schreibt die Untersuchung beiden Werkzeugen zu. Geprüft wurden die öffentlichen Quellen, ohne die Pakete auszuführen oder die Kompatibilität der Spielstände zu testen.

## Was zu lernen ist

Das ursprüngliche Verhalten und Speicherformat dokumentieren und neue Einstellungen separat speichern.

## REA Nutzungsnachweis in der Quelle

Die Formatierung von Auszügen wird vereinfacht. Lesen Sie die Originalquelle für den vollständigen Kontext.

> used, alongside Ghidra, to study `SmashSet.exe` and write the behavioral specifications

## Originalquellen

- [Primärquelle / angeheftete Beweise](https://github.com/VFansss/smashset-forever/blob/5a2d381219b9c7277e14afefa71883a00b0d4f72/README.md#development-tools)
- [Projekt / Demo](https://github.com/VFansss/smashset-forever)
- [Zusätzliche Quelle 1](https://github.com/VFansss/smashset-forever/blob/5a2d381219b9c7277e14afefa71883a00b0d4f72/docs/re/README.md)
- [Zusätzliche Quelle 2](https://github.com/VFansss/smashset-forever/blob/5a2d381219b9c7277e14afefa71883a00b0d4f72/docs/SAVEDATA.md)
- [Zusätzliche Quelle 3](https://github.com/VFansss/smashset-forever/releases/tag/v1.1.0)

Unabhängige redaktionelle Zusammenfassung. Die Urheberschaft liegt bei den Originalautoren. Zielsoftware, Installationsprogramme und die komplette Dekompilerausgabe werden hier nicht weitergegeben.

<!-- Aus Katalogdaten generiert; Bearbeiten Sie die Datendateien, um diesen Hinweis zu aktualisieren. -->
