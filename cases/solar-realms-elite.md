# Solar Realms Elite: preserving a DOS bulletin board game

[← Back to all cases](../README.md) · Games

[English](solar-realms-elite.md) · [简体中文](zh-CN/solar-realms-elite.md) · [繁體中文](zh-TW/solar-realms-elite.md) · [日本語](ja/solar-realms-elite.md) · [한국어](ko/solar-realms-elite.md) · [Español](es/solar-realms-elite.md) · [Français](fr/solar-realms-elite.md) · [Deutsch](de/solar-realms-elite.md) · [Português (Brasil)](pt-BR/solar-realms-elite.md) · [Русский](ru/solar-realms-elite.md) · [العربية](ar/solar-realms-elite.md) · [हिन्दी](hi/solar-realms-elite.md)

- **Author / attribution:** formix
- **Source review date:** 2026-12-02
- **Review status:** Sources reviewed; author tests not independently rerun.
- **Target:** Solar Realms Elite 0.994b for DOS

## The question

How can a lost-source bulletin board game be preserved on Linux?

## What REA did

REA used its Ghidra provider for the initial examination of SRE.EXE. The full export used Ghidra directly.

## Author-reported results

The maintainer published a Rust remake, save format notes and comparisons with selected original DOSBox runs.

## Limitations and unverified claims

Some recovered values remain unconfirmed. The maintainer reports no multi-day shared game test. This catalog reviewed the sources.

## What to learn

Document each rule and check it against saved data from the original.

## REA usage evidence in the source

Excerpt formatting is simplified. Read the original source for full context.

> REA ran the first analysis of `SRE.EXE` through its Ghidra provider

## Original sources

- [Primary source / pinned evidence](https://github.com/formix/sre/blob/a246564d1a4420395da5ef02e3b24f4f67779069/README.md#history)
- [Project / demo](https://github.com/formix/sre)
- [Additional source 1](https://github.com/formix/sre/blob/a246564d1a4420395da5ef02e3b24f4f67779069/docs/game/verification.md)
- [Additional source 2](https://github.com/formix/sre/blob/a246564d1a4420395da5ef02e3b24f4f67779069/TESTING.md)

Independent editorial summary. Credit belongs to the original authors. Target software, installers and complete decompiler output are not redistributed here.

<!-- Generated from catalog data; edit the data files to update this note. -->
