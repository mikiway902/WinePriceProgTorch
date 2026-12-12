# Прогноз оценки белого вина

Машинное обучение · PyTorch · 4 898 образцов и 11 признаков

**[Нейронная сеть](NeuralNetwork.ipynb)** · **[Пороговое правило](ManualAlgorithm.ipynb)** · [Данные](data/README.md) · [Результаты экспериментов](Results/README.md)

Можно ли по химическому составу вина предсказать оценку дегустаторов? Первый эксперимент проверяет простое правило по содержанию диоксида серы. Второй использует все 11 признаков, чтобы определить конкретную оценку.

[![Число образцов по оценкам от 3 до 9. На оценки 5 и 6 приходится почти три четверти выборки](Results/quality.png)](Results/quality.csv)

## Два эксперимента

| Подход | Задача | Результат сохранённого запуска |
|---|---|---|
| [Порог по SO₂](ManualAlgorithm.ipynb) | Выделить вина с оценкой выше 5 | Точность отбора 74,00 %, полнота 61,94 % |
| [Нейронная сеть](NeuralNetwork.ipynb) | Предсказать оценку по 11 признакам | 55,41 % точных совпадений на тестовой выборке |

Первая проверка выполнена на всей выборке, вторая — на 980 отложенных образцах. Сравнивать проценты напрямую нельзя, поскольку у методов разные цели и метрики. [Как устроена проверка](Results/README.md).

## Стек

| Этап | Реализация |
|---|---|
| Подготовка данных | В ноутбуках Jupyter на Python загружается CSV. NumPy и pandas используются для работы с признаками и метками. |
| Базовое правило | [Первый эксперимент](ManualAlgorithm.ipynb) проверяет порог по содержанию диоксида серы. |
| Обучение и оценка | В [нейросети на PyTorch](NeuralNetwork.ipynb) два скрытых слоя на 64 и 32 нейрона. Для обучения используются перекрёстная энтропия и оптимизатор Adam. Matplotlib показывает, как меняется функция потерь. |

## Литература и данные

- P. Cortez, A. Cerdeira, F. Almeida, T. Matos, J. Reis. [*Wine Quality*](https://archive.ics.uci.edu/dataset/186/wine+quality). UCI Machine Learning Repository, 2009. Для проекта взята [таблица белых вин](data/winequality-white.csv) с 4 898 наблюдениями. [Описание полей](data/README.md) отделяет 11 входных признаков от оценки дегустаторов.
- Статья авторов набора [*Modeling wine preferences by data mining from physicochemical properties*](https://doi.org/10.1016/j.dss.2009.05.016), *Decision Support Systems*, 2009, описывает исходную задачу. Результаты собственных экспериментов приведены [отдельно](Results/README.md).

## Запуск

В Colab можно открыть [ноутбук с нейросетью](https://colab.research.google.com/github/mikiway902/WinePriceProgTorch/blob/main/NeuralNetwork.ipynb) или [ноутбук с пороговым правилом](https://colab.research.google.com/github/mikiway902/WinePriceProgTorch/blob/main/ManualAlgorithm.ipynb).

Для локального запуска выполните из корня проекта в отдельном окружении Python следующие команды.

```bash
python -m pip install -r requirements.txt jupyterlab
python -m jupyterlab
```

Откройте один из ноутбуков и выполните ячейки сверху вниз. Оба используют [локальный CSV](data/winequality-white.csv). При его отсутствии файл загружается из UCI.

[Другие проекты Михаила Сладкова](https://mikiway902.github.io/)
