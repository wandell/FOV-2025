---
name: git-workflow
description: Manage git branches, commits, pushing, pull requests, and automatic post-merge cleanup for FOV-2025. Use whenever preparing, committing, or pushing changes, creating branches, opening or merging pull requests on GitHub, or starting a new task after a PR has merged.
---

# FOV-2025 Git and Pull Request Workflow

## Core Principle: Never Push Directly to `main`

All commits to the codebase must enter `main` via a **pull request (PR)** on GitHub (<https://github.com/wandell/FOV-2025>), never via a direct `git push origin main`. This guarantees:
- Every change is reviewed on GitHub before landing.
- Automated CI (`.github/workflows/ci.yml`) validates citations, Quarto HTML rendering, and internal link integrity before merging.
- Git history remains clean, traceable, and revertible.

## Step-by-Step Workflow

### 1. Start from an Up-to-Date `main`
Always ensure your local `main` is fresh before branching:
```bash
git checkout main
git pull origin main
```

### 2. Create a Feature Branch
Create a descriptive branch for the task:
```bash
git checkout -b <branch-name>
```
Naming conventions:
- `dev-<topic>` or `feat-<topic>` for content, chapters, figures, or feature additions (e.g., `feat-color-figs`, `dev-retina-update`)
- `fix-<topic>` for corrections, broken links, errata, or formatting fixes (e.g., `fix-bib-links`, `fix-callout-syntax`)
- `refactor-<topic>` for prose revisions, chapter re-organization, or asset restructuring

### 3. Stage and Commit Changes
Keep commits focused and coherent. Inspect changes before staging:
```bash
git status
git diff
git add <target-files>
git commit -m "type(scope): concise description"
```
Rules for commits:
- Do not commit generated build outputs (`_book/`, `.quarto/`, `.html.md` debug files) or OS cruft (`.DS_Store`).
- Verify with `git status` that only intended files are staged.

### 4. Push Feature Branch to GitHub
Push the branch and set upstream:
```bash
git push -u origin <branch-name>
```

### 5. Open a Pull Request on GitHub
Open the PR in the browser using the GitHub CLI:
```bash
gh pr create --web
```
If running non-interactively or web opening is unavailable:
```bash
gh pr create --title "Short PR Title" --body "Summary of changes" --base main
```
Always provide the user with the direct URL to the PR on GitHub (`https://github.com/wandell/FOV-2025/pull/...`) so it can be reviewed on GitHub.

### 6. Review and CI Verification
- The GitHub Actions `CI` workflow (`.github/workflows/ci.yml`) automatically triggers on the PR:
  - Runs `python3 scripts/check_citations.py`.
  - Renders the HTML book (`quarto render --to html`).
  - Runs `python3 scripts/check_internal_links.py _book`.
- Review the PR diff and CI check results on GitHub before merging.

### 7. Merge on GitHub and Sync Locally (Automatic Post-Merge Cleanup)
- Complete the merge on GitHub or via `gh pr merge`.
- Immediately after a PR merges — **or automatically before starting a new task whenever the workspace is still on a non-`main` branch** — run the post-merge cleanup script:
```bash
scripts/git_post_merge_cleanup.sh
```
This script safely:
1. Runs `git fetch --prune origin`.
2. Checks if the current branch is merged into `origin/main` (via git ancestry or `gh pr view` for squash merges).
3. If merged and the working tree is clean, switches to `main`, fast-forward pulls `origin/main`, and deletes the merged local branch.
4. Prunes any other local branches already merged into `origin/main` (never deleting `main`, `gh-pages`, unmerged branches, or switching away from a dirty working tree).

If you prefer to run the steps manually:
```bash
git fetch --prune origin
git checkout main
git pull --ff-only origin main
git branch -d <branch-name>       # delete local feature branch
```

### 8. Pre-Task Check for Agents
When starting a new task in this repository:
- If the current branch is not `main` and the working tree is clean, check whether its PR has already been merged (by running `scripts/git_post_merge_cleanup.sh`).
- If it has been merged, automatically switch to `main`, pull the latest `origin/main`, and prune merged local branches before creating a fresh feature branch for the new task.
- If it has **not** been merged, stay on the branch or ask the user before switching.

## Prohibited Actions
Never push to `main` (including a bare `git push` while on `main`), commit directly to `main`, force-push `main`, or land book, chapter, or configuration changes without a PR. Each one bypasses the review and CI described above.
