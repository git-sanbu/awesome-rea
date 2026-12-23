# Pourcentages dans la Calculatrice Windows

[← Retour à tous les cas](../../README.fr.md) · Vitrines officielles

[English](../windows-calculator-percent.md) · [简体中文](../zh-CN/windows-calculator-percent.md) · [繁體中文](../zh-TW/windows-calculator-percent.md) · [日本語](../ja/windows-calculator-percent.md) · [한국어](../ko/windows-calculator-percent.md) · [Español](../es/windows-calculator-percent.md) · [Français](../fr/windows-calculator-percent.md) · [Deutsch](../de/windows-calculator-percent.md) · [Português (Brasil)](../pt-BR/windows-calculator-percent.md) · [Русский](../ru/windows-calculator-percent.md) · [العربية](../ar/windows-calculator-percent.md) · [हिन्दी](../hi/windows-calculator-percent.md)

Cette édition est traduite automatiquement à partir de la version éditoriale anglaise. Les citations originales restent dans leur langue source. Lorsque la formulation n’est pas claire, consultez l’anglais et les sources liées.

- **Auteur / attribution:** REA (morluto/rea)
- **Date d'examen des sources:** 2026-12-23
- **Statut de l'examen:** Sources examinées ; les tests de l'auteur ne sont pas réexécutés indépendamment.
- **Cible:** Windows Calculator 11.2508.4.0 (x64), CalcViewModel.dll

## La question

Pourquoi le calcul de % dépend-il de l’opérateur ?

## Ce que REA a fait

Un analyste a repéré la fonction et REA 4.1.0 a fourni les instructions et le pseudo-code.

## Résultats rapportés par l'auteur

La multiplication et la division utilisent x/100, l’addition utilise x % de la valeur précédente. Les tests Microsoft prévoient 6 × 6 % = 0,36 et 50 + 20 % = 60.

## Limitations et réclamations non vérifiées

Le commit de compilation reste inconnu. Les tests ont seulement été lus et la saisie graphique reste à confirmer.

## Quoi apprendre

Vérifier les identifiants des opérateurs dans le code source.

## Preuve d'utilisation de REA dans la source

Le formatage des extraits est simplifié. Lisez la source originale pour le contexte complet.

> REA supplied pseudocode, original instructions, calls and references.

## Sources originales

- [Source principale/preuve épinglée](https://github.com/morluto/rea/blob/1b9528dabe6b4bf7c3cfa27035b1f37867e65840/website/evidence/calculator-and-dino.md#windows-calculator)
- [Projet / démo](https://rea.tools/)
- [Source supplémentaire 1](https://github.com/microsoft/calculator/blob/d125246a4e19842ce1332e6c7839cf0e110027d8/src/CalcManager/Header%20Files/CCommand.h)
- [Source supplémentaire 2](https://github.com/microsoft/calculator/blob/d125246a4e19842ce1332e6c7839cf0e110027d8/src/CalcManager/CEngine/scifunc.cpp#L98-L111)
- [Source supplémentaire 3](https://github.com/microsoft/calculator/blob/d125246a4e19842ce1332e6c7839cf0e110027d8/src/CalculatorUnitTests/CalculatorManagerTest.cpp#L350-L370)

Résumé éditorial indépendant. Le crédit appartient aux auteurs originaux. Les logiciels cibles, les installateurs et la sortie complète du décompilateur ne sont pas redistribués ici.

<!-- Généré à partir des données du catalogue ; modifiez les fichiers de données pour mettre à jour cette note. -->
