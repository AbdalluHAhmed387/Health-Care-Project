# API integration

Use when integrating external APIs.

1. Confirm contract, auth, data classification, and rate limits.
2. Read credentials from environment/secret stores only.
3. Set timeouts, validate responses, and avoid logging secrets/sensitive payloads.
4. Retry only transient failures with bounded attempts.
5. Mock provider calls in offline tests.

Never embed keys or send sensitive health data without approval.