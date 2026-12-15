# Diabetes Prediction Challenge

Proyecto grupal de machine learning basado en la competición **Diabetes Prediction Challenge** de Kaggle.

## Objetivo

Predecir la probabilidad de que un paciente sea diagnosticado con diabetes. La variable objetivo es `diagnosed_diabetes` y la métrica principal es ROC AUC.

## Estructura

```text
diabetes_prediction_challenge/
├── data/
│   ├── raw/          # Archivos originales de Kaggle
│   └── processed/    # Datos derivados, si fueran necesarios
├── notebooks/        # EDA, preprocesamiento, modelado y evaluación
├── results/
│   ├── figures/      # Gráficos exportados
│   └── metrics/      # Métricas y resultados
├── README.md
└── requirements.txt
```

## Datos esperados

Colocar sin modificar los siguientes archivos en `data/raw/`:

- `train.csv`
- `test.csv`
- `sample_submission.csv`

## Instalación

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

## Reproducibilidad

Los notebooks deberán ejecutarse desde la raíz del proyecto y utilizar una semilla aleatoria fija cuando corresponda.
