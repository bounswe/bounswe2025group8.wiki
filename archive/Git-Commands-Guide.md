# Git Commands Guide

Welcome to our Git commands guide! This is a place where you can quickly find the most useful Git commands without digging through long documentation. Whether you're new to Git or just need a refresher, this page should help.

---

## Getting Started

### Initialize a repository
🔹 `git init` → Creates a new Git repository in your current folder.  

**Example:**  
```sh
cd my-new-project
git init
```

### Clone an existing repo
🔹 `git clone <repo-url>` → Copies an existing Git repository to your local machine.  

**Example:**  
```sh
git clone https://github.com/user/project.git
```

---

## Tracking Changes

### Check the status of your files
🔹 `git status` → Shows what’s changed, what’s staged, and what’s untracked.  

### Stage changes
🔹 `git add <file>` → Moves a file to the staging area.  

**Example:**  
```sh
git add index.html
```

### Commit changes
🔹 `git commit -m "your message"` → Saves the staged changes with a message.  

**Example:**  
```sh
git commit -m "Fixed the navbar layout"
```
*Try to write clear and descriptive commit messages!*

### View commit history
🔹 `git log` → Displays a list of past commits.  

---

## Branching & Merging

### Create a new branch
🔹 `git branch new-feature` → Creates a new branch.

### Switch to a branch
🔹 `git checkout new-feature` → Moves you to the specified branch.

**Shortcut:**  
```sh
git checkout -b new-feature
```

### Merge changes from another branch
🔹 `git merge new-feature` → Merges the `new-feature` branch into your current branch.  

**Example:**  
```sh
git checkout main
git merge new-feature
```
👉 Always check `git status` before merging to avoid conflicts.

### Delete a branch
🔹 `git branch -d new-feature` → Deletes a branch after merging.

---

## Working with Remotes

### Link a remote repository
🔹 `git remote add origin <repo-url>` → Links your local repository to a remote one.

### Push your changes
🔹 `git push origin main` → Sends your local commits to a remote repo.  

### Pull the latest changes
🔹 `git pull origin main` → Fetches and merges updates from the remote repository.  

### Fetch changes without merging
🔹 `git fetch origin` → Retrieves remote changes **without** merging them.  

---

## Undoing & Fixing Mistakes

### Unstage a file 
🔹 `git reset <file>` → Removes a file from staging but keeps the changes.

### Discard local changes 
🔹 `git checkout -- <file>` → Resets a file back to the last committed state.

### Undo a commit
🔹 `git revert <commit>` → Creates a new commit that undoes a specific commit.

### Reset to a previous commit 
🔹 `git reset --hard <commit>` → Resets your repo **to a specific commit** and deletes all changes after it.

---

## Helpful Tips

✅ **Commit often** – Small, frequent commits are better than one giant commit.  
✅ **Use branches** – Keep your `main` branch clean by developing features in separate branches.  
✅ **Pull before pushing** – Always run `git pull` before `git push` to avoid conflicts.  
✅ **Write meaningful commit messages** – Make sure your commit messages clearly explain what changed.  
✅ **Use `.gitignore`** – Prevent unnecessary files (like logs, dependencies, or config files) from being tracked.

---

## Resources

- [Official Git Docs](https://git-scm.com/doc)  
- [Pro Git Book](https://git-scm.com/book/en/v2)  
- [GitHub Docs](https://docs.github.com/en/get-started/using-git)  

---

That’s it! This guide should cover most of what you need in daily Git use. Happy coding! 🚀
