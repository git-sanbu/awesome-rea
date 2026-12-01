# SmashSet Forever : préserver un jeu gratuit japonais et ses sauvegardes

[← Retour à tous les cas](../../README.fr.md) · Jeux

[English](../smashset-forever.md) · [简体中文](../zh-CN/smashset-forever.md) · [繁體中文](../zh-TW/smashset-forever.md) · [日本語](../ja/smashset-forever.md) · [한국어](../ko/smashset-forever.md) · [Español](../es/smashset-forever.md) · [Français](../fr/smashset-forever.md) · [Deutsch](../de/smashset-forever.md) · [Português (Brasil)](../pt-BR/smashset-forever.md) · [Русский](../ru/smashset-forever.md) · [العربية](../ar/smashset-forever.md) · [हिन्दी](../hi/smashset-forever.md)

Cette édition est traduite automatiquement à partir de la version éditoriale anglaise. Les citations originales restent dans leur langue source. Lorsque la formulation n’est pas claire, consultez l’anglais et les sources liées.

- **Auteur / attribution:** VFansss
- **Date d'examen des sources:** 2026-12-01
- **Statut de l'examen:** Sources examinées ; les tests de l'auteur ne sont pas réexécutés indépendamment.
- **Cible:** SmashSet v2.3, un jeu gratuit japonais pour Windows

## La question

Comment faire tourner le jeu sur des plateformes actuelles tout en conservant le format de sauvegarde d’origine ?

## Ce que REA a fait

L’équipe a utilisé REA et Ghidra pour étudier SmashSet.exe et documenter la gestion du temps, les commandes et les modes de jeu.

## Résultats rapportés par l'auteur

Le projet publie un moteur en C++20/SDL3 et documente le format de sauvegarde d’origine. La version v1.1.0 est disponible pour Windows, macOS et Android. Les nouveaux réglages sont enregistrés dans Forever.dat.

## Limitations et réclamations non vérifiées

Les versions distribuées nécessitent les ressources du jeu d’origine. La source attribue l’étude aux deux outils. La vérification s’est limitée aux sources publiques, sans exécution des programmes ni test de compatibilité des sauvegardes.

## Quoi apprendre

Documenter le comportement et le format de sauvegarde d’origine, puis stocker les nouveaux réglages séparément.

## Preuve d'utilisation de REA dans la source

Le formatage des extraits est simplifié. Lisez la source originale pour le contexte complet.

> used, alongside Ghidra, to study `SmashSet.exe` and write the behavioral specifications

## Sources originales

- [Source principale/preuve épinglée](https://github.com/VFansss/smashset-forever/blob/5a2d381219b9c7277e14afefa71883a00b0d4f72/README.md#development-tools)
- [Projet / démo](https://github.com/VFansss/smashset-forever)
- [Source supplémentaire 1](https://github.com/VFansss/smashset-forever/blob/5a2d381219b9c7277e14afefa71883a00b0d4f72/docs/re/README.md)
- [Source supplémentaire 2](https://github.com/VFansss/smashset-forever/blob/5a2d381219b9c7277e14afefa71883a00b0d4f72/docs/SAVEDATA.md)
- [Source supplémentaire 3](https://github.com/VFansss/smashset-forever/releases/tag/v1.1.0)

Résumé éditorial indépendant. Le crédit appartient aux auteurs originaux. Les logiciels cibles, les installateurs et la sortie complète du décompilateur ne sont pas redistribués ici.

<!-- Généré à partir des données du catalogue ; modifiez les fichiers de données pour mettre à jour cette note. -->
