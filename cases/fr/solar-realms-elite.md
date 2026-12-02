# Solar Realms Elite : préserver un jeu de BBS sous DOS

[← Retour à tous les cas](../../README.fr.md) · Jeux

[English](../solar-realms-elite.md) · [简体中文](../zh-CN/solar-realms-elite.md) · [繁體中文](../zh-TW/solar-realms-elite.md) · [日本語](../ja/solar-realms-elite.md) · [한국어](../ko/solar-realms-elite.md) · [Español](../es/solar-realms-elite.md) · [Français](../fr/solar-realms-elite.md) · [Deutsch](../de/solar-realms-elite.md) · [Português (Brasil)](../pt-BR/solar-realms-elite.md) · [Русский](../ru/solar-realms-elite.md) · [العربية](../ar/solar-realms-elite.md) · [हिन्दी](../hi/solar-realms-elite.md)

Cette édition est traduite automatiquement à partir de la version éditoriale anglaise. Les citations originales restent dans leur langue source. Lorsque la formulation n’est pas claire, consultez l’anglais et les sources liées.

- **Auteur / attribution:** formix
- **Date d'examen des sources:** 2026-12-02
- **Statut de l'examen:** Sources examinées ; les tests de l'auteur ne sont pas réexécutés indépendamment.
- **Cible:** Solar Realms Elite 0.994b pour DOS

## La question

Comment préserver sous Linux un jeu de BBS dont le code source a été perdu ?

## Ce que REA a fait

REA a utilisé son fournisseur Ghidra pour le premier examen de SRE.EXE. L’export complet a été effectué directement dans Ghidra.

## Résultats rapportés par l'auteur

Le responsable a publié une réimplémentation en Rust, des notes sur le format des sauvegardes et des comparaisons avec certaines parties de l’original sous DOSBox.

## Limitations et réclamations non vérifiées

Certaines valeurs récupérées restent à confirmer. Le responsable signale qu’un test de partie partagée sur plusieurs jours reste à faire. Le catalogue a examiné les sources publiques.

## Quoi apprendre

Documenter chaque règle et la vérifier sur les sauvegardes de l’original.

## Preuve d'utilisation de REA dans la source

Le formatage des extraits est simplifié. Lisez la source originale pour le contexte complet.

> REA ran the first analysis of `SRE.EXE` through its Ghidra provider

## Sources originales

- [Source principale/preuve épinglée](https://github.com/formix/sre/blob/a246564d1a4420395da5ef02e3b24f4f67779069/README.md#history)
- [Projet / démo](https://github.com/formix/sre)
- [Source supplémentaire 1](https://github.com/formix/sre/blob/a246564d1a4420395da5ef02e3b24f4f67779069/docs/game/verification.md)
- [Source supplémentaire 2](https://github.com/formix/sre/blob/a246564d1a4420395da5ef02e3b24f4f67779069/TESTING.md)

Résumé éditorial indépendant. Le crédit appartient aux auteurs originaux. Les logiciels cibles, les installateurs et la sortie complète du décompilateur ne sont pas redistribués ici.

<!-- Généré à partir des données du catalogue ; modifiez les fichiers de données pour mettre à jour cette note. -->
