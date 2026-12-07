# Git & GitHub Quick-Reference Cheat Sheet

> **MSP Tech Club - ASU** | Knowledge Shared, Knowledge Squared

---

## 1. Terminal Basics

| Command | Meaning | Example |
| :--- | :--- | :--- |
| `ls` | List files and folders in current directory | `ls` |
| `ls -l` | List items with detailed info (permissions, size, date) | `ls -l` |
| `cd <dir>` | Change into another directory (`cd ..` goes up one level) | `cd Desktop` |
| `mkdir <name>` | Create a new folder | `mkdir project` |
| `touch <file>` | Create a new empty file | `touch index.html` |
| `rm <file>` | Remove a file permanently | `rm notes.txt` |
| `rm -r <dir>` | Remove a folder and everything inside it | `rm -r old-folder` |
| `clear` | Clear the terminal screen | `clear` |

---

## 2. Repository & Identity Setup

| Command | Meaning |
| :--- | :--- |
| `git config --global user.name "Your Name"` | Set your author name for all local repositories |
| `git config --global user.email "you@gmail.com"` | Set your email address for all local repositories |
| `git init` | Initialize a new local Git repository in the current folder |

---

## 3. Tracking Files & Commits (Local Workflow)

| Command | Meaning |
| :--- | :--- |
| `git status` | Check untracked, modified (red), and staged (green) files |
| `git add <file>` | Add a specific modified or new file to the Staging Area |
| `git add .` | Stage all modified and new files in the current directory |
| `git commit -m "message"` | Save staged changes as a permanent checkpoint with a description |
| `git log` | View full commit history (hash, author, date, message) |
| `git log --oneline` | View compact one-line-per-commit history with short hashes |

---

## 4. Ignoring Files (`.gitignore`)

Create a plain text file named `.gitignore` in the root folder of your project **before** staging files:

```gitignore
# Dependencies & packages
node_modules/

# Secret keys & environment variables
.env

# OS junk & log files
.DS_Store
*.log
```

---

## 5. Remote Repositories & GitHub

| Command | Meaning |
| :--- | :--- |
| `git clone <url>` | Download a remote repository from GitHub onto your machine |
| `git remote add origin <url>` | Link your local repo to a GitHub repo under the alias `origin` |
| `git branch -M main` | Rename the current default branch to `main` |
| `git push -u origin main` | Push local `main` commits to `origin` and set upstream tracking |
| `git pull` | Fetch and merge latest updates from the remote branch |

---

## 6. Branching & Merging

| Command | Meaning |
| :--- | :--- |
| `git branch` | List all local branches |
| `git branch <branch-name>` | Create a new branch from your current branch |
| `git checkout <branch-name>` | Switch to an existing branch |
| `git checkout -b <branch-name>` | Create a new branch and switch to it in one step |
| `git merge <branch-name>` | Merge `<branch-name>` into your current branch |

---

## 7. Reset vs. Revert (Undoing Mistakes)

| Command | When to Use | Effect on History |
| :--- | :--- | :--- |
| `git reset <commit-hash>` | Local mistakes **before** pushing | Moves branch pointer back; keeps file changes unstaged |
| `git reset --hard <commit-hash>` | Local mistakes **before** pushing | Moves branch pointer back and **discards** later commits/edits |
| `git revert <commit-hash>` | Shared/pushed commits on GitHub | Creates a **new undo commit**; preserves full team history |

---

## 8. Topics to Search Next

- `git rebase <branch>`: Reapply your commits cleanly on top of another branch.
- `git commit --amend`: Modify your most recent commit message or add forgotten staged files.
- `git stash`: Temporarily shelve uncommitted edits so you can switch branches cleanly.
