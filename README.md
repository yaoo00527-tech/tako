# Tako 2.5

Codex skill for turning Chinese or bilingual scripts into Phase 1 director breakdowns and Phase 2 Seedance 2.0 prompts.

## Contents

- `tako/SKILL.md`
- `tako/agents/openai.yaml`
- `tako/references/`

## Install

Copy the `tako` folder into your Codex skills directory.

Windows example:

```powershell
Copy-Item -Recurse .\tako $env:USERPROFILE\.codex\skills\tako
```

Then start a new Codex session and use `$tako`.