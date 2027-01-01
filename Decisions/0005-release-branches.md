# 0005 — Release from release branches (iOS and Android)

**Date:** 2027-01-01

## Context

iOS releases were made by merging `develop` into `main`, and Android was about to do the same. That only works while nobody else is merging: whatever is in `develop` on the day goes into the release. If testing or store review finds a problem, the fix goes through `develop` too, along with anything merged since.

A build can also spend days or weeks in testing and review, and may never go live. Other work shouldn't have to stop during that time.

Upstream Element X uses a different process for each app. On both, a problem is usually fixed by cutting a new version from `develop`. That suits a team that releases every week or two. We release less often and test for longer.

## Decision

Both apps use [git flow](https://nvie.com/posts/a-successful-git-branching-model/), with the differences listed below.

```mermaid
gitGraph
    commit id: "1.1.2 is live"
    branch develop order: 3
    commit id: "feature A"
    branch release/1.2.0 order: 2
    commit id: "upload build 6" tag: "1.2.0-6"
    checkout develop
    commit id: "feature B"
    checkout release/1.2.0
    commit id: "fix, upload build 7" tag: "1.2.0-7"
    checkout main
    merge release/1.2.0 id: "1.2.0 is live"
    checkout develop
    merge main id: "main into develop"
    checkout main
    branch hotfix/1.2.1 order: 1
    commit id: "fix, upload build 8" tag: "1.2.1-8"
    checkout develop
    commit id: "feature C"
    checkout main
    merge hotfix/1.2.1 id: "1.2.1 is live"
    checkout develop
    merge main id: "main into develop again"
```

Feature B was merged after the release branch was cut, so it isn't in 1.2.0. Build 6 never went live, but keeps its tag.

| Branch | What it holds | Starts from | Merges into |
|---|---|---|---|
| `main` | What is live in the store | | `develop` |
| `develop` | Work for the next release | | |
| Feature and fix branches | One change | `develop` | `develop` |
| `chore/merge-upstream-<version>` | A sync with upstream Element X | `develop` | `develop` |
| `release/<version>` | One release being tested | `develop` | `main`, once live |
| `hotfix/<version>` | An urgent fix to the live app | `main` | `main`, once live |

### Making a release

1. Create `release/<version>` from `develop`. Anything merged into `develop` after this goes into the next release.
2. Set the version and build number on that branch. Open a PR into `main` and leave it open.
3. Build from the release branch and upload it for testing (Google Play's internal test track or TestFlight).
4. Tag the commit you built from as `<version>-<build>`, for example `1.2.0-6`. Push only that tag.
5. Fix problems on the release branch. Raise the build number, upload and tag again. **Don't merge `develop` into it.**
6. Release the build that was tested. Don't make a new one.
7. Once it is live, merge the PR into `main` and publish a GitHub Release from that build's tag:
   `gh release create 1.2.0-7 --verify-tag --title "1.2.0" --generate-notes --latest`
8. Merge `main` into `develop`.

If `develop` needs a fix before the release is live, merge the release branch into `develop` early. If a release is abandoned, close its PR and merge any fixes worth keeping into `develop`.

### Making a hotfix

Follow the same steps, but start `hotfix/<version>` from `main` and include only the urgent fix.

If another release is being tested at the time, merge `main` into that release branch once the hotfix is live, or the next release brings the bug back. On Android, that release then needs a new upload with a build number above the hotfix's, because Android won't install a lower number over a higher one.

### Syncing with upstream

We sync on a `chore` branch, `chore/merge-upstream-<version>`, created from `develop` and merged back into it. It is a normal change to `develop`, not a release branch. Merge `develop` into the chore branch as often as needed while working on it. Leave our version and build number alone; they are set on the release branch.

The best time to merge a sync is just after cutting a release, so it gets the longest time in `develop` before it ships.

### Rules

- **Use merge commits** for releases, hotfixes, upstream syncs and `main` into `develop`, not squash or rebase. Otherwise Git loses track of what is already merged, and the same conflicts come back.
- **Never reuse a build number**, including one from a build that never went live. Each upload of the production app needs a higher number than the last.
- **A tag means a build was uploaded. A GitHub Release means it went live.** Automated test builds from PRs and `develop` get neither.
- **Keep unfinished work out of `develop`**, or behind a switch that is off.

### Differences from standard git flow

- `main` changes when a release goes live, not when it is ready.
- Tags go on the commit that was uploaded, not on the merge commit in `main`.
- We merge `main` into `develop`, instead of merging the release branch into both.

## Consequences

- Other work can keep merging into `develop` while a release is tested.
- There is always a record of which commit each uploaded build came from, and of which builds went live.
- It adds a step that is easy to forget: if `main` isn't merged back into `develop`, a fix can go missing from the next release.
- **Android:** 1.1.2 is the first release to work this way ([android#41](https://github.com/The-Forest-Network/the-forest-network-android/pull/41)). `main` is still at 1.0.0 until it goes live, so hotfixes can't start from `main` before then.
- **iOS:** the [release checklist](https://github.com/The-Forest-Network/the-forest-network-ios/blob/develop/.github/ISSUE_TEMPLATE/release.md) still describes the old process, and needs updating before the next release. It already uses the same tag names.
