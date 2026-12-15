# releasability-action

A reusable GitHub Actions workflow that fails unless a commit range contains a
release-worthy change and the pull request comes from an allowed source branch.
It is intended to gate pushes to a production branch.

The workflow contains two pass/fail jobs:

1. **Check Eligibility** — compares the production branch (exclusive) with the
   current commit (inclusive) and passes only when at least one commit is of a
   configured type. The default types are `feat`, `fix`, and `perf`. The job
   fails when no matching commit exists.
2. **From Trunk** — passes only when the pull request originates from the
   repository's default branch or a branch named `staging`. It fails for any
   other source branch.

There is no final aggregator job. Require both checks on the production branch:
if either one fails, the push is blocked.

## Usage

Create a workflow in your repository, for example
`.github/workflows/release-eligibility.yaml`:

```yaml
name: Release Eligibility

on:
  pull_request:
    branches: [production]

jobs:
  release-eligibility:
    name: Release Eligibility
    permissions:
      contents: read
    uses: Drazape/releasability-action/.github/workflows/release-eligibility.yaml@main
```

Pin `@main` to a tag or commit SHA if you want a stable version.

The calling job name becomes the first half of the reported status check names.
With the example above, the checks are:

- `release-eligibility / Check Eligibility`
- `release-eligibility / From Trunk`

Require both on the production branch.

If you name the calling job differently, the required check names change with
it. For example, a calling job named `release-gate` reports
`release-gate / Check Eligibility` and `release-gate / From Trunk`.

Keep the caller workflow triggered for every pull request that targets
production. Do not add a `paths:` filter to the caller workflow: a workflow
that never starts reports no check at all, and a required check that is never
reported blocks the pull request indefinitely. Put any path filtering on jobs
inside the workflow instead.

## Commit range

The range is:

```text
origin/<production-branch>..HEAD
```

The production branch is excluded and `HEAD` is included, exactly matching the
usual “commits since production” range. `HEAD` is the commit that
`actions/checkout` checks out for the workflow run (for pull requests this is
the merge commit by default).

If the production branch does not exist yet, the workflow checks the entire
history reachable from `HEAD` and emits a notice. This makes the first release
possible. Fetching is handled by the workflow with `fetch-depth: 0`, plus an
explicit fetch of the production branch.

## Source branch

**From Trunk** compares the source branch with
`github.event.repository.default_branch` and with the literal name `staging`.
For pull requests the source branch is `github.head_ref`; for other events it
falls back to `github.ref_name`. Any other branch fails the job.

If your default branch is named `main`, allowed sources are `main` and
`staging`. A pull request from `feature/...` fails **From Trunk**.

## Inputs

| Input | Default | Description |
| --- | --- | --- |
| `production-branch` | `production` | Branch that represents production. Commits are compared from this branch (exclusive) to the current commit (inclusive). |
| `commit-types` | `feat\|fix\|perf` | Pipe-separated conventional commit types that make a release significant. |

Example with overrides:

```yaml
jobs:
  release-eligibility:
    name: Release Eligibility
    uses: Drazape/releasability-action/.github/workflows/release-eligibility.yaml@main
    with:
      production-branch: prod
      commit-types: feat|fix|perf|revert
```

## Matching rules

A commit subject matches when it starts with one of the configured types,
optionally followed by a scope and a breaking-change marker:

```text
feat: add the thing
feat(api): add the thing
feat!: replace the thing
fix(ui)!: correct the thing
perf: make the thing faster
```

Types are matched case-sensitively, as required by Conventional Commits. Merge
commits and other non-conventional subjects simply do not match.

## Deployment

Because **Check Eligibility** fails when nothing significant exists, a deployment
job that depends on the reusable workflow will not run for a non-release push:

```yaml
jobs:
  release-eligibility:
    name: Release Eligibility
    permissions:
      contents: read
    uses: Drazape/releasability-action/.github/workflows/release-eligibility.yaml@main

  deploy:
    name: Deploy
    needs: release-eligibility
    runs-on: ubuntu-latest
    steps:
      - name: Deploy release
        run: echo "Deploying a significant release"
```
