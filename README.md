# Diabetes Prediction Challenge

Proyecto grupal de _machine learning_ basado en la competición [Diabetes Prediction Challenge](https://www.kaggle.com/competitions/playground-series-s5e12) de Kaggle.

## Objetivo

El objetivo es predecir la probabilidad de que una persona tenga diabetes a partir de sus datos demográficos, hábitos y antecedentes médicos. La variable objetivo es `diagnosed_diabetes`, por lo que se trata de un problema de clasificación binaria. Los modelos se comparan mediante **ROC AUC**.

El conjunto de entrenamiento contiene 700.000 registros y 26 columnas. El conjunto de test contiene 300.000 registros y 25 columnas, ya que no incluye la variable objetivo.

## Informe técnico

El informe técnico del proyecto está en 'Informe técnico ML challenge.pdf'. Recoge el contexto del problema, la descripción del dataset, la metodología, los tres modelos con su justificación, los resultados, las conclusiones y el reparto de las tareas del equipo. No incluye código: las referencias apuntan a los notebooks de 'notebooks/' y a los resultados de 'results/'.

## Estructura del proyecto

```text
diabetes_prediction_challenge/
├── data/
│   ├── raw/                         # Archivos originales de Kaggle
│   └── processed/                   # Datos derivados, si fueran necesarios
├── notebooks/
│   ├── 01_eda_preparacion_datos.ipynb
│   ├── 02_regresion_logistica.ipynb
│   ├── 03_xgboost.ipynb
│   ├── 04_random_forest.ipynb
│   └── plantillas/
│       └── plantilla_modelo.ipynb
├── results/
│   ├── figures/                     # Gráficos del EDA y de cada modelo
│   └── metrics/                     # Métricas, búsquedas e importancias
├── submissions/                     # Predicciones para Kaggle
├── README.md
└── requirements.txt
```

## Datos

Los archivos originales se encuentran en `data/raw/`:

- `train.csv`: datos utilizados para entrenar y validar los modelos.
- `test.csv`: datos utilizados para generar las predicciones finales.
- `sample_submission.csv`: ejemplo del formato exigido por Kaggle.

La carpeta `data/processed/` se conserva para posibles datos derivados. Actualmente no es necesario generar nuevos CSV porque las transformaciones se realizan dentro del `Pipeline` de cada modelo.

## Instalación

Se recomienda utilizar Python 3.12 y un entorno virtual:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
jupyter lab
```

## Orden de ejecución

Los notebooks deben abrirse desde la carpeta `notebooks/` y ejecutarse en este orden:

1. `01_eda_preparacion_datos.ipynb`: carga, revisión, análisis exploratorio y definición del preprocesamiento.
2. `02_regresion_logistica.ipynb`: modelo lineal de referencia y ajuste de hiperparámetros.
3. `03_xgboost.ipynb`: modelo de _gradient boosting_ y ajuste de hiperparámetros.
4. `04_random_forest.ipynb`: modelo basado en conjuntos de árboles.

La plantilla de `notebooks/plantillas/` puede utilizarse como punto de partida para añadir otros modelos, pero no forma parte de la ejecución principal.

## Metodología común

Para que la comparación sea coherente, los modelos utilizan una semilla fija (`random_state = 42`) y una división estratificada de entrenamiento y validación. El preprocesamiento se incluye dentro de cada `Pipeline`: las variables numéricas se escalan cuando el modelo lo requiere, las categóricas se codifican con _one-hot encoding_ y las variables binarias se conservan.

## Resultados de validación

| Modelo              |     ROC AUC |
| ------------------- | ----------: |
| Regresión logística |     0,69694 |
| Random Forest       |     0,70818 |
| XGBoost base        |     0,72344 |
| XGBoost ajustado    | **0,72734** |

El modelo XGBoost ajustado obtuvo el mejor resultado de validación. Los detalles de cada experimento se encuentran en `results/metrics/` y sus gráficos en `results/figures/`.

## Archivos de predicción

La carpeta `submissions/` contiene un archivo de predicciones por modelo:

- `logistic_predicciones.csv`
- `random_forest_predicciones.csv`
- `xgboost_predicciones.csv`

Cada archivo mantiene los identificadores del conjunto de test y contiene la probabilidad estimada para `diagnosed_diabetes`.

## Reproducibilidad

Cada notebook contiene la carga de datos, el preprocesamiento, el entrenamiento y la evaluación necesarios para reproducir sus resultados. Para evitar diferencias entre equipos, se recomienda instalar las versiones indicadas en `requirements.txt` y ejecutar las celdas en orden.
