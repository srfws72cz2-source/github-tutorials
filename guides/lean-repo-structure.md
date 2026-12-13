# Lean Repository Structure Guide

**Goal:** Keep repos small, fast to clone, and easy to navigate.

## The one-gigabyte rule

- Aim for under 1 GB per repo. 5 GB is the hard ceiling GitHub recommends.
- Large repos slow down clones, Actions, and code search for everyone.

## Where things go

| Content | Where it lives |
|---|---|
| Source code, docs, configs | The repo itself |
| Files over 50 MB | Git LFS (2 GB per file on Free) |
| Datasets, media, binaries | Cloud object storage (S3, GCS, R2) + a link in the README |
| Build artifacts, dependencies | .gitignore them — never commit node_modules, dist, or venv |

## Suggested layout

```
my-project/
├── README.md          # what it is, how to run it
├── LICENSE
├── .gitignore
├── src/               # actual code
├── docs/              # guides and tutorials
├── examples/          # small, runnable samples only
└── scripts/           # automation, CI helpers
```

## Rules of thumb

1. **One project per repo.** If two folders have unrelated purposes, split them.
2. **Commit source, not output.** Anything regenerable from a build step belongs in .gitignore.
3. **Link, don't store.** A URL to a large asset costs nothing; the asset itself costs clone time forever.
4. **Prune early.** Deleting a big file from history later requires rewriting it with git filter-repo — painful. Don't let it in.

## When to upgrade instead

If you're hitting Packages (500 MB) or Actions artifact caps on the Free plan, Pro raises Packages to 2 GB for a few dollars a month. That's cheaper than engineering around the limit.