# Machine learning mini-project

Clustering, classification and regression on two small datasets. Mini-project for the machine learning workshop of the Data Science master's program (Faculty of Sciences of Bizerte, University of Carthage), by Adel Sidi M'Hamed.

## 1. Vehicle clustering (Weka)

K-means and hierarchical clustering. The elbow method gives 7 clusters with random initialization and 5 with k-means++, whose results are more stable. Details in the [report](docs/rapport.pdf) (in French).

## 2. Vehicle price classification

Predicting whether the price is low or high from 6 features (58 vehicles, 18 of them for testing).

| Model | Accuracy (test) |
|---|---|
| KNN (k = 2) | 100% |
| Decision tree | 100% |
| Random forest | 100% |
| Perceptron | 100% |
| Logistic regression | 89% |
| Naive Bayes | 89% |
| AdaBoost | 89% |
| SVM | 78% |

With 18 test vehicles, a single error costs 5.6 points: these scores are only indicative. With cross-validation, KNN reaches 95%.

## 3. Regression: apartment prices in Tunisia

Linear regression on 92 listings, based on area and number of bedrooms. R² = 0.76, measured on the training data.

![Regression plane](docs/regression.png)

## Contents

- `Classification.html` and `Regression.html`: exported notebooks, to download and open in a browser
- `docs/rapport.pdf`: full report (in French)

The data files are not included.
