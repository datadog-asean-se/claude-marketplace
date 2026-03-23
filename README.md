# claude-marketplace
Unofficial claude marketplace from Datadog ASEAN SE for prospects and customers to use.

This `README.md` is designed to be clear, professional, and easy for your team to follow. It emphasizes the specific naming convention you requested to ensure the repository stays organized as it grows.

---

# SE Plugin Ecosystem 🚀

Welcome to the Sales Engineering Plugin Repository! This project serves as a centralized hub for all custom tools, scripts, and extensions developed by our SE team to streamline demos, automate workflows, and solve technical hurdles.

## Contribution Rule: The "Nickname" Standard

To maintain clarity and ownership, every plugin contributed must follow a strict naming convention. **Your plugin directory must start with your username or nickname.**

* **Format:** `[nickname]-[plugin-name]` or simply `[nickname]`
* **Example 1:** `jekbao-data-generator`
* **Example 2:** `nuttee-slack-bot`

---

## How to Contribute

Follow these steps to add your plugin to the ecosystem:

### 1. Setup
* **Fork** this repository to your own account.
* **Clone** your fork locally:
    ```bash
    git clone https://github.com/your-org/se-plugins.git
    ```
* **Create a branch** for your plugin:
    ```bash
    git checkout -b feature/add-plugin-[nickname]
    ```

### 2. Create Your Plugin
Navigate to the `/plugins` directory and create your folder using the naming convention:

```text
/plugins
  ├── jekbao-auth-helper/
  │   ├── index.js
  │   └── README.md
  └── nuttee-validator/
      ├── main.py
      └── README.md
```

### 3. Documentation
Each plugin folder **must** contain its own `README.md` explaining:
* What the plugin does.
* Required dependencies (e.g., `requirements.txt` or `package.json`).
* How to run/install it.

### 4. Submit Your Changes
* Stage and commit your files:
    ```bash
    git add .
    git commit -m "feat: add [nickname] plugin"
    ```
* Push to your fork:
    ```bash
    git push origin feature/add-plugin-[nickname]
    ```
* Open a **Pull Request** (PR) against the `main` branch of this repository.

---

## Best Practices
* **Keep it Modular:** Ensure your plugin doesn't break others.
* **Security First:** Never hardcode API keys or credentials. Use environment variables (`.env`).
* **Lightweight:** Avoid committing large binary files or `node_modules` folders.

## 🆘 Support
If you have questions about the architecture or need help with a PR, reach out in the **#sgse2** Slack channel or tag a maintainer in your Pull Request.
