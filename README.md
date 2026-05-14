# Datadog Observability — Claude Code Marketplace

A community-maintained marketplace of Claude Code (and Cursor-compatible) plugins focused on **Datadog and observability** workflows. Plugins are bundled by **use-case scenario**, sourced from a single shared pool of skills so one skill can power multiple scenarios without duplication.

> Community project. Not affiliated with or maintained by Datadog Inc.

---

## Install

### 1. Add the marketplace

```bash
/plugin marketplace add datadog-asean-se/claude-marketplace
```

### 2. Install a scenario plugin

```bash
/plugin install <plugin-name>@datadog-observability
```

For example:

```bash
/plugin install datadog-org-health@datadog-observability
```

### 3. Update later

```bash
/plugin marketplace update datadog-observability
```

---

## Available scenarios (v0.1.0)

| Scenario plugin | Use case | Skills bundled |
|---|---|---|
| `datadog-org-health` | Analyse a live Datadog org (config health, tagging, usage, SLI/SLO) | `datadog-healthcheck`, `datadog-tagging-strategy`, `datadog-usage-analysis`, `datadog-sli-slo-analysis` |
| `observability-instrumentation` | Instrument apps / migrate observability tooling onto Datadog | `datadog-log-parsing`, `postman-to-datadog-synthetics` |
| `meeting-pipeline` | Framework-neutral meeting analysis | `customer-meeting-analysis` |

The canonical catalog lives in [`.claude-plugin/marketplace.json`](./.claude-plugin/marketplace.json).

---

## Repository structure

```text
.
├── .claude-plugin/
│   └── marketplace.json          # Catalog manifest (Claude Code spec)
├── skills/                       # Single source of truth — every skill lives here exactly once
│   ├── datadog-log-parsing/SKILL.md
│   ├── datadog-healthcheck/SKILL.md
│   └── ...
├── plugins/                      # Scenario plugins — symlink the skills they need
│   ├── _template/
│   ├── datadog-org-health/
│   │   ├── .claude-plugin/plugin.json
│   │   └── skills/
│   │       ├── datadog-healthcheck       -> ../../../skills/datadog-healthcheck
│   │       ├── datadog-tagging-strategy  -> ../../../skills/datadog-tagging-strategy
│   │       ├── datadog-usage-analysis    -> ../../../skills/datadog-usage-analysis
│   │       └── datadog-sli-slo-analysis  -> ../../../skills/datadog-sli-slo-analysis
│   ├── observability-instrumentation/
│   └── meeting-pipeline/
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

### Why symlinks?

Claude Code copies each plugin into `~/.claude/plugins/cache/` at install time. Files outside the plugin directory are **not** copied, but **symlinks pointing inside the repo are followed during the copy** (per the [official docs](https://docs.claude.com/en/docs/claude-code/plugin-marketplaces)). So a single edit to `skills/datadog-log-parsing/SKILL.md` propagates to every scenario plugin that links it.

This layout follows the [official Claude Code plugin marketplace spec](https://docs.claude.com/en/docs/claude-code/plugin-marketplaces). The same skill files also work in Cursor when placed under a project's `.cursor/skills/` directory.

---

## Contributing

See [`CONTRIBUTING.md`](./CONTRIBUTING.md) for the full workflow. Short version:

1. Add (or update) the skill under `skills/<skill-name>/SKILL.md`.
2. Symlink it into one or more scenario plugins: `ln -s ../../../skills/<skill-name> plugins/<plugin-name>/skills/<skill-name>`.
3. If you need a brand-new scenario, `cp -R plugins/_template plugins/<new-scenario>` and edit `plugin.json`.
4. Register the scenario in `.claude-plugin/marketplace.json` (only if it's new).
5. Validate: `claude plugin validate .` (or `/plugin validate .`).
6. Open a PR.

---

## Guidelines

- **No secrets.** Never commit API keys, OAuth tokens, customer data, or private URLs. Read secrets from environment variables at runtime.
- **Public-safe content only.** Strip company-internal names, customer-specific notes, and personal config paths before publishing.
- **Document triggers clearly.** The SKILL.md frontmatter `description` field is the only thing the model sees when deciding to invoke the skill — list the verbs and phrases that should activate it.
- **Pin author and license.** Every `plugin.json` should set `author`, `license` (default `Apache-2.0`), and `keywords`.
- **One source of truth.** Edit skills only in `skills/`. Never duplicate a skill into a plugin folder — always symlink.
