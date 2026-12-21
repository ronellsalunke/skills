# Personal skills

My collection of reusable agent skills.

## Repository layout

Each skill lives in its own directory under `skills/` with a `SKILL.md` entry file and optional supporting files.

```text
skills/
└── <skill-id>/
    ├── SKILL.md
    └── references/   # Optional supporting material loaded on demand
```

## Available skills

| Skill ID | Description |
| --- | --- |
| `worked-example-tutor` | Teaches multi-step skills and concepts using Cognitive Load Theory worked examples, micro-level step load checks, backward fading, retention practice, and near-transfer problems. |

## Use in OpenCode

Add the `skills` directory to the `skills` array in `~/.config/opencode/opencode.jsonc` (or a project `opencode.jsonc`):

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "skills": [
    "~/projects/skills/skills"
  ]
}
```

OpenCode discovers skills under that directory automatically and reloads changes on save.
Invoke a skill explicitly with `@worked-example-tutor` or let the agent load it when your prompt matches the skill description.

## License

MIT. See [LICENSE](LICENSE).
