# Security audit

Use for code, dependencies, notebooks, workflows, data, and deployment.

1. Search relevant files/history for credentials without printing values.
2. Inspect authentication, validation, uploads, rendering, error output, and workflow permissions.
3. Review dependency sources and third-party actions.
4. Check sensitive data, notebook outputs, logs, and serialized model loading.
5. Recommend rotation for exposed credentials; removing from HEAD does not erase history.
6. Document severity, evidence, mitigation, and owner actions.

Never transmit secrets/private data or weaken security controls.