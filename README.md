# github-actions

Reusable GitHub Actions for CI/CD workflows.

## Actions

### `assert-git-ancestor`

Ensures one Git ref is an ancestor of another. Useful for bidirectional
branch gates between `main` and `release`.

```
- uses: softwarepatterns/github-actions/assert-git-ancestor@v1
  with:
    ancestor: origin/main
    descendant: HEAD
```

### `assert-dts-match`

Diffs `.d.ts` declaration files between two build artifacts. Fails if the
public API surface has changed. Useful for release pipelines that need to
freeze type declarations.

```
- uses: softwarepatterns/github-actions/assert-dts-match@v1
  with:
    baseline: path/to/release-artifact
    candidate: .
    packages: |
      react
      react-i18n
      react-form-builder
```

## Versioning

Tag commits with `v1`, `v1.0.1`, etc. Callers pin to the major version
(`@v1`), which resolves to the latest tag on that major. Increment the
major version when removing or renaming inputs.
