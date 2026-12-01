# SmashSet Forever: preserving a Japanese freeware game and its saves

[← Back to all cases](../README.md) · Games

[English](smashset-forever.md) · [简体中文](zh-CN/smashset-forever.md) · [繁體中文](zh-TW/smashset-forever.md) · [日本語](ja/smashset-forever.md) · [한국어](ko/smashset-forever.md) · [Español](es/smashset-forever.md) · [Français](fr/smashset-forever.md) · [Deutsch](de/smashset-forever.md) · [Português (Brasil)](pt-BR/smashset-forever.md) · [Русский](ru/smashset-forever.md) · [العربية](ar/smashset-forever.md) · [हिन्दी](hi/smashset-forever.md)

- **Author / attribution:** VFansss
- **Source review date:** 2026-12-01
- **Review status:** Sources reviewed; author tests not independently rerun.
- **Target:** SmashSet v2.3, a Japanese Windows freeware game

## The question

How can the game run on current platforms while retaining the original save format?

## What REA did

The maintainers credit REA and Ghidra for studying SmashSet.exe and documenting timing, input and game modes.

## Author-reported results

The project publishes a C++20/SDL3 engine and documents the original save format. Version v1.1.0 has Windows, macOS and Android builds. New settings go in Forever.dat.

## Limitations and unverified claims

The builds require original game assets. The source credits both tools jointly. We reviewed the sources without running the builds or testing save compatibility.

## What to learn

Document the original behavior and save format. Store new settings separately.

## REA usage evidence in the source

Excerpt formatting is simplified. Read the original source for full context.

> used, alongside Ghidra, to study `SmashSet.exe` and write the behavioral specifications

## Original sources

- [Primary source / pinned evidence](https://github.com/VFansss/smashset-forever/blob/5a2d381219b9c7277e14afefa71883a00b0d4f72/README.md#development-tools)
- [Project / demo](https://github.com/VFansss/smashset-forever)
- [Additional source 1](https://github.com/VFansss/smashset-forever/blob/5a2d381219b9c7277e14afefa71883a00b0d4f72/docs/re/README.md)
- [Additional source 2](https://github.com/VFansss/smashset-forever/blob/5a2d381219b9c7277e14afefa71883a00b0d4f72/docs/SAVEDATA.md)
- [Additional source 3](https://github.com/VFansss/smashset-forever/releases/tag/v1.1.0)

Independent editorial summary. Credit belongs to the original authors. Target software, installers and complete decompiler output are not redistributed here.

<!-- Generated from catalog data; edit the data files to update this note. -->
