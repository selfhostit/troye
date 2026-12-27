# Changelog

What changed in each release of Troye. Installs update to the newest release; see
[docs/deploy.md](docs/deploy.md#updates-and-versions).

## Unreleased

- The workflows use github/codeql-action 4.39.7, which fixes GHSA-r4rr-x8p7-qv2x.
- Images are built with the Go version in `backend/go.mod` (now 1.27.5) instead of the
  one in the build image, so a Go security fix reaches the image with the go.mod bump.
- Go 1.27.5 and golang.org/x/net 0.64.0 (with x/crypto 0.60.0, x/sync 0.25.0, x/sys
  0.50.0 and x/text 0.44.0), which fix GO-2026-7037, GO-2026-7038, GO-2026-7039,
  GO-2026-7049, GO-2026-7051 and GO-2026-7052.
- Reminders to log: at 9 pm when a meal is missing from today, and once a day after 8 hours
  of eating time with nothing logged. They respect fasting days and eating windows, and
  each can be turned off in Me › Notifications.
- Nutrition screen, after a few weeks of data: your real daily burn measured from what you
  ate and how your weight moved, with a one-tap budget built on it (and back to the
  formula); nutrients drifting up or down over 4 weeks; and the weekday that runs over.
- Progress tab: the Weight screen now sits next to a new Nutrition screen with a chart per
  nutrient (daily bars, 7-day average, target), warnings when last week's average of
  calories, protein, carbs, fat, fiber, sugar or salt was off target, and estimates for days
  you didn't log or only half logged. The Monday summary names up to two warnings.
- Every published image carries a software bill of materials (SBOM), and an OpenSSF
  Scorecard run checks the repository's security practices every week.
- golang.org/x/net 0.62.0, which fixes GO-2026-6860.
- SECURITY.md: how to report a problem privately, and how quickly fixes ship.
- Security scans on every pull request and every Monday: CodeQL, govulncheck, Grype
  (web and worker dependencies, released images), dependency review and gitleaks.
- The containers' filesystems are read-only apart from `pb_data` and `/tmp`.
- The compose file follows the major version (`:0`) instead of `:latest`, and the
  installer fetches the compose files of the newest release instead of `main`.

## 0.1.0 (2026-11-04)

- Releases: a `vX.Y.Z` tag publishes `:X.Y.Z`, `:X.Y`, `:X` and `:latest`, and installs follow
  `:latest`, so they only update to a release. `main` publishes `:edge`.
- Every published image has a signed provenance attestation (`gh attestation verify`).
- Security and maintenance section in the README.
