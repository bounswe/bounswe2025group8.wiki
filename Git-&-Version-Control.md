## 📌 Table of Contents  
1. [What is Version Control?](#what-is-version-control)  
2. [What is Git?](#what-is-git)  
3. [How Git Works](#how-git-works)  
4. [Git Workflows](#git-workflows)  
5. [Best Practices](#best-practices)  
6. [Common Git Commands](#common-git-commands)  
7. [References](#references)  

---

## What is Version Control?  
Version control, also known as **source control**, is the practice of tracking and managing changes to software code. It allows developers to:  
✔️ Keep a history of changes  
✔️ Collaborate effectively  
✔️ Revert to previous versions if needed  

### Centralized vs. Distributed Version Control  

#### 📍 Centralized Version Control Systems (CVCS)  
In **CVCS** (e.g., CVS, Subversion, Perforce):  
- A **single server** stores all the versioned files.  
- Clients check out files from the central server.  
- Easy to administer but has a **single point of failure**.  

✅ **Pros:** Simpler to manage  
❌ **Cons:** If the server crashes, you lose everything without proper backups  

#### 📍 Distributed Version Control Systems (DVCS)  
In **DVCS** (e.g., Git, Mercurial, Darcs):  
- Every developer has a **complete copy** of the repository, including history.  
- No reliance on a central server for history tracking.  
- Any client can restore a lost server.  

✅ **Pros:** No single point of failure, faster local operations  
❌ **Cons:** Slightly higher learning curve  

---

## What is Git?  
Git is the **most widely used modern version control system**, originally developed by **Linus Torvalds** in 2005.  
✔️ **Fast and distributed** version control  
✔️ Used for managing **collaborative development**  
✔️ Tracks code history **efficiently**  

---

## How Git Works  

### 📌 Snapshots, Not Differences  
Unlike older VCS (like SVN), Git:  
- Stores **snapshots** of the entire project at each commit instead of just differences.  
- Saves space by **referencing unchanged files** rather than duplicating them.  
- Makes history tracking and branching more efficient.  

### 📌 The Three States of Git  
Git tracks files in **three states**:  

| **State**      | **Description** |
|---------------|---------------|
| **Modified**  | Changes made but not saved yet |
| **Staged**    | Marked for the next commit |
| **Committed** | Permanently stored in Git |

🔹 **Three Key Areas in a Git Project:**  
- **Working Tree:** Your local files (modified state)  
- **Staging Area:** Prepares selected changes for commit  
- **Git Directory:** Stores metadata and history  

### 📌 Basic Git Workflow  
1. Modify files in your working tree.  
2. Stage specific changes (`git add`).  
3. Commit the changes (`git commit`).  
4. Push them to a remote repository (`git push`).  

---

## Git Workflows  
Different teams follow different **Git workflows** based on project needs:  

1. **Centralized Workflow:**  
   - Everyone commits directly to `main`.  
   - Simple but can cause conflicts.  

2. **Feature Branch Workflow:**  
   - Developers create branches for features.  
   - Merge via **Pull Requests (PRs)**.  

3. **Git Flow (Advanced Workflow):**  
   - Uses multiple branches: `main`, `develop`, `feature`, `release`, `hotfix`.  
   - Useful for large teams and structured development.  

4. **Forking Workflow:**  
   - Used in **open-source** projects.  
   - Developers fork a repo, make changes, and submit **Pull Requests**.  

---

## Best Practices  
✔️ **Commit often** – Small, frequent commits help track changes.  
✔️ **Pull latest changes before working** – Prevents conflicts.  
✔️ **Write clear commit messages** – Explain *why* the change was made.  
✔️ **Use branches** – Keep `main` clean and use feature branches.  
✔️ **Agree on a workflow** – Follow team conventions.  

---

## Common Git Commands  
For details and examples of commands, visit our [Git Commands Wiki Page](https://github.com/bounswe/bounswe2025group8/wiki/Git-Commands-Guide).  

| **Command**      | **Description** |
|---------------|----------------|
| `git init`   | Initialize a new repository |
| `git clone <repo>` | Clone a repository |
| `git add <file>` | Stage changes |
| `git commit -m "message"` | Commit staged changes |
| `git push` | Push commits to a remote repository |
| `git pull` | Fetch and merge updates |
| `git status` | Show file status |
| `git branch` | List or create branches |
| `git checkout <branch>` | Switch branches |
| `git merge <branch>` | Merge branches |

---

## References  
1. [Git Documentation](https://git-scm.com/doc)  
2. [Pro Git Book](https://git-scm.com/book/en/v2)  
3. [Atlassian Git Tutorials](https://www.atlassian.com/git/tutorials)  

---

