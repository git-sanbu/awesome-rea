# Le portage web de Sonic 1 documente un test de connexion à REA

[← Retour à tous les cas](../../README.fr.md) · Jeux

[English](../sonic1-web-recomp.md) · [简体中文](../zh-CN/sonic1-web-recomp.md) · [繁體中文](../zh-TW/sonic1-web-recomp.md) · [日本語](../ja/sonic1-web-recomp.md) · [한국어](../ko/sonic1-web-recomp.md) · [Español](../es/sonic1-web-recomp.md) · [Français](../fr/sonic1-web-recomp.md) · [Deutsch](../de/sonic1-web-recomp.md) · [Português (Brasil)](../pt-BR/sonic1-web-recomp.md) · [Русский](../ru/sonic1-web-recomp.md) · [العربية](../ar/sonic1-web-recomp.md) · [हिन्दी](../hi/sonic1-web-recomp.md)

Cette édition est traduite automatiquement à partir de la version éditoriale anglaise. Les citations originales restent dans leur langue source. Lorsque la formulation n’est pas claire, consultez l’anglais et les sources liées.

- **Auteur / attribution:** lochesystem
- **Date d'examen des sources:** 2026-12-06
- **Statut de l'examen:** Sources examinées ; les tests de l'auteur ne sont pas réexécutés indépendamment.
- **Cible:** Sonic the Hedgehog pour Mega Drive et Genesis

## La question

REA peut-il se connecter à Ghidra pour un portage de Sonic 1 dans le navigateur ?

## Ce que REA a fait

L’auteur a testé REA 7.0.0. La vérification MCP a détecté les 274 outils attendus. Le système a refusé la création du socket Unix local du pont Ghidra.

## Résultats rapportés par l'auteur

Le projet publie les résultats et un prototype pour navigateur. L’auteur a examiné la ROM directement dans Ghidra et comparé certaines routines avec Unicorn.

## Limitations et réclamations non vérifiées

La connexion native de REA a échoué sur le système testé. Les comparaisons portent sur une sélection de routines. Le catalogue a examiné les éléments publiés.

## Quoi apprendre

Consigner séparément la disponibilité de MCP, le résultat de la connexion native et la validation des routines.

## Preuve d'utilisation de REA dans la source

Le formatage des extraits est simplifié. Lisez la source originale pour le contexte complet.

> O REA 7.0.0 foi instalado e seu transporte MCP foi testado neste ambiente.

## Sources originales

- [Source principale/preuve épinglée](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/README.md#rea)
- [Projet / démo](https://github.com/lochesystem/sonic1-web-recomp)
- [Source supplémentaire 1](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/evidence/rea-status.json)
- [Source supplémentaire 2](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/docs/GHIDRA.md)
- [Source supplémentaire 3](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/docs/CALCSINE.md)

Résumé éditorial indépendant. Le crédit appartient aux auteurs originaux. Les logiciels cibles, les installateurs et la sortie complète du décompilateur ne sont pas redistribués ici.

<!-- Généré à partir des données du catalogue ; modifiez les fichiers de données pour mettre à jour cette note. -->
