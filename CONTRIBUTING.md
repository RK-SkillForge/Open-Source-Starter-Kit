# Contributing to <PROJECT_NAME>

Thank you for your interest in contributing! We welcome contributions of all kinds—bug reports, feature ideas, documentation improvements, and code changes.

## Ways to Contribute

- **Report a Bug:** Open an issue with clear steps to reproduce the problem.
- **Suggest a Feature:** Open an issue describing the idea and why it would be helpful.
- **Improve Documentation:** Fix typos, clarify instructions, or add helpful examples.
- **Submit Code:** Pick an open issue (look for `good first issue` or `help wanted` labels) and open a Pull Request.

---

## How to Submit a Pull Request

1. **Fork the repository** on GitHub by clicking the **Fork** button.
2. **Clone your fork** to your local computer:
   ```bash
   git clone https://github.com/<YOUR-USERNAME>/<REPO-NAME>.git
   cd <REPO-NAME>
   ```
3. **Add the original repository as `upstream`** to stay up to date:
   ```bash
   git remote add upstream https://github.com/<OWNER>/<REPO-NAME>.git
   ```
4. **Create a new branch** for your change (never commit directly to `main`):
   ```bash
   git checkout -b <short-descriptive-branch-name>
   ```
5. **Make your changes** and test them thoroughly.
6. **Stage and commit** your changes with a clear commit message:
   ```bash
   git add .
   git commit -m "Describe what you changed"
   ```
7. **Sync with `upstream`** before pushing (to avoid conflicts):
   ```bash
   git fetch upstream
   git merge upstream/main
   ```
8. **Push your branch** to your fork:
   ```bash
   git push -u origin <short-descriptive-branch-name>
   ```
9. **Open a Pull Request** on GitHub targeting the `main` branch:
   - Explain what your PR changes and why.
   - Link any related issue (for example, `Fixes #123`).

---

## Pull Request Guidelines

- Keep Pull Requests focused on a single bug fix, feature, or documentation update.
- Follow the existing style and structure of the project.
- Make sure all status checks pass and resolve any review comments before merging.

---

## Code of Conduct & Questions

Please be respectful and follow our [Code of Conduct](./CODE_OF_CONDUCT.md) in all interactions.

If you have questions, feel free to start a thread in **Discussions** or open an **Issue**.
