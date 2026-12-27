<img width="576" height="455" alt="figure" src="https://github.com/user-attachments/assets/a833bfc0-10d2-413b-b728-109f28d46fd1" />Вопрос:

Как минимальное число примеров в листе влияет на accuracy при классификации цифр?

Гипотеза:

При увеличении min_samples_leaf accuracy сначала растёт, затем падает из-за переобучения.

Методика:

Датасет Digits: 1797 картинок 8×8, 10 сбалансированных классов. Метрика - accuracy (классы сбалансированы), дополнительно macro-F1 в classification report. Разбиение 80/20: train 1437, test 360, random_state=42, stratify=y. Test - для финальной оценки.

Baseline: DummyClassifier(strategy="most_frequent"), accuracy 0.10.

Менялся один параметр - min_samples_leaf дерева решений: 1, 2, 3, 5, 10, 20, 50. Остальные параметры по умолчанию. Каждое значение — 5-fold CV на train. Лучшее значение обучено на всём train, проверено на test: accuracy, classification report, confusion matrix. График - figure.png.
<img width="576" height="455" alt="figure" src="https://github.com/user-attachments/assets/dddac347-8c3e-4497-be85-9055235e9aa7" />

Выводы:

Гипотеза не подтвердилась — accuracy падает монотонно (0.8497 → 0.7209), роста нет. Оптимум min_samples_leaf=1, test accuracy 0.825 vs baseline 0.10. Ошибки — 8&3, 8&9, 1&8. Ограничения: малый датасет, одно разбиение, разрешение 8×8, один фактор, только дерево.
