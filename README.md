# Git Internals Lab

## Overview

This repository contains my practical exploration of Git internals, including repository setup, commits, branches, remote repositories, and SSH authentication.

The goal of this project was to gain hands-on experience with Git workflows and understand how local repositories connect and communicate with GitHub.

---

## Objectives

Through this project, I learned:

- How Git repositories work
- How commits are created and managed
- How branches are created and maintained
- How local repositories connect to remote repositories
- How SSH authentication works with GitHub

---

## Technologies Used

- Git
- GitHub
- Linux/WSL
- SSH

---

# Project Setup

The repository was initialized locally using Git.

## Initialize Repository

```bash
git init
```

## Check Repository Status

```bash
git status
```

## Add Files to Staging Area

```bash
git add .
```

## Create Commit

```bash
git commit -m "Initial commit"
```

---

# Connecting Local Repository to GitHub

## Add Remote Repository

```bash
git remote add origin git@github.com:umuashraf1/git-internals-lab.git
```

## Verify Remote Connection

```bash
git remote -v
```

Example output:

```text
origin git@github.com:umuashraf1/git-internals-lab.git (fetch)
origin git@github.com:umuashraf1/git-internals-lab.git (push)
```

---

# SSH Authentication

To securely connect my local Git repository with GitHub, I configured SSH authentication.

## Test SSH Connection

```bash
ssh -T git@github.com
```

Successful authentication response:

```text
Hi umuashraf1! You've successfully authenticated, but GitHub does not provide shell access.
```

---

# Challenges Encountered & Solutions

During this project, I encountered several Git and GitHub connection issues and resolved them through troubleshooting.

## 1. Branch Error

### Error:

```text
src refspec main does not match any
```

### Solution:

The local repository was using the `master` branch instead of `main`.

I verified the current branch:

```bash
git branch
```

and pushed using:

```bash
git push -u origin master
```

---

## 2. SSH Authentication Error

### Error:

```text
Permission denied (publickey)
```

### Solution:

I generated and configured a new SSH key, added the public key to GitHub, and verified the connection:

```bash
ssh -T git@github.com
```

---

## 3. Repository Not Found Error

### Error:

```text
ERROR: Repository not found.
```

### Solution:

The remote repository URL was pointing to the wrong GitHub account.

I updated the remote URL:

```bash
git remote set-url origin git@github.com:umuashraf1/git-internals-lab.git
```

After correcting the remote repository, I successfully pushed my project.

---

# Pushing Changes to GitHub

After configuring the repository and authentication, I pushed my changes:

```bash
git push -u origin master
```

---

# Lessons Learned

This project helped me understand:

- The difference between local and remote repositories
- How Git tracks changes using commits
- How branches work in Git
- How SSH keys authenticate GitHub connections
- How to troubleshoot common Git errors
- How to document technical projects using Markdown

---

# Author

**Ganiyat Adebayo**