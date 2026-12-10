# Réseaux sociaux, confiance dans les journalistes et complotisme

Étude statistique en R à partir de l'enquête Arcom « Les Français et l'information » (2024).

**[Voir le rapport complet avec les tableaux et les graphiques](https://stnl10.github.io/analyse-arcom-reseaux-sociaux-complotisme/analyse_arcom_complotisme.html)**

**Auteur :** Stanel ANGOGNA NZOLI, Licence Économie d'entreprise, Université de Tours

## Question

S'informer tous les jours sur les réseaux sociaux est-il lié à une moindre confiance dans les journalistes et à une plus forte adhésion aux thèses complotistes ? Et ce lien tient-il à âge égal ?

L'âge compte, parce que les jeunes utilisent beaucoup plus les réseaux sociaux. Un écart entre utilisateurs et non-utilisateurs pourrait donc venir seulement de l'âge.

## Données

- Enquête Arcom 2024 auprès de 3 346 personnes de 15 ans et plus, disponible sur [data.gouv.fr](https://www.data.gouv.fr/datasets/les-francais-et-linformation-2024/).
- Variables utilisées : la fréquence d'information sur les réseaux sociaux, la confiance dans les journalistes, la tranche d'âge et l'avis sur six thèses complotistes.
- On garde les personnes qui ont répondu à la fois aux questions sur les réseaux sociaux et sur la confiance.

## Méthode

- Recodage des variables : usage quotidien ou non, quatre tranches d'âge, niveau de confiance ordonné.
- Score de complotisme : nombre de thèses complotistes jugées exactes (0, 1 à 3, ou 4 à 6), comme dans le rapport de l'Arcom.
- Tableaux croisés et graphiques par tranche d'âge.
- Tests du khi-deux d'indépendance, sur l'ensemble des répondants puis dans chaque tranche d'âge, après vérification des effectifs théoriques.

## Résultats

1. **Confiance dans les journalistes :** à âge égal, on ne trouve pas de lien avec l'usage quotidien des réseaux sociaux. L'écart observé sur l'ensemble des répondants vient surtout de l'âge. Chez les 15-24 ans, ceux qui s'informent tous les jours sur les réseaux sociaux font même plutôt plus confiance aux journalistes.
2. **Thèses complotistes :** l'usage quotidien des réseaux sociaux va de pair avec une plus forte adhésion, et ce dans toutes les tranches d'âge (p-values inférieures à 0,05).

Il s'agit d'un lien statistique, pas forcément d'une cause. Les personnes qui croient déjà à ces thèses cherchent peut-être davantage l'information sur les réseaux sociaux.

## Outils

R, R Markdown, dplyr, ggplot2, tinytable.

## Reproduire l'analyse

1. Télécharger la base anonymisée sur data.gouv.fr et la placer dans `data/les-francais-et-l-information-arcom-2024-base-anonymisee.txt`.
2. Ouvrir `analyse_arcom_complotisme.Rmd` dans RStudio et cliquer sur **Knit**.

Le rapport compilé, avec les tableaux et les graphiques, est dans `analyse_arcom_complotisme.html`.
