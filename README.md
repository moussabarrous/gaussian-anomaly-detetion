# Gaussian Anomaly Detection for Server Telemetry

A course-based portfolio project by Mosaab Arrous implementing Gaussian density estimation, anomaly detection, F1-based threshold selection and visualization with Python, NumPy and Matplotlib.

## Results

| Dataset | Features | Training samples | Validation samples | Precision | Recall | Validation F1 |
|---|---:|---:|---:|---:|---:|---:|
| Server latency / throughput | 2 | 307 | 307 | 1.0000 | 0.7778 | 0.8750 |
| Higher-dimensional telemetry | 11 | 1,000 | 100 | 0.5000 | 0.8000 | 0.6154 |

The second model flags 117 training observations. These are potential anomalies, not confirmed failures. F1 scores are validation results after threshold selection, not independent test performance.

## Notebook and original datasets

[Open the Jupyter notebook](server_anomaly_detection.ipynb). The six original NumPy datasets are included in `data/`:

- `X_part1.npy`, `X_val_part1.npy`, `y_val_part1.npy`
- `X_part2.npy`, `X_val_part2.npy`, `y_val_part2.npy`

The notebook loads these data directly and preserves the three original plots. No simulated data, course helper modules or grading scripts are required.

## Run locally

```bash
pip install -r requirements.txt
jupyter notebook server_anomaly_detection.ipynb
```

Run all cells from the repository root to reproduce the experiment.

## Attribution

Adapted from the DeepLearning.AI / Stanford Online Machine Learning Specialization (Unsupervised Learning, Recommenders, Reinforcement Learning). Original datasets are course-provided; the original experiment was completed as coursework. This is a portfolio presentation for learning purposes, not a production monitoring system.
