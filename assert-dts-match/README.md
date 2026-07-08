# Assert DTS Match

A GitHub Action that diffs TypeScript declaration files (`.d.ts`) between
two build artifacts and fails if there is any difference. Used to enforce
that public API surfaces are identical between a release and a candidate.

## Usage

```yaml
- uses: softwarepatterns/github-actions/assert-dts-match@v1
  with:
    baseline: path/to/release-artifact
    candidate: .
    packages: |
      react
      react-i18n
      react-form-builder
```

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `baseline` | yes | — | Directory containing the baseline (release) package builds |
| `candidate` | yes | — | Directory containing the candidate (PR) package builds |
| `packages` | yes | — | Newline- or space-separated list of package directory names |

## How it works

For each package directory listed in `packages`, the action copies all
`*.d.ts` files from `{root}/{package}/dist/` into a temporary directory,
preserving relative paths. It then runs `diff -ru` between the two sets.
Any difference exits fatally with the diff output.
