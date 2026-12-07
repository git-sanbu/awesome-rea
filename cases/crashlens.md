# crashlens reads recorded Linux crashes with REA

[← Back to all cases](../README.md) · Tools and integrations

[English](crashlens.md) · [简体中文](zh-CN/crashlens.md) · [繁體中文](zh-TW/crashlens.md) · [日本語](ja/crashlens.md) · [한국어](ko/crashlens.md) · [Español](es/crashlens.md) · [Français](fr/crashlens.md) · [Deutsch](de/crashlens.md) · [Português (Brasil)](pt-BR/crashlens.md) · [Русский](ru/crashlens.md) · [العربية](ar/crashlens.md) · [हिन्दी](hi/crashlens.md)

- **Author / attribution:** mingleiw
- **Source review date:** 2026-12-07
- **Review status:** Sources reviewed; author tests not independently rerun.
- **Target:** Linux core dumps and matching executable files

## The question

How can a saved crash become a report with traceable evidence?

## What REA did

The CLI calls REA to read recorded crash data and the binary layout.

## Author-reported results

The author provides a sample native crash report that separates observations, calculations and hypotheses.

## Limitations and unverified claims

The sample covers a specific crash. The catalog reviewed the source and report.

## What to learn

Link the diagnosis to the recorded evidence and label assumptions.

## REA usage evidence in the source

Excerpt formatting is simplified. Read the original source for full context.

> crashlens is built on [REA](https://github.com/morluto/rea)

## Original sources

- [Primary source / pinned evidence](https://github.com/mingleiw/crashlens/blob/a98175febdbcfdcc507b22a529b36573951dcb1b/README.md#how-it-works)
- [Project / demo](https://github.com/mingleiw/crashlens)
- [Additional source 1](https://github.com/mingleiw/crashlens/blob/a98175febdbcfdcc507b22a529b36573951dcb1b/src/rea.ts#L167-L183)
- [Additional source 2](https://github.com/mingleiw/crashlens/blob/a98175febdbcfdcc507b22a529b36573951dcb1b/README.md#whats-in-a-report)
- [Additional source 3](https://github.com/mingleiw/crashlens/blob/a98175febdbcfdcc507b22a529b36573951dcb1b/docs/images/report.png)

Independent editorial summary. Credit belongs to the original authors. Target software, installers and complete decompiler output are not redistributed here.

<!-- Generated from catalog data; edit the data files to update this note. -->
