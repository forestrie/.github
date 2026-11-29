# .github

Organisation profile repository, and the single home for CI machinery shared
across forestrie repositories.

## Policy

[**docs/ci-policy.md**](./docs/ci-policy.md) — binding for every repository
here: secrets never cross a job boundary, a version bump is publishing intent,
scheduled health workflows report their verdict, and a soft path must name the
assertion that catches its silence.

## Reusable actions

| Action                                                       | What it does                                                                    |
| ------------------------------------------------------------ | ------------------------------------------------------------------------------- |
| [`linear-health-alert`](./actions/linear-health-alert)       | one self-resolving Linear issue per `alert_key`, so a red canary is owned within one cycle |
| [`secret-egress-lint`](./actions/secret-egress-lint)         | fails a job that exports secret-derived data — the class GitHub drops silently   |
| [`auto-tag`](./actions/auto-tag)                             | pushes the release / package tags a merge implies                                |

```yaml
- uses: forestrie/.github/actions/<name>@main
```

Each action's README carries its own rationale, inputs and failure modes. They
are tested where they live — see [`.github/workflows/ci.yml`](./.github/workflows/ci.yml).

## Public status badges

`status-*.yml` plus [`scripts/status-mirror.sh`](./scripts/status-mirror.sh)
mirror private workflow verdicts into the public badges on the org profile.
They go **red on silence**, so a source that stops reporting is never mistaken
for a healthy one.

| Mirror | Source | Red after | What the source checks |
|:--|:--|:--|:--|
| `status-endpoints.yml` | `forest-1` `forestrie-status.yaml` | 8 h | reachability of the public per-lane SCRAPI endpoints (scitt-configuration, register-grant, onboard) and the forest-2 external-dns / cert-manager machinery |
| `status-lane-a.yml` | `release-orchestrator` `qualify-dev.yml` | 26 h | the Lane A (dev) T3 system suites that gate promotion |
| `status-lane-b.yml` | `release-orchestrator` `qualify-stage.yml` | 26 h | the Lane B (stage) T3 system suites that gate promotion |

- **Liveness is not qualification.** The endpoints badge is a reachability
  probe. It runs no system tests, so it cannot go red on a test regression.
  The qualification badges run system-testing orchestrator-system-e2e. Lane
  A, via `qualify-dev`, captures the release frontier (CLI and service pins
  per ADR-0054), proves it, and publishes it as a `qualified/<run>` GitHub
  Release (ADR-0061). Lane B, via `qualify-stage`, soaks the latest qualified
  release on the stage tier.
- **The full spec inventory, not the Actions conclusion.** Each source checks
  the lane's declared spec inventory (release-orchestrator
  `config/lane-inventory.json`). A spec that silently `test.skip`s, because a
  secret is unset or an env gate is unwired, fails the lane instead of passing
  it.
- **Why mirrors.** The sources live in private repositories, whose `badge.svg`
  GitHub serves only to viewers who can see the repository, so anonymous
  visitors got a broken image. Each source reports its verdict here by
  `repository_dispatch`.
- **Silence is red.** Each mirror also ticks on a schedule and fails when no
  verdict has arrived within the source's expected interval (the "red after"
  column). A badge that stops being updated goes red rather than holding its
  last colour, and a lane that has never reported is red rather than grey.
  Grey previously hid a Lane B whose T3 suite was failing.
- **The 60-day switch-off.** GitHub disables every workflow in a public
  repository with no commits for 60 days, and a disabled workflow ignores
  `repository_dispatch` as well as its schedule while the dispatch API still
  returns success. This repository only changes when the profile does, so on
  2026-10-01 all three mirrors were switched off and the badges froze. Each
  mirror now re-enables itself on every tick, and each source re-enables its
  mirror before dispatching, so a disabled mirror heals on the next report.

## Org profile

[`profile/`](./profile) renders on <https://github.com/forestrie>.
