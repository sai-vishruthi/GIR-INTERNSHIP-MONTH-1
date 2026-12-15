# **Day 5 – Git Fundamentals: Four Stages and Version Control**

**Name:** Gurram Sai Vishruthi\
**Student ID:** STU-00038\
**Internship:** DevSecOps\
**Organization:** GIR Technologies\
**Date:** 5 December 2026\
**Topic:** Git Basics

## **Overview**

This session introduced the concept of **Version Control** and the fundamental Git workflow. During the practical session, we explored how to create a Git repository, add files, track changes, commit changes to the local repository, and push them to a remote repository.

## **Learning Outcomes**

- Learned the basics of Git and Version Control.
- Understood the four stages of the Git workflow.
- Learned how to initialize Git repositories.
- Understood the working directory and staging area.
- Practiced adding and committing files.
- Learned how to push commits to a remote repository.
- Understood how Git helps track and manage changes in projects.

## 1. What is Version Control?
Version Control is a system that records and manages changes made to files over time. It helps developers track modifications, restore previous versions, and collaborate with other developers on the same project.
Key Points
- Tracks changes made to files.
- Maintains the history of a project.
- Helps restore previous versions of files.
- Allows multiple developers to work on the same project.
- Helps identify who made changes and when.

  <img width="582" height="526" alt="image" src="https://github.com/user-attachments/assets/0919b59f-5c38-488f-936f-3f22545b1a40" />

 

## **Why Version Control Is Useful**

Version Control is useful because it helps developers manage project changes, maintain code history, and work together efficiently.

**Key Benefits:**

- **Change Tracking:** Keeps track of all changes made to project files.
- **Version History:** Maintains a record of previous versions.
- **Easy Recovery:** Helps restore previous versions if something goes wrong.
- **Team Collaboration:** Allows multiple developers to work on the same project.
- **Error Management:** Makes it easier to identify and fix mistakes.
- **Backup:** Maintains a history of project changes in the repository.
- **Code Management:** Helps organize and manage project development efficiently.

  Paste this directly into your GitHub editor:

## **2. What is Git?**

**Definition:** Git is a free, open-source, distributed version control system used to track changes in source code and manage project versions. It allows developers to work together and maintain the history of their projects.

### **Key Features of Git**

- **Distributed System:** Every developer has a local copy of the repository.
- **Version Tracking:** Records changes made to files.
- **Branching:** Allows developers to work on different features independently.
- **Merging:** Combines changes from different branches.
- **Collaboration:** Helps multiple developers work on the same project.
- **Fast Performance:** Performs version control operations quickly.
<img width="813" height="687" alt="image" src="https://github.com/user-attachments/assets/9096f52d-b888-43e7-949b-3493b805cd29" />

## 3. The four stages of Git

<img width="1297" height="295" alt="image" src="https://github.com/user-attachments/assets/54c1585b-edeb-40ed-aca3-055157f8b879" />



### **Stage 1 – Working Directory**

The working directory is the project folder where files are created, modified, or deleted. Changes made here are not automatically saved in Git.

**Command:**

`git status`

**Purpose:** Displays the current branch and shows the status of modified, untracked, and staged files.

### **Stage 2 – Staging Area**

The staging area is an intermediate area where we select the changes that need to be included in the next commit.

**Commands:**

- `git add filename` – Adds a specific file to the staging area.
- `git add .` – Adds all changes in the current directory and its subdirectories.
- `git status` – Checks which files are staged.

### **Stage 3 – Local Repository (Commit)**

A commit saves the staged changes in the local Git repository. Each commit acts as a checkpoint in the project's history.

**Command:**

`git commit -m "Add project files"`

**Purpose:** Saves the staged changes with a meaningful commit message.

To view the commit history:

`git log --oneline`

### **Stage 4 – Remote Repository (Push)**

A remote repository is a version of the project stored on a hosting platform such as GitHub. It allows developers to share their code and collaborate.

In this practical, we used `origin` as the remote name and `main` as the branch name.

**Command:**

`git push origin main`

**Purpose:** Uploads local commits from the `main` branch to the remote repository named `origin`.

## **4. Practical – Creating and Pushing the&#x20;**`git-demo`**&#x20;Repository**

In this practical, we created a local Git repository, added project files, committed the changes, connected it to GitHub, and pushed the files to the remote repository.

### **Step 1 – Create a Project Folder**

Create a folder named `git-demo` and navigate into it.

**Commands:**

```
mkdir git-demo
cd git-demo
```

**Explanation:** Creates a new project folder and opens it in the terminal.

### **Step 2 – Initialize Git Repository**

**Command:**

```
git init
```

**Explanation:** Initializes a new Git repository inside the project folder.

### **Step 3 – Create a Project File**

Create a README file for the project.

**Command:**

```
echo "# Git Demo" > README.md
```

**Explanation:** Creates a README file containing the project title.

### **Step 4 – Check Repository Status**

**Command:**

```
git status
```

**Explanation:** Displays the current status of the repository. Newly created files appear as untracked files.

### **Step 5 – Add Files to the Staging Area**

**Command:**

```
git add .
```

**Explanation:** Adds all new and modified files to the staging area.

Run the following command to verify:

```
git status
```

The files should now appear under changes to be committed.

### **Step 6 – Commit the Changes**

**Command:**

```
git commit -m "Initial commit"
```

**Explanation:** Saves the staged changes in the local repository with a commit message.

### **Step 7 – Connect to GitHub Remote Repository**

Create a new repository on GitHub and copy its repository URL.

**Command:**

```
git remote add origin YOUR-GITHUB-REPOSITORY-URL
```

Replace `YOUR-GITHUB-REPOSITORY-URL` with your actual GitHub repository URL.

**Explanation:** Connects the local repository to the remote GitHub repository using the name `origin`.

To verify the remote connection:

```
git remote -v
```

### **Step 8 – Push Changes to GitHub**

**Commands:**

```
git branch -M main
git push -u origin main
```

**Explanation:**

- `git branch -M main` – Renames the current branch to `main`.
- `git push -u origin main` – Uploads local commits to GitHub and sets the upstream branch.

### **Step 9 – Verify the Uploaded Files**

Run the following commands:

```
git status
git log --oneline
git remote -v
```

**Explanation:** These commands help verify the repository status, commit history, and remote connection.

Finally, open the GitHub repository and check whether the uploaded files and commit history are visible.

## **5. Important Git Commands – Quick Reference**

| Command                   | Purpose                                |
| ------------------------- | -------------------------------------- |
| `git init`                | Creates a new local repository         |
| `git status`              | Displays the current repository status |
| `git add filename`        | Stages a specific file                 |
| `git add .`               | Stages all changes                     |
| `git commit -m "message"` | Saves staged changes                   |
| `git log --oneline`       | Displays commit history                |
| `git remote -v`           | Shows remote repository URLs           |
| `git push origin main`    | Pushes commits to GitHub               |
| `git pull`                | Fetches and integrates remote changes  |
| `git branch`              | Displays available branches            |

## **6. Important Git Terms**

- **Repository:** A storage location that contains project files and their version history.
- **Working Directory:** The folder where project files are created and modified.
- **Staging Area:** The area where changes are selected before committing.
- **Commit:** A saved checkpoint of changes in the local repository.
- **Remote Repository:** A repository hosted on a platform such as GitHub.
- **Origin:** The default name commonly assigned to a remote repository.
- **Main:** The primary branch used in this practical.
- **Push:** The process of uploading local commits to a remote repository.
- **Pull:** The process of fetching and integrating changes from a remote repository.

## **7. Key Learnings**

- Understood the importance of Git and Version Control.
- Learned the four stages of the Git workflow.
- Practiced initializing a local Git repository.
- Learned how to add and commit project files.
- Understood how to connect a local repository to GitHub.
- Practiced pushing local commits to a remote repository.
- Learned essential Git commands for managing projects.

## **8. Conclusion**

This session provided practical knowledge of Git and its role in version control. We learned how to create repositories, track changes, stage files, commit updates, and push projects to GitHub. These fundamentals help developers manage code efficiently and collaborate on software development projects.

