# Classification KNN - Détection de Cancer à partir de l'Expression Génétique

## Description
Projet de classification binaire visant à prédire la présence d'un cancer à partir de l'expression de deux gènes, en utilisant l'algorithme des K plus proches voisins (KNN) avec Scikit-learn. Construction d'une Pipeline (StandardScaler + KNN), optimisation des hyperparamètres avec GridSearchCV, évaluation du model et test sur un nouveau patient.

---

## Objectifs
* Explorer le jeu de données d'expression génétique (`gene_expression.csv`).
* Préparer et normaliser les données avec **StandardScaler**.
* Entraîner un premier modèle KNN de référence.
* Déterminer la valeur optimale de **K** grâce à la courbe du taux d'erreur.
* Construire une **Pipeline** (scaler + KNN) et l'optimiser avec **GridSearchCV**.
* Évaluer les performances du modèle et prédire un nouveau cas patient.

---

## Technologies utilisées
* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

## Structure du projet
```
.
├── KNN.ipynb
├── gene_expression.csv
└── README.md
```

---

## Résultats
* Un premier modèle KNN (K=1) atteint une **précision d'environ 89 %**.
* L'analyse du taux d'erreur pour K allant de 1 à 30 permet d'identifier la zone optimale de voisins.
* Après optimisation via **GridSearchCV** (Pipeline StandardScaler + KNN, validation croisée à 5 plis), le meilleur modèle retient **K = 16** et atteint une **précision d'environ 94 %**.
* Le modèle final est utilisé pour prédire la probabilité de cancer d'un nouveau patient à partir de l'expression de ses deux gènes.

---

## Lancement
1. Cloner le dépôt ou télécharger le notebook.
2. Installer les dépendances :
```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```
3. Ouvrir le notebook `KNN.ipynb`.
4. Exécuter les cellules dans l'ordre.

---

## Compétences développées
* Classification binaire
* Algorithme des K plus proches voisins (KNN)
* Analyse exploratoire des données (EDA)
* Normalisation des données (StandardScaler)
* Construction de Pipelines Scikit-learn
* Optimisation d'hyperparamètres (GridSearchCV)
* Évaluation de modèles (matrice de confusion, classification report)
* Machine Learning avec Scikit-learn

---

## Auteur
Emmanuel YOHORE
