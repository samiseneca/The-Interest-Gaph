# The-Interest-Gaph

A collection of AI skills for turning source material into batches of content.

## Skills

| Skill | What it does |
| --- | --- |
| [Gary](skills/gary/SKILL.md) | Turns one or more sources into a batch of content plans, publish-ready drafts, or finished media. You choose the batch size. |
| [Contextualize](skills/contextualize/SKILL.md) | Adapts content to a platform and surface using audience context, format recommendations, and editorial guidance. |

## Use a skill in Codex

Copy the entire skill folder into the `skills` directory under your Codex home directory (usually `~/.codex/skills/`). Start a new session and invoke it by name.

```text
$gary Turn this interview into 12 platform-specific placements. Show me the plan first.
```

## Add a skill

Give each skill its own `skills/<name>/` directory with a `SKILL.md`. Keep any supporting files in the same skill directory and add an entry to the table above.
