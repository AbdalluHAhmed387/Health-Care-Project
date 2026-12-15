# Security policy

- Never commit API keys or credentials. Configure `GENAI_API_KEY` in the deployment secret store or local environment.
- A previously committed API key was found in source. Revoke/rotate it with the provider immediately. Removing it from current source does not remove it from Git history.
- Treat health-related datasets and prediction inputs as sensitive. Do not publish identifiable records or send them to external APIs without explicit approval.
- Load only trusted model artifacts. Pickle/joblib deserialization can execute code.
- Report vulnerabilities privately to the repository owner.
