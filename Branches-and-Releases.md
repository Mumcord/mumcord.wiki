# Branches and releases

Mumcord keeps two kinds of long-lived branches: `main`, which is always releasable, and one **milestone branch** per upcoming feature release.

```mermaid
gitGraph
  commit id: "v0.7.2"
  branch milestone/0.8.0
  checkout milestone/0.8.0
  commit id: "feature A"
  commit id: "feature B"
  checkout main
  commit id: "fix (bug)"
  commit id: "v0.7.3" tag: "v0.7.3"
  checkout milestone/0.8.0
  merge main id: "sync main"
  commit id: "feature C"
  checkout main
  merge milestone/0.8.0 id: "release 0.8.0" tag: "v0.8.0"
```

## Which branch?

| Change | Branch and PR target | Released as |
| --- | --- | --- |
| New feature or enhancement of the current milestone | `milestone/<version>`, e.g. `milestone/0.8.0` | the next minor release (`0.8.0`) |
| Bug fix, crash fix, security fix | `main` | a patch release (`0.7.3`, …) |
| CI, dependency update, docs about the released app | `main` | with the next release |

If you are not sure which one fits, ask in the issue. Every pull request names its base branch in its description.

## How it works

1. **Start of a milestone:** `milestone/<version>` is created from `main`.
2. **Features:** branch off the milestone branch, open the pull request against it. CI and E2E run on it as on `main`.
3. **Fixes:** branch off `main`, open the pull request against `main`. A patch release is tagged on `main` when needed.
4. **Keeping in sync:** after something lands on `main`, `main` is merged into the milestone branch with a pull request "chore: sync main into milestone/<version>". It is a merge, never a rebase, because the branch is shared. `CHANGELOG.md` conflicts keep both sides.
5. **Milestone release:** a pull request merges `milestone/<version>` into `main`. With green CI and E2E on `main`, the release is tagged on `main` (see [RELEASING.md](https://github.com/Mumcord/mumcord/blob/main/RELEASING.md)). The milestone branch is then deleted, and the next one is created from `main`.

## Rules

- Release tags only ever point to commits on `main`; the Release workflow checks this. Nothing is released from a milestone branch.
- Never force-push `main` or a milestone branch. Your own feature branch is rebased onto its base before pushing (`--force-with-lease`).
- Every user-visible change adds a line to `## [Unreleased]` in `CHANGELOG.md` on the branch it targets.
