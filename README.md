# Статистические тесты в контексте EDA для страховой компании

[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![pandas](https://img.shields.io/badge/pandas-2.0+-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![scipy](https://img.shields.io/badge/scipy-stats-8CAAE6)](https://scipy.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Year](https://img.shields.io/badge/Year-2026-blue)](https://github.com/theKerimKerimov/statistical-hypothesis-testing-insurance-eda)

Исследовательский проект: разведочный анализ (EDA) и проверка статистических гипотез на датасете медицинских страховых выплат. Уровень значимости для всех тестов: **α = 0.05**.

## Вопросы анализа

| № | Вопрос | Тест | Результат при α = 0.05 |
|---|--------|------|------------------------|
| 1 | Выплаты у мужчин выше, чем у женщин? | Mann–Whitney U (one-sided) | Различия **не подтверждены** (p ≈ 0.347) |
| 2 | Выплаты у некурящих ниже, чем у курящих? | Mann–Whitney U (one-sided) | Гипотеза **подтверждена** (p < 0.001) |
| 3 | Регион влияет на размер выплат? | Kruskal–Wallis | Различия **не подтверждены** (p ≈ 0.202) |
| 4 | Есть связь между полом и курением? | χ² (таблица сопряжённости) | Связь **есть** (p ≈ 0.006) |

После загрузки данных удаляется 1 полный дубликат; анализ выполняется на **1337** наблюдениях.

## Структура проекта

```
statistical-hypothesis-testing-insurance-eda/
├── data/
│   └── insurance.csv          # датасет (в репозитории)
├── notebooks/
│   └── insurance_hypothesis_testing_eda.ipynb
├── requirements.txt
├── LICENSE
└── README.md
```

## Данные

- **Файл:** `data/insurance.csv`
- **Источник:** [Medical Cost Personal Datasets (Kaggle)](https://www.kaggle.com/datasets/mirichoi0218/insurance/) — автор Mirai Choi et al.
- **Столбцы:** `age`, `sex`, `bmi`, `children`, `smoker`, `region`, `charges`

Использование датасета в проекте — в соответствии с условиями Kaggle и указанием источника в ноутбуке и README.

## Быстрый старт

```bash
git clone https://github.com/theKerimKerimov/statistical-hypothesis-testing-insurance-eda.git
cd statistical-hypothesis-testing-insurance-eda

python -m venv venv
# Windows:
venv\Scripts\activate
# Linux/macOS:
# source venv/bin/activate

pip install -r requirements.txt
jupyter notebook notebooks/insurance_hypothesis_testing_eda.ipynb
```

Рекомендуется запускать Jupyter **из корня репозитория** — ноутбук сам находит `data/insurance.csv` (работает и при cwd = `notebooks/`).

## Pipeline

1. Загрузка данных и описательная статистика  
2. Проверка дубликатов, визуализация `charges` по полу, курению, региону  
3. Проверка нормальности (Shapiro–Wilk)  
4. Непараметрические тесты (Mann–Whitney, Kruskal–Wallis, χ²)  
5. Итоговые выводы по четырём бизнес-вопросам  

## Навыки

EDA · проверка гипотез · Shapiro–Wilk · Mann–Whitney U · Kruskal–Wallis · χ² · pandas · scipy · seaborn

## 👤 Автор

**Karim**

- GitHub: [@theKerimKerimov](https://github.com/theKerimKerimov)
- Kaggle: [@kerimkerimov](https://www.kaggle.com/kerimkerimov)
- Email: k.kerimow@yandex.ru
