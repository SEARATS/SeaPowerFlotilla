# Releases: merge often, release on purpose

Same process as Keel ([Keel's releases.md](https://github.com/SEARATS/RatsSeaPowerKeel/blob/main/docs/community/releases.md), with the diagram).
Merging only collects work; a release is a snapshot we choose to make and ship to the Steam Workshop and GitHub together.

## Every merge

- Merge into `main` as often as needed; nothing ships.
- Each change adds its bullets under `## Unreleased` at the top of [CHANGELOG.md](../CHANGELOG.md).
- **No version bump in a merge**: `<Version>` in `src/Flotilla/Flotilla.csproj` and the README facts box stay at the last release.
- No virus scan in a merge: it runs on release day.

## Release day

One release owner runs it on their own PC, start to finish.

| # | Step | What |
|---|---|---|
| 1 | Decide | "Today we release", who owns it, the number (table below) |
| 2 | Snapshot | `## Unreleased` becomes `## x.y.z - <date>`; `<Version>` and README facts box set; commit "Release x.y.z"; tag `vx.y.z` |
| 3 | Build + checks from the tag | Release build, offline tests (`tests/Flotilla.Tests`), every program file through VirusTotal |
| 4 | Test round | one run in the test VM when code changed since the last tested build; findings get fixed, then back to step 2 with the same number |
| 5 | Notes once | from the CHANGELOG bullets: GitHub release, Workshop change note, post with a picture |
| 6 | Ship together | Workshop upload of the build from the tag; GitHub release of the same tag right after |
| 7 | Tell people | the release owner posts; `main` gets a fresh empty `## Unreleased` |

## Which number

| Bump | When |
|---|---|
| x.y.**z+1** | only fixes |
| x.**y+1**.0 | new features or settings |
| **x+1**.0.0 | breaks something for players (copies, saved settings) |

## Never

- Bump the version in a normal change.
- Upload a build that is not from a release tag.
- Ship to the Workshop without the GitHub release, or the other way round.
- Skip the virus scan on release day.
