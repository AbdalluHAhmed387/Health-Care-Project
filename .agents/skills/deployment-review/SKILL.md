# Deployment review

Use for runtime, container, environment, and release changes.

1. Identify runtime, start command, ports, install steps, and required variables.
2. Keep secrets external and permissions least-privilege.
3. Preserve CSRF/XSRF and transport protections; review CORS deliberately.
4. Check startup, logs, resource limits, and artifact provenance.
5. Document prerequisites and run non-production validation only.

Do not modify production or incur paid costs without approval.