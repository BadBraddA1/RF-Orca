# Security policy

## Supported versions

This project is pre-1.0. **Only the `main` branch is supported.** Older commits and unreleased branches do not receive security fixes.

## Reporting a vulnerability

Please report suspected vulnerabilities to **Hello@Braddcorp.com**. Do not open a public issue for an unpatched vulnerability. Include steps to reproduce and the affected version, and never include real secrets in a report. We aim to acknowledge reports within 7 days (best effort).

## Hosted service vs self-hosting

BraddCorp hosts a **free** instance at [https://rforca.com](https://rforca.com). That is the recommended way to use RF Orca (RForca). Self-hosting is possible and the source is public, but **we do not recommend running your own copy** unless you are prepared to manage Turso, Ably, Worker secrets, and access control yourself.

## Threat model (summary)

A show board is shared by a crew over a link. Some roles (coordinator / Tools, BO Lead) can import frequencies, undeploy, or delete a show.

- Treat the coordinator password and BO Lead link as credentials for that show.
- Crews on venue Wi-Fi may be on an untrusted network; the hosted service is HTTPS only.

## What this project does

- Example env files use empty tokens and a placeholder Turso URL. Real database and API credentials belong in Worker secrets.
- Browser clients get short-lived Ably tokens from the server; the Ably server key stays on the Worker.

## What it does NOT do

- Self-hosted deployments are not a supported product with an SLA. You are responsible for backups, Access, and secret rotation.
- A workers.dev URL with no authenticating proxy is a public app. Do not point it at production data.
- Analytics and error reporting (if you enable PostHog or Sentry) are only as private as those projects’ settings.

## Operator hygiene and hardening (self-host)

- Never commit `TURSO_AUTH_TOKEN`, `ABLY_API_KEY`, Sentry auth tokens, or PostHog keys. Use `wrangler secret put` (stdin) or a secrets manager.
- Put Cloudflare Access or a similar authenticating proxy in front of any non-demo deploy. Keep `workers_dev` off in production, or accept that the subdomain is public.
- Rotate a show’s BO Lead link if it may have leaked. Use a strong coordinator password per show.
- Run a secret scanner (gitleaks or trufflehog) over your fork before publishing it.
