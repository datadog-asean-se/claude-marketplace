---
name: example
description: One-sentence description of what this skill does and the trigger phrases that should activate it. Use when the user mentions <keywords>, asks to <action>, or says <verbs>.
---

# Example Skill

Replace this with your skill body. Keep the frontmatter `description` field rich with trigger phrases so Claude picks the right skill — that field is the only thing the model sees before deciding to load the full SKILL.md.

## Workflow

1. Step one.
2. Step two.
3. Step three.

## Notes

- Reference files within this plugin using paths relative to the plugin root, e.g. `scripts/helper.py`.
- For runtime paths, use `${CLAUDE_PLUGIN_ROOT}` inside hooks/MCP configs (not inside SKILL.md prose).
- Do not commit secrets. Read API keys from environment variables at runtime.
