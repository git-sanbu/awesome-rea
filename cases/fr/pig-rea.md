# pig-rea : intégrer un environnement REA à version fixe dans PiG

[← Retour à tous les cas](../../README.fr.md) · Outils et intégrations

[English](../pig-rea.md) · [简体中文](../zh-CN/pig-rea.md) · [繁體中文](../zh-TW/pig-rea.md) · [日本語](../ja/pig-rea.md) · [한국어](../ko/pig-rea.md) · [Español](../es/pig-rea.md) · [Français](../fr/pig-rea.md) · [Deutsch](../de/pig-rea.md) · [Português (Brasil)](../pt-BR/pig-rea.md) · [Русский](../ru/pig-rea.md) · [العربية](../ar/pig-rea.md) · [हिन्दी](../hi/pig-rea.md)

Cette édition est traduite automatiquement à partir de la version éditoriale anglaise. Les citations originales restent dans leur langue source. Lorsque la formulation n’est pas claire, consultez l’anglais et les sources liées.

- **Auteur / attribution:** Pi-in-Go
- **Date d'examen des sources:** 2026-12-03
- **Statut de l'examen:** Sources examinées ; les tests de l'auteur ne sont pas réexécutés indépendamment.
- **Cible:** PiG avec REA 6.8.0 et une version fixe de Node.js

## La question

Comment garder la même version de REA dans une intégration locale ?

## Ce que REA a fait

L’extension Go décompresse l’environnement intégré et enregistre le serveur MCP local de REA.

## Résultats rapportés par l'auteur

Le projet publie l’extension et un tableau de bord des résultats des outils. Son test d’intégration utilise un modèle simulé par un script pour vérifier que REA répond à une demande d’état de session.

## Limitations et réclamations non vérifiées

Le test vérifie la connexion sans ouvrir de cible d’analyse. Le catalogue a examiné le code source et la définition des tests.

## Quoi apprendre

Fixer les versions des dépendances et afficher la version active ainsi que les résultats des appels.

## Preuve d'utilisation de REA dans la source

Le formatage des extraits est simplifié. Lisez la source originale pour le contexte complet.

> m.err = ext.RegisterMcpServer(serverName, m.serverConfig())

## Sources originales

- [Source principale/preuve épinglée](https://github.com/Pi-in-Go/pig-rea/blob/43d6d7c47a19479ed1b5f27daf2b4cbbc7f792f3/components/rea/extensions/rea/extension.go)
- [Projet / démo](https://github.com/Pi-in-Go/pig-rea)
- [Source supplémentaire 1](https://github.com/Pi-in-Go/pig-rea/blob/43d6d7c47a19479ed1b5f27daf2b4cbbc7f792f3/components/rea/extensions/rea-dashboard/README.md)
- [Source supplémentaire 2](https://github.com/Pi-in-Go/pig-rea/blob/43d6d7c47a19479ed1b5f27daf2b4cbbc7f792f3/components/rea/tests/harness.test.mjs#L91-L115)
- [Source supplémentaire 3](https://github.com/Pi-in-Go/pig-rea/blob/43d6d7c47a19479ed1b5f27daf2b4cbbc7f792f3/components/rea/rea.lock.json)

Résumé éditorial indépendant. Le crédit appartient aux auteurs originaux. Les logiciels cibles, les installateurs et la sortie complète du décompilateur ne sont pas redistribués ici.

<!-- Généré à partir des données du catalogue ; modifiez les fichiers de données pour mettre à jour cette note. -->
