# P2 — Analysez les données de systèmes éducatifs

## Présentation du projet

Ce projet a été réalisé dans le cadre du parcours **Data Engineer** d’OpenClassrooms.

L’objectif est d’analyser des données issues de systèmes éducatifs internationaux afin d’aider une académie en ligne à identifier des pays présentant un fort potentiel pour une expansion internationale.

Le projet repose sur l’exploitation des données **Education Statistics (EdStats)** de la Banque mondiale. Ces données contiennent des indicateurs liés à l’éducation, comme les taux d’inscription, la parité filles/garçons, la durée des cycles scolaires, les métadonnées des pays, les définitions des indicateurs et les notes méthodologiques.

L’analyse vise à transformer des données brutes complexes en informations exploitables pour soutenir une décision stratégique.

---

## Contexte métier

Une académie en ligne souhaite se développer à l’international. Avant de choisir les pays prioritaires, elle a besoin d’une analyse exploratoire permettant d’identifier les zones où l’environnement éducatif semble favorable.

Le besoin métier peut être résumé ainsi :

> Identifier les pays ayant un potentiel intéressant pour l’expansion d’une académie en ligne, à partir d’indicateurs éducatifs fiables et pertinents.

L’analyse prend en compte des éléments tels que :

* la structure des systèmes éducatifs ;
* la durée de l’enseignement primaire et secondaire ;
* l’âge d’entrée dans le secondaire ;
* la parité filles/garçons dans l’éducation ;
* la disponibilité et la complétude des données ;
* la capacité à comparer les pays à partir d’indicateurs communs.

---

## Source des données

Les données utilisées proviennent de la base **Education Statistics (EdStats)** de la Banque mondiale.

Le projet utilise cinq fichiers principaux :

| Fichier                     | Description                                                                                     |
| --------------------------- | ----------------------------------------------------------------------------------------------- |
| `EdStatsData.csv`           | Dataset principal contenant les indicateurs éducatifs par pays et par année                     |
| `EdStatsCountry.csv`        | Métadonnées sur les pays : région, groupe de revenu, informations économiques et démographiques |
| `EdStatsCountry-Series.csv` | Informations liant les pays et les séries d’indicateurs                                         |
| `EdStatsFootNote.csv`       | Notes de bas de page expliquant certaines valeurs, estimations ou ajustements                   |
| `EdStatsSeries.csv`         | Métadonnées des indicateurs : thèmes, définitions, sources et catégories                        |

Les fichiers de données brutes ne sont pas nécessairement inclus dans ce dépôt afin d’éviter d’ajouter des fichiers volumineux. Ils peuvent être récupérés depuis la source officielle de la Banque mondiale.

---

## Objectifs de l’analyse

Les objectifs principaux du projet sont les suivants :

1. Explorer et comprendre la structure des cinq datasets EdStats.
2. Nettoyer les données et supprimer les entrées qui ne correspondent pas à de vrais pays.
3. Sélectionner les indicateurs éducatifs les plus pertinents pour le besoin métier.
4. Analyser la complétude des données afin de conserver des indicateurs exploitables.
5. Réaliser des analyses statistiques descriptives.
6. Interpréter les indicateurs dans une logique d’expansion internationale.
7. Construire un score agrégé permettant de comparer les pays.
8. Identifier une liste de pays à fort potentiel pour l’académie.

---

## Méthodologie

Le projet suit une démarche d’analyse exploratoire structurée.

### 1. Exploration initiale des datasets

La première étape consiste à charger les cinq fichiers EdStats, à examiner leur structure, leurs dimensions, leurs colonnes, leurs types de données et leur contenu général.

Cette étape permet de comprendre le rôle de chaque fichier et d’identifier les datasets les plus utiles pour l’analyse.

### 2. Nettoyage des pays et suppression des agrégats

Certains enregistrements ne représentent pas des pays réels, mais des groupes régionaux ou des agrégats statistiques, par exemple :

* `World`
* `Arab World`
* `High income`
* `Europe & Central Asia`

Ces entrées sont supprimées afin de conserver uniquement les pays valides.

Deux approches sont utilisées :

* filtrage à partir des codes et noms de pays valides ;
* jointures internes pour aligner les datasets sur les pays réellement exploitables.

### 3. Sélection des indicateurs pertinents

Les données EdStats contiennent un très grand nombre d’indicateurs. Pour rendre l’analyse exploitable, le projet sélectionne les indicateurs les plus pertinents par rapport au besoin métier.

La sélection se base notamment sur :

* le thème de l’indicateur ;
* sa pertinence pour l’éducation primaire et secondaire ;
* son lien avec le potentiel d’expansion ;
* sa disponibilité sur plusieurs pays ;
* son niveau de complétude.

### 4. Analyse des valeurs manquantes

La complétude des données est étudiée afin d’éviter de fonder les recommandations sur des indicateurs trop incomplets.

Les indicateurs ayant une meilleure couverture sont privilégiés, car ils permettent une comparaison plus fiable entre les pays.

### 5. Analyse statistique descriptive

Des statistiques descriptives sont calculées pour les indicateurs sélectionnés :

* nombre de valeurs disponibles ;
* moyenne ;
* écart-type ;
* minimum ;
* quartiles ;
* médiane ;
* maximum.

Ces statistiques permettent de comprendre la distribution des indicateurs et d’interpréter leur intérêt pour le choix des pays.

### 6. Classement des pays

Un score agrégé est calculé à partir des indicateurs sélectionnés afin d’identifier les pays présentant le meilleur potentiel d’expansion.

Ce score permet de comparer les pays de manière synthétique, tout en gardant une interprétation métier des résultats.

---

## Indicateurs étudiés

Plusieurs indicateurs éducatifs ont été analysés. Parmi les indicateurs retenus, on retrouve notamment :

| Code indicateur     | Description                                                                  |
| ------------------- | ---------------------------------------------------------------------------- |
| `SE.ENR.PRSC.FM.ZS` | Indice de parité filles/garçons dans l’inscription à l’enseignement primaire |
| `SE.PRM.DURS`       | Durée de l’enseignement primaire                                             |
| `SE.SEC.AGES`       | Âge d’entrée dans l’enseignement secondaire                                  |
| `SE.SEC.DURS`       | Durée de l’enseignement secondaire                                           |
| `SE.SEC.DURS.UP`    | Durée de l’enseignement secondaire supérieur                                 |

Ces indicateurs sont importants car ils permettent d’évaluer la stabilité, la cohérence et l’inclusivité des systèmes éducatifs.

---

## Résultats principaux

L’analyse a permis d’identifier plusieurs pays présentant un potentiel intéressant pour l’expansion de l’académie.

Le classement final fait ressortir les cinq pays suivants :

| Rang | Code pays | Pays       | Score agrégé |
| ---: | --------- | ---------- | -----------: |
|    1 | MMR       | Myanmar    |        693.5 |
|    2 | AGO       | Angola     |        664.5 |
|    3 | SGP       | Singapore  |        656.5 |
|    4 | BLR       | Belarus    |        642.0 |
|    5 | TJK       | Tajikistan |        635.0 |

Ces pays ont été sélectionnés car ils présentent une combinaison favorable d’indicateurs éducatifs, notamment en matière de structure scolaire, d’inscription, de durée des cycles éducatifs et de cohérence avec des standards internationaux.

---

## Interprétation métier

Les résultats suggèrent que les pays à fort potentiel pour l’expansion de l’académie sont ceux qui combinent plusieurs caractéristiques :

* une parité filles/garçons proche de 1 dans l’accès à l’éducation primaire ;
* une durée de l’enseignement primaire proche des standards internationaux ;
* une entrée dans le secondaire autour d’un âge cohérent avec les normes internationales ;
* une durée de l’enseignement secondaire relativement stable ;
* des indicateurs suffisamment complets pour permettre une comparaison fiable.

Ces éléments indiquent un environnement éducatif structuré, ce qui peut faciliter l’adaptation de programmes pédagogiques standardisés.

---

## Limites de l’analyse

Cette analyse constitue une première étude exploratoire. Elle ne doit pas être considérée comme une étude de marché complète.

Plusieurs limites doivent être prises en compte :

* certains indicateurs contiennent des valeurs manquantes ;
* le score agrégé dépend du choix des indicateurs ;
* les données éducatives ne suffisent pas à elles seules pour prendre une décision d’expansion ;
* des facteurs économiques, politiques, linguistiques et technologiques devraient être ajoutés dans une étude plus avancée.

Une analyse plus complète pourrait intégrer :

* le niveau d’accès à Internet ;
* le pouvoir d’achat ;
* la taille du marché cible ;
* la concurrence locale ;
* les langues parlées ;
* les habitudes d’apprentissage en ligne ;
* les conditions réglementaires ;
* la stabilité économique et politique.

---

## Technologies utilisées

* Python
* Pandas
* Matplotlib
* Seaborn
* Jupyter Notebook
* Poetry
* Données EdStats de la Banque mondiale

---

## Structure du dépôt

```text
.
├── README.md
├── notebooks/
│   └── Motasem_notebook_11_2024.ipynb
├── presentation/
│   └── Motasem_presentation_11_2024.pptx
├── pyproject.toml
└── data/
    └── README.md
```

---

## Installation et environnement

Le projet utilise Python avec Poetry.

Les principales dépendances sont indiquées dans le fichier `pyproject.toml`.

Pour installer l’environnement avec Poetry :

```bash
poetry install
```

Pour lancer Jupyter Notebook :

```bash
poetry run jupyter notebook
```

---

## Compétences démontrées

Ce projet démontre plusieurs compétences importantes pour un profil Data Engineer junior :

* exploration de datasets volumineux et hétérogènes ;
* compréhension de la structure des données ;
* nettoyage et filtrage de données ;
* identification et suppression d’entrées non pertinentes ;
* sélection d’indicateurs selon un objectif métier ;
* analyse des valeurs manquantes ;
* statistiques descriptives ;
* interprétation de résultats dans un contexte business ;
* création d’un classement d’aide à la décision ;
* présentation claire des résultats.

---

## Valeur ajoutée du projet

Ce projet montre la capacité à transformer des données publiques complexes en informations exploitables pour soutenir une décision stratégique.

Il démontre également une démarche structurée allant de la compréhension des données à la recommandation finale, en passant par le nettoyage, la sélection d’indicateurs, l’analyse statistique et l’interprétation métier.

Dans un contexte professionnel, ce type d’analyse peut aider une entreprise à réduire l’incertitude avant de choisir de nouveaux marchés ou de nouvelles zones d’expansion.

---

## Auteur

**Motasem Abualqumboz**
Parcours Data Engineer — OpenClassrooms
