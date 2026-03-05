# Gitflow Workflow

This project follows the **Gitflow** branching model. Below are the minimum steps and rules to work with it.

---

## Branch Overview

| Branch | Purpose | Created from | Merges into |
|---|---|---|---|
| `main` | Production-ready code. Every commit here is a release. | — | — |
| `develop` | Integration branch for the next release. **Default target for PRs.** | `main` | `main` (via `release/*`) |
| `feature/*` | New features or tasks. | `develop` | `develop` |
| `release/*` | Prepare a new production release (version bump, final fixes). | `develop` | `main` **and** `develop` |
| `hotfix/*` | Urgent fix on production. | `main` | `main` **and** `develop` |

---

## Day-to-Day Workflow

### 1. Starting a new feature

```bash
git checkout develop
git pull origin develop
git checkout -b feature/my-feature
```

Work on your changes, commit, and push:

```bash
git push -u origin feature/my-feature
```

When done, open a **Pull Request** targeting `develop`. After approval, merge and delete the feature branch.

### 2. Creating a release

When `develop` has enough features for a release:

```bash
git checkout develop
git pull origin develop
git checkout -b release/1.0.0
```

Apply last-minute fixes or version bumps on this branch. When ready:

1. Merge `release/1.0.0` into `main` and tag it (e.g., `v1.0.0`).
2. Merge `release/1.0.0` back into `develop` to keep any fixes.
3. Delete the `release/1.0.0` branch.

### 3. Hotfixing production

```bash
git checkout main
git pull origin main
git checkout -b hotfix/fix-description
```

Apply the fix, then:

1. Merge `hotfix/fix-description` into `main` and tag it (e.g., `v1.0.1`).
2. Merge `hotfix/fix-description` into `develop`.
3. Delete the `hotfix/fix-description` branch.

---

## Branch Protection (Recommended)

| Branch | Rules |
|---|---|
| `main` | Require PR with at least 1 approval. No direct pushes. |
| `develop` | Require PR with at least 1 approval. No direct pushes. |

---

## Quick Reference

```
main ─────●────────────────────●──────── (releases/hotfixes only)
           \                  /
develop ────●──●──●──●──●──●── (integration branch, default PR target)
               \     /
feature/x       ●──● (short-lived, one per task)
```

