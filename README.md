# Bank Customer Churn

[Kaggle](https://www.kaggle.com/competitions/playground-series-s4e1) · [Notebook](bank_churn.ipynb)

Local validation on the 2024 competition data. No predictions were submitted to Kaggle. Both Git author and committer dates follow a reconstructed study schedule for 2024 (UTC+3).

---

Результаты получены локально на данных соревнования 2024 года. На Kaggle прогнозы не отправлялись. Даты авторства и записи коммитов в Git отражают условный график занятий за 2024 год по Минску.

## Results / Результаты

| Model | Validation ROC AUC |
|---|---:|
| Constant | 0.50000 |
| Logistic regression | 0.81650 |
| Tree, depth 4 | 0.86010 |
| Tree, depth 6 | 0.87842 |
| Tree, depth 8 | 0.88067 |
| Tree, depth 12 | 0.83591 |
| Random forest | **0.88371** |

The forest reached **0.88502 ROC AUC** on 33,007 held-out rows. The final CSV contains probabilities.

На отложенных 33 007 строках случайный лес получил **ROC AUC 0,88502**. В итоговом CSV сохранены вероятности.

## Reproduce / Запуск

Place sample_submission.csv, test.csv, train.csv next to the notebook. Use a fresh Python 3.12 environment and run all cells in order. The last cell writes submission.csv. Check the [public data mirror](https://github.com/aaronteork/kaggle-binary_classification_bank_churn/tree/911becd02278325cfaeaaeb8bb55e79bb9635a66/data) for the exact input snapshot.

Положи входные CSV рядом с ноутбуком. В новом окружении Python 3.12 запусти команды ниже и выполни ячейки по порядку. Последняя ячейка сохранит submission.csv. Контрольные суммы относятся к файлам из [публичной копии](https://github.com/aaronteork/kaggle-binary_classification_bank_churn/tree/911becd02278325cfaeaaeb8bb55e79bb9635a66/data).

```bash
python check_inputs.py
python -m pip install -r requirements.txt
jupyter notebook bank_churn.ipynb
```
