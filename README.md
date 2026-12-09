# Machine Learning — Atelier d'apprentissage supervisé

## Présentation

Cet atelier universitaire porte sur la mise en pratique des principaux algorithmes d'apprentissage supervisé (Supervised Learning) à l'aide de Python et de la bibliothèque Scikit-learn.

L'objectif est de comprendre les différentes étapes de réalisation d'un projet de Machine Learning, depuis l'exploration des données jusqu'à l'évaluation et la comparaison des performances des modèles.

L'atelier est organisé en deux parties principales : la classification et la régression.

## Objectifs pédagogiques

- Comprendre les principes de l'apprentissage supervisé.
- Explorer et analyser des jeux de données réels.
- Visualiser les distributions et les corrélations entre les variables.
- Préparer et standardiser les données.
- Entraîner différents modèles de Machine Learning.
- Évaluer et comparer les performances des modèles.
- Comprendre les avantages et les limites de chaque algorithme.

## Partie I — Classification : Iris Dataset

Cette première partie consiste à classifier les fleurs du dataset Iris en trois espèces : Setosa, Versicolor et Virginica, à partir de quatre caractéristiques morphologiques.

### Étapes de réalisation

1. Chargement et exploration du dataset.
2. Visualisation des données avec les histogrammes, le Pairplot et la matrice de corrélation.
3. Séparation des données en ensembles d'entraînement (80 %) et de test (20 %).
4. Standardisation des caractéristiques.
5. Entraînement des modèles de classification.
6. Évaluation et comparaison des performances.

### Modèles utilisés

| Algorithme | Principe |
|---|---|
| K-Nearest Neighbors (KNN) | Classification basée sur les voisins les plus proches |
| Support Vector Machine (SVM) | Recherche d'une frontière de séparation entre les classes |
| Decision Tree | Classification basée sur des règles de décision |
| Random Forest | Combinaison de plusieurs arbres de décision |
| Gaussian Naive Bayes | Classification basée sur les probabilités |

### Métriques d'évaluation

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- Cross-validation à 5 folds

## Partie II — Régression : California Housing Dataset

Cette deuxième partie consiste à prédire la valeur médiane des logements en Californie à partir de huit variables explicatives, notamment le revenu médian, l'âge des logements et leur localisation géographique.

### Étapes de réalisation

1. Chargement et exploration du dataset.
2. Analyse statistique et visualisation des données.
3. Analyse des corrélations entre les variables et la cible.
4. Séparation et standardisation des données.
5. Entraînement des modèles de régression.
6. Comparaison des valeurs réelles et prédites.
7. Évaluation des performances et analyse des résidus.

### Modèles utilisés

| Algorithme | Principe |
|---|---|
| Linear Regression | Modélisation d'une relation linéaire |
| Ridge Regression | Régression avec régularisation L2 |
| Lasso Regression | Régression avec régularisation L1 |
| Support Vector Regression (SVR) | Modélisation de relations non linéaires |
| Decision Tree Regressor | Prédiction basée sur un arbre de décision |

### Métriques d'évaluation

- MAE — Mean Absolute Error
- MSE — Mean Squared Error
- RMSE — Root Mean Squared Error
- R² — Coefficient de détermination

## Jeux de données

| Caractéristique | Iris | California Housing |
|---|---|---|
| Type de problème | Classification | Régression |
| Nombre d'observations | 150 | 20 640 |
| Nombre de features | 4 | 8 |
| Variable cible | Espèce de fleur | Valeur médiane des logements |
| Source | Scikit-learn | Scikit-learn |

## Technologies utilisées

| Technologie | Utilisation |
|---|---|
| Python | Langage de programmation |
| Jupyter Notebook | Exécution interactive et documentation |
| NumPy | Calcul numérique |
| Pandas | Manipulation et analyse des données |
| Matplotlib | Visualisation graphique |
| Seaborn | Visualisation statistique |
| Scikit-learn | Entraînement et évaluation des modèles |
| Visual Studio Code | Environnement de développement |

## Installation et exécution

### 1. Créer un environnement virtuel

```bash
python -m venv .venv
```

### 2. Activer l'environnement sous Windows

```powershell
.\.venv\Scripts\Activate.ps1
```

### 3. Installer les dépendances

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter ipykernel
```

### 4. Exécuter le notebook

- Ouvrir le projet dans Visual Studio Code.
- Ouvrir le fichier `atelier_supervised_learning_4IIR.ipynb`.
- Sélectionner le kernel Python correspondant à l'environnement virtuel.
- Cliquer sur **Run All** pour exécuter toutes les cellules.

Une connexion Internet peut être nécessaire lors du premier chargement du dataset California Housing.

## Résultats et observations

La partie classification permet de constater que les caractéristiques des pétales jouent un rôle important dans la distinction des espèces du dataset Iris.

La partie régression met en évidence l'influence du revenu médian sur la valeur des logements ainsi que l'intérêt des modèles capables de représenter des relations non linéaires.

Les résultats détaillés, les graphiques, les tableaux comparatifs et leurs interprétations sont disponibles directement dans le notebook.

## Compétences acquises

- Analyse exploratoire des données (EDA).
- Prétraitement et standardisation des données.
- Apprentissage supervisé.
- Classification multiclasse.
- Régression linéaire et non linéaire.
- Régularisation L1 et L2.
- Validation croisée.
- Évaluation et comparaison des modèles.
- Interprétation des résultats.

## Conclusion

Cet atelier constitue une introduction pratique aux principales méthodes d'apprentissage supervisé. Il permet de comprendre l'importance de la qualité des données, du choix des algorithmes, du prétraitement et des métriques d'évaluation dans la réalisation d'un projet de Machine Learning.

## Références

- [Documentation Scikit-learn](https://scikit-learn.org/)
- [Documentation Pandas](https://pandas.pydata.org/docs/)
- [Documentation NumPy](https://numpy.org/doc/)
- [Documentation Matplotlib](https://matplotlib.org/)
- [Documentation Seaborn](https://seaborn.pydata.org/)

---

**Établissement :** École Marocaine des Sciences de l'Ingénieur (EMSI)

**Niveau :** 4IIR

**Module :** Machine Learning

**Année universitaire :** 2026-2027
