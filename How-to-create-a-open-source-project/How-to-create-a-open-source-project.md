# How to Create an Open Source Project on GitHub (Step-by-Step Guide)

Launching an open source project is more than just uploading code—it's about making your repository welcoming, easy to understand, and ready for contributors. This guide walks you through creating a repository, pushing it from VS Code, enabling community features, and configuring GitHub's Community Standards.

---

## Step 1: Create a New Repository on GitHub

1. Sign in to your GitHub account at [github.com](https://github.com).
2. Click the **`+`** icon in the top-right corner and select **New repository**.
3. Fill in the details:
   - **Repository name:** Choose a clear, descriptive name (e.g., `my-open-source-project`).
   - **Description:** Write a short, one-line summary of what your project does.
   - **Visibility:** Select **Public** so anyone on the internet can view, use, and contribute to your project.
4. Click **Create repository**.

---

## Step 2: Initialize and Push Your Project from VS Code Terminal

After creating the repository, GitHub shows you a list of commands. Open your project folder in **VS Code**, open the integrated terminal (`Ctrl + \`` or `Terminal -> New Terminal`), and run these commands one by one:

### 1. Initialize Git in your project folder

```bash
git init
```

- `git init` — Turns your current project folder into a Git repository by creating a hidden `.git` folder that tracks your file history.

### 2. Stage your files

```bash
git add README.md
```

*(Or use `git add .` to stage **all** files in your project folder.)*

- `git add` — Places your file(s) into the **staging area**, telling Git which changes you want to include in your first commit.
- `.` — Means "every file and subfolder in the current directory."

### 3. Create your first commit

```bash
git commit -m "first commit"
```

- `git commit` — Saves a permanent snapshot of your staged files in Git history.
- `-m "first commit"` — Stands for **message**. It attaches a short description to your snapshot.

### 4. Set the default branch name to `main`

```bash
git branch -M main
```

- `git branch` — Manages branches in your repository.
- `-M main` — Force-renames your current branch to `main` (the modern standard default branch name on GitHub).

### 5. Connect your local folder to GitHub (`origin`)

```bash
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git
```

- `git remote add` — Saves a shortcut name for your GitHub repository URL.
- `origin` — The standard nickname for your own repository on GitHub.
- `https://github.com/...` — Your repository's HTTPS URL copied from GitHub.

### 6. Push your code to GitHub

```bash
git push -u origin main
```

- `git push` — Uploads your local commits to GitHub.
- `-u` — Short for `--set-upstream`. It links your local `main` branch to GitHub's `main` branch so future pushes only require `git push`.
- `origin main` — Pushes your commits to the `main` branch on `origin`.

---

## Step 3: Enable Repository Features (Discussions & Sponsorships)

Make it easy for users to talk about your project and support your work:

1. Open your repository on GitHub and click **Settings** in the top navigation bar.
2. Scroll down to the **Features** section:
   - **Discussions:**
     - Check the **Discussions** box to turn on GitHub Discussions.
     - Click **Set up discussions** (or go to the new **Discussions** tab) and start a welcome discussion so visitors can introduce themselves, ask questions, and share ideas.
   - **Sponsorships:**
     - Check the **Sponsorships** box if you want people to be able to sponsor your project.
     - Click **Set up sponsorship button**—GitHub will create a `.github/FUNDING.yml` template file where you can add your GitHub Sponsors username or other funding links, then commit it.

---

## Step 4: Set Up Community Standards (`Insights` -> `Community`)

GitHub provides a built-in checklist to make sure your project follows open source best practices:

1. Click **Insights** in the top navigation bar of your repository.
2. In the left sidebar, click **Community** (or **Community Standards**).
3. Review the checklist and add/enable every recommended item:
   - **Description:** Confirm your repo has a clear description.
   - **README:** Make sure `README.md` explains what the project does, how to install/use it, and how to get started.
   - **Code of Conduct (`CODE_OF_CONDUCT.md`):** Click **Add**, choose a standard template (like the *Contributor Covenant*), and commit it to set expectations for respectful behavior.
   - **Contributing (`CONTRIBUTING.md`):** Click **Add** to explain how others can report bugs, suggest features, and submit Pull Requests.
   - **License (`LICENSE`):** Click **Add**, pick an open source license (such as **MIT License** for permissive sharing), and commit it. Without a license, others legally cannot reuse your code.
   - **Security Policy (`SECURITY.md`):** Click **Add** to tell users how to responsibly report security vulnerabilities privately.
   - **Issue Templates (`.github/ISSUE_TEMPLATE/`):** Go to **Settings -> General -> Features -> Issues -> Set up templates** to add structured **Bug report** and **Feature request** templates.
   - **Pull Request Template (`.github/PULL_REQUEST_TEMPLATE.md`):** Add a template file so contributors know what details to include when opening a Pull Request.

---

## Step 5: Add a Social Preview Image

When someone shares your repository link on LinkedIn, X/Twitter, or Discord, GitHub displays a preview card:

1. Go to **Settings** -> **General**.
2. Scroll to **Social preview**.
3. Click **Edit** -> **Upload an image...** and upload a clean banner image (recommended size: **1280 × 640 px**).

---

## Step 6: Customize the "About" Section

The **About** box on the right side of your repository's main **Code** page is the first thing visitors see:

1. Go to the **Code** tab of your repository.
2. In the right sidebar, click the **gear icon (⚙️)** next to **About**.
3. Customize:
   - **Description:** A concise summary of your project.
   - **Website:** Link to your live demo, documentation, or project site (if any).
   - **Topics:** Add relevant tags (e.g., `open-source`, `starter-kit`, `github`, `beginner-friendly`) so people searching GitHub can discover your repository.
4. Click **Save changes**.

---

## Step 7: Set Up Classic Branch Protection Rules (`Settings` -> `Branches`)

Branch protection rules prevent accidental direct pushes to your `main` branch and ensure every change is reviewed and tested before merging.

1. Open your repository on GitHub and click **Settings** in the top navigation bar.
2. In the left sidebar (under **Code and automation**), click **Branches**.
3. Click **Add branch protection rule** (or **Add classic branch protection rule**).
4. In **Branch name pattern**, enter:
   ```text
   main
   ```
5. Enable the following rules to protect your `main` branch:
   - **Require a pull request before merging:** Ensures all commits must be made to a separate (non-protected) branch and submitted via a Pull Request before they can be merged into `main`.
     - **Require approvals:** Requires a chosen number of approving reviews (and no unresolved change requests) before a PR can be merged.
     - **Dismiss stale pull request approvals when new commits are pushed:** Automatically clears previous approvals whenever new reviewable commits are pushed to the PR, so new changes must be re-reviewed.
     - **Require review from Code Owners:** Requires approval from designated code owners (defined in a `CODEOWNERS` file) when a PR modifies their files.
     - **Require approval of the most recent reviewable push:** Requires the latest push to be approved by someone *other* than the person who pushed it.
   - **Require status checks to pass before merging:** Requires selected automated checks (such as CI tests or linters) to pass before merging into `main`.
     - **Require branches to be up to date before merging:** Ensures the PR branch has been tested with the latest `main` code before merging *(takes effect once at least one status check is selected)*.
   - **Require conversation resolution before merging:** Requires all review comment threads on the code to be marked as resolved before the PR can be merged.
   - **Require linear history:** Prevents merge commits from being pushed to `main`, keeping your commit history clean (using squash or rebase merges).
   - **Require deployments to succeed before merging:** Requires selected deployment environments to succeed before merging *(only applies once deployment environments are configured in your repository)*.
6. Scroll down and click **Create** (or **Save changes**).

---

## Reference Video

For a complete visual walkthrough of creating and configuring an open source project on GitHub, watch:

- [How To Start An Open Source Project On GitHub? #opensource #github](https://www.youtube.com/watch?v=eNDuqcrLTLs)

---

## Quick Command Cheat Sheet

| Command | What It Does |
| :--- | :--- |
| `git init` | Initializes a new local Git repository in your folder. |
| `git add README.md` / `git add .` | Stages `README.md` or all files for your commit. |
| `git commit -m "first commit"` | Saves a snapshot of your staged files with a message. |
| `git branch -M main` | Renames your current branch to `main`. |
| `git remote add origin <url>` | Links your local repository to your GitHub repository. |
| `git push -u origin main` | Uploads your commits to GitHub and links the `main` branch. |
