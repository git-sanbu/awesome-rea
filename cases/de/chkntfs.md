# chkntfs: NTFS-Reparaturen unter Linux überprüfen

[← Zurück zu allen Fällen](../../README.de.md) · Anwendungen

[English](../chkntfs.md) · [简体中文](../zh-CN/chkntfs.md) · [繁體中文](../zh-TW/chkntfs.md) · [日本語](../ja/chkntfs.md) · [한국어](../ko/chkntfs.md) · [Español](../es/chkntfs.md) · [Français](../fr/chkntfs.md) · [Deutsch](../de/chkntfs.md) · [Português (Brasil)](../pt-BR/chkntfs.md) · [Русский](../ru/chkntfs.md) · [العربية](../ar/chkntfs.md) · [हिन्दी](../hi/chkntfs.md)

Diese Ausgabe wurde maschinell aus der redaktionellen englischen Version übersetzt. Originalzitate bleiben in ihrer Ausgangssprache. Wenn der Wortlaut unklar ist, konsultieren Sie Englisch und die verlinkten Quellen.

- **Autor / Namensnennung:** aperkins81
- **Datum der Quellenüberprüfung:** 2026-12-02
- **Überprüfungsstatus:** Quellen überprüft; Autorentests werden nicht unabhängig wiederholt.
- **Ziel:** ntfsfix und libntfs-3g.so.91

## Die Frage

Wie kann ein NTFS-Prüfwerkzeug unter Linux das Verhalten seiner Reparaturen überprüfen?

## Was REA getan hat

Der Autor untersuchte mit REA 6.10.1 und Ghidra die Datenträgerflags und das Zurücksetzen des Journals in der installierten Bibliothek und verglich beides mit dem Upstream-Quellcode.

## Vom Autor gemeldete Ergebnisse

Der Autor veröffentlichte ein Rust-Prüfwerkzeug mit schreibgeschützter Diagnose sowie Berichte zur Validierung anhand von Testabbildern.

## Einschränkungen und unbestätigte Ansprüche

Die Ergebnisse beziehen sich auf den untersuchten Build und die veröffentlichten Testszenarien. Der Katalog hat die öffentlichen Quellen geprüft.

## Was zu lernen ist

Die installierte Implementierung mit dem Upstream-Quellcode vergleichen und Reparaturen an Testabbildern prüfen.

## REA Nutzungsnachweis in der Quelle

Die Formatierung von Auszügen wird vereinfacht. Lesen Sie die Originalquelle für den vollständigen Kontext.

> REA (github.com/morluto/rea) + Ghidra decompiled
`ntfs_volume_write_flags` and `ntfs_logfile_reset` from the installed
`libntfs-3g.so.91`

## Originalquellen

- [Primärquelle / angeheftete Beweise](https://github.com/aperkins81/chkntfs/blob/d2cec5e55b194cd0e26955e0922008f3aead9083/README.md#why-the-fix-semantics-are-trustworthy)
- [Projekt / Demo](https://github.com/aperkins81/chkntfs)
- [Zusätzliche Quelle 1](https://github.com/aperkins81/chkntfs/blob/d2cec5e55b194cd0e26955e0922008f3aead9083/docs/rea-findings.md)
- [Zusätzliche Quelle 2](https://github.com/aperkins81/chkntfs/blob/d2cec5e55b194cd0e26955e0922008f3aead9083/README.md#build-and-test)

Unabhängige redaktionelle Zusammenfassung. Die Urheberschaft liegt bei den Originalautoren. Zielsoftware, Installationsprogramme und die komplette Dekompilerausgabe werden hier nicht weitergegeben.

<!-- Aus Katalogdaten generiert; Bearbeiten Sie die Datendateien, um diesen Hinweis zu aktualisieren. -->
