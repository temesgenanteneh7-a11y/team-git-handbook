# Introduction to Software Engineering Practice

## 1. What Software Engineering Is
Software engineering is the disciplined application of engineering principles to design, build, test, and maintain reliable software systems. Unlike ad-hoc coding—where scripts are written quickly for a single task—software engineering emphasizes repeatability, clear documentation, version control, and long-term maintainability so multiple developers can work together safely over time.

## 2. Why Collaborative Version Control Matters
Modern software is almost never built alone. Using Git and GitHub allows a team to:
- **Track every change** with author metadata, timestamps, and commit messages.
- **Work in parallel** on isolated feature branches without overwriting each other's work.
- **Review code before merging** through Pull Requests, catching bugs and style issues early.
- **Recover cleanly** if an experiment breaks something or needs to be rolled back.

## 3. Core Workflow Used in This Handbook
1. **Clone the repository** so you have a local copy connected to `origin`.
2. **Create a feature branch** (`git switch -c feature/<topic>`) off `main`.
3. **Make small, atomic commits** with clear, imperative commit messages.
4. **Push your branch** (`git push -u origin feature/<topic>`) and open a Pull Request.
5. **Review and refine** based on peer and maintainer feedback.
6. **Merge into `main`**, pull the latest changes locally, and delete the finished branch.

## 4. Essential Starter Commands
| Command | Purpose |
| :--- | :--- |
| `git status` | Check which branch you are on and see modified/untracked files. |
| `git log --oneline` | View a compact summary of recent commits. |
| `git switch -c <branch>` | Create and switch to a new branch in one step. |
| `git add <file>` | Stage changes for the next commit snapshot. |
| `git commit -m "<msg>"` | Save staged changes to local repository history. |
| `git diff HEAD~1` | Inspect the exact line-by-line changes in the latest commit. |
| `git push -u origin <branch>` | Upload a new local branch to GitHub and link it to `origin`. |

## 5. Team Etiquette & Best Practices
- Keep pull requests focused on **one task or documentation page** at a time.
- Never commit broken work directly to `main`; always use a branch and PR.
- Write constructive review comments that explain *why* a change helps.
- Pull from `origin/main` regularly to stay in sync and reduce merge conflicts.

---
**Maintainer:** Temesgen Anteneh (ID: ETS1621/18) — Member 1
