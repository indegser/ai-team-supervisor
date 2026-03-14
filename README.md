# ai-team-supervisor

Reusable Codex skill for installing the multi-agent supervisor workflow into another repository.

## Contents

- `SKILL.md`: skill trigger and operating instructions
- `agents/openai.yaml`: UI metadata
- `scripts/install.mjs`: installer for target repositories
- `assets/template/`: bundled workflow files copied into target repositories

## Local Use

From a target repository root:

```bash
node /Users/indegser/Agents/ai-team-supervisor/scripts/install.mjs --target .
```

Useful flags:

- `--dry-run`
- `--force`

## Publish

Push this repository as its own GitHub repo, then install it from your skill source or `skills.sh` flow using the repo URL.
