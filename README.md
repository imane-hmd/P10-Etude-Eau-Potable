# Projet 10 – Étude sur l'accès à l'eau potable

<img src="./Visuels/Logo_DWFA.webp" width="300" alt="Logo DWFA – Drinking Water For All">

## DWFA – Identification des zones prioritaires d'intervention

**Projet réalisé dans le cadre du parcours Data Analyst – OpenClassrooms**  
Décembre 2026

---

## Sommaire

1. [Contexte et besoins métiers](#1-contexte-et-besoins-métiers)
2. [Données exploitées](#2-données-exploitées)
3. [Démarche analytique](#3-démarche-analytique)
4. [Outils et méthodes](#4-outils-et-méthodes)
5. [Principaux résultats](#5-principaux-résultats)
6. [Recommandations et valeur ajoutée métier](#6-recommandations-et-valeur-ajoutée-métier)
7. [Limites et perspectives d'amélioration](#7-limites-et-perspectives-damélioration)
8. [Compétences mobilisées](#8-compétences-mobilisées)
9. [Livrables et preuves associées](#9-livrables-et-preuves-associées)

---

## 1. Contexte et besoins métiers

L'ONG Drinking Water For All (DWFA) œuvre pour améliorer durablement l'accès à l'eau potable dans le monde.

Dans le cadre d'une demande de financement, l'organisation souhaite identifier les pays prioritaires selon ses trois domaines d'expertise :

- Création de nouveaux services d'accès à l'eau potable.
- Modernisation des infrastructures existantes.
- Accompagnement des administrations et gouvernements dans leurs politiques publiques.

L'objectif est de concevoir un tableau de bord interactif permettant aux décideurs d'explorer les données et d'orienter leurs investissements.

## 2. Données exploitées

L'étude repose sur cinq fichiers de données fournis dans le cadre de la mission.

| Fichier source | Contenu des données | Période |
|---|---|---|
| BasicAndSafelyManagedDrinkingWaterServices | Part de la population bénéficiant d'un accès de base ou sécurisé à l'eau potable, par pays et milieu urbain/rural | 2000–2017 |
| MortalityRateAttributedToWater | Nombre de décès et taux de mortalité attribuables à des services d'eau, d'assainissement et d'hygiène insalubres (WASH) | 2016 |
| Population | Population par pays, année et milieu urbain/rural | 2000–2018 |
| PoliticalStability | Indice de stabilité politique par pays | 2000–2018 (2001 absent) |
| RegionCountry | Référentiel géographique des pays et régions de l'Organisation mondiale de la santé (OMS) | Référentiel non historisé |

**Qualité et limites des données :** la couverture géographique et temporelle varie selon les fichiers. Les contrôles réalisés portent notamment sur le typage des données, les formats numériques, les doublons, les espaces superflus dans les noms de pays et la cohérence des correspondances entre les sources. Les données de mortalité WASH sont limitées à 2016.

Les contrôles et les traitements de préparation sont présentés dans le [support de présentation – page 5](./Livrables/Hamidouche_Imane_1_presentation_122026.pdf#page=5).

## 3. Démarche analytique

1. Analyse des besoins métiers et définition des indicateurs.
2. Conception d'un blueprint associant les besoins utilisateurs aux mesures et visualisations.
3. Nettoyage, typage et harmonisation des données avec Power Query.
4. Contrôle des correspondances entre les sources par anti-jointure.
5. Construction d'un modèle relationnel en étoile.
6. Création de 11 mesures DAX dynamiques.
7. Conception d'un tableau de bord interactif à trois niveaux : mondial, continental et national.
8. Optimisation du modèle et prise en compte des principes d'accessibilité.
9. Analyse des résultats et formulation de recommandations par domaine d'intervention.

## 4. Outils et méthodes

- Power BI Desktop : conception du tableau de bord interactif.
- Power Query : préparation et transformation des données.
- DAX : construction des mesures et indicateurs dynamiques.
- Modélisation relationnelle : schéma en étoile.
- Blueprint : formalisation des besoins et conception des visualisations.
- Data visualisation : cartes, courbes, histogrammes, nuages de points et cartes KPI.
- PowerPoint : restitution des résultats.

## 5. Principaux résultats

### Vue mondiale

Pour l'année de référence 2016 :

- Accès à l'eau potable de base : 86,92 %.
- Accès à l'eau sécurisée : 77,27 %.
- Mortalité WASH : 12,49 décès pour 100 000 habitants.

L'analyse met en évidence d'importantes disparités géographiques, notamment en Afrique subsaharienne.

### Vue continentale

- En Afrique, l'accès à l'eau potable de base atteint 66,62 %.
- La mortalité WASH y atteint 39 décès pour 100 000 habitants.
- Les régions caractérisées par une forte ruralité présentent des besoins importants en infrastructures.

### Vue nationale

L'analyse croisée des indicateurs permet de distinguer trois profils de besoins :

- Création de services : pays faiblement urbanisés présentant un accès limité à l'eau potable.
- Modernisation : pays disposant d'un accès de base relativement élevé, mais d'un accès insuffisant à l'eau sécurisée.
- Consulting : identification des besoins d'accompagnement en tenant compte de la stabilité politique et des indicateurs sanitaires.

## 6. Recommandations et valeur ajoutée métier

### Création de services

Prioriser notamment l'Éthiopie, le Soudan du Sud, le Tchad et la Papouasie-Nouvelle-Guinée.

### Modernisation des infrastructures

Cibler notamment le Nigeria, la Côte d'Ivoire, le Congo, le Ghana, le Népal, le Laos, la Mongolie et le Cambodge.

### Accompagnement des administrations

Étudier les opportunités d'intervention en Micronésie, au Laos, au Cambodge et à Sao Tomé-et-Principe.

Le Laos et le Cambodge présentent notamment un potentiel de double intervention associant modernisation et consulting.

Le tableau de bord facilite :

- L'identification des zones prioritaires.
- L'orientation des investissements selon les besoins locaux.
- L'exploration autonome des données par les décideurs.
- La communication des résultats auprès des parties prenantes.

Ces bénéfices sont attendus dans le cadre de la mission et n'ont pas fait l'objet d'une mesure d'impact réelle.

## 7. Limites et perspectives d'amélioration

- Ancienneté des données exploitées.
- Données de mortalité WASH limitées à l'année 2016.
- Couverture géographique variable selon les sources.
- Indicateurs nationaux susceptibles de masquer des disparités locales.
- Nécessité de compléter les recommandations par des études de terrain et des données actualisées.

Une actualisation régulière des données permettrait d'améliorer la pertinence du tableau de bord pour le suivi des interventions.

## 8. Compétences mobilisées

- Analyser et formaliser les besoins métiers.
- Concevoir un blueprint de tableau de bord.
- Préparer et transformer des données avec Power Query.
- Modéliser des données selon un schéma en étoile.
- Construire des mesures et indicateurs avec DAX.
- Concevoir un tableau de bord interactif avec Power BI.
- Optimiser un modèle de données et ses visualisations.
- Intégrer les principes d'accessibilité : contrastes, textes alternatifs et ordre de tabulation.
- Formuler des recommandations adaptées aux enjeux métiers.
- Présenter et synthétiser les résultats d'une analyse.

## 9. Livrables et preuves associées

- [Support de présentation](./Livrables/Hamidouche_Imane_1_presentation_122026.pdf)
- [Tableau de bord Power BI](./Livrables/Hamidouche_Imane_2_tableau_de_bord_DWFA_122026.pbix)
- [Blueprint](./Livrables/Hamidouche_Imane_2_Blueprint_122026_ok.docx.pdf)
- [Schéma relationnel](./Livrables/Schema_relationnel.png)

Le fichier PBIX est téléchargeable et consultable avec Power BI Desktop sous Windows. Les captures du tableau de bord sont également disponibles dans le support de présentation.

---

[Retour au portfolio](https://github.com/imane-hmd)

[Consulter les compétences et preuves associées](https://github.com/imane-hmd/imane-hmd/blob/main/README.md#compétences-et-preuves-associées)
