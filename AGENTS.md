# Colleague Skill Handoff

## Scope

- Product/docs repo for dot-skill / colleague-skill design and public
  documentation.
- Review continuation lives in `docs/review-log.md`; central audit state lives
  in `security-reviews/2026-07-02-all-repos-30d-cutoff`.
- Multilingual docs live under `docs/lang/`; image assets live under
  `docs/assets/`.

## Commands

- No repo-local build or test command is currently defined.
- Treat docs-only edits as the default safe change type unless a task explicitly
  identifies runnable tooling.

## Review Rules

- Keep public README, localized docs, product specs, and generated assets
  separated unless the task explicitly spans them.
- Do not add private chat logs, private source material, personal identifiers,
  credentials, or consent-sensitive data to this repo.
- Before committing env, deployment, OAuth, payment, token, or data-ingestion
  workflow changes, run `git status` and a staged-only secret scan.
