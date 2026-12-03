# pig-rea: Eine festgelegte REA-Laufzeitumgebung für PiG

[← Zurück zu allen Fällen](../../README.de.md) · Tools und Integrationen

[English](../pig-rea.md) · [简体中文](../zh-CN/pig-rea.md) · [繁體中文](../zh-TW/pig-rea.md) · [日本語](../ja/pig-rea.md) · [한국어](../ko/pig-rea.md) · [Español](../es/pig-rea.md) · [Français](../fr/pig-rea.md) · [Deutsch](../de/pig-rea.md) · [Português (Brasil)](../pt-BR/pig-rea.md) · [Русский](../ru/pig-rea.md) · [العربية](../ar/pig-rea.md) · [हिन्दी](../hi/pig-rea.md)

Diese Ausgabe wurde maschinell aus der redaktionellen englischen Version übersetzt. Originalzitate bleiben in ihrer Ausgangssprache. Wenn der Wortlaut unklar ist, konsultieren Sie Englisch und die verlinkten Quellen.

- **Autor / Namensnennung:** Pi-in-Go
- **Datum der Quellenüberprüfung:** 2026-12-03
- **Überprüfungsstatus:** Quellen überprüft; Autorentests werden nicht unabhängig wiederholt.
- **Ziel:** PiG mit REA 6.8.0 und einer festgelegten Node.js-Version

## Die Frage

Wie bleibt die Version der REA-Laufzeit in einer lokalen Integration einheitlich?

## Was REA getan hat

Die Go-Erweiterung entpackt die eingebettete Laufzeit und registriert den lokalen MCP-Server von REA.

## Vom Autor gemeldete Ergebnisse

Das Projekt veröffentlicht die Erweiterung und ein Dashboard für Werkzeugergebnisse. Der Integrationstest prüft mit einem skriptgesteuerten Modell, ob REA auf eine Abfrage des Sitzungsstatus antwortet.

## Einschränkungen und unbestätigte Ansprüche

Der Test prüft die Verbindung, ohne ein Analyseziel zu öffnen. Für den Katalog wurden Quellcode und Testdefinitionen geprüft.

## Was zu lernen ist

Abhängigkeiten der Laufzeit festschreiben und die aktive Version sowie die Aufrufergebnisse anzeigen.

## REA Nutzungsnachweis in der Quelle

Die Formatierung von Auszügen wird vereinfacht. Lesen Sie die Originalquelle für den vollständigen Kontext.

> m.err = ext.RegisterMcpServer(serverName, m.serverConfig())

## Originalquellen

- [Primärquelle / angeheftete Beweise](https://github.com/Pi-in-Go/pig-rea/blob/43d6d7c47a19479ed1b5f27daf2b4cbbc7f792f3/components/rea/extensions/rea/extension.go)
- [Projekt / Demo](https://github.com/Pi-in-Go/pig-rea)
- [Zusätzliche Quelle 1](https://github.com/Pi-in-Go/pig-rea/blob/43d6d7c47a19479ed1b5f27daf2b4cbbc7f792f3/components/rea/extensions/rea-dashboard/README.md)
- [Zusätzliche Quelle 2](https://github.com/Pi-in-Go/pig-rea/blob/43d6d7c47a19479ed1b5f27daf2b4cbbc7f792f3/components/rea/tests/harness.test.mjs#L91-L115)
- [Zusätzliche Quelle 3](https://github.com/Pi-in-Go/pig-rea/blob/43d6d7c47a19479ed1b5f27daf2b4cbbc7f792f3/components/rea/rea.lock.json)

Unabhängige redaktionelle Zusammenfassung. Die Urheberschaft liegt bei den Originalautoren. Zielsoftware, Installationsprogramme und die komplette Dekompilerausgabe werden hier nicht weitergegeben.

<!-- Aus Katalogdaten generiert; Bearbeiten Sie die Datendateien, um diesen Hinweis zu aktualisieren. -->
