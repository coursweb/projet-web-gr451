---
layout: page
title: Opérations Typo et IA
permalink: oprations-typo-ia.html
---

## Notes de travail

Opérations pour nouveau site des typo spécimens.

Objectifs:

- Générer des SVG avec la phrase "QUI SUIS-JE ?"
- Uniqument pour les typos qui figurent dans le site des 5 saisons.
- Exécuter cela automatiqument sur son ordinateur.

## Historique de conversations avec IA

> Quel est le moyen le plus simple pour générer une série d'images SVG vectorielles présentant les caractères "Aa" dans différentes fontes.
> _ j'ai les fichiers des fontes.
> _ dans chaque fichier SVG, les caractères Aa doivent être vectorisés.

Réponse: 

> Le plus simple : un petit script Python avec la bibliothèque fontTools. Il lit directement les contours des glyphes dans chaque fichier de fonte et les écrit en <path> SVG. Le texte est donc vectorisé dès le départ, sans Inkscape ni conversion manuelle.