# medical-charges-prediction
# Analyse Prédictive des Charges Médicales en Assurance

## Description
Projet d'analyse statistique complète sur un jeu de données d'assurance santé (1338 observations),
visant à prédire les charges médicales annuelles à l'aide de plusieurs approches de régression.

## Objectifs
- Analyser les facteurs influençant les charges médicales
- Comparer différentes méthodes de régression
- Proposer un modèle optimal pour la tarification

## Données
Le dataset `insurance.csv` contient 7 variables :
| Variable | Type | Description |
|----------|------|-------------|
| `charges` | Quantitative continue | Charges médicales annuelles (variable cible) |
| `age` | Quantitative | Âge du patient |
| `bmi` | Quantitative | Indice de masse corporelle |
| `children` | Discrète | Nombre d'enfants à charge |
| `sex` | Catégorielle | Sexe du patient |
| `smoker` | Catégorielle | Statut tabagique |
| `region` | Catégorielle | Région de résidence |

## Méthodologie

### 1. Analyse Univariée
- Exploration et nettoyage des données (doublons, valeurs manquantes, outliers via IQR)
- Étude de la normalité : histogrammes, QQ-plots, test de Shapiro-Wilk
- Distribution des variables qualitatives

### 2. Analyse Bivariée
- Corrélation de Spearman (données non normales)
- Tests t, ANOVA à deux facteurs avec interaction
- Étude des interactions entre variables qualitatives

### 3. Modèles de Régression

| Modèle | Description | R² |
|--------|-------------|-----|
| `modele1` | Régression linéaire multiple classique | 0.748 |
| `modele2` | Régression améliorée (transformations + interactions) | 0.860 |
| `modele3` | Régression sur composantes principales (ACP) | **0.862** |

### 4. Régression Pénalisée
- Implémentation manuelle de Ridge (L2) et Lasso (L1)
- Comparaison des coefficients avec la régression classique

### 5. Analyse en Composantes Principales (ACP)
- Réduction de 7 variables en 4 composantes principales (93.4% de variance expliquée)
- Critère de Kaiser + critère des 80%
- Construction du modèle final sur les composantes retenues

## Résultats Clés
- Le statut fumeur est le facteur le plus déterminant des charges médicales
- L'interaction BMI × tabagisme améliore significativement le pouvoir prédictif (+11% de R²)
- Le modèle ACP (modele3) offre le meilleur compromis performance/parcimonie

## Technologies
![R](https://img.shields.io/badge/R-276DC3?style=flat&logo=r&logoColor=white)
![RMarkdown](https://img.shields.io/badge/RMarkdown-blue?style=flat)
```r
# Packages utilisés
library(ggplot2)
library(gridExtra)
library(psych)
```

## Structure du projet
```
├── mini-projet.Rmd      # Code source RMarkdown
├── mini-projet.pdf      # Rapport final compilé
├── insurance.csv        # Données
└── README.md
```

## Auteur
**Hajer Abdelkefi** — Décembre 2025
