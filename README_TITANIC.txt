# Titanic Dataset – Exploratory Data Analysis (EDA)

## Objetivo
Explorar el dataset de Titanic, detectar problemas de calidad de datos y preparar variables para Machine Learning.

## Hallazgos Clave
- 19.8% de valores nulos en 'age' -> imputados con mediana.
- 'deck' con > 70% nulos -> eliminado.
- 'fare' con outliers extremos -> log-transformado.
- 'pclass' correlaciona fuertemente con 'fare'.

## Feature Engineering
- **IsChild** (edad < 12)
- **FamilySize** ('sibsp + parch + 1')
- **Fare_log** (transformación logarítmica)
- One-Hot Encoding para 'embarked' y 'sex'.

## Próximo Paso
Entrenamiento de modelos de ML clásicos (Logistic Regression, Random Forest, XGBoost).

## Herramientas
- Python 3.12
- Pandas, Numpy, Scikit-learn, Matplotlib, Seaborn

---
Autor: *Edder Cruz Rodríguez*
