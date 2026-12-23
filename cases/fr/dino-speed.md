# Vitesse du dinosaure sur le Web

[← Retour à tous les cas](../../README.fr.md) · Vitrines officielles

[English](../dino-speed.md) · [简体中文](../zh-CN/dino-speed.md) · [繁體中文](../zh-TW/dino-speed.md) · [日本語](../ja/dino-speed.md) · [한국어](../ko/dino-speed.md) · [Español](../es/dino-speed.md) · [Français](../fr/dino-speed.md) · [Deutsch](../de/dino-speed.md) · [Português (Brasil)](../pt-BR/dino-speed.md) · [Русский](../ru/dino-speed.md) · [العربية](../ar/dino-speed.md) · [हिन्दी](../hi/dino-speed.md)

Cette édition est traduite automatiquement à partir de la version éditoriale anglaise. Les citations originales restent dans leur langue source. Lorsque la formulation n’est pas claire, consultez l’anglais et les sources liées.

- **Auteur / attribution:** REA (morluto/rea)
- **Date d'examen des sources:** 2026-12-23
- **Statut de l'examen:** Sources examinées ; les tests de l'auteur ne sont pas réexécutés indépendamment.
- **Cible:** wayou/t-rex-runner (HTTP, Chrome 150.0.7871.124)

## La question

La vitesse peut-elle dépasser 13 ?

## Ce que REA a fait

REA 4.1.0 a lu index.js sur la page HTTP en cours d’exécution.

## Résultats rapportés par l'auteur

La vitesse initiale est de 6. Sans collision, chaque mise à jour ajoute 0,001 si la vitesse est inférieure à 13. Un essai distinct avec Playwright a relevé environ 13,001 après 10 000 mises à jour.

## Limitations et réclamations non vérifiées

Seule la règle de vitesse de la version web de wayou a été reconstituée. Le périmètre exclut chrome://dino/.

## Quoi apprendre

Vérifier si la comparaison précède l’incrément.

## Preuve d'utilisation de REA dans la source

Le formatage des extraits est simplifié. Lisez la source originale pour le contexte complet.

> REA inspected the HTTP page
<https://wayou.github.io/t-rex-runner/> in an owned Chrome 150.0.7871.124
session through a loopback debugging connection.

## Sources originales

- [Source principale/preuve épinglée](https://github.com/morluto/rea/blob/1b9528dabe6b4bf7c3cfa27035b1f37867e65840/website/evidence/calculator-and-dino.md#dinosaur-speed)
- [Projet / démo](https://rea.tools/examples/dino-lab/)
- [Source supplémentaire 1](https://github.com/wayou/t-rex-runner/blob/5455bfa408ec6b707c7300ff194b7390733a766d/index.js#L106-L135)
- [Source supplémentaire 2](https://github.com/wayou/t-rex-runner/blob/5455bfa408ec6b707c7300ff194b7390733a766d/index.js#L565-L571)

Résumé éditorial indépendant. Le crédit appartient aux auteurs originaux. Les logiciels cibles, les installateurs et la sortie complète du décompilateur ne sont pas redistribués ici.

<!-- Généré à partir des données du catalogue ; modifiez les fichiers de données pour mettre à jour cette note. -->
