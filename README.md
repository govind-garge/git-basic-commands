# 🚀 Git & GitHub Basic Commands Guide

This guide covers essential Git and GitHub commands — from configuration to branching, merging, and pushing code to remote repositories.

---

## 🧰 Setup Git User Configuration

Set your username and email:

```bash
git config --global user.name "<your name>"
git config --global user.email "<your email>"
```

Verify your configuration:

```bash
git config --global user.name
git config --global user.email
```

---

## 🏗️ Initialize a Repository

Initialize a new Git repository:

```bash
git init
```

This creates a hidden `.git` directory.

---

## 📄 Checking Status

Check the current status of files:

```bash
git status
git status -s   # Short format
```

---

## 🧾 Ignoring Files

Create a `.gitignore` file:

```bash
touch .gitignore
```

Add entries to ignore files or folders:

```
mylog.log          # Ignore this file globally
/mylog.log         # Ignore in specific directory
*.log              # Ignore all .log files
foldername/        # Ignore folder
```

---

## 📁 File Operations

List all files:

```bash
ls
```

Create a new blank file:

```bash
touch index.html
```

If `touch` is not recognized, install it using:

```bash
npm install touch-cli -g
```

---

## 🧩 Staging Files

Add files to the staging area:

```bash
git add index.html
git add -A          # Add all files
```

Remove files from the staging area:

```bash
git reset HEAD -- #all files
git rm --cached index.js #index.js only
git restore --staged filename.js #filename.js only
```

Remove a file from a specific directory:

```bash
git rm --cached subdir/index.js
```

---

## 💾 Committing Changes

Commit changes using the default editor:

```bash
git commit
```

When the editor opens:
1. Press `i` to insert your message.
2. Type your commit message.
3. Press `Esc` → type `:wq` → press `Enter`.

Commit directly from the terminal:

```bash
git commit about.html -m "Add about page"
git commit -m "Add all changes"
```

---

## 🔁 Restoring Changes

Restore a specific file:

```bash
git checkout about.html
```

Restore all files:

```bash
git checkout -f
```

---

## 🧱 Logs and Differences

View commit history:

```bash
git log
git log -p -1
```

Press `q` to quit the log view.

Compare changes:

```bash
git diff            # Working directory vs Staging area
git diff --staged   # Staging vs Last commit
```

Commit directly from working directory:

```bash
git commit -a -m "Direct commit from working directory"
```

Delete files:

```bash
git rm filename.html
git rm --cached filename.html
```

---

## 🌿 Branching

Create a branch:

```bash
git branch <branchname>
```

Create and switch to a branch in one step:

```bash
git checkout -b <branchname>
```

List branches:

```bash
git branch
```

Switch branches:

```bash
git checkout <branchname>
git checkout master
```

Merge branches:

```bash
git merge feature1
```

---

## 🌍 Connecting to GitHub

Add a remote repository:

```bash
git remote add origin https://github.com/username/repo.git
```

Check remotes:

```bash
git remote
git remote -v
```

---

## 🔐 SSH Key Setup

Generate a new SSH key:

```bash
ssh-keygen -t rsa -b 4096 -C "<your email>"
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_rsa
```

Get your public key:

```bash
cat ~/.ssh/id_rsa.pub
```

Copy the key, then go to **GitHub → Settings → SSH and GPG keys → New SSH key**  
Paste your key and save it.

Change the remote to use SSH:

```bash
git remote set-url origin git@github.com:username/repo.git
```

---

## 🚀 Pushing and Pulling Code

Push to GitHub:

```bash
git push -u origin master
```

When prompted:

```
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```
Type `yes` and press `Enter`.

Push a specific branch:

```bash
git push -u origin feature1
```

Subsequent pushes can simply use:

```bash
git push
```

Pull updates from GitHub:

```bash
git pull origin master
git pull origin feature1
```

---

## 📦 Cloning Repositories

Clone a repository:

```bash
git clone git@github.com:username/repo.git <optional-folder-name>
```

---

## 🧠 Summary

| Task | Command |
|------|----------|
| Initialize repo | `git init` |
| Add files | `git add <file>` |
| Commit changes | `git commit -m "message"` |
| Create branch | `git branch <name>` |
| Switch branch | `git checkout <name>` |
| Merge branch | `git merge <name>` |
| Push to remote | `git push -u origin master` |
| Pull from remote | `git pull origin master` |
| Clone repo | `git clone <url>` |

---

✅ **Reference Links:**
- [Git Documentation](https://git-scm.com/doc)
- [GitHub SSH Setup Guide](https://docs.github.com/en/authentication/connecting-to-github-with-ssh)

### 👨‍💻 Author

Created with ❤️ by **Govind Garge**