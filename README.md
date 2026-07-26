# Superstore Sales Dashboard

Tableau de bord Excel analysant la performance commerciale d'un magasin à partir du jeu de
données Superstore. L'objectif est d'identifier les régions les plus performantes, les
catégories les plus rentables, les tendances mensuelles des ventes, et les axes d'amélioration.

## Aperçu du dashboard

![Vue d'ensemble du dashboard](images/dashboard-overview.png)

Le dashboard est interactif : 3 segments (Année, Catégorie, Région) permettent de filtrer
l'ensemble des graphiques simultanément.

## KPI clés

| Indicateur | Valeur |
|---|---|
| Total des ventes | $2,297,200.86 |
| Total des profits | $286,397.02 |
| Marge | 12% |
| Quantité vendue | 37 873 unités |

## Analyses

**Évolution mensuelle des ventes et profits (2014-2017)**

![Évolution mensuelle](images/monthly-trend.png)

Tendance haussière des ventes sur la période, avec un pic marqué en fin d'année 2017.

**Ventes et profits par région**

![Ventes par région](images/sales-by-region.png)

La région West génère le plus de profit ($108,418), suivie de l'East ($91,523). La région
South, malgré des ventes plus faibles, reste rentable proportionnellement.

**Ventes et profits par catégorie**

![Ventes par catégorie](images/sales-by-category.png)

Technology est la catégorie la plus rentable ($836,154), devant Furniture ($742,000) et
Office Supplies ($719,047).

**Ventes et profits par année**

![Ventes par année](images/sales-by-year.png)

Croissance continue des ventes chaque année, de $484,247 en 2014 à $733,215 en 2017.

**Ventes par région et par catégorie**

![Ventes par région et catégorie](images/sales-region-category.png)

Technology domine dans la région East, tandis que Furniture et Technology sont proches dans
la région West.

## Outils utilisés

- Microsoft Excel
- Tableaux croisés dynamiques (TCD)
- Graphiques croisés dynamiques
- Segments (slicers)
- Nettoyage de données
- Analyse KPI

## Compétences démontrées

- Nettoyage et préparation de données
- Analyse de données
- Conception de tableau de bord
- Business Intelligence
- Reporting Excel

## Jeu de données

[Superstore Sample Dataset](data/Sample%20-%20Superstore.csv) — données de ventes d'un
magasin fictif sur la période 2014-2017 (régions, catégories, ventes, profits, quantités).

## Fichier

Le classeur Excel complet (données + tableau de bord) se trouve dans
[`dashboard/Tableau_Bord_Superstore.xlsm`](dashboard/Tableau_Bord_Superstore.xlsm).
