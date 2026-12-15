# Codex Cloud setup

## Environment
- Python 3.11
- Install runtime dependencies with `python -m pip install -r requirements.txt`.
- Streamlit starts with `streamlit run app.py --server.address 0.0.0.0`.

## Secrets
- Set `GENAI_API_KEY` in the Codex environment or deployment secret store if the optional AI assistant is required.
- Never place secret values in repository files, notebooks, logs, or prompts.
- Do not send health-related input to external APIs without explicit approval.

## Validation
- CI compiles Python and checks dependency consistency; it does not execute notebooks, load model files, or call external APIs.
