# Models in PyTorch

Both training and scoring accept `--currency CAD|USD|GBP`, with CAD as the default. The loader for Gold reads the Hive
partitions by event date and picks a single currency. Checkpoints that are new record their currency, and scoring
refuses checkpoints that do not match, or older ones with no label. Gold data from before this change, without a currency
column, has to be rebuilt, and old checkpoints retrained. The focused batch proof covers loading and aggregation only;
it says nothing about the quality of PyTorch training, or about claims regarding chronology or generalization.

PyTorch utilities for ML that work on data from the Gold layer are in this directory.

## Scripts

- `train_sales_predictor.py` trains a regressor, a neural network, on `gold/daily_revenue_by_store`.
- `score_sales_predictor.py` scores historical examples using the latest model, or one that you name.
- `sales_features.py` has helpers for engineering features on Gold, shared by the flows for training and scoring.

## Installing the ML dependencies

```bash
pip install -r requirements-ml.txt
```

## Training locally

```bash
python models/train_sales_predictor.py \
  --gold-path data/lakehouse/gold/daily_revenue_by_store \
  --output-dir artifacts/models/sales_revenue_predictor \
  --epochs 30 \
  --batch-size 64
```

## Scoring locally

```bash
python models/score_sales_predictor.py \
  --gold-path data/lakehouse/gold/daily_revenue_by_store \
  --model-root artifacts/models/sales_revenue_predictor \
  --output-file artifacts/models/predictions/sales_predictions.jsonl
```

## What gets written

- The checkpoint of the trained model: `artifacts/models/sales_revenue_predictor/<run_id>/model.pt`
- Metrics and history of training: `metrics.json`, `history.json`, `summary.json`
- A pointer to the latest model: `artifacts/models/sales_revenue_predictor/latest_model_path.txt`
