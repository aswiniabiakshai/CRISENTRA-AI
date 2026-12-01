## Model Validation and Evaluation

The RoBERTa model was evaluated using a held-out test dataset containing 8,606 disaster-related messages.

| Evaluation Metric | Score |
|---|---:|
| Accuracy | 79.00% |
| Precision | 76.71% |
| Recall | 76.53% |
| F1-score | 76.11% |

The model was evaluated using multiple classification metrics to understand its overall predictive performance.

The F1-score provides a balance between precision and recall, which is important when classifying humanitarian messages across multiple categories.

## Application Integration

The trained RoBERTa model is integrated into the CRISENTRA AI application.

The local application includes:

- React and TypeScript frontend.
- Node.js backend API.
- Python-based machine learning and analysis components.
- Disaster-message classification.
- Priority assessment and interactive dashboard.

## Deployment Status

The application currently runs in a local development environment. It has not yet been deployed to a public cloud or production environment.
