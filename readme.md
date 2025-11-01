Here’s a clean, professional **`README.md`** version of your Git command guide — formatted for GitHub or any code editor (VS Code, etc.) with headers, emoji sections, and code blocks for easy reading:

---

````markdown
# 🧠 Git Command Guide for Beginners

A concise, professional reference of essential Git commands — each with a one-line explanation of what it does.

---

## 🧩 Setup & Configuration

```bash
git config --global user.name "Your Name"      # Sets your global username for commits
git config --global user.email "you@example.com"  # Sets your global email address for commits
git config --list                              # Displays all Git configuration settings
git help                                       # Shows help for Git commands
````

---

## 📂 Starting a Repository

```bash
git init                                       # Initializes a new Git repository in the current folder
git clone <url>                                # Clones an existing repository from a remote source
```

---

## 📄 Basic Workflow

```bash
git status                                     # Shows the current status of your files
git add <file>                                 # Stages a specific file for the next commit
git add .                                      # Stages all changes in the current directory
git commit -m "message"                        # Commits staged changes with a message
git log                                        # Displays a history of commits in the current branch
git show <commit_id>                           # Shows details of a specific commit
```

---

## 🔁 Branching & Merging

```bash
git branch                                     # Lists all branches in your repository
git branch <branch_name>                       # Creates a new branch
git checkout <branch_name>                     # Switches to another branch
git checkout -b <branch_name>                  # Creates and switches to a new branch
git merge <branch_name>                        # Merges another branch into your current branch
git branch -d <branch_name>                    # Deletes a branch
```

---

## 🌍 Remote Repositories

```bash
git remote add origin <url>                    # Connects your local repo to a remote (like GitHub)
git remote -v                                  # Lists all configured remotes
git push origin <branch>                       # Uploads your branch commits to the remote repository
git push -u origin <branch>                    # Pushes and sets upstream (default remote for future pushes)
git pull                                       # Fetches and merges changes from remote into local branch
git fetch                                      # Downloads commits and branches without merging
```

---

## 🔧 Undoing Changes

```bash
git restore <file>                             # Discards unstaged changes in a file
git reset <file>                               # Unstages a staged file but keeps changes
git reset --hard                               # Removes all local changes and resets to the last commit
git revert <commit_id>                         # Creates a new commit that undoes changes from a previous commit
```

---

## 🧹 Cleaning & Inspection

```bash
git diff                                       # Shows differences between working directory and staged files
git diff --staged                              # Shows differences between staged files and last commit
git clean -n                                   # Previews which untracked files would be removed
git clean -f                                   # Deletes untracked files from the working directory
```

---

## 🧭 Tagging

```bash
git tag                                        # Lists all tags (used for marking release versions)
git tag <tag_name>                             # Creates a lightweight tag
git push origin <tag_name>                     # Pushes a tag to the remote repository
```

---

## 📜 Stashing

```bash
git stash                                      # Temporarily saves uncommitted changes
git stash list                                 # Shows all saved stashes
git stash apply                                # Reapplies the most recent stash
git stash drop                                 # Deletes the most recent stash
```

---

## 🧱 Advanced Essentials

```bash
git log --oneline --graph --all                # Shows a compact, visual commit history
git blame <file>                               # Shows who last modified each line in a file
git reflog                                     # Shows all recent actions (commits, checkouts, resets, etc.)
```

---

### 📘 Notes

* Always commit small, logical chunks of work.
* Use meaningful commit messages.
* Regularly pull before pushing to avoid conflicts.
* Create branches for each new feature or fix.

---

⭐ **Pro Tip:** Practice these commands daily — Git becomes natural only with usage!

```

