# Skills

Reusable agent skills for debugging and engineering workflows.

## Included Skills

- [`design-forensics`](./design-forensics/SKILL.md): evidence-first debugging for unresolved, intermittent, production-only, concurrency, identity, cache, session, distributed-state, and data-corruption issues.

## Installation

Copy a skill folder into your agent skills directory.

For Codex:

```bash
cp -r design-forensics ~/.codex/skills/
```

For Claude Code:

```bash
cp -r design-forensics ~/.claude/skills/
```

If your agent uses a different skill directory, copy the same `design-forensics/` folder there. The skill uses the common `SKILL.md` structure with optional `agents/openai.yaml` metadata, so it can be used by agents that support standard skill folders.

Then invoke it explicitly with:

```text
$design-forensics
```

## License

MIT
