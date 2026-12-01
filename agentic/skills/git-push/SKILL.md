---
name: git-push
description: Push changes to a remote repository
---

# How to push changes to a remote repository

The repository has **one remote, `origin`** — GitLab (`git.lan.vlasto.com`). GitLab push-mirrors every branch and tag to the repository's GitHub copy, which is the off-site backup. **Do not add a `github` remote or push to GitHub directly:** the mirror keeps refs that diverged on GitHub, so a direct push stops the mirror instead of being overwritten, and the backup silently stops following.

1. Push the branch you are on; `-u` sets the upstream the first time:

    ```bash
    git push -u origin HEAD
    ```

2. Verify it landed — the two hashes must be identical:

    ```bash
    B=$(git branch --show-current)
    for r in HEAD "origin/$B"; do printf '%-26s %s\n' "$r" "$(git rev-parse --short "$r")"; done
    ```

A rejected push means the remote has commits you do not. **Do not force.** Fetch, rebase or merge, and push again.

The mirror follows within minutes. A failed mirror shows in GitLab under *Settings → Repository → Mirroring repositories*.
