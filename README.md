# releasability-action

A reusable GitHub Actions workflow that decides whether a commit range contains
a release-worthy change. It is intended to gate releases to a production branch
without turning the repository status red when there is nothing significant to
release.

The workflow contains two jobs:

1. **Check Eligibility** — compares the production branch (exclusive) with the
   current commit (inclusive) and checks whether at least one commit is of a
   configured type. The default types are `feat`, `fix`, and `perf`. This job
   always succeeds; the result is exposed as the `significant` output.
2. **Releasable** — runs only when **Check Eligibility** found a significant
   commit. It never fails: it either runs and passes, or it is skipped.

## Why two jobs?

GitHub treats a job that is skipped by a job-level `if:` condition as a
successful status check. That is the key to this design:

- When the range contains a significant commit, **Releasable** runs and passes.
- When it does not, **Releasable** is skipped, which still counts as success for
  branch protection.

As a result, the production branch can require only **Releasable** and stay
green in both cases. There is no red status for a non-significant release and no
failed deployment for a commit that should not be released.

> **Important:** because a skipped required check counts as success, requiring
> **Releasable** does not by itself block a non-significant push. It marks the
> commit as releasable when a significant commit exists. Gate the actual
> release/deployment workflow on the same result — either on the `significant`
> output or on **Releasable** running — so that production only publishes
> significant releases.

Conventional commit format is assumed to be enforced elsewhere. This workflow
only reads the commit subject and does not re-validate the format.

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
    permissions:
      contents: read
    uses: Drazape/releasability-action/.github/workflows/release-eligibility.yaml@main
```

Pin `@main` to a tag or commit SHA if you want a stable version.

The calling job name becomes the first half of the reported status check name.
With the example above, the checks are:

- `release-eligibility / Check Eligibility`
- `release-eligibility / Releasable`

Require only `release-eligibility / Releasable` on the production branch. Do
not require **Check Eligibility**.

If you name the calling job differently, the required check name changes with
it. For example, a calling job named `releasable` reports
`releasable / Releasable`.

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

## Inputs

| Input | Default | Description |
| --- | --- | --- |
| `production-branch` | `production` | Branch that represents production. Commits are compared from this branch (exclusive) to the current commit (inclusive). |
| `commit-types` | `feat\|fix\|perf` | Pipe-separated conventional commit types that make a release significant. |

Example with overrides:

```yaml
jobs:
  release-eligibility:
    uses: Drazape/releasability-action/.github/workflows/release-eligibility.yaml@main
    with:
      production-branch: prod
      commit-types: feat|fix|perf|revert
```

## Outputs

| Output | Description |
| --- | --- |
| `significant` | `"true"` when the range contains at least one commit of a configured type, otherwise `"false"`. |

The output is available on the calling job, so a deployment job can consume it:

```yaml
jobs:
  release-eligibility:
    permissions:
      contents: read
    uses: Drazape/releasability-action/.github/workflows/release-eligibility.yaml@main

  deploy:
    needs: release-eligibility
    if: needs.release-eligibility.outputs.significant == 'true'
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploying a significant release"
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
