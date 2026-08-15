# Security Policy

## Supported Use

Agent Ready is a local repository scanner and context-file generator. It is designed to inspect repository metadata, source file names, lightweight package files, and generated agent guidance files.

## Reporting Security Issues

Please open a GitHub issue with a minimal reproduction when the report does not contain private credentials. If the report includes secrets, tokens, private repository data, or exploit details that should not be public, contact the maintainer privately instead of posting the sensitive content in an issue.

## Secret Handling Expectations

- Do not commit `.env` files, tokens, wallet keys, SSH keys, OAuth credentials, or private infrastructure details.
- Redact secrets from screenshots, terminal logs, generated context files, and reproduction steps.
- Run Agent Ready only against repositories you are authorized to inspect.
- Review generated `AGENTS.md`, `CLAUDE.md`, `CODEX.md`, and `.agent/context.json` before publishing them from private or sensitive repositories.

## Maintainer Notes

Security-sensitive changes should keep diffs narrow, include a clear test or smoke-check path, and avoid unrelated formatting or dependency churn.
