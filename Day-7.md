# Day 7 – Git Collaboration: Fetch, Pull, Push and Pull Requests

**Name:** Gurram Sai Vishruthi  
**Student ID:** STU-00038  
**Course:** B.Tech – Computer Science and Engineering  
**Internship Domain:** DevSecOps  
**Organization:** GIR Technologies  
**Date:** 9 December 2026  
**Topic:** Git Collaboration – Fetch, Pull, Push and Pull Requests

---

## 1. Overview

This session covered Git collaboration techniques used by developers to work together on shared projects. It explained how local repositories communicate with remote repositories using Git commands such as `fetch`, `pull`, and `push`.

The practical session used a repository named `git-demo` and demonstrated branch management with `main`, `dev`, `branch-A`, and `branch-B`. It also covered GitHub pull requests and the process of identifying and resolving merge conflicts.

## 2. Learning Objectives

- Understand the difference between local and remote repositories.
- Learn how to connect a local repository to GitHub.
- Understand the purpose of Git fetch, pull, and push.
- Learn how to publish local commits and branches.
- Understand the pull request workflow in GitHub.
- Perform branch merging and resolve merge conflicts.

## 3. Local and Remote Repositories

A **local repository** is the Git repository stored on our computer. A **remote repository** is hosted on an online platform such as GitHub and allows multiple developers to share and collaborate on the same project.

The default name commonly given to a remote repository is `origin`.

### Important Commands

| Command | Description |
|---|---|
| `git status` | Displays the current repository status. |
| `git remote -v` | Shows configured remote repository URLs. |
| `git remote add origin URL` | Connects the local repository to a remote repository. |
| `git remote set-url origin URL` | Updates the URL of an existing remote. |

To connect a local repository to GitHub:

```bash
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git remote -v
```

**Note:** Replace the URL with your own GitHub repository URL. If `origin` is already configured, use `git remote set-url` instead of adding it again.

## 4. Git Push

**Git push** is used to upload committed changes from a local repository to a remote repository.

### Steps to Push Changes

```bash
git status
git add .
git commit -m "Update project files"
git push origin main
```

### Pushing a New Branch

```bash
git switch -c feature-name
git add .
git commit -m "Add new feature"
git push -u origin feature-name
```

The `-u` option sets the upstream tracking branch. After this setup, we can generally use `git push` without specifying the remote and branch every time.

## 5. Git Fetch

**Git fetch** downloads the latest commits and branch information from a remote repository without automatically merging those changes into the current local branch.

### Commands

```bash
git fetch origin
git branch -r
git log --oneline --graph --all
```

### Key Points

- Downloads new information from the remote repository.
- Updates remote-tracking branches such as `origin/main`.
- Does not directly modify the current working files.
- Allows us to review remote changes before integrating them.

## 6. Git Pull

**Git pull** retrieves updates from a remote repository and integrates them into the current local branch.

It generally performs two operations: fetching remote changes and integrating them through merging or, depending on configuration, rebasing.

### Command

```bash
git switch main
git pull origin main
```

To explicitly use merge-based integration:

```bash
git pull --no-rebase origin main
```

### Difference Between Git Fetch and Git Pull

| Git Fetch | Git Pull |
|---|---|
| Downloads remote changes. | Downloads and integrates remote changes. |
| Does not merge automatically. | Integrates changes into the current branch. |
| Useful for inspecting updates. | Useful for updating the current branch. |
| Command: `git fetch origin` | Command: `git pull origin main` |

**Remember:** Fetch means download and inspect, whereas Pull means download and integrate.

## 7. Git Merge

**Git merge** combines changes from one branch into another branch. The branch currently checked out is the destination branch.

### Example: Merging dev into main

```bash
git switch main
git pull origin main
git merge dev
git status
git push origin main
```

### Types of Merge

#### Fast-Forward Merge

A fast-forward merge occurs when the destination branch has no new commits since the feature branch was created. Git simply moves the destination branch pointer forward.

#### ORT Merge Strategy

ORT stands for *Ostensibly Recursive's Twin*. It is the default strategy used by modern Git for ordinary two-branch merges. When branches have diverged, Git uses this strategy to combine their changes.

The practical session demonstrated Git displaying:

```text
Merge made by the 'ort' strategy.
```

## 8. GitHub Pull Requests

A **Pull Request (PR)** is a GitHub feature that allows developers to propose changes from one branch into another branch. It provides an opportunity to review code before merging it into the main project.

### Pull Request Workflow

1. Create a new feature branch from the base branch.
2. Make the required changes to project files.
3. Stage and commit the changes.
4. Push the feature branch to GitHub.
5. Open the repository on GitHub.
6. Select **Pull requests → New pull request**.
7. Choose the base branch (`main`) and compare branch (for example, `feature-update`).
8. Enter a suitable title and description.
9. Create the pull request.
10. Review the changes and address feedback.
11. Merge the pull request after approval and required checks.

### Commands Before Creating a Pull Request

```bash
git switch -c feature-update
git add .
git commit -m "Update project"
git push -u origin feature-update
```

After pushing the branch, open GitHub and create a pull request from `feature-update` into `main`.

### Benefits of Pull Requests

- Supports team collaboration.
- Allows code review before merging.
- Helps identify mistakes in code.
- Provides a platform for feedback and discussion.
- Maintains a record of proposed changes.

**Note:** A GitHub Pull Request and the `git pull` command are different concepts.

## 9. Practical Implementation – git-demo
