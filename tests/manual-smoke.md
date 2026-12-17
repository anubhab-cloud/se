# Manual smoke checklist

Use once the first workflow exists. Run it on a clean checkout with synthetic data.

1. Follow the documented setup and confirm the entry point opens.
2. Complete the core workflow once and check the visible and stored result.
3. Repeat with missing or invalid input. Confirm the error is clear and no partial state remains.
4. Restart the app and confirm the documented persistence behavior.
5. Record commit SHA, environment, expected result, actual result and a link to evidence.

This is a checklist, not a claim that the app or tests already exist.
