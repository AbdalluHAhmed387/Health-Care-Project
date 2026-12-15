# Automated testing

Use when adding features, fixing bugs, or configuring CI.

1. Reuse existing test tools before adding dependencies.
2. Test normal, boundary, malformed, and failure inputs.
3. Keep tests deterministic and offline; mock external APIs.
4. Avoid running full notebooks or live services in routine CI.
5. Report actual commands and results.

Never weaken assertions just to make CI green.