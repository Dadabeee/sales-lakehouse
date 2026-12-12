# Integrating ML with PyTorch

## Goal

Provide an ML path in which a simple neural network predicting sales is trained, and retrained,
on data from the Gold layer (`daily_revenue_by_store`).

## Pieces

- Scripts for the model:
  - [`models/train_sales_predictor.py`](C:/Users/USER/sales-lakehouse/models/train_sales_predictor.py)
  - [`models/score_sales_predictor.py`](C:/Users/USER/sales-lakehouse/models/score_sales_predictor.py)
  - [`models/sales_features.py`](C:/Users/USER/sales-lakehouse/models/sales_features.py)
- The Airflow DAG that retrains:
  - [`ml_sales_retraining.py`](C:/Users/USER/sales-lakehouse/infra/airflow/dags/ml_sales_retraining.py)
- The optional set of ML dependencies:
  - [`requirements-ml.txt`](C:/Users/USER/sales-lakehouse/requirements-ml.txt)

## Installing the dependencies

```bash
pip install -r requirements-ml.txt
```

## Training locally

```bash
make ml-train \
  ML_GOLD_DAILY_REVENUE_PATH=data/lakehouse/gold/daily_revenue_by_store \
  ML_MODEL_OUTPUT_DIR=artifacts/models/sales_revenue_predictor \
  ML_MODEL_EPOCHS=30 \
  ML_MODEL_BATCH_SIZE=64
```

What it writes:

- `artifacts/models/sales_revenue_predictor/<run_id>/model.pt`
- `artifacts/models/sales_revenue_predictor/<run_id>/metrics.json`
- `artifacts/models/sales_revenue_predictor/latest_model_path.txt`

## Scoring locally

```bash
make ml-score \
  ML_GOLD_DAILY_REVENUE_PATH=data/lakehouse/gold/daily_revenue_by_store \
  ML_MODEL_OUTPUT_DIR=artifacts/models/sales_revenue_predictor \
  ML_PREDICTIONS_OUTPUT=artifacts/models/predictions/sales_predictions.jsonl
```

## Retraining automatically in Airflow

The DAG: `retail_ml_sales_retraining`

How it is triggered:

- Schedule: driven by datasets, running when the Gold dataset of daily revenue is updated.
- Steps:
  1. Check that Gold training data is present
  2. Train the PyTorch model
  3. Score the model on the examples available
  4. Publish the metadata of the run

Environment variables of Airflow that apply:

- `AIRFLOW_ML_GOLD_DAILY_REVENUE_PATH`
- `AIRFLOW_ML_MODEL_OUTPUT_DIR`
- `AIRFLOW_ML_PREDICTION_OUTPUT_FILE`
- `AIRFLOW_ML_TRAIN_EPOCHS`
- `AIRFLOW_ML_TRAIN_BATCH_SIZE`
- `AIRFLOW_ML_TRAIN_LEARNING_RATE`
- `AIRFLOW_ML_TRAIN_VALIDATION_RATIO`
- `AIRFLOW_DATASET_ML_SALES_MODEL`

## Remarks

- The model is kept simple on purpose (a baseline MLP regression), since it is there to prove operational
  integration rather than forecasting quality.
- Later phases can build on it to add a feature store, a model registry and
  monitoring of drift.
