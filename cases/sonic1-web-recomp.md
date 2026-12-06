# Sonic 1 web port documents an REA connection test

[← Back to all cases](../README.md) · Games

[English](sonic1-web-recomp.md) · [简体中文](zh-CN/sonic1-web-recomp.md) · [繁體中文](zh-TW/sonic1-web-recomp.md) · [日本語](ja/sonic1-web-recomp.md) · [한국어](ko/sonic1-web-recomp.md) · [Español](es/sonic1-web-recomp.md) · [Français](fr/sonic1-web-recomp.md) · [Deutsch](de/sonic1-web-recomp.md) · [Português (Brasil)](pt-BR/sonic1-web-recomp.md) · [Русский](ru/sonic1-web-recomp.md) · [العربية](ar/sonic1-web-recomp.md) · [हिन्दी](hi/sonic1-web-recomp.md)

- **Author / attribution:** lochesystem
- **Source review date:** 2026-12-06
- **Review status:** Sources reviewed; author tests not independently rerun.
- **Target:** Sonic the Hedgehog for Mega Drive and Genesis

## The question

Can REA connect to Ghidra for a browser port of Sonic 1?

## What REA did

The author tested REA 7.0.0. The MCP check observed all 274 expected tools. The host denied the local Unix socket for the Ghidra bridge.

## Author-reported results

The project publishes the check results and a browser prototype. The author used Ghidra directly to inspect the ROM and Unicorn to compare selected routines.

## Limitations and unverified claims

The native REA connection failed on the tested host. The comparisons cover selected routines. The catalog reviewed the published evidence.

## What to learn

Record MCP availability, the native connection result and routine validation separately.

## REA usage evidence in the source

Excerpt formatting is simplified. Read the original source for full context.

> O REA 7.0.0 foi instalado e seu transporte MCP foi testado neste ambiente.

## Original sources

- [Primary source / pinned evidence](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/README.md#rea)
- [Project / demo](https://github.com/lochesystem/sonic1-web-recomp)
- [Additional source 1](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/evidence/rea-status.json)
- [Additional source 2](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/docs/GHIDRA.md)
- [Additional source 3](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/docs/CALCSINE.md)

Independent editorial summary. Credit belongs to the original authors. Target software, installers and complete decompiler output are not redistributed here.

<!-- Generated from catalog data; edit the data files to update this note. -->
