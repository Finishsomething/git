# Git Ignore Rules and Empty Folders Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Exclude common local-only files while preserving the repository's current empty `git-test` directory.

**Architecture:** Keep repository policy in the root `.gitignore` and represent the otherwise empty directory with `git-test/.gitkeep`. Use Git's own ignore engine and status output as the acceptance tests.

**Tech Stack:** Git, `.gitignore`, PowerShell

---

### Task 1: Add conservative repository ignore rules

**Files:**
- Modify: `.gitignore`

- [ ] **Step 1: Verify the sensitive environment file is not yet ignored**

Run:

```powershell
git -c safe.directory=D:/git check-ignore -q .env
if ($LASTEXITCODE -eq 0) { throw '.env is already ignored unexpectedly' }
```

Expected: `git check-ignore` exits with code 1 and the PowerShell command completes without throwing.

- [ ] **Step 2: Add the minimal generic rules**

Replace `.gitignore` with:

```gitignore
# Environment variables and local secrets
.env
.env.*
!.env.example

# Logs and temporary data
*.log
tmp/
temp/
.cache/

# Operating system files
.DS_Store
Thumbs.db

# Editor metadata
.idea/
.vscode/
```

- [ ] **Step 3: Verify environment-file behavior**

Run:

```powershell
git -c safe.directory=D:/git check-ignore -v .env
git -c safe.directory=D:/git check-ignore -q .env.example
if ($LASTEXITCODE -eq 0) { throw '.env.example must remain trackable' }
```

Expected: the first command identifies the `.env` rule; `.env.example` is not ignored and the command does not throw.

- [ ] **Step 4: Commit the ignore policy**

Run:

```powershell
git -c safe.directory=D:/git add -- .gitignore
git -c safe.directory=D:/git -c user.name=Finishsomething -c user.email=Finishsomething@users.noreply.github.com commit -m "chore: add generic ignore rules"
```

Expected: one commit containing only `.gitignore`.

### Task 2: Preserve the current empty directory

**Files:**
- Create: `git-test/.gitkeep`

- [ ] **Step 1: Verify the directory has no trackable file**

Run:

```powershell
if (Test-Path 'git-test/.gitkeep') { throw 'git-test/.gitkeep already exists unexpectedly' }
```

Expected: the command completes without throwing.

- [ ] **Step 2: Create the empty placeholder**

Create an empty file at `git-test/.gitkeep`.

- [ ] **Step 3: Verify the placeholder is visible to Git**

Run:

```powershell
git -c safe.directory=D:/git status --short
```

Expected: output includes `?? git-test/` and does not include `.env`. Unrelated user files may remain untracked.

- [ ] **Step 4: Commit the placeholder**

Run:

```powershell
git -c safe.directory=D:/git add -- git-test/.gitkeep
git -c safe.directory=D:/git -c user.name=Finishsomething -c user.email=Finishsomething@users.noreply.github.com commit -m "chore: preserve empty git-test directory"
```

Expected: one commit containing only `git-test/.gitkeep`.

### Task 3: Run final repository verification

**Files:**
- Verify: `.gitignore`
- Verify: `git-test/.gitkeep`

- [ ] **Step 1: Verify ignored and tracked paths**

Run:

```powershell
git -c safe.directory=D:/git check-ignore -v .env
git -c safe.directory=D:/git ls-files --error-unmatch .gitignore git-test/.gitkeep
git -c safe.directory=D:/git status --short --branch
```

Expected: `.env` is matched by `.gitignore`; both intended files are tracked; neither `.gitignore` nor `git-test/.gitkeep` has uncommitted changes. Unrelated user files may remain untracked, and `main` is ahead of `origin/main` only by the new local commits.
