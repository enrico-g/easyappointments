# Git Workflow Runbook (Fork + Upstream)

This file documents:

-   What was already done in this repository
-   What to do next for daily work
-   How to sync official updates without losing custom code

## Goal

Keep a personal customized version while still receiving updates from the official repository.

## Current Setup (Already Done)

The repository is configured with two remotes:

-   origin: your fork
-   upstream: official repository

Expected remote URLs:

-   origin -> https://github.com/enrico-g/easyappointments.git
-   upstream -> https://github.com/alextselegidis/easyappointments.git

A backup branch was also created:

-   backup/local-2026-04-05

A custom long-lived branch was created and pushed:

-   custom/enrico-main

## Commands Already Executed

The following operations were completed:

1. Create backup pointer

    git branch backup/local-2026-04-05

2. Rename original remote to upstream

    git remote rename origin upstream

3. Add fork as new origin

    git remote add origin https://github.com/enrico-g/easyappointments.git

4. Push main to fork and set tracking

    git push -u origin main

5. Verify upstream access

    git fetch upstream

6. Create custom branch

    git checkout -b custom/enrico-main

7. Publish custom branch to fork

    git push -u origin custom/enrico-main

## Verify Setup Anytime

Run:

git remote -v
git branch -vv

You should see:

-   main tracking origin/main
-   remotes origin and upstream configured as above

## Daily Workflow

### A) Develop your custom code

1. Work on custom branch

    git checkout custom/enrico-main

2. Commit and push changes

    git add .
    git commit -m "Describe your customization"
    git push

### B) Pull latest official updates

1. Update local main from official repo

    git checkout main
    git fetch upstream
    git merge upstream/main

2. Push updated main to your fork

    git push origin main

### C) Bring official updates into your custom branch

1. Move to custom branch

    git checkout custom/enrico-main

2. Merge updated main

    git merge main

3. Resolve conflicts if needed, then push

    git push origin custom/enrico-main

## Optional Rebase Variant

If you prefer linear history on your custom branch:

1. Update main first (same as above)
2. Rebase custom branch on main

    git checkout custom/enrico-main
    git rebase main
    git push --force-with-lease origin custom/enrico-main

Use this only if you are comfortable with rebasing.

## Conflict Resolution Basics

When a merge conflict happens:

1. Check files

    git status

2. Edit conflicted files and keep the correct final code
3. Mark resolved

    git add <file>

4. Complete merge

    git commit

If rebasing:

-   Continue: git rebase --continue
-   Abort: git rebase --abort

## Safety Practices

1. Never develop directly on main
2. Keep main as the integration branch for official updates
3. Keep all custom work in custom/enrico-main or feature branches from it
4. Push frequently to origin
5. Create backup tags before big merges

    git tag backup-YYYYMMDD
    git push origin --tags

## If Official Repository Is Deleted

You can continue normally from your fork:

-   origin remains fully usable
-   your branches and history stay intact

Optional cleanup if upstream disappears:

git remote remove upstream

## Quick Command Block

Use this sequence whenever you want to sync official updates safely:

git checkout main
git fetch upstream
git merge upstream/main
git push origin main
git checkout custom/enrico-main
git merge main
git push origin custom/enrico-main
