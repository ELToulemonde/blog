---
layout: post
title: "Le lineage automatique est à jour c'est possible"
date: 2026-12-04
permalink: /2026/12/04/Luttez-contre-les-acronymes.html
---

## Data Engineers, luttez contre les acronymes !

CA, ETP, DAF, SAV, RSE, PDM, NC, PCB...

Autant d'acronymes classiques qu'un métier comprend parfaitement, mais qui ne sont pas forcément évidents pour les autres.

Pourtant, l'objectif d'une plateforme data est justement de centraliser la donnée pour la rendre accessible et réutilisable par le plus grand nombre.

Sur la plateforme sur laquelle je travaille depuis près de 4 ans, nous avons fait un choix : dire non aux acronymes !

Toutes nos tables, nos chemins de fichiers et notre documentation utilisent des noms explicites.

Plutôt que d'écrire PDM, nous écrivons part_de_marche.

Plutôt que NC, nous écrivons non_conformite.

C'est plus long à écrire, mais les bénéfices sont énormes :
- En découvrant le nom d'une table, les utilisateurs savent immédiatement à quoi s'attendre.
- Les agents de code comprennent eux aussi beaucoup mieux le contexte et le sens des données.
- Plus besoin de fouiller la documentation ou d'essayer de deviner ce que cache un nom de table.

Et pour ceux qui veulent continuer à parler en acronymes : notre agent d'interaction avec la plateforme data dispose d'un dictionnaire de correspondance entre acronymes et termes explicites.

La prochaine étape pour nous : expliciter également tous les noms de colonnes.

Et vous, comment luttez-vous contre les ambiguïtés sur votre plateforme data ?

Idée postée originellement sur [linkedin](https://lnkd.in/p/ec5ZUQqA).
