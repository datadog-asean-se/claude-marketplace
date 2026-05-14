# Contributing

This marketplace uses a **shared-skill-pool + scenario-plugin** architecture:

- Every skill lives **once** under `skills/<skill-name>/SKILL.md`.
- Plugins under `plugins/<scenario>/skills/` are **symlinks** back into `skills/`.
- A single skill can therefore appear in any number of scenario plugins.

Edit the skill once, and every scenario that links it gets the update.

---

## Add or update a skill

```bash
# 1. Add the skill source
mkdir -p skills/<skill-name>
$EDITOR skills/<skill-name>/SKILL.md
```

`SKILL.md` must start with YAML frontmatter:

```yaml
---
name: <skill-name>            # must match the folder name
description: One sentence that lists the trigger phrases. Use when the user mentions X, asks to Y, or says Z.
---
```

The `description` is the only thing the model sees before deciding to load the skill — load it up with verbs and trigger phrases.

```bash
# 2. Link it into one or more scenario plugins
ln -s ../../../skills/<skill-name> plugins/<scenario>/skills/<skill-name>
```

---

## Add a new scenario plugin

```bash
cp -R plugins/_template plugins/<scenario-name>
```

Then:

1. Edit `plugins/<scenario-name>/.claude-plugin/plugin.json`:
   ```json
   {
     "name": "<scenario-name>",
     "description": "What this scenario covers in 1–2 sentences.",
     "version": "0.1.0",
     "author": { "name": "Your Name or Group" },
     "homepage": "https://github.com/datadog-asean-se/claude-marketplace",
     "license": "Apache-2.0",
     "keywords": ["datadog", "<domain>", "observability"]
   }
   ```
2. Remove the template's `skills/example` symlink, then add real skill symlinks:
   ```bash
   rm plugins/<scenario-name>/skills/example
   ln -s ../../../skills/<skill-a> plugins/<scenario-name>/skills/<skill-a>
   ln -s ../../../skills/<skill-b> plugins/<scenario-name>/skills/<skill-b>
   ```
3. Register it in `.claude-plugin/marketplace.json` under `plugins[]`:
   ```json
   {
     "name": "<scenario-name>",
     "source": "./plugins/<scenario-name>",
     "description": "What this scenario covers.",
     "category": "datadog",
     "tags": ["datadog", "<domain>"],
     "author": { "name": "Datadog Observability Plugins" }
   }
   ```

Suggested `category` values: `datadog`, `observability`, `productivity`, `utilities`.

---

## Naming conventions

| Prefix | When to use |
| --- | --- |
| `datadog-*` | Plugins that primarily exercise a Datadog product (APM, Logs, SLOs, Synthetics, etc.) |
| `observability-*` | Vendor-neutral or cross-cutting observability workflows |
| Any other domain prefix | Generic productivity / utility plugins |

Use kebab-case for both plugin names and skill names. No uppercase, no spaces.

---

## Public-safe checklist (before opening the PR)

- [ ] No company-internal names, team-internal jargon, or sales-process-specific terminology.
- [ ] No customer names, account-specific notes, or private URLs.
- [ ] No API keys, OAuth tokens, or `.env` files committed.
- [ ] No hard-coded personal paths (e.g. `/Users/your-name/...`). Use `${HOME}` or env vars.
- [ ] No references to private internal config files unless the skill gracefully falls back when they're missing.
- [ ] SKILL.md `description` reads as something any external user would understand and want to install.
- [ ] Skill works on a fresh machine — required CLIs, MCP servers, and env vars are documented in the SKILL.md.

---

## Validate

```bash
claude plugin validate .
```

Common errors:

- `Duplicate plugin name`: two entries share a `name`.
- `YAML frontmatter failed to parse`: bad SKILL.md frontmatter.
- `File not found: .claude-plugin/marketplace.json`: manifest is in the wrong place.
- `Path contains ".."`: don't use `..` in `source` fields (it's fine inside symlinks).

---

## Test locally

```bash
/plugin marketplace add ./
/plugin install <scenario-name>@datadog-observability
# ... try the skill ...
/plugin uninstall <scenario-name>@datadog-observability
/plugin marketplace remove datadog-observability
```

---

## Open a PR

- Branch: `add-<scenario-or-skill>` or `update-<scenario-or-skill>`.
- Title: `feat(<plugin-name>): <short description>`.
- PR body must include:
  - What the change does and which skill(s) it touches.
  - Required env vars / MCP servers / CLIs.
  - A 1-paragraph demo prompt that triggers the skill.

Bump `version` in the affected `plugin.json` on every change so users get updates.
