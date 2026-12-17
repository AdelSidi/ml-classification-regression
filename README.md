# Mini-projet de machine learning

Clustering, classification et régression sur deux petits jeux de données. Mini-projet de l'atelier de machine learning du master Data Science (Faculté des Sciences de Bizerte, Université de Carthage), par Adel Sidi M'Hamed.

## 1. Clustering de véhicules (Weka)

K-means et classification hiérarchique. La méthode du coude donne 7 groupes avec une initialisation aléatoire et 5 avec k-means++, dont les résultats sont plus stables. Détails dans le [rapport](docs/rapport.pdf).

## 2. Classification du prix des véhicules

Prédire si le prix est bas ou élevé à partir de 6 caractéristiques (58 véhicules, dont 18 pour le test).

| Modèle | Exactitude (test) |
|---|---|
| KNN (k = 2) | 100 % |
| Arbre de décision | 100 % |
| Random Forest | 100 % |
| Perceptron | 100 % |
| Régression logistique | 89 % |
| Naïve Bayes | 89 % |
| AdaBoost | 89 % |
| SVM | 78 % |

Avec 18 véhicules de test, une seule erreur fait perdre 5,6 points : ces scores sont indicatifs. En validation croisée, le KNN atteint 95 %.

## 3. Régression : prix des appartements en Tunisie

Régression linéaire sur 92 annonces, selon la surface et le nombre de chambres. R² = 0,76, mesuré sur les données d'entraînement.

![Plan de régression](docs/regression.png)

## Contenu

- `Classification.html` et `Regression.html` : notebooks exportés, à télécharger puis à ouvrir dans un navigateur
- `docs/rapport.pdf` : rapport complet

Les fichiers de données ne sont pas inclus.
