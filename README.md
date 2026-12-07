# Gaussian Anomaly Detection for Server Telemetry

A course-based portfolio project by Mosaab Arrous exploring Gaussian density estimation and anomaly detection with Python, NumPy and Matplotlib. The notebook preserves my original loop-based parameter estimation and F1-based threshold search, the original course helper functions, all six datasets and the original saved plots.

## Results

| Dataset | Features | Training samples | Validation samples | Validation F1 |
|---|---:|---:|---:|---:|
| Server latency / throughput | 2 | 307 | 307 | 0.8750 |
| Higher-dimensional telemetry | 11 | 1,000 | 100 | 0.6154 |

The second model flags 117 training observations as potential anomalies. These are validation scores after threshold selection, not independent test performance.

## Files

- [`server_anomaly_detection.ipynb`](server_anomaly_detection.ipynb): original implementation and saved results, with portfolio-style explanations.
- `utils.py`: original course data-loading, density and plotting helpers.
- `data/`: all six original NumPy datasets.
- `requirements.txt`: runtime dependencies.

## Run locally

```bash
pip install -r requirements.txt
jupyter notebook server_anomaly_detection.ipynb
```

Run all cells from the repository root. The original threshold search can issue a NumPy division warning for candidates with no positive predictions; this does not change the selected F1 scores. Grading-only calls and instructions were removed.

## Attribution

Adapted from the DeepLearning.AI / Stanford Online Machine Learning Specialization (Unsupervised Learning, Recommenders, Reinforcement Learning). Original datasets and helper functions are course-provided; the original experiment was completed as coursework. This is a learning portfolio project, not a production monitoring system.
