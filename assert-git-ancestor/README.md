# Assert Git Ancestor

A GitHub Action that fails if a specified ancestor commit is not in the
history of a descendant commit. Used to enforce linear branch discipline
between protected branches (e.g. `main` and `release`).

## Usage

```yaml
- uses: softwarepatterns/github-actions/assert-git-ancestor@v1
  with:
    ancestor: origin/main
    descendant: HEAD
```

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `ancestor` | yes | — | Git ref that must appear in the descendant's history |
| `descendant` | no | `HEAD` | Git ref that must contain the ancestor |

## How it works

Runs `git merge-base --is-ancestor` between the two refs. Fails with a
descriptive message if the ancestor is not reachable from the descendant.

The action fetches `ancestor` from the remote so the caller does not need
to pre-fetch it — just make sure `actions/checkout` has `fetch-depth: 0`.
