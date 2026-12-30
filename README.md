# renovate-config

Shared Renovate preset for TurboCheetah repos. Repos adopt it with:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>TurboCheetah/renovate-config"]
}
```

## What `default.json` does

- Groups all non-major updates into one PR per run (`group:allNonMajor`), so dependency PRs stop colliding with each other.
- Automerges minor, patch, pin, and digest bumps once checks pass.
- Refreshes every lockfile once a week (`lockFileMaintenance`), so transitive dependencies that no direct bump touches don't go stale. These PRs automerge once checks pass.
  - **CI is the only gate.** These PRs can include indirect major bumps, so a repo's checks are what stand between them and the default branch.
  - Repos that want a human on these PRs, or that lack meaningful CI, should set `"lockFileMaintenance": { "automerge": false }`.
- Direct major bumps never automerge — they always need a human. Lock file maintenance (above) is the exception: it can carry indirect major bumps and still automerges.
- Runs on Sundays before noon, labels PRs `Meta: Dependencies`, pins GitHub Action digests, and enables vulnerability alerts.
- For npm dependencies with a `pnpm-lock.yaml`, wait one day before proposing updates to match pnpm's default release age. This doesn't delay GitHub Actions digests or other lockfile formats. Renovate handles vulnerability alerts separately. The package manager still controls transitive versions during lockfile generation.

## Per-repo overrides

Anything a repo needs on top (custom managers, extra grouping, stricter automerge) lives in that repo's own config file, which is applied after the preset. Later rules win.

Repos can set [`minimumReleaseAge`](https://docs.renovatebot.com/key-concepts/minimum-release-age/) for dependency updates. For lockfile maintenance, use the package manager's own release-age setting where supported.
