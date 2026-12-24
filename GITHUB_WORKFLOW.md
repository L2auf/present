# GitHub workflow quick reference

## One-time setup

```bash
git init
git add .
git commit -m "chore: create sprint 1 gift app"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/chelsea-chronicles.git
git push -u origin main
```

## Start a sprint

```bash
git switch main
git pull
git switch -c sprint/02-magical-interactions
```

## Commit in small, meaningful steps

```bash
git add src
git commit -m "feat: add beginner spell practice"
git push -u origin sprint/02-magical-interactions
```

Open a Pull Request on GitHub, compare against `main`, and merge only after the sprint demo and checklist pass.

## Mark a presentable release

After merging a sprint into `main`:

```bash
git switch main
git pull
git tag -a v0.2.0 -m "Sprint 2: magical interactions"
git push origin v0.2.0
```

Use `v0.1.0` for the Sprint 1 Christmas gift and increment the minor version for each completed sprint. Keep `main` deployable. Vercel can automatically preview pull requests and deploy `main` after merges.
