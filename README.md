# MSP Tech Club - ASU | Git & GitHub Workshop

> **Knowledge Shared, Knowledge Squared**

Welcome to the official educational repository for the **MSP Tech Club - ASU** **Git & GitHub** workshop! Here you will find the complete session guide, command cheat sheet, and live demo starter files.

---

## Table of Contents

- [Overview & Session Goals](#overview--session-goals)
- [Speakers](#speakers)
- [Prerequisites & Git Installation](#prerequisites--git-installation)
- [Part 1: Terminal & Local Git Commands](#part-1-terminal--local-git-commands)
- [Part 2: GitHub, Branching, PRs & Teamwork](#part-2-github-branching-prs--teamwork)
- [Live Demos & Hands-On Labs Guide](#live-demos--hands-on-labs-guide)
- [Extra Learning Resources](#extra-learning-resources)

---

## Overview & Session Goals

This workshop takes you from zero experience in the command line to collaborating confidently with a team on GitHub. By the end of the session, you will be able to:

- Navigate folders and manage files from the Terminal.
- Understand Version Control Systems (Local, Centralized, and Distributed).
- Track changes through the **Working Directory**, **Staging Area**, and **Repository** checkpoints.
- Undo local mistakes safely with `git reset`.
- Connect a local repo to **GitHub**, configure `.gitignore`, and push code.
- Collaborate using **Branches**, **Pull Requests (PRs)**, **Merge Conflict** resolution, and team-safe **`git revert`**.

> **[View Presentation Slides](https://docs.google.com/presentation/d/14KodHIAqDn0DQ-AEpu0c0z7FesXe9WuC)**

> **[View Youtube Video](https://www.youtube.com/watch?v=Zv-JTSmXYd4)**

---

## Speakers

| Speaker | Role | Covered Sections |
| :--- | :--- | :--- |
| **Mostafa Medhat** | Technical Presenter | **Part 1:** Terminal Basics, Git Fundamentals, Tracking, Commits & Local `git reset` |
| **Ahmed Abd El-Latif** | Technical Presenter | **Part 2:** GitHub, Remotes, `.gitignore`, Branching, PRs, Conflicts & `git revert` |

---

## Prerequisites & Git Installation

Before running any commands on your laptop:

1. **Install Git:** Download and install Git for your OS from [git-scm.com/downloads](https://git-scm.com/downloads).
   - *Windows users:* This also installs **Git Bash**, which supports all Linux-style terminal commands (`ls`, `mkdir`, `touch`, `rm`, `clear`).
2. **Create a GitHub Account:** Sign up for free at [github.com](https://github.com).
3. **Verify Installation:** Open your terminal (or Git Bash) and run:
   ```bash
   git --version
   ```
4. **Configure Your Identity (once per machine):**
   ```bash
   git config --global user.name "Your Name"
   git config --global user.email "you@gmail.com"
   ```

---

## Part 1: Terminal & Local Git Commands

*Presented by **Mostafa Medhat***

1. **Terminal Basics:**
   - Syntax: `Command -Option Arguments`
   - Essential commands: `ls`, `ls -l`, `cd`, `mkdir`, `touch`, `rm`, `rm -r`, `clear`.
2. **Version Control Systems (VCS):**
   - **Local VCS:** Version database on a single machine.
   - **Centralized VCS:** Clients connect to one central server database.
   - **Distributed VCS (Git):** Every developer has a full copy of the project history locally.
3. **The 3-Zone Git Workflow:**
   - **Working Directory** (edit files) -> `git add` -> **Staging Area** (adjust the photo frame) -> `git commit -m "..."` -> **Repository** (save checkpoint).
4. **Local Undo (`git reset`):**
   - Rewinds local commit history back to a previous commit when changes have **not** been pushed yet (`git reset <commit-hash>` or `git reset --hard <commit-hash>`).

For every command and flag, see the full **[Git & GitHub Cheat Sheet](cheatsheet/git-github-cheatsheet.md)**.

---

## Part 2: GitHub, Branching, PRs & Teamwork

*Presented by **Ahmed Abd El-Latif***

1. **Remote Repositories & GitHub:**
   - Link local to remote via `origin`: `git remote add origin <url>` and push with `git push -u origin main`.
2. **Ignoring Unwanted Files (`.gitignore`):**
   - Place a `.gitignore` file in your project root to prevent dependencies (`node_modules/`), secret keys (`.env`), OS files (`.DS_Store`), and logs (`*.log`) from being tracked or pushed.
3. **Branching & Merging:**
   - Create isolated versions (`git branch <name>`, `git checkout -b <name>`), pull teammate updates (`git pull`), and merge finished work (`git merge <branch-name>`).
4. **Pull Requests (PRs) & Merge Conflicts:**
   - Open a PR on GitHub for team review before merging into `main`.
   - When two branches edit the same lines, resolve conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`), then `git add` and `git commit`.
5. **Safe Team Undo (`git revert`):**
   - On shared GitHub branches, undo a pushed commit safely by creating a new inverse commit (`git revert <commit-hash>`) without rewriting team history.

---

## Live Demos & Hands-On Labs Guide

Ready-to-use starter files for the projector live demos are inside [`live-demos/`](live-demos/):

| Demo / Lab | Folder / File | What It Covers |
| :--- | :--- | :--- |
| **Live Demo 1** | [`live-demos/demo-1-terminal/msp-workshop/`](live-demos/demo-1-terminal/msp-workshop/) | `cd`, `mkdir`, `touch`, `ls -l`, `rm`, `clear` using `notes.txt` & `index.html` |
| **Live Demo 2** | [`live-demos/demo-2-checkpoints/story.txt`](live-demos/demo-2-checkpoints/story.txt) | `git init`, `git status` (red vs. green), `"Add chapter 1"` / `"Add chapter 2"`, `git log`, local `git reset` |
| **Live Demo 3** | [`live-demos/demo-3-gitignore/`](live-demos/demo-3-gitignore/) | Ignoring `node_modules/`, `.env`, `.DS_Store` & `debug.log` while tracking `index.html` |
| **Live Demo 4** | [`live-demos/demo-4-conflict/config.txt`](live-demos/demo-4-conflict/config.txt) | Resolving a live merge conflict (`title = "MSP ASU"` vs `title = "MSP Tech Club - ASU"`) |
| **Live Demo 5** | [`live-demos/demo-5-revert/app-settings.txt`](live-demos/demo-5-revert/app-settings.txt) | Undoing a pushed commit safely on `main` using `git revert` |

---

## Extra Learning Resources

Explore these three Git topics next (from our **Topics to Search** slide):
- **Rebase** (`git rebase`) for linear commit histories
- **Amend** (`git commit --amend`) for editing your latest commit
- **Stash** (`git stash`) for temporarily shelving uncommitted work

Helpful documentation:
- **[View Presentation Slides](https://docs.google.com/presentation/d/14KodHIAqDn0DQ-AEpu0c0z7FesXe9WuC)**
- [Pro Git Book (Free Official Guide)](https://git-scm.com/book/en/v2)
- [GitHub Docs: Get Started](https://docs.github.com/en/get-started)
- [Learn Git Branching (Interactive Visual Sandbox)](https://learngitbranching.js.org/)
