# Dinosaur speed in the web edition

[← Back to all cases](../README.md) · Official showcases

[English](dino-speed.md) · [简体中文](zh-CN/dino-speed.md) · [繁體中文](zh-TW/dino-speed.md) · [日本語](ja/dino-speed.md) · [한국어](ko/dino-speed.md) · [Español](es/dino-speed.md) · [Français](fr/dino-speed.md) · [Deutsch](de/dino-speed.md) · [Português (Brasil)](pt-BR/dino-speed.md) · [Русский](ru/dino-speed.md) · [العربية](ar/dino-speed.md) · [हिन्दी](hi/dino-speed.md)

- **Author / attribution:** REA (morluto/rea)
- **Source review date:** 2026-12-23
- **Review status:** Sources reviewed; author tests not independently rerun.
- **Target:** wayou/t-rex-runner (HTTP, Chrome 150.0.7871.124)

## The question

Can speed exceed 13?

## What REA did

REA 4.1.0 read index.js from the running HTTP page.

## Author-reported results

Starting at 6, each collision-free update adds 0.001 if speed is below 13. A separate Playwright run recorded about 13.001 after 10,000 updates.

## Limitations and unverified claims

Only the speed rule was reconstructed. The target was wayou’s web edition, separate from chrome://dino/.

## What to learn

Check whether the comparison precedes the increment.

## REA usage evidence in the source

Excerpt formatting is simplified. Read the original source for full context.

> REA inspected the HTTP page
<https://wayou.github.io/t-rex-runner/> in an owned Chrome 150.0.7871.124
session through a loopback debugging connection.

## Original sources

- [Primary source / pinned evidence](https://github.com/morluto/rea/blob/1b9528dabe6b4bf7c3cfa27035b1f37867e65840/website/evidence/calculator-and-dino.md#dinosaur-speed)
- [Project / demo](https://rea.tools/examples/dino-lab/)
- [Additional source 1](https://github.com/wayou/t-rex-runner/blob/5455bfa408ec6b707c7300ff194b7390733a766d/index.js#L106-L135)
- [Additional source 2](https://github.com/wayou/t-rex-runner/blob/5455bfa408ec6b707c7300ff194b7390733a766d/index.js#L565-L571)

Independent editorial summary. Credit belongs to the original authors. Target software, installers and complete decompiler output are not redistributed here.

<!-- Generated from catalog data; edit the data files to update this note. -->
