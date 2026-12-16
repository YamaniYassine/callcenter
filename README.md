# 📞 Call Center Analysis 2018–2021 · Power BI

**🇫🇷 Français** · [🇬🇧 English version](README.en.md)

Tableau de bord Power BI interactif qui analyse **près de 131 000 appels** traités par un centre d'appels sur quatre ans (2018–2021) : volumes, revenus, respect des niveaux de service (SLA) et performance des équipes.

![Démo](images/demo.gif)

---

## Sommaire

1. [Contexte et besoin métier](#1-contexte-et-besoin-métier)
2. [Données](#2-données)
3. [Démarche](#3-démarche)
4. [Résultats par page](#4-résultats-par-page)
5. [Analyse et recommandations](#5-analyse-et-recommandations)
6. [Structure du dépôt](#6-structure-du-dépôt)
7. [Compétences mobilisées](#7-compétences-mobilisées)

---

## 1. Contexte et besoin métier

Un centre d'appels réparti sur **3 sites** (Jacksonville FL, Aurora CO, Spokane WA) traite trois types de demandes : **Sales**, **Billing** et **Tech Support**. Chaque appel est facturé à la minute, selon un tarif qui dépend du type d'appel et qui augmente chaque année.

La direction souhaitait un outil unique pour répondre à trois questions :

- **Activité** : combien d'appels traitons-nous, quand, et de quel type ?
- **Revenus** : combien rapporte l'activité, comment évolue-t-elle d'une année sur l'autre, et d'où vient le chiffre d'affaires (site, type d'appel, équipe) ?
- **Performance** : les équipes respectent-elles le niveau de service attendu (SLA) ? Quels managers et quels employés font attendre le plus les clients ?

## 2. Données

| Source | Contenu | Volume |
|---|---|---|
| `Call_Center_Data_2018/2019/2020.csv`, `Call_Center_Data_2021.xlsx` | Un appel par ligne : horodatage, type, employé, durée, temps d'attente, abandon | ~33 000 lignes par an |
| `Lookup_Tables.xlsx` | Employés (nom, site, manager) et types d'appel | 64 employés, 12 managers, 3 types |
| `Call_Charges.xlsx` | Tarif à la minute par type d'appel et par année | 3 types × 4 ans |

Les données sources sont fournies dans `data/`.

## 3. Démarche

### 3.1 Préparation des données (Power Query)

- **Consolidation** des quatre années d'appels (3 CSV + 1 fichier Excel) en une seule table de faits `Calls`.
- **Typage et normalisation** des dates (format US `M/D/YYYY H:MM` converti en date/heure), des durées et des temps d'attente.
- **Dépivotage** de la table des tarifs : le fichier d'origine a une colonne par année ; il a été transformé en une ligne par *type d'appel × année* pour pouvoir associer à chaque appel le bon tarif.
- **Suppression de la colonne `CallAbandoned`**, non utilisée dans l'analyse.
- **Contrôles qualité** : aucune valeur manquante, aucun doublon, tous les employés des appels existent dans la table Employés.
- **Colonnes dérivées** : année de l'appel, tarif à la minute applicable, statut SLA.
- **Définition du SLA** : la colonne `SLA Compliance` vaut `Within SLA` si le temps d'attente (`WaitTime`) est **inférieur à 35 secondes**, sinon `Outside SLA`.

### 3.2 Modélisation (schéma en étoile)

![Modèle de données](images/04_model.png)

- **Calls** : table de faits (un appel par ligne).
- **Calendar** et **Time** : dimensions date et heure, pour l'analyse par année, mois et heure de la journée.
- **Employee** : dimension employés avec une **hiérarchie Manager > Employé** (drill-down dans la matrice de performance).
- **Call Type** : dimension type d'appel.
- Les **tarifs par type et par année** (Call Charges) sont rapprochés des appels pour valoriser chaque appel.
- Une table dédiée **Mesures** regroupe toutes les mesures DAX.

### 3.3 Mesures DAX

Toutes les formules sont dans [`dax/measures.dax`](dax/measures.dax).

| Mesure | Rôle |
|---|---|
| `Total Calls` | Nombre d'appels |
| `Total Revenue` | `SUMX` de *durée (min) × tarif à la minute* sur chaque appel |
| `Avg Revenue per Call` | Revenu moyen par appel |
| `Revenue LY` / `Revenue YoY %` | Revenu de l'année précédente et croissance annuelle (time intelligence) |
| `YoY Label` | Croissance annuelle formatée avec son signe (+14,6 %) pour les étiquettes du graphique |
| `Avg Call Duration (sec)` / `Avg Wait Time (sec)` | Durée moyenne d'appel et temps d'attente moyen |
| `Calls Outside SLA`, `Outside SLA %`, `Within SLA %` | Suivi du niveau de service |
| `Employés` | `DISTINCTCOUNT` des employés actifs |

### 3.4 Conception du rapport

- **3 pages** reliées par une barre de navigation (boutons) : *Vue globale*, *Revenus*, *Managers et employés*.
- **Filtres communs** : période (segment de dates) et site.
- Une ligne de **KPI** en haut de chaque page, puis les visuels du plus général au plus détaillé.
- Palette bleu marine cohérente sur tout le rapport.

## 4. Résultats par page

### Page 1 · Vue globale

![Vue globale](images/01_vue_globale.png)

| KPI | Valeur |
|---|---|
| Appels traités | **131K** |
| Revenu moyen par appel | **81,15 $** |
| Durée moyenne d'un appel | **748 s** (≈ 12,5 min) |
| Appels hors SLA | **11,73 %** |

- **Répartition par type** : Tech Support représente **50 %** des appels (66K), Billing **33 %** (44K) et Sales **16 %** (21K).
- **Saisonnalité** : le profil mensuel se répète chaque année, avec un **creux en février**, un **pic en mars** et un second creux en septembre. Janvier 2021 se démarque avec le plus haut volume mensuel de la période (~3 000 appels).
- **Heures** : l'activité est **régulière entre 8 h et 19 h** (≈ 10,7K à 11,1K appels par tranche horaire), avec un léger pic à 12 h ; elle est quasi nulle après 20 h.
- **SLA** : le taux de conformité est **remarquablement homogène**, autour de 88 % quel que soit le site (88,08 % à 88,46 %) ou le type d'appel (88,07 % à 88,49 %).

### Page 2 · Revenus

![Revenus](images/02_revenus.png)

| KPI | Valeur |
|---|---|
| Revenu total 2018–2021 | **10,62 M$** |
| Revenu 2021 | **3,27 M$** |
| Croissance 2021 vs 2020 | **+14,6 %** |
| Revenu moyen par appel | **81,15 $** |

- **Croissance continue** : 2,07 M$ (2018) → 2,43 M$ (2019, +17,0 %) → 2,85 M$ (2020, +17,6 %) → 3,27 M$ (2021, +14,6 %), soit **+58 % en quatre ans**.
- **Par site** : Jacksonville **3,82 M$**, Aurora **3,66 M$**, Spokane **3,14 M$**.
- **Par type** : Tech Support **5,0 M$**, Billing **3,3 M$**, Sales **2,3 M$**.
- **Par manager** : quatre équipes dépassent **1,15 M$** (Elsie Taplin 1,18 M$, Ardath Ducharme 1,17 M$, Jamar Prahl 1,17 M$, Casey Bainbridge 1,16 M$) ; la plus petite (Deidre Robbs) génère 0,46 M$.

### Page 3 · Managers et employés

![Managers et employés](images/03_managers_employes.png)

| KPI | Valeur |
|---|---|
| Temps d'attente moyen | **27,1 s** |
| Appels dans le SLA | **88,3 %** |
| Appels hors SLA | **15,35K** |
| Effectif | **64 employés · 12 managers** |

- **Matrice de performance** (avec drill-down Manager > Employé) : appels, attente, durée, SLA et revenu pour chaque équipe.
- **Attente par manager** : de **24,6 s** (Deidre Robbs) à **28,9 s** (Jamar Prahl).
- **SLA par manager** : de **87,3 %** (Jamar Prahl) à **89,0 %** (Deidre Robbs).
- **Employés** : les temps d'attente les plus longs concernent Dwana Rymer (31,0 s), Kelvin Nicoletti (30,5 s) et Alla Winkel (29,9 s).
- **Nuage de points durée / attente** par employé : pas de lien net entre la durée des appels et le temps d'attente ; les écarts viennent donc plutôt de l'organisation que de la longueur des appels.

## 5. Analyse et recommandations

**1. La croissance du revenu vient des prix, pas du volume.**
Le nombre d'appels est stable (~33K par an, et même en très légère baisse), alors que le revenu progresse de 58 % en quatre ans. Cette hausse s'explique par l'augmentation annuelle des tarifs à la minute, en particulier sur le Tech Support (tarif presque doublé entre 2018 et 2021). *Piste* : ce levier a ses limites ; la croissance future passera par l'acquisition de volume ou la montée en gamme des services.

**2. Le Tech Support est le cœur de l'activité.**
Il représente la moitié des appels et près de la moitié du revenu (5,0 M$ sur 10,62 M$). C'est aussi le type d'appel dont le tarif progresse le plus vite. *Piste* : prioriser la formation et les outils de cette équipe (base de connaissances, self-service pour les demandes simples).

**3. Le SLA est un sujet global, pas local.**
Environ 12 % des appels sortent du SLA, et ce taux est quasiment identique sur les trois sites et les trois types d'appel. Ce n'est donc pas un site ou une équipe qui pose problème, mais le dimensionnement global. *Piste* : revoir la planification des effectifs (workforce management), en particulier sur les tranches horaires et les mois de pointe (mars, juillet, décembre).

**4. La charge n'explique pas tout chez les managers.**
Jamar Prahl et Casey Bainbridge gèrent un volume comparable (~14 300 appels), mais avec 28,9 s d'attente et 87,3 % de SLA pour le premier contre 26,0 s et 88,7 % pour le second. *Piste* : partager les pratiques des équipes les plus performantes (Casey Bainbridge, Deidre Robbs, Rana Taub) et accompagner individuellement les employés dont l'attente dépasse 29 s.

**5. Le revenu par équipe reflète d'abord sa taille.**
La durée moyenne des appels varie peu d'un manager à l'autre (737 à 761 s), donc le revenu par appel est très proche partout. Les écarts de revenu entre managers viennent surtout du nombre d'appels traités. *Piste* : comparer les équipes sur des indicateurs ramenés à l'effectif (revenu et appels par employé) plutôt que sur le revenu brut.

**Pour aller plus loin** : intégrer le taux d'abandon (≈ 6 % des appels dans les données sources), suivre le revenu par employé, et ajouter une prévision du volume mensuel pour anticiper les pics.

## 6. Structure du dépôt

```
.
├── README.md                 ← ce document (FR)
├── README.en.md              ← version anglaise
├── report/
│   └── Call_Center_Analysis.pbix   ← rapport Power BI
├── images/                   ← captures des 3 pages + le modèle de données
├── dax/
│   └── measures.dax          ← mesures DAX
└── data/                     ← données sources (CSV / Excel)
```

**Ouvrir le rapport** : télécharger `report/Call_Center_Analysis.pbix` et l'ouvrir avec Power BI Desktop ou le publier sur le service Power BI.

## 7. Compétences mobilisées

`Power BI` · `Power Query` (consolidation, dépivotage, typage) · `Modélisation en étoile` · `DAX` (SUMX, CALCULATE, DIVIDE, time intelligence, DISTINCTCOUNT) · `Data storytelling` · `Conception de tableaux de bord`

