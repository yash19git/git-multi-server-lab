# Git Multi-Server Workflow Lab

## Overview
I simulated two Linux servers on WSL2 and practiced a real team Git
workflow between them, using GitHub as the central repository.

**Tools:** Git, GitHub, Linux (Ubuntu on WSL2), SSH

## Setup
- Created two independent Linux instances (server1, server2) using WSL2 export/import
- Gave each its own hostname and its own SSH key
- Added both public keys to GitHub

![Two servers](screenshots/01-two-servers.png)

## 1. SSH authentication, first push and pull
Server 1 created the repo and pushed. Server 2 pulled it.

![SSH push pull](screenshots/02-ssh-push-pull.png)

## 2. Push rejected (diverged history)
Both servers committed independently. Server 1's push was rejected
(fetch first). I fixed it with git pull (merge) and pushed again.

![Push rejected](screenshots/03-push-rejected-fix.png)

## 3. Merge conflict
Both servers created the same file with different content, which caused an
add/add conflict on pull.

![Conflict](screenshots/04-merge-conflict.png)

I edited the file, removed the conflict markers, committed and pushed.

![Resolved](screenshots/05-conflict-resolved.png)

## 4. Branching and merge
Created branch1, committed, and merged it into master (fast-forward).

![Graph](screenshots/06-branch-graph.png)

## 5. Stash
Saved unfinished changes with git stash and restored them with git stash pop.

![Stash](screenshots/07-stash.png)

## 6. Revert
Undid a bad commit safely with git revert, which keeps history intact.

![Revert](screenshots/08-revert.png)

## 7. Tag
Created an annotated tag v1.0 and pushed it with git push origin --tags.

![Tag](screenshots/09-tag.png)

## Key commands
| Command | Purpose |
|---|---|
| git push / git pull | Sync with GitHub |
| git merge | Combine branches |
| git stash | Save unfinished work |
| git revert | Safely undo a pushed commit |
| git tag | Mark release versions |

## What I learned
- Why pushes get rejected and how to integrate remote changes
- How to read and resolve merge conflicts manually
- The difference between reset and revert
- Working with SSH keys on separate machines
