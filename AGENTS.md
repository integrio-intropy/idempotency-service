# idempotency-service: agent guide

An ASP.NET Core service (.NET 10) that tells integration components whether to process or ignore a message. It runs with Dapr and stores records in a Dapr state store. See [README.md](README.md) for how it works and how to configure it.

## Repository layout

- `src/`: the service
- `test/`: service unit tests
- `client/src/`: the `Intropy.IdempotencyService.Client` NuGet package
- `client/test/`: client unit tests
- `charts/idempotency-service/`: Helm chart
- `api/openapi.yaml`: OpenAPI spec
- `local/`: `docker compose` setup for local development
- `.github/workflows/`: CI (`ci.yml`), release (`release.yml`) and auto-release (`auto-release.yml`)
- `.github/scripts/auto-release-check.sh`: decides whether `main` gets an automatic patch release
- `.github/actions/trivy-scan/`: the CVE scan, shared by CI and release
- `.trivyignore.yaml`: CVEs the scan skips for now
- `renovate.json`: Renovate configuration

## Commands

```bash
dotnet build                                  # build everything
dotnet test                                   # run all unit tests
docker compose -f local/compose.yaml up       # run locally with Dapr
helm lint charts/idempotency-service          # lint the chart
docker build -t idempotency-service:local .   # build the image
```

## Conventions

- Commits use Conventional Commits with a scope, for example `feat(service): ...`, `fix(client): ...`, `fix(chart): ...`, `ci: ...`, `docs: ...`.
- Do not change the version in `charts/idempotency-service/Chart.yaml`. The release workflow sets it from the tag.
- If you change configuration, update the Configuration table in the README and the chart values.

## Releases

Admins release by pushing a version tag. The auto-release workflow also pushes patch tags, but only when every commit since the last release is a Renovate update. Our own commits always need an admin release. **Agents never create, push or delete tags, and never create GitHub releases.** See [Releasing](README.md#releasing) and [Automatic patch releases](README.md#automatic-patch-releases).

The release workflow creates the GitHub release itself as its last step. Using "Publish release" in the GitHub UI does not start a release.

## Dependency updates

Renovate opens dependency PRs. See [Dependency updates](README.md#dependency-updates).

- Every Renovate update that ships is `fix(deps)`, also minor and major ones: the type describes our change, not the size of the dependency's version jump. The exception is a major in the client's dependencies, `fix(deps)!`, because it breaks apps that use the client. `chore(deps)` and `ci(deps)` do not ship. If you change `renovate.json`, keep that mapping, and keep `.github/scripts/auto-release-check.sh` in step with it.
- If you push a fix to a Renovate PR, the squash commit gets your `Co-authored-by` line and the next release needs an admin. That is intended.
- `.github/scripts/auto-release-check.sh` and `.github/workflows/auto-release.yml` are copied to business-incident-service and message-resender. Keep the copies in sync.
- Test the auto-release script against a throwaway repo before you change it. A wrong decision publishes a release.

## CVE scan

Every PR and every release scans the image with Trivy. The scan fails on any HIGH or CRITICAL CVE that has a fix. A failed scan blocks the release. See [Vulnerability scanning](README.md#vulnerability-scanning).

When the scan fails:

1. Fix the CVE if you can. Usually that means updating a package version, or rebuilding so the build picks up a newer base image.
2. If it cannot be fixed right away, add an entry to `.trivyignore.yaml` with a `statement` (why, and where the fix is tracked) and an `expired_at` date at most 45 days ahead. Never add an entry without an expiry date. A maintainer must approve it in review.

When you change the scan, change it in `.github/actions/trivy-scan/action.yml`, so CI and release stay the same. Trivy is pinned by version and checksum. Do not replace it with `aquasecurity/trivy-action` or `setup-trivy`, and pin any new third-party action by commit SHA.
