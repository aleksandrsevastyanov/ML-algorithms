# Machine Learning Algorithms

Личный репозиторий для изучения алгоритмов машинного обучения: разбор идеи алгоритма, реализация "с нуля" на NumPy и, где уместно, сравнение со `scikit-learn`.

## Структура

Разделы соответствуют классическим категориям ML. Внутри каждого — README с чек-листом алгоритмов и ссылками на готовые ноутбуки.

```
ml-algorithms/
├── supervised_learning/       # обучение с учителем
│   ├── regression/
│   ├── classification/
│   │   └── svm/
│   └── ensemble_methods/
├── unsupervised_learning/     # обучение без учителя
│   ├── clustering/
│   └── dimensionality_reduction/
├── neural_networks/           # нейросети
└── model_evaluation/          # метрики, валидация, подбор гиперпараметров
```

Папка конкретного алгоритма появляется тогда, когда до него доходит очередь в изучении — так структура растёт вместе с прогрессом, а не заводится впрок.

## Прогресс

| Раздел | Алгоритм | Статус |
|---|---|---|
| [Supervised / Classification](supervised_learning/README.md) | [Simple Binary Classification](supervised_learning/classification/simple_binary_classification.ipynb) | ✅ |
| [Supervised / Classification](supervised_learning/README.md) | [SVM](supervised_learning/classification/svm/svm.ipynb) | ✅ |
| [Supervised / Classification](supervised_learning/README.md) | Logistic Regression | ⬜ |
| [Supervised / Classification](supervised_learning/README.md) | kNN | ⬜ |
| [Supervised / Classification](supervised_learning/README.md) | Naive Bayes | ⬜ |
| [Supervised / Classification](supervised_learning/README.md) | Decision Tree | ⬜ |
| [Supervised / Regression](supervised_learning/README.md) | Linear / Polynomial Regression | ⬜ |
| [Supervised / Regression](supervised_learning/README.md) | Ridge / Lasso | ⬜ |
| [Supervised / Ensemble](supervised_learning/README.md) | Random Forest | ⬜ |
| [Supervised / Ensemble](supervised_learning/README.md) | Gradient Boosting | ⬜ |
| [Unsupervised / Clustering](unsupervised_learning/README.md) | k-Means | ⬜ |
| [Unsupervised / Clustering](unsupervised_learning/README.md) | DBSCAN | ⬜ |
| [Unsupervised / Dim. Reduction](unsupervised_learning/README.md) | PCA | ⬜ |
| [Neural Networks](neural_networks/README.md) | Perceptron | ⬜ |
| [Neural Networks](neural_networks/README.md) | MLP | ⬜ |
| [Model Evaluation](model_evaluation/README.md) | Метрики, cross-validation | ⬜ |

Полные чек-листы с деталями — в README каждого раздела.

## Формат ноутбука

Каждый алгоритм разбирается по одной и той же схеме:

1. Идея алгоритма своими словами (что решает, какие допущения делает).
2. Реализация "с нуля" на NumPy — чтобы понимать, что происходит под капотом.
3. Проверка на игрушечном датасете + визуализация результата.
4. Сравнение с реализацией из `scikit-learn` (опционально).

## Окружение

```bash
pip install numpy pandas matplotlib scikit-learn jupyter
```
or
```bash
conda install numpy pandas matplotlib scikit-learn jupyter
```
