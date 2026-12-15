\# Execution Logs – Task 4



\## Environment

\- Operating System: Windows

\- Git Version: 2.44.0.windows.1

\- Platform: GitHub



\## Step 1: Initialize Repository

```bash

git init

```



\## Step 2: Configure Git

```bash

git config --global user.name

git config --global user.email

```



\## Step 3: Rename Default Branch

```bash

git branch -M main

```



\## Step 4: Add Initial Project File

```bash

git add index.html

git commit -m "Initial commit: Add project homepage"

```



\## Step 5: Branching

```bash

git checkout -b dev

git checkout -b feature

git branch

```



\## Step 6: Project Documentation

Created README.md, .gitignore and execution-logs.md.

## Step 7: Connect to GitHub
```bash
git remote add origin <GitHub repository URL>
```

## Step 8: Push Branches
```bash
git push -u origin main
git push -u origin dev
git push -u origin feature
```

## Step 9: Pull Requests
- PR #1: feature into main (accidental initial merge).
- PR #2: feature into dev.
- PR #3: dev into main.

All three pull requests were merged successfully.

## Step 10: Git Tag
```bash
git tag -a v1.0.0 -m "Task 4 - Initial release"
git push origin v1.0.0
git tag
```

## Step 11: Final Verification
Verified repository branches, commit history, GitHub pull requests and project documentation.

## Step 12: Screenshots
Captured screenshots of Git commands, branches, pull requests, Git tag and project files.

