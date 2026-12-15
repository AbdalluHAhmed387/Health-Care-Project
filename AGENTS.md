# Agent guidance

## Project
Streamlit heart-risk demonstration app, Jupyter analysis/modeling notebooks, CSV data, and serialized scikit-learn models.

## Workflow
- Treat health-related records as sensitive even if described as public; do not upload or reproduce rows in logs.
- Never place API keys in source, notebooks, examples, or workflow files. Read credentials only from environment variables or approved secret stores.
- Preserve model feature order and preprocessing compatibility. Never load untrusted pickle/joblib artifacts.
- Keep medical messaging educational; predictions are not diagnosis or treatment advice.
- Review HTML rendering and user-controlled content before unsafe rendering.

## Validation
- Run syntax/import checks and focused tests; do not execute full notebooks or external APIs by default.
- Verify model artifacts only from trusted history; report compatibility limitations.
- Do not claim clinical validity without reproducible evaluation.

## Deployment
- Keep Streamlit XSRF protection enabled. Configure credentials outside the repository.
