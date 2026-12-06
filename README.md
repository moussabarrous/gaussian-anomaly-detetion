# Gaussian Anomaly Detection for Server Telemetry

A course-based portfolio project by Mosaab Arrous implementing Gaussian density estimation, anomaly scoring, F1-based threshold selection and visualization with Python, NumPy and Matplotlib.

## Results from the original experiment

| Dataset | Features | Training samples | Validation F1 |
|---|---:|---:|---:|
| Server latency / throughput | 2 | 307 | 0.875 |
| Higher-dimensional telemetry | 11 | 1,000 | 0.6154 |

These are validation scores after threshold selection, not independent test metrics. The second model flagged 117 training observations as potential anomalies.

## Project notebook

[Open the Jupyter notebook](server_anomaly_detection.ipynb) for the implementation, original experiment plots and reproducible synthetic-data demonstration with an independent test split.

## Run locally

```bash
pip install -r requirements.txt
jupyter notebook server_anomaly_detection.ipynb
```

The notebook is self-contained for simulated data. To reproduce the original experiments, place the six authorized NumPy course datasets in `data/` as described in the notebook. Raw course datasets and grading helpers are not redistributed here.

## Attribution

Adapted from the DeepLearning.AI / Stanford Online Machine Learning Specialization (Unsupervised Learning, Recommenders, Reinforcement Learning). Original experiment completed as coursework; this is a cleaned portfolio presentation, not a production monitoring system.
