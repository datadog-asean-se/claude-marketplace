# Datadog ASEAN SE Claude Marketplace

Welcome to the unofficial Datadog ASEAN SE Claude Marketplace. This repository is a centralized hub for Claude Code plugins and skills developed by our regional SE team to automate workflows and enhance technical delivery.

## How to Use

To add this marketplace to your local Claude Code instance:

1. **Register the Marketplace:**
   ```bash
   /plugin marketplace add https://github.com/datadog-asean-se/claude-marketplace
   ```

2. **Install an SE Plugin:**
   Identify the nickname of the SE whose tool you want to use (e.g., `jekbao`):
   ```bash
   /plugin install [nickname]
   ```

---

## Contribution Rule: The Nickname Standard

To maintain clear ownership and prevent naming collisions, we follow one strict rule: **Your plugin folder must be named after your nickname.**

* **Correct:** `/jekbao/` (Top-level folder)
* **Correct:** `/nuttee/` (Top-level folder)
* **Incorrect:** `/my-plugin/` or `/plugins/jekbao/`

---

## Repository Structure

The repository uses a flat structure where each SE has their own dedicated workspace at the root:

```text
.
├── marketplace.json        # The global registry
├── jekbao/                 # Top-level plugin folder for jekbao
│   ├── plugin.json         # Manifest (ID, Name, Version)
│   └── skills/             # Your Claude logic/prompts
│       └── log-parser/
│           └── README.md   # Skill instructions
└── nuttee/                 # Top-level plugin folder for nuttee
    ├── plugin.json
    └── ...
```

---

## How to Contribute

### 1. Workspace Setup
* Fork this repository and clone it to your machine.
* Create a branch: `git checkout -b add-[nickname]-plugin`

### 2. Create Your Top-Level Folder
Create your folder directly in the root of the project:
```bash
mkdir -p [nickname]/skills/[your-skill-name]
```

### 3. Define the Manifest (plugin.json)
Create `[nickname]/plugin.json`. Ensure the `id` matches your folder name:
```json
{
  "id": "jekbao",
  "name": "jekbao's SE Toolkit",
  "version": "1.0.0",
  "description": "Custom Datadog automation for ASEAN SEs."
}
```

### 4. Create Your Skill
Inside `[nickname]/skills/[skill-name]/README.md`, define the instructions for Claude. This is what Claude reads to understand how to execute your automation.

### 5. Register in marketplace.json
Update the `marketplace.json` file in the root directory:
```json
{
  "plugins": [
    {
      "id": "jekbao",
      "path": "jekbao"
    },
    {
      "id": "nuttee",
      "path": "nuttee"
    }
  ]
}
```

### 6. Submit
* Commit: `git commit -m "feat: add [nickname] to marketplace"`
* Push and open a Pull Request.

---

## Guidelines
* **No Secrets:** Do not commit Datadog API keys or client secrets. Use environment variables.
* **Documentation:** Keep your Skill READMEs updated so other SEs know how to use your tools.
* **Testing:** Test your plugin locally with `/plugin install ./[nickname]` before submitting your PR.

