# pig-rea: packaging a pinned REA runtime for PiG

[← Back to all cases](../README.md) · Tools and integrations

[English](pig-rea.md) · [简体中文](zh-CN/pig-rea.md) · [繁體中文](zh-TW/pig-rea.md) · [日本語](ja/pig-rea.md) · [한국어](ko/pig-rea.md) · [Español](es/pig-rea.md) · [Français](fr/pig-rea.md) · [Deutsch](de/pig-rea.md) · [Português (Brasil)](pt-BR/pig-rea.md) · [Русский](ru/pig-rea.md) · [العربية](ar/pig-rea.md) · [हिन्दी](hi/pig-rea.md)

- **Author / attribution:** Pi-in-Go
- **Source review date:** 2026-12-03
- **Review status:** Sources reviewed; author tests not independently rerun.
- **Target:** PiG with REA 6.8.0 and a pinned Node.js runtime

## The question

How can a local integration keep its REA runtime version consistent?

## What REA did

The Go extension unpacks the embedded runtime and registers REA's local MCP server.

## Author-reported results

The project publishes the extension and a dashboard that displays tool results. Its integration test checks that REA answers a session status query with a scripted model.

## Limitations and unverified claims

The test checks a connection without opening a target. The catalog reviewed source and test definitions.

## What to learn

Pin runtime dependencies and display the active version and call results.

## REA usage evidence in the source

Excerpt formatting is simplified. Read the original source for full context.

> m.err = ext.RegisterMcpServer(serverName, m.serverConfig())

## Original sources

- [Primary source / pinned evidence](https://github.com/Pi-in-Go/pig-rea/blob/43d6d7c47a19479ed1b5f27daf2b4cbbc7f792f3/components/rea/extensions/rea/extension.go)
- [Project / demo](https://github.com/Pi-in-Go/pig-rea)
- [Additional source 1](https://github.com/Pi-in-Go/pig-rea/blob/43d6d7c47a19479ed1b5f27daf2b4cbbc7f792f3/components/rea/extensions/rea-dashboard/README.md)
- [Additional source 2](https://github.com/Pi-in-Go/pig-rea/blob/43d6d7c47a19479ed1b5f27daf2b4cbbc7f792f3/components/rea/tests/harness.test.mjs#L91-L115)
- [Additional source 3](https://github.com/Pi-in-Go/pig-rea/blob/43d6d7c47a19479ed1b5f27daf2b4cbbc7f792f3/components/rea/rea.lock.json)

Independent editorial summary. Credit belongs to the original authors. Target software, installers and complete decompiler output are not redistributed here.

<!-- Generated from catalog data; edit the data files to update this note. -->
