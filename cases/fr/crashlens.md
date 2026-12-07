# crashlens lit les plantages Linux enregistrés avec REA

[← Retour à tous les cas](../../README.fr.md) · Outils et intégrations

[English](../crashlens.md) · [简体中文](../zh-CN/crashlens.md) · [繁體中文](../zh-TW/crashlens.md) · [日本語](../ja/crashlens.md) · [한국어](../ko/crashlens.md) · [Español](../es/crashlens.md) · [Français](../fr/crashlens.md) · [Deutsch](../de/crashlens.md) · [Português (Brasil)](../pt-BR/crashlens.md) · [Русский](../ru/crashlens.md) · [العربية](../ar/crashlens.md) · [हिन्दी](../hi/crashlens.md)

Cette édition est traduite automatiquement à partir de la version éditoriale anglaise. Les citations originales restent dans leur langue source. Lorsque la formulation n’est pas claire, consultez l’anglais et les sources liées.

- **Auteur / attribution:** mingleiw
- **Date d'examen des sources:** 2026-12-07
- **Statut de l'examen:** Sources examinées ; les tests de l'auteur ne sont pas réexécutés indépendamment.
- **Cible:** Fichiers core Linux et exécutables correspondants

## La question

Comment produire un rapport aux preuves traçables à partir d’un plantage enregistré ?

## Ce que REA a fait

La CLI appelle REA pour lire le plantage enregistré et la structure du binaire.

## Résultats rapportés par l'auteur

L’auteur fournit un rapport d’exemple sur un plantage natif qui distingue observations, calculs et hypothèses.

## Limitations et réclamations non vérifiées

L’exemple porte sur un plantage précis. Le catalogue a examiné le code et le rapport.

## Quoi apprendre

Relier le diagnostic aux éléments enregistrés et signaler les hypothèses.

## Preuve d'utilisation de REA dans la source

Le formatage des extraits est simplifié. Lisez la source originale pour le contexte complet.

> crashlens is built on [REA](https://github.com/morluto/rea)

## Sources originales

- [Source principale/preuve épinglée](https://github.com/mingleiw/crashlens/blob/a98175febdbcfdcc507b22a529b36573951dcb1b/README.md#how-it-works)
- [Projet / démo](https://github.com/mingleiw/crashlens)
- [Source supplémentaire 1](https://github.com/mingleiw/crashlens/blob/a98175febdbcfdcc507b22a529b36573951dcb1b/src/rea.ts#L167-L183)
- [Source supplémentaire 2](https://github.com/mingleiw/crashlens/blob/a98175febdbcfdcc507b22a529b36573951dcb1b/README.md#whats-in-a-report)
- [Source supplémentaire 3](https://github.com/mingleiw/crashlens/blob/a98175febdbcfdcc507b22a529b36573951dcb1b/docs/images/report.png)

Résumé éditorial indépendant. Le crédit appartient aux auteurs originaux. Les logiciels cibles, les installateurs et la sortie complète du décompilateur ne sont pas redistribués ici.

<!-- Généré à partir des données du catalogue ; modifiez les fichiers de données pour mettre à jour cette note. -->
