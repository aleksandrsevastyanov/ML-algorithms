# Supervised Learning

Алгоритмы, обучающиеся на размеченных данных (есть пары `X -> y`).

## Regression

Предсказание непрерывной величины.

- [ ] Linear Regression
- [ ] Polynomial Regression
- [ ] Ridge / Lasso / ElasticNet (регуляризация)

## Classification

Предсказание категории / класса.

- [x] [SVM (Support Vector Machine)](classification/svm/binary_classification.ipynb) — линейный классификатор, бинарная классификация
- [ ] Logistic Regression
- [ ] k-Nearest Neighbors (kNN)
- [ ] Naive Bayes
- [ ] Decision Tree

## Ensemble methods

Комбинирование нескольких моделей для улучшения качества.

- [ ] Random Forest
- [ ] Gradient Boosting (GBM)
- [ ] AdaBoost
- [ ] XGBoost / LightGBM / CatBoost

## Структура папки

```
supervised_learning/
├── regression/
├── classification/
│   └── svm/
│       └── binary_classification.ipynb
└── ensemble_methods/
```

Папка для алгоритма создаётся, когда до него доходит очередь в изучении — по образцу `classification/svm/`.
