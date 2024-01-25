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
