# Home Credit Default Risk

Классический ML-проект для оценки вероятности дефолта по заявке клиента и его кредитной истории.

## Результат

Финальная модель — LightGBM на данных из основной заявки и агрегированных дополнительных таблиц.

| Модель | Validation ROC-AUC | Test ROC-AUC | Test F1 |
|---|---:|---:|---:|
| Dummy | 0.50000 | 0.50000 | 0.14940 |
| Logistic Regression | 0.76354 | 0.76989 | 0.32060 |
| Random Forest | 0.74041 | 0.74713 | 0.29101 |
| LightGBM | **0.77917** | **0.78253** | **0.32945** |

Kaggle Late Submission для финальной LightGBM:

| Public ROC-AUC | Private ROC-AUC |
|---:|---:|
| 0.77667 | 0.77565 |

## Данные

Основные признаки заявки берутся из `application_train.csv` и `application_test.csv`.
Дополнительные таблицы приводятся к уровню клиента по `SK_ID_CURR`:

- `bureau.csv` и `bureau_balance.csv` — кредиты из бюро и их помесячная история;
- `previous_application.csv` — предыдущие заявки;
- `POS_CASH_balance.csv` — история POS/CASH-кредитов;
- `installments_payments.csv` — платежи по рассрочкам;
- `credit_card_balance.csv` — история кредитных карт.

Для числовых признаков дополнительных таблиц рассчитываются `mean`, `max`, `min`, `sum` и число строк на клиента. Технические идентификаторы `SK_ID_PREV` и `SK_ID_BUREAU` используются только для соединения таблиц и не попадают в модель.

## Методология

1. Основные данные делятся на train, validation и local test в пропорции 64% / 16% / 20% со стратификацией по `TARGET`.
2. На validation выбираются гиперпараметры LightGBM по ROC-AUC и F1-порог для каждой модели.
3. На local test фиксируются ROC-AUC и F1 всех моделей.
4. После оценки каждая модель переобучается на полном `application_train.csv` и формирует вероятности для `application_test.csv`.

## Ноутбуки

| Файл | Назначение |
|---|---|
| `home_credit_pipeline.ipynb` | Базовый pipeline только по данным заявки. |
| `home_credit_with_additional_data.ipynb` | Финальный pipeline с агрегацией дополнительных таблиц. |

## Артефакты

| Файл | Назначение |
|---|---|
| `outputs/test_metrics_with_additional_data.csv` | Финальные метрики всех моделей на local test. |
| `outputs/submission_lightgbm_with_additional_data.csv` | Финальный Kaggle submission. |
| `outputs/submission_logistic_regression_with_additional_data.csv` | Kaggle прогноз логистической регрессии. |
| `outputs/submission_random_forest_with_additional_data.csv` | Kaggle прогноз случайного леса. |
| `outputs/submission_dummy_with_additional_data.csv` | Kaggle прогноз baseline-модели. |

## Запуск

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Структура

```text
project-01-classic-ml/
├── data/raw/home-credit-default-risk/   исходные CSV-файлы
├── outputs/                             метрики и submission-файлы
├── home_credit_pipeline.ipynb           базовый pipeline
├── home_credit_with_additional_data.ipynb
├── requirements.txt
└── README.md
```
