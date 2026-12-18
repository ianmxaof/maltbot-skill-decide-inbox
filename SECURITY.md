# Security policy

## Reporting a vulnerability

Please report security issues privately through GitHub: open the repository's **Security** tab and choose **Report a vulnerability**. Do not open a public issue for a vulnerability.

You can expect an acknowledgement within a few days. Fixes land on `main`; there are no maintained release branches.

## What is in scope

- Worker routes (`/api/workers/*`) accepting posts without the worker secret, or a worker able to act without a human decision.
- Sign-in bypasses outside local development (`NEXT_PUBLIC_DEV_BYPASS` is for local use only; never set it in a deployment).

## Handling your data

- All secrets come from `.env.local` / the environment and are git-ignored. Never commit a filled-in env file.
- Without a database configured, data is written to `.data/*.json` on the machine running the app.
- The worker scores items with a local Ollama model; feed and repository content is not sent to a hosted model unless you configure one.
