# Security

## Reporting

Report security issues to `hello@eidosagi.com`.

## Threat Model

- Contracts define output schemas that agents satisfy — a malformed constraint could cause an agent to accept dangerous outputs
- Contract files are plain Markdown/JSON with no executable code — no runtime attack surface

## Expected Controls

- All contracts are reviewed before merge
- JSON Schema constraints are specific and observable — no open-ended "review this" rules
- Breaking schema changes are versioned and documented in CHANGELOG
