# ML_TASK_1

# Digits: влияние min_samples_leaf на accuracy

Учебный эксперимент: как минимальное число примеров в листе (`min_samples_leaf`) дерева решений влияет на accuracy классификации рукописных цифр.

## Данные

Датасет Digits из scikit-learn: 1797 изображений 8×8 пикселей, 10 классов (цифры 0–9), классы сбалансированы.

## Результат

- Baseline (`DummyClassifier`, most_frequent): accuracy **0.10**
- `DecisionTreeClassifier`, `min_samples_leaf=1`: test accuracy **0.825**
- Гипотеза (сначала рост accuracy, затем падение) **не подтвердилась**: accuracy падает монотонно с ростом `min_samples_leaf` (0.8497 → 0.7209 на 5-fold CV)

## Запуск (Google Colab)

1. Открыть `experiment.ipynb` в Google Colab: File → Upload notebook.
2. Runtime → Restart and run all (или Shift+Enter по ячейкам сверху вниз).
3. График сохранится в `results/figure.png`.

Локально: `jupyter notebook experiment.ipynb`. Зависимости: scikit-learn, matplotlib, numpy.

## Файлы

- `experiment.ipynb` — ноутбук: загрузка, разбиение, baseline, 5-fold CV по `min_samples_leaf`, финальная оценка на test, график
- `research.md` — вопрос, гипотеза, методика, выводы
- `results/figure.png` — график accuracy vs `min_samples_leaf`

## Ключевые цифры

| Модель | Accuracy |
|---|---|
| DummyClassifier (baseline) | 0.10 |
| DecisionTreeClassifier, min_samples_leaf=1 (test) | 0.825 |

*при выполнении работы использовался ИИ.
