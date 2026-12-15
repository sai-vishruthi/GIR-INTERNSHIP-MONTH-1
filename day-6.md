
# Day 6 – Git Branching & Merging

## Student and Internship Details

**Name:** Gurram Sai Vishruthi  
**Student ID:** STU-00038  
**Course:** B.Tech – Computer Science and Engineering  
**Internship Domain:** DevSecOps  
**Organization:** GIR Technologies  
**Date:** 8 December 2026  
**Topic:** Git Branching and Merging

### Topics Covered
- Introduction to Git Branching
- Creating and Managing Branches
- Switching Between Branches
- Git Merging
- Fast-Forward and Three-Way Merge
- ORT Merge Strategy
- Merge Conflict Resolution

---

## 1. What is a Git Branch?

A Git branch is a movable pointer to a commit. It allows developers to work on different features or changes without directly modifying the main branch.

For example:
- `main` – Contains the stable version of the project.
- `dev` – Used for development and testing before changes are added to the main branch.

### Why Are Branches Useful?

- **Parallel Development:** Multiple developers can work on different tasks simultaneously.
- **Isolation:** Developers can work on new features without affecting the main branch.
- **Safe Collaboration:** Changes can be reviewed before merging.
- **Experimentation:** Developers can test new ideas independently.

A branch does not create a complete copy of the repository. It is a lightweight pointer to a commit.

## 2. Important Git Branch Commands

| Command | Purpose |
|---|---|
| `git branch` | Lists all local branches |
| `git branch branch-name` | Creates a new branch |
| `git switch branch-name` | Switches to an existing branch |
| `git switch -c branch-name` | Creates and switches to a new branch |
| `git branch -m new-name` | Renames the current branch |
| `git branch -d branch-name` | Deletes a merged branch |
| `git branch -D branch-name` | Force-deletes a branch |

**Note:** The modern command `git switch` is used to switch between branches. The older `git checkout` command can also perform this operation.

## 3. Practical Session – Git Branching and Merging

In this practical session, a repository named `git-demo` was used to understand how to create branches, make changes, and merge development work into the main branch.

### Step 1 – Create or Open the Repository

Create a new directory and initialize it as a Git repository.

Commands:

```bash
mkdir git-demo
cd git-demo
git init
```

Rename the default branch to `main` if required:

```bash
git branch -M main
```

If the repository already exists on GitHub, clone it instead:

```bash
git clone <repository-url>
cd git-demo
```

**Note:** Use either the local repository setup or the cloning method, depending on your situation.

### Step 2 – Add a File and Create the Initial Commit

Create a README file:

```bash
echo "# Git Demo" > README.md
```

Check the repository status:

```bash
git status
```

Add the file to the staging area:

```bash
git add README.md
```

Create the initial commit:

```bash
git commit -m "Add initial README"
```

A commit records a snapshot of the staged changes. The `git status` command helps identify modified, staged, and untracked files.

### Step 3 – Create the Dev Branch

Create a new branch named `dev` and switch to it:

```bash
git switch -c dev
```

Check the available branches:

```bash
git branch
```

The `*` symbol indicates the currently active branch.

Example:

```text
* dev
  main
```

### Step 4 – Make Changes in the Dev Branch

Create a new file named `development.txt`:

```bash
echo "Development work in progress" > development.txt
```

Add the file to the staging area:

```bash
git add development.txt
```

Commit the changes:

```bash
git commit -m "Add development notes"
```

The new commit is now part of the `dev` branch.

Switch back to the main branch:

```bash
git switch main
```

The `development.txt` file will not appear on `main` yet because the changes were committed only to `dev`.

### Step 5 – Merge Dev into Main

While on the `main` branch, execute:

```bash
git merge dev
```

This command merges the changes from `dev` into the currently checked-out branch, `main`.

Verify the merge:

```bash
git log --oneline --graph --decorate --all
git status
```

The changes made in `dev` should now be available in `main`.

**Important:** Always switch to the destination branch before running the merge command.


<img width="940" height="1030" alt="image" src="https://github.com/user-attachments/assets/495d7fdf-73c1-4d90-91aa-2e14df6992f4" />
<img width="940" height="626" alt="image" src="https://github.com/user-attachments/assets/c1004402-6a77-4e56-83e2-6259d4171169" />
<img width="940" height="655" alt="image" src="https://github.com/user-attachments/assets/3b194601-c480-4532-8999-0f1baa1666e0" />
<img width="940" height="902" alt="image" src="https://github.com/user-attachments/assets/b9749634-525f-4fd8-bd4a-040df0d94b43" />
<img width="940" height="893" alt="image" src="https://github.com/user-attachments/assets/a9674ab2-ea99-4ad6-92ce-43df476984a1" />
<img width="940" height="339" alt="image" src="https://github.com/user-attachments/assets/3371e142-4d73-493b-a526-fc419181ea3f" />




## 4. What is Git Merge?

Git merge is a process of combining changes from one branch into another branch.

### General Syntax

```bash
git switch destination-branch
git merge source-branch
```

### Example

```bash
git switch main
git merge dev
```

This command combines the changes from `dev` into `main`.

### Before Merging

- Save or commit your changes.
- Check the current branch using `git branch`.
- Check the working directory using `git status`.
- Make sure you are merging into the correct destination branch.
- Update your local branches when collaborating with others.

## 5. Types of Git Merge

### A. Fast-Forward Merge

A fast-forward merge happens when the destination branch has not received any separate commits since the source branch was created.

Git simply moves the destination branch pointer forward to the latest commit.

Example:

```bash
git switch main
git merge dev
```

**Key Points:**

- No separate merge commit is created.
- The project history remains in a straight line.
- It is possible when the destination branch is an ancestor of the source branch.

### B. Three-Way Merge

A three-way merge happens when both branches have new commits after they were created from a common starting point.

Git uses the common ancestor and the latest commits from both branches to combine the changes.

Example:

```bash
git switch main
git merge --no-ff dev
```

The `--no-ff` option prevents a fast-forward merge and creates a merge commit.

### Difference Between Fast-Forward and Three-Way Merge

| Fast-Forward Merge | Three-Way Merge |
|---|---|
| Moves the destination branch pointer forward. | Combines changes from diverged branches. |
| Does not create a merge commit. | Usually creates a merge commit. |
| Maintains a straight-line history. | Records the merge point in history. |
| Works when the destination branch has not diverged. | Used when branches have diverged. |

## 6. What is the ORT Merge Strategy?

**ORT** stands for **Ostensibly Recursive's Twin**. It is Git's modern default merge strategy for ordinary two-branch merges in current Git versions.

Git generally uses this strategy automatically when performing a normal merge.

Example:

```bash
git switch main
git merge dev
```

To explicitly use the ORT strategy:

```bash
git merge -s ort dev
```

### Important Points

- ORT is a merge strategy used by Git to combine changes.
- Fast-forward is a merge outcome in which Git moves a branch pointer forward.
- ORT and fast-forward are not the same thing.
- Git automatically selects the appropriate merge process in normal situations.

## 7. Practical Demonstration – Merge Conflict

A merge conflict occurs when Git cannot automatically combine changes made in different branches.

For example, two developers modify the same line of a file differently.

In this practical session, two branches named `branch-A` and `branch-B` are used to demonstrate conflict creation and resolution.

### Step 1 – Create a Common Base

Check the repository status:

```bash
git status
```

Switch to the main branch:

```bash
git switch main
```

Create a file named `status.txt`:

```bash
echo "Project status: starting" > status.txt
```

Add and commit the file:

```bash
git add status.txt
git commit -m "Add shared status file"
```

### Step 2 – Create Branch-A and Modify the File

Create a new branch:

```bash
git switch -c branch-A
```

Modify the file:

```bash
echo "Project status: completed by A" > status.txt
```

Add and commit the changes:

```bash
git add status.txt
git commit -m "Update status from branch A"
```

### Step 3 – Create Branch-B from the Common Base

Switch back to the main branch:

```bash
git switch main
```

Create another branch:

```bash
git switch -c branch-B
```

Modify the same file differently:

```bash
echo "Project status: completed by B" > status.txt
```

Add and commit the changes:

```bash
git add status.txt
git commit -m "Update status from branch B"
```

**Important:** Create `branch-B` from `main`, not from `branch-A`. Both branches must start from the same common base to demonstrate this conflict.

### Step 4 – Merge Branch-B into Branch-A

Switch to `branch-A`:

```bash
git switch branch-A
```

Merge `branch-B`:

```bash
git merge branch-B
```

Git detects that both branches have modified the same line differently and reports a merge conflict.

### Step 5 – Inspect the Merge Conflict

Check the repository status:

```bash
git status
```

Open `status.txt`. Git may display conflict markers like these:

```text
<<<<<<< HEAD
Project status: completed by A
=======
Project status: completed by B
>>>>>>> branch-B
```

### Meaning of Conflict Markers

- `<<<<<<< HEAD` – Shows the content from the currently checked-out branch (`branch-A`).
- `=======` – Separates the two conflicting versions.
- `>>>>>>> branch-B` – Shows the incoming content from `branch-B`.

These markers help identify the conflicting changes. They must be removed before completing the merge.

### Step 6 – Resolve the Merge Conflict

Open `status.txt` and edit the content to keep the required final version.

For this demonstration, use:

```text
Project status: completed by A and B
```

Save the file after resolving the conflict.

### Step 7 – Mark the Conflict as Resolved

Add the resolved file to the staging area:

```bash
git add status.txt
```

Check the status:

```bash
git status
```

Complete the merge by creating a commit:

```bash
git commit -m "Merge branch-B into branch-A and resolve conflict"
```

### Step 8 – Verify the Merge History

Run the following command:

```bash
git log --oneline --graph --decorate --all
```

This displays the commit history and helps verify the branches and merge commit.

### Cancelling an Unfinished Merge

If you want to cancel a merge before completing it, use:

```bash
git merge --abort
```

This returns the repository to the state before the unfinished merge, provided Git can safely restore it.

---

## 8. Common Git Mistakes and Fixes

| Common Mistake | Correct Approach |
|---|---|
| Merging while on the wrong branch | Check the current branch using `git branch` and switch to the destination branch. |
| Creating branch-B from branch-A accidentally | Switch to the common base branch before creating branch-B. |
| Forgetting to stage a resolved file | Use `git add filename` after editing the file. |
| Leaving conflict markers in a file | Remove `<<<<<<<`, `=======`, and `>>>>>>>` before committing. |
| Deleting a branch before confirming its work is merged | Verify the merge history before deleting the branch. |
| Assuming every merge creates a merge commit | Check whether Git can perform a fast-forward merge. |

## 9. Useful Git Commands for Revision

| Command | Purpose |
|---|---|
| `git branch` | Lists local branches. |
| `git branch -a` | Lists local and remote branches. |
| `git switch main` | Switches to the main branch. |
| `git switch -c feature-name` | Creates and switches to a new branch. |
| `git status` | Displays repository status. |
| `git log --oneline --graph --decorate --all` | Displays the commit history graph. |
| `git merge dev` | Merges dev into the current branch. |
| `git merge --no-ff dev` | Forces a merge commit. |
| `git merge -s ort dev` | Explicitly uses the ORT merge strategy. |
| `git merge --abort` | Cancels an unfinished merge. |

## 10. Short Notes

**1. What is a Git branch?**

A branch is a lightweight, movable pointer to a commit that provides an independent line of development.

**2. Why do developers create branches?**

To develop features, fix bugs, and experiment without directly affecting the stable branch.

**3. What does `git switch -c dev` do?**

It creates a branch named `dev` and switches to it.

**4. What is Git merging?**

Merging combines changes from one branch into the currently checked-out branch.

**5. What is a fast-forward merge?**

It moves the destination branch pointer forward without creating a separate merge commit.

**6. What is a three-way merge?**

It combines changes using the common ancestor and the latest commits from both branches.

**7. What is a merge conflict?**

A merge conflict occurs when Git cannot automatically combine changes, such as when two branches modify the same line differently.

**8. What is ORT?**

ORT is Git's modern default merge strategy for ordinary two-branch merges.

**9. How do you resolve a merge conflict?**

Edit the conflicted file, stage it using `git add`, and complete the merge with a commit.

**10. How do you cancel an unfinished merge?**

Use `git merge --abort`.

## 11. Key Learnings

- Understood the concept and importance of Git branching.
- Learned how to create, list, rename, and switch between branches.
- Practiced working with `main` and `dev` branches.
- Understood how to merge changes from one branch into another.
- Learned the difference between fast-forward and three-way merges.
- Understood the ORT merge strategy.
- Practiced creating and resolving merge conflicts.
- Learned how to verify commit history using Git commands.
- Understood common mistakes and safe merging practices.

## 12. Practice Checklist

- [ ] Create a repository named `git-demo`.
- [ ] Create and switch to a `dev` branch.
- [ ] Make changes and commit them in `dev`.
- [ ] Merge `dev` into `main`.
- [ ] View the commit history using `git log`.
- [ ] Create `branch-A` and `branch-B` from a common base.
- [ ] Modify the same line differently in both branches.
- [ ] Merge the branches and observe the conflict.
- [ ] Resolve the conflict and stage the file.
- [ ] Complete the merge and verify the commit history.

## 13. Conclusion

In this session, I learned about Git branching and merging and understood how branches help developers work independently on different tasks. I practiced creating and switching branches, merging development changes into the main branch, and understanding fast-forward and three-way merges. I also learned about the ORT merge strategy and gained practical experience in identifying and resolving merge conflicts.
