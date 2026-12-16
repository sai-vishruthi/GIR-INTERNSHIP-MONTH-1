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


The practical session was performed using a Git repository named `git-demo`. Different Git commands were used to create branches, commit changes, merge branches, and resolve merge conflicts.

### Step 1 – Check Repository Status and Branches

First, open the Git Bash terminal and navigate to the project directory.

```bash
cd ~/OneDrive/Desktop/git-demo
```

Check the repository status, current branch, remote details, and commit history.

```bash
git status
git branch
git remote -v
git log --oneline
```

Switch to the `main` branch:

```bash
git switch main
```

### Step 2 – Merge dev into main

Check the latest commit history:

```bash
git log --oneline
```

Merge the `dev` branch into `main`:

```bash
git merge dev
```

If Git displays `Already up to date`, it means the `main` branch already contains all the changes from `dev`.

### Step 3 – Create a Feature Branch

Create a new branch named `feature`:

```bash
git branch feature
git switch feature
```

Create the first feature file:

```bash
echo "Feature File branch 1" > feat1.txt
git status
git add feat1.txt
git commit -m "Create feat1 file"
```

Create the second feature file:

```bash
echo "Feature File 2" > feat2.txt
ls
git status
git add feat2.txt
git commit -m "Create feat2 file"
```

Check the commit history:

```bash
git log --oneline
```

### Step 4 – Add Changes to the main Branch

Switch back to the `main` branch:

```bash
git switch main
```

List the project files:

```bash
ls
```

Create a sample file if it does not already exist:

```bash
echo "This is a sample file" > file.txt
echo "This is Line 2" >> file.txt
```

Display the file contents:

```bash
cat file.txt
```

Add another line:

```bash
echo "This is Latest change" >> file.txt
cat file.txt
```

Check the repository status:

```bash
git status
```

Stage and commit the changes:

```bash
git add file.txt
git commit -m "Add new line to file"
```

### Step 5 – Perform ORT Merge

Check the available branches:

```bash
git branch
git log --oneline
```

Merge the `feature` branch into `main`:

```bash
git merge feature
```

**Expected Output:**

```text
Merge made by the 'ort' strategy.
feat1.txt | 1 +
feat2.txt | 1 +
2 files changed, 2 insertions(+)
```

The ORT strategy combines the changes from the feature branch into the main branch.

### Step 6 – Verify Merge History

Display the commit history:

```bash
git log --oneline
```

Check all local and remote-tracking branches:

```bash
git branch -a
```

Delete the feature branch after successful merging:

```bash
git branch -d feature
```

Verify the branches again:

```bash
git branch -a
```

The feature branch is deleted locally, but its merged changes remain in `main`.

### Step 7 – Push Changes to GitHub

Push the updated `main` branch to the remote repository:

```bash
git push -u origin main
```

This uploads the local commits to the GitHub repository and sets the upstream tracking branch.

### Step 8 – Create branch-A and branch-B

Create two branches from the `main` branch:

```bash
git switch main
git branch branch-A
git branch branch-B
```

Switch to the first branch:

```bash
git switch branch-A
```

Check the project files:

```bash
ls
git status
```

Both branches start from the same base commit, allowing separate changes to be made for conflict demonstration.

### Step 9 – Make Changes in branch-A

Create or update a shared file named `greetings.txt`:

```bash
echo "Hello from branch A" > greetings.txt
```

Check the changes:

```bash
git status
cat greetings.txt
```

Stage and commit the file:

```bash
git add greetings.txt
git commit -m "Update greeting from branch A"
```

### Step 10 – Make Changes in branch-B

Switch to the second branch:

```bash
git switch branch-B
```

Make a different change to the same file:

```bash
echo "Hello from branch B" > greetings.txt
```

Stage and commit the changes:

```bash
git status
git add greetings.txt
git commit -m "Update greeting from branch B"
```

Both branches now contain different versions of the same file.

### Step 11 – Create a Merge Conflict

Try merging `branch-A` into `branch-B`:

```bash
git merge branch-A
```

Since both branches modified the same line differently, Git may report a merge conflict.

Check the repository status:

```bash
git status
```

Git identifies the file that needs conflict resolution.

### Step 12 – Resolve the Merge Conflict

Open `greetings.txt` in VS Code or another text editor.

The conflicting content may look like this:

```text
<<<<<<< HEAD
Hello from branch B
=======
Hello from branch A
>>>>>>> branch-A
```

Review both versions and decide the final content.

For example, update the file to:

```text
Hello from branch A and branch B
```

Save the file after removing all conflict markers.

Stage the resolved file:

```bash
git add greetings.txt
```

Check the status:

```bash
git status
```

Complete the merge:

```bash
git commit -m "Resolve merge conflict between branch A and B"
```

### Step 13 – Verify the Final Commit History

Display the commit history:

```bash
git log --oneline --graph --decorate --all
```

Check all branches:

```bash
git branch -a
```

Check the final repository status:

```bash
git status
```

This confirms the merge history and the completion of the conflict-resolution process.

### Step 14 – Delete Unnecessary Local Branches

After completing the practical exercise, switch to `main`:

```bash
git switch main
```

Delete the temporary branches if they are no longer required:

```bash
git branch -d branch-A
git branch -d branch-B
```

Check the remaining branches:

```bash
git branch -a
```

**Note:** Delete branches only after confirming that their required changes have been merged and you no longer need them.

## 10. Key Learnings

- Learned how to check repository status and branch information.
- Practiced creating and switching between feature branches.
- Understood how to commit changes in different branches.
- Learned how to merge feature branches into the main branch.
- Understood the ORT merge strategy.
- Practiced pushing local changes to GitHub.
- Learned how to create separate branches for collaboration.
- Understood how merge conflicts occur when different branches modify the same lines.
- Practiced resolving conflicts and completing merge commits.
- Learned how to verify commit history and delete unnecessary branches.

## 11. Conclusion

This practical session provided hands-on experience with Git collaboration and branch management. It helped in understanding how developers work with local and remote repositories, create feature branches, commit changes, and merge different branches.

The exercises also demonstrated how merge conflicts occur and how to resolve them manually. These Git concepts are essential for collaborative software development and DevSecOps workflows.
