# chkntfs: checking NTFS repair behavior on Linux

[← Back to all cases](../README.md) · Applications

[English](chkntfs.md) · [简体中文](zh-CN/chkntfs.md) · [繁體中文](zh-TW/chkntfs.md) · [日本語](ja/chkntfs.md) · [한국어](ko/chkntfs.md) · [Español](es/chkntfs.md) · [Français](fr/chkntfs.md) · [Deutsch](de/chkntfs.md) · [Português (Brasil)](pt-BR/chkntfs.md) · [Русский](ru/chkntfs.md) · [العربية](ar/chkntfs.md) · [हिन्दी](hi/chkntfs.md)

- **Author / attribution:** aperkins81
- **Source review date:** 2026-12-02
- **Review status:** Sources reviewed; author tests not independently rerun.
- **Target:** ntfsfix and libntfs-3g.so.91

## The question

How can a Linux NTFS checker verify what its repair operations should do?

## What REA did

The author used REA 6.10.1 with Ghidra to inspect how the installed library handles volume flags and resets its journal, then compared the findings with upstream source.

## Author-reported results

The author published a Rust checker with read-only diagnostics and reported validation using test images.

## Limitations and unverified claims

The findings concern the inspected build and the published test scenarios. This catalog reviewed the sources.

## What to learn

Check the installed implementation against upstream source and validate repairs on test images.

## REA usage evidence in the source

Excerpt formatting is simplified. Read the original source for full context.

> REA (github.com/morluto/rea) + Ghidra decompiled
`ntfs_volume_write_flags` and `ntfs_logfile_reset` from the installed
`libntfs-3g.so.91`

## Original sources

- [Primary source / pinned evidence](https://github.com/aperkins81/chkntfs/blob/d2cec5e55b194cd0e26955e0922008f3aead9083/README.md#why-the-fix-semantics-are-trustworthy)
- [Project / demo](https://github.com/aperkins81/chkntfs)
- [Additional source 1](https://github.com/aperkins81/chkntfs/blob/d2cec5e55b194cd0e26955e0922008f3aead9083/docs/rea-findings.md)
- [Additional source 2](https://github.com/aperkins81/chkntfs/blob/d2cec5e55b194cd0e26955e0922008f3aead9083/README.md#build-and-test)

Independent editorial summary. Credit belongs to the original authors. Target software, installers and complete decompiler output are not redistributed here.

<!-- Generated from catalog data; edit the data files to update this note. -->
