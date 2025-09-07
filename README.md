# Heart Disease ML Project (TFM)

Este repositorio contiene el código, figuras y tablas generadas para el Trabajo Final de Máster.

## Estructura
- `heart.csv`: dataset base.
- `scripts/`: scripts Python (EDA, modelado, exportación de modelo).
- `figures/`: figuras generadas.
- `artifacts/`: métricas y resultados.
- `models/`: modelo entrenado.
- `anexos/`: tablas comparativas y parámetros óptimos.

## Uso
1. Instalar dependencias: `pip install -r requirements.txt`
2. Ejecutar scripts en orden:
   - `python scripts/01_eda.py --data heart.csv --outdir figures`
   - `python scripts/02_modeling.py --data heart.csv --figdir figures --artifacts artifacts`
   - `python scripts/03_export_model.py --data heart.csv --model models/model_rf.pkl`
