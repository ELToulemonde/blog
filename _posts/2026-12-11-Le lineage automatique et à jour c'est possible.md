---
layout: post
title: "Le lineage automatique est à jour c'est possible"
date: 2026-12-11
permalink: /2026/12/11/Lineage-automatique-a-jour.html
---

## Être automatiquement prévenu lorsqu'un flux qui alimente vos usages change, sans avoir à faire le moindre effort ? C'est possible !

À condition d'avoir un lineage à jour, exact et construit automatiquement.

Depuis toujours, on rêve de connaître les dépendances entre les tables, les dashboards et les cas d'usage. Mais mettre en place un tel lineage est un chantier complexe.

Pour chaque cas d'usage ou dashboard, il faut :
- Identifier les tables qu'il utilise.
- Pour chacune de ces tables, identifier les tables et les flux qui ont permis de la construire.
- Répéter l'opération, de proche en proche, jusqu'aux sources de données.

Et quand on a des centaines de services de traitement, plusieurs langages, différentes implémentations et différents modes de déclenchement, l'exercice devient vite compliqué.

Sur la plateforme data à laquelle je contribue depuis plusieurs années, nous avons réussi à automatiser entièrement cette construction, de manière déterministe.

Comment ?
Nous avons développé des scripts qui :
- Analysent nos dashboards (versionnés as-code) pour en extraire les sources de données.
- Extraient le lineage de nos centaines de services de traitement de données.
- Consolident toutes ces informations dans nos Data Contracts.

Ces scripts, parfois assez complexes, sont devenus possibles grâce à deux éléments :

1. Des standards simples, mais respectés.
Des conventions de nommage et d'organisation des données communes à toute la plateforme. C'est ce qui permet d'interpréter automatiquement les différents flux.

2. L'IA comme accélérateur de développement.
Elle nous aide à créer des scripts capables d'interpréter du code en quelques minutes, là où il aurait parfois fallu plusieurs jours, voire plusieurs semaines de développement.

Le résultat : Dans le Data Contract de chaque table et de chaque cas d'usage, nous ajoutons un champ lineage qui référence ses sources :
"lineage": [
   "domaine1/source2/objet_1/bronze/fichier.csv",        
   "domaine1/source5/objet_2/gold/fichier_consolide.parquet" 
]

Peu lisible sous cette forme ? Pas de problème : ces informations peuvent facilement être restituées sous forme de graphe.

Ce qui m'intéresse ici, c'est l'aide que cela apporte pour l'évolution des flux :
- On peut identifier automatiquement tous les usages impactés.
- Notre agent de code peut alerter sur les conséquences d'un changement.
- On peut prévenir les utilisateurs concernés.
- On peut même aller jusqu'à générer une Pull Request pour mettre à jour les dépôts des consommateurs impactés.

Le lineage n'est donc plus seulement une documentation technique peu à jour que l'on consulte de temps en temps,  il devient un outil actif de pilotage des évolutions de la plateforme data.

Et vous, avez-vous un lineage à jour sur votre plateforme de données ?
Idée postée originellement sur [linkedin](https://lnkd.in/p/e452M_2a).
