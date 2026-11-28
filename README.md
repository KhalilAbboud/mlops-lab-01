# MLOps Lab 01

End-to-end MLOps pipeline lab covering synthetic dataset generation, automated model training gates, API request tracing, and production data drift monitoring.

## Project Structure

```text
mlops-lab-01/
├── src/
│   ├── generate_data.py      # Synthetic dataset generation & preprocessing
│   ├── train.py              # Model training & metric evaluation
│   ├── api.py                # Inference service with request_id tracking
│   └── monitor.py            # Data drift detection (window & threshold checks)
├── experiments/
│   └── reset_test.txt        # Experiment tracking & version artifacts
├── training_gate.txt         # Minimum F1 score threshold required for promotion
├── requirements.txt
└── README.md

## implementing MLOps CI/CD
