# Contributing

Eidos Contracts Hub is maintained by Eidos AGI and published through the Eidos marketplace.

## Adding a contract

1. Create `skills/<name>/SKILL.md` with a valid JSON Schema contract
2. Every contract must have: `$schema`, `title`, `purpose`, `constraints[]`, `required[]`, `properties`
3. Add the entry to `.well-known/agent-skills/index.json`
4. Open a PR

## Contract design rules

- Contracts define *what done looks like*, not how to get there
- Every `required` field must have a `type` and `description` in `properties`
- `constraints[]` must have at least 2 entries, each naming a specific rule (not "be careful")
- `done_when` / `not_done_when` conditions must be observable, not subjective

## Standards

- Contracts must be model-agnostic — no Claude-specific syntax
- Breaking schema changes require a major version bump and a CHANGELOG entry
