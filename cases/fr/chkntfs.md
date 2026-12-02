# chkntfs : vérifier le comportement des réparations NTFS sous Linux

[← Retour à tous les cas](../../README.fr.md) · Applications

[English](../chkntfs.md) · [简体中文](../zh-CN/chkntfs.md) · [繁體中文](../zh-TW/chkntfs.md) · [日本語](../ja/chkntfs.md) · [한국어](../ko/chkntfs.md) · [Español](../es/chkntfs.md) · [Français](../fr/chkntfs.md) · [Deutsch](../de/chkntfs.md) · [Português (Brasil)](../pt-BR/chkntfs.md) · [Русский](../ru/chkntfs.md) · [العربية](../ar/chkntfs.md) · [हिन्दी](../hi/chkntfs.md)

Cette édition est traduite automatiquement à partir de la version éditoriale anglaise. Les citations originales restent dans leur langue source. Lorsque la formulation n’est pas claire, consultez l’anglais et les sources liées.

- **Auteur / attribution:** aperkins81
- **Date d'examen des sources:** 2026-12-02
- **Statut de l'examen:** Sources examinées ; les tests de l'auteur ne sont pas réexécutés indépendamment.
- **Cible:** ntfsfix et libntfs-3g.so.91

## La question

Comment un outil de vérification NTFS sous Linux peut-il contrôler le comportement des réparations ?

## Ce que REA a fait

L’auteur a utilisé REA 6.10.1 et Ghidra pour examiner les indicateurs de volume et la réinitialisation du journal dans la bibliothèque installée, puis a comparé les résultats au code source en amont.

## Résultats rapportés par l'auteur

L’auteur a publié un vérificateur en Rust avec des diagnostics en lecture seule et a documenté la validation sur des images de test.

## Limitations et réclamations non vérifiées

Les résultats couvrent la version examinée et les scénarios de test publiés. Le catalogue a examiné les sources publiques.

## Quoi apprendre

Comparer l’implémentation installée au code source en amont et valider les réparations sur des images de test.

## Preuve d'utilisation de REA dans la source

Le formatage des extraits est simplifié. Lisez la source originale pour le contexte complet.

> REA (github.com/morluto/rea) + Ghidra decompiled
`ntfs_volume_write_flags` and `ntfs_logfile_reset` from the installed
`libntfs-3g.so.91`

## Sources originales

- [Source principale/preuve épinglée](https://github.com/aperkins81/chkntfs/blob/d2cec5e55b194cd0e26955e0922008f3aead9083/README.md#why-the-fix-semantics-are-trustworthy)
- [Projet / démo](https://github.com/aperkins81/chkntfs)
- [Source supplémentaire 1](https://github.com/aperkins81/chkntfs/blob/d2cec5e55b194cd0e26955e0922008f3aead9083/docs/rea-findings.md)
- [Source supplémentaire 2](https://github.com/aperkins81/chkntfs/blob/d2cec5e55b194cd0e26955e0922008f3aead9083/README.md#build-and-test)

Résumé éditorial indépendant. Le crédit appartient aux auteurs originaux. Les logiciels cibles, les installateurs et la sortie complète du décompilateur ne sont pas redistribués ici.

<!-- Généré à partir des données du catalogue ; modifiez les fichiers de données pour mettre à jour cette note. -->
