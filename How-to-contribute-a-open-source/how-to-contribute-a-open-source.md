# How to Contribute to an Open Source Project (Beginner's Step-by-Step Guide)

Contributing to open source is a great way to learn, build real-world experience, and help the developer community. You don't need to be an expert to start—fixing typos, improving documentation, reporting bugs, or solving small issues are all valuable contributions.

This guide walks you through the entire process from start to finish, with **every command explained in plain English**.

---

## Prerequisites & One-Time Setup

Before you start, make sure you have:
1. A free **GitHub account** ([github.com](https://github.com)).
2. **Git** installed on your computer ([git-scm.com](https://git-scm.com)).
3. A code editor (such as VS Code).

### Check if Git is installed

Open your terminal (Command Prompt, PowerShell, or Terminal) and run:

```bash
git --version
```

- **What this does:** Prints the installed version of Git (for example, `git version 2.45.0`). If you get an error saying `git` is not recognized, install Git first and restart your terminal.

### Tell Git who you are (One-Time Setup)

Git attaches your name and email to every change you save. Run these two commands once on your computer (replace the example values with your own):

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

- `git config` — Changes Git's settings.
- `--global` — Applies this setting to **all** Git projects on your computer (so you don't have to set it again for each project).
- `user.name` / `user.email` — Sets the author name and email attached to your commits. Use the same email linked to your GitHub account.

---

## Step 1: Find a Project and Pick an Issue

1. Browse GitHub for a project you use or find interesting.
2. Click the **Issues** tab in the repository.
3. Look for labels like **`good first issue`**, **`beginner-friendly`**, or **`help wanted`**.
4. Read the project's **`README.md`** and **`CONTRIBUTING.md`** files carefully—they explain the project's rules, coding style, and how to run tests.
5. Leave a short comment on the issue (e.g., *"Hi! I'd like to work on this issue. Could you assign it to me?"*) so two people don't work on the same thing at once.

---

## Step 2: Fork the Repository

You cannot directly edit someone else's repository on GitHub. Instead, you make your own personal copy of it on GitHub called a **Fork**.

1. Go to the project's GitHub page.
2. Click the **Fork** button in the top-right corner.
3. Click **Create fork**.

Now you have your own copy at `https://github.com/YOUR-USERNAME/PROJECT-NAME`.

---

## Step 3: Clone Your Fork to Your Computer

Next, download your forked copy from GitHub to your local computer so you can edit the files.

1. On **your** forked repository page on GitHub, click the green **`<> Code`** button and copy the HTTPS URL.
2. Run:

```bash
git clone https://github.com/YOUR-USERNAME/PROJECT-NAME.git
```

- `git clone` — Downloads a complete copy of a repository (all files and its Git history) from GitHub to a new folder on your computer.
- `https://github.com/...` — The web address of **your fork** (not the original project).

3. Move your terminal inside the newly downloaded project folder:

```bash
cd PROJECT-NAME
```

- `cd` — Stands for **Change Directory**. It moves your terminal into the `PROJECT-NAME` folder so that the next Git commands run inside that project.

---

## Step 4: Connect to the Original Repository (`upstream`)

Right now, your local folder only knows about **your fork** (which Git automatically names `origin`). To get future updates from the **original project**, add it as a second remote connection called `upstream`.

```bash
git remote add upstream https://github.com/ORIGINAL-OWNER/PROJECT-NAME.git
```

- `git remote add` — Saves a shortcut name for a repository URL so you don't have to type the full URL every time.
- `upstream` — The standard nickname for the **original** repository you forked from.
- `https://github.com/ORIGINAL-OWNER/...` — The URL of the original project.

Verify your connections:

```bash
git remote -v
```

- `git remote -v` — Lists all saved remote connections (`-v` stands for *verbose*, meaning it shows the full URLs). You should see `origin` (your fork) and `upstream` (the original project).

---

## Step 5: Create a New Branch

**Never make changes directly on the `main` branch.** Creating a separate branch keeps your changes isolated and makes it easy to work on multiple fixes cleanly.

```bash
git checkout -b fix-readme-typo
```

*(Note: Newer versions of Git also support `git switch -c fix-readme-typo`, which does the exact same thing.)*

- `git checkout -b` — Creates a new branch and immediately switches you into it.
  - `-b` stands for **branch** (create a new one).
- `fix-readme-typo` — The name of your new branch. Pick a short, descriptive name using hyphens (for example: `add-login-validation` or `docs-update-setup`).

---

## Step 6: Make Your Changes and Check Them

Open the project in your code editor, make your edits, and test them to make sure everything works.

When you're done editing, check what files you changed:

```bash
git status
```

- `git status` — Shows which branch you are on, which files have been modified or created, and which changes are ready to be saved. It does not change anything—it's safe to run anytime.

To inspect the exact lines you added or removed:

```bash
git diff
```

- `git diff` — Shows line-by-line differences between your edited files and the last saved version (`+` for added lines, `-` for removed lines).

---

## Step 7: Stage and Commit Your Changes

Saving your work in Git takes two steps: **staging** (choosing which changes to include) and **committing** (saving a permanent snapshot with a message).

### 1. Stage your changes

To stage a specific file:

```bash
git add path/to/your-file.md
```

Or, to stage **all** modified and new files in your project:

```bash
git add .
```

- `git add` — Places your changes into the **staging area** (a waiting room for changes you want to save in your next commit).
- `.` — Means "everything in the current folder and its subfolders."

### 2. Commit your changes

```bash
git commit -m "Fix typo in installation instructions"
```

- `git commit` — Saves a snapshot of everything in the staging area to your local branch history.
- `-m "..."` — Stands for **message**. Always write a short, clear description of *what* you changed so maintainers can understand it easily.

---

## Step 8: Sync With the Original Project (If Needed)

While you were working, other contributors might have added new changes to the original repository. Syncing before you upload prevents conflicts.

```bash
git fetch upstream
```

- `git fetch upstream` — Downloads the latest updates from the original repository (`upstream`) without changing your local files yet.

```bash
git merge upstream/main
```

- `git merge upstream/main` — Combines the latest changes from the original project's `main` branch into your current branch. *(Note: If the project uses `master` instead of `main`, use `upstream/master`.)*

If Git reports a **merge conflict**, open the marked file(s) in your editor, choose which lines to keep, save the file, and run `git add .` followed by `git commit -m "Resolve merge conflict"`.

---

## Step 9: Push Your Branch to GitHub

Now upload your new branch and commits from your computer up to **your fork** on GitHub:

```bash
git push -u origin fix-readme-typo
```

- `git push` — Uploads your local commits to a remote repository on GitHub.
- `-u` — Short for `--set-upstream`. It links your local branch to the remote branch on GitHub so next time you can just type `git push`.
- `origin` — Your forked repository on GitHub.
- `fix-readme-typo` — The name of the branch you are uploading.

---

## Step 10: Open a Pull Request (PR)

A **Pull Request (PR)** is how you ask the project maintainers to review your changes and merge them into the original project.

1. Go to **your fork** on GitHub (`https://github.com/YOUR-USERNAME/PROJECT-NAME`).
2. You will usually see a yellow banner saying **"Compare & pull request"**—click it!
3. Make sure the base repository is the **original project** (`main`) and the compare branch is **your fork** (`fix-readme-typo`).
4. Write a clear **Title** and **Description** explaining:
   - What you changed and why.
   - If you fixed an existing issue, write `Fixes #123` (replace `123` with the issue number) so GitHub automatically links and closes the issue when your PR is merged.
5. Click **Create pull request**.

### What happens next?
Maintainers will review your code. If they ask for changes:
1. Make the requested edits on your computer (on the **same branch**).
2. Run `git add .`
3. Run `git commit -m "Address review feedback"`
4. Run `git push` (your Pull Request will update automatically!).

Once approved, the maintainer will merge your Pull Request—congratulations, you're officially an open source contributor!

---

## Quick Command Cheat Sheet

| Command | What It Does |
| :--- | :--- |
| `git --version` | Checks if Git is installed and shows its version. |
| `git config --global user.name "Name"` | Sets your author name for all Git projects. |
| `git config --global user.email "Email"` | Sets your author email for all Git projects. |
| `git clone <url>` | Downloads a repository from GitHub to your computer. |
| `cd <folder>` | Moves your terminal into the project folder. |
| `git remote add upstream <url>` | Connects your local copy to the original repository. |
| `git remote -v` | Lists all connected remote repositories and their URLs. |
| `git checkout -b <branch-name>` | Creates a new branch and switches to it. |
| `git status` | Shows which files are modified or staged. |
| `git diff` | Shows the exact line-by-line changes you made. |
| `git add <file>` / `git add .` | Stages specific file(s) or all changes for commit. |
| `git commit -m "message"` | Saves a snapshot of your staged changes with a message. |
| `git fetch upstream` | Downloads recent updates from the original repository. |
| `git merge upstream/main` | Merges the original repo's `main` branch into yours. |
| `git push -u origin <branch-name>` | Uploads your branch and commits to your GitHub fork. |
