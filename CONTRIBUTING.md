# 🤝 Contributing to Future Vault

Thank you for wanting to leave your mark in **Future Vault**! Every snippet, script, and note preserved here becomes part of a living digital time capsule for future generations of developers.

---

## 📂 Required Directory Structure

Please place your contribution inside the current year's folder following this exact structure:

```text
vault/
└── <year>/                          # e.g., 2026
    └── <first-letter>/              # Lowercase first letter of your username (or 0-9 if starting with a digit)
        └── <your-github-username>/  # Exact GitHub username (e.g., rhdevid)
            └── <repo-name>/         # Name of your project or snippet folder
                ├── <code-file>      # Any programming language!
                └── NOTE.md          # Optional: Story or explanation for future readers
```

> **Tip:** Don't worry if you accidentally misplace your folder—our **Future Vault Bot** will automatically organize your path before merging!

---

## 🛠️ Step-by-Step Contribution Guide

1. **Fork** the [Future-Vault](https://github.com) repository.
2. **Create a new branch** (e.g., `add-capsule-yourusername`).
3. **Add your folder and files** under `vault/<year>/<first-letter>/<your-github-username>/<repo-name>/`.
4. **Commit your changes** with a clear message:
   ```bash
   git commit -m "Add capsule: <your-github-username>/<repo-name>"
   ```
5. **Open a Pull Request** targeting the `main` branch.
6. **Automated Review & Merge:** Our bot will validate your Pull Request (checking file size and rules) and automatically merge it so you officially become a **Future Vault Contributor**!

---

## ✅ Pull Request Checklist

Before submitting, make sure your contribution meets these rules:
- [ ] Total Pull Request size is **under 100 KB** (text, source code, and markdown only).
- [ ] You did **not** edit, move, or delete another user's capsule or core repository files (`README.md`, `LICENSE`, `.github/`).
- [ ] No sensitive data (API keys, passwords, tokens, `.env` files) or malicious code is included.
- [ ] Content is safe and respectful for readers of all ages.

---

## ⚖️ Licensing Note

By submitting a Pull Request:
* Your **source code** is shared under the **MIT License** (`LICENSE`).
* Your **notes/stories (`NOTE.md`)** are dedicated to the public domain under **CC0 1.0 Universal** (`LICENSE-CC0`).
