# Intropy Idempotency Service

The Idempotency Service provides distributed message idempotency checking for integration components within the Intropy ecosystem. It ensures that messages are processed exactly once, while also handling message updates based on timestamps.

## How it works

A component processes a message and asks the service whether to **proceed** or **ignore**, supplying:

- **Component** — which integration is processing the message
- **Id** — unique identifier for the message
- **Hash** — SHA-256 hash of the message content
- **Timestamp** — when the message was created/updated

Decision logic:

| Stored state | Hash matches | Newer timestamp | Result |
|---|---|---|---|
| No record | — | — | **Proceed** (NoPreviousData) |
| Record exists | yes | — | **Ignore** (SameData) |
| Record exists | no | yes | **Proceed** (NewerData) |
| Record exists | no | no | **Ignore** (StaleData) |

## Configuration

| Setting | Environment variable | Default | Description |
|---|---|---|---|
| `DaprComponentsConfig:StateStoreName` | `DaprComponentsConfig__StateStoreName` | — (required) | Name of the Dapr state store component used to persist records. |
| `IdempotencyConfig:RecordTtl` | `IdempotencyConfig__RecordTtl` | `30.00:00:00` (30 days) | How long a committed record is retained before it expires. |

`RecordTtl` is a .NET `TimeSpan` in `[d.]hh:mm:ss` form — `30.00:00:00` is 30 days, `12:00:00` is 12 hours. It must be greater than zero; the service fails to start otherwise.

The TTL is stamped onto each record when it is committed, so changing `RecordTtl` only affects records committed afterwards — it does not re-age records already in the state store.

Via the Helm chart:

```yaml
idempotency:
  recordTtl: "30.00:00:00"
```

## Repository layout

- `src/` — the ASP.NET Core service
- `client/src/` — the `Intropy.IdempotencyService.Client` NuGet package
- `client/test/`, `test/` — unit tests
- `charts/idempotency-service/` — Helm chart
- `api/openapi.yaml` — OpenAPI spec
- `local/` — `docker compose` setup for local development
- `.github/` — CI, release and auto-release workflows, and the shared CVE scan
- `.trivyignore.yaml` — CVEs the image scan skips for now
- `renovate.json` — Renovate configuration for dependency updates
- `AGENTS.md` — guide for coding agents (`CLAUDE.md` points to it)

## Running locally

```bash
docker compose -f local/compose.yaml up
```

## Client library

Install the NuGet package:

```bash
dotnet add package Intropy.IdempotencyService.Client
```

Register it:

```csharp
builder.Services.AddIdempotencyServiceClient(options =>
{
    options.AppId = "idempotency-service";
});
```

Use it:

```csharp
var info = new MessageInfo(
    Component: "my-component",
    Id: messageId,
    Hash: ComputeSha256(content),
    Timestamp: DateTimeOffset.UtcNow);

var status = await idempotencyClient.GetStatusAsync(info);
if (status.Action == Action.Proceed)
{
    // process...
    await idempotencyClient.CommitAsync(info);
}
```

See [`client/src/README.md`](client/src/README.md) for the full client API reference.

## Dependency updates

[Renovate](https://docs.renovatebot.com) (the Mend-hosted app) keeps dependencies up to date. The configuration is in [`renovate.json`](renovate.json).

- It runs on Monday mornings (Europe/Stockholm) and only targets `main`.
- It updates NuGet packages, the `Dockerfile` base images and GitHub Actions. Base images and actions are pinned by digest. It does not touch `local/`, `Dockerfile.debug` or Trivy.
- It stays on .NET 10 (LTS).
- A new version must be at least 3 days old. Our own `Intropy.*` packages, base images and security fixes do not wait.
- Security fixes skip the schedule and get the `security` label.

Updates are grouped, and the commit type says whether the update ships:

| Group | Patch and digest | Minor | Major |
|---|---|---|---|
| Service (`src/`) | `fix(deps)`, automerged | `feat(deps)`, review | `feat(deps)!`, review |
| Client (`client/src/`) | `fix(deps)`, automerged | `feat(deps)`, review | `feat(deps)!`, review |
| Base images (`Dockerfile`) | `fix(deps)`, automerged | `feat(deps)`, review | `feat(deps)!`, review |
| Test dependencies | `chore(deps)`, automerged | `chore(deps)`, automerged | `chore(deps)`, review |
| GitHub Actions | `ci(deps)`, automerged | `ci(deps)`, automerged | `ci(deps)`, review |

Major updates get a PR only after someone ticks them in the Dependency Dashboard issue. Automerge waits for the required checks on `main`.

Keep the PR title when you merge a Renovate PR. The [automatic patch release](#automatic-patch-releases) reads it.

## Releasing

A release starts when a version tag is pushed. Admins push tags by hand. The auto-release workflow pushes patch tags for Renovate fixes, see [Automatic patch releases](#automatic-patch-releases).

To release by hand (admins only):

```bash
git checkout main && git pull
git tag v1.2.3
git push origin v1.2.3
```

| Tag | Use for | Allowed from |
|---|---|---|
| `vX.Y.Z` | Final release | A commit on `main` |
| `vX.Y.Z-rc.N` | Release candidate (pre-release) | Any branch |

The release workflow runs these steps in order. Each step runs only if the one before it passed:

1. **Validate** the tag format. A final release must be on `main`.
2. **Test** and pack the NuGet package.
3. **Build and scan** the image. The release stops here if the image has a fixable HIGH or CRITICAL CVE. See [Vulnerability scanning](#vulnerability-scanning).
4. **Push the image** to `harbor.intropy.io/platform/idempotency-service`, tagged with the version. Final releases also move `latest`.
5. **Push the Helm chart** to `oci://harbor.intropy.io/platform-charts`.
6. **Push the NuGet package** to nuget.org.
7. **Create the GitHub release** with generated release notes. Release candidates are marked as pre-releases. A final release also closes the open `release-needed` issue.

Nothing is published until the scan has passed. The image pushed in step 4 is the image scanned in step 3.

Do not use "Publish release" in the GitHub UI. It does not start a release, and the workflow fails if a GitHub release for the tag already exists.

### When a release fails

If the release stops before step 4, nothing has been published. Only the tag exists. Fix the problem, then either:

- release the next patch version (for example `v1.2.4`), or
- delete the tag and push it again on the fixed commit (admins only):

  ```bash
  git push --delete origin v1.2.3
  git tag -d v1.2.3
  git tag v1.2.3 <fixed-commit>
  git push origin v1.2.3
  ```

If it stops after step 4, some packages were already published. Release the next patch version instead of reusing the tag.

### Automatic patch releases

The auto-release workflow runs every Monday at 09:00 UTC, after Renovate's automerges. It looks at every commit on `main` since the last stable tag (`vX.Y.Z`; release candidates do not count) and decides:

| Commits since the last release | Result |
|---|---|
| All by Renovate, all `fix(deps)`, `chore(deps)` or `ci(deps)`, at least one `fix(deps)` | Tags the next patch version. The release workflow does the rest. |
| All by Renovate, only `chore(deps)` and `ci(deps)` | Nothing. Nothing that ships has changed. |
| Anything else, for example a commit by a person or a `feat(deps)` update | Nothing is tagged. If Renovate updates that ship are waiting, it opens a `release-needed` issue (or updates the open one). An admin releases by hand. |

The job summary of each run lists the commits and the decision. To check by hand, run the workflow from the Actions tab. It runs as a dry run unless you untick **dry-run**.

The workflow needs:

| Name | Kind | Value |
|---|---|---|
| `RELEASE_APP_CLIENT_ID` | Variable | Client ID of the release GitHub App |
| `RELEASE_APP_PRIVATE_KEY` | Secret in the `release` environment | Private key of the release GitHub App |

The `release` environment only allows the `main` branch and `v*` tags. A workflow on any other branch cannot read its secrets.
| `BOT_AUTHORS` | Variable (optional) | Extended regex of bot author names. Default `renovate\[bot\]`. |

The release app has only **Contents: write** and is a bypass actor on the `tags` ruleset. Tags pushed with the workflow's own `GITHUB_TOKEN` would not start the release workflow.

## Vulnerability scanning

Every pull request, every push to `main` and every release scans the image with [Trivy](https://trivy.dev). The scan covers the base image, OS packages and .NET libraries, including indirect ones.

- **Blocks:** any HIGH or CRITICAL CVE that has a fix. On a pull request the check fails. On a release, nothing is published.
- **Does not block:** CVEs with no fix, and lower severities.
- **Also blocks:** a scan that cannot run, for example when the vulnerability database download fails. Re-run the job.

Results show up in the job summary of the workflow run, and under **Security → Code scanning** in GitHub.

### Skipping a CVE

If a CVE cannot be fixed right away (for example, there is no fixed base image yet), add it to `.trivyignore.yaml`:

```yaml
vulnerabilities:
  - id: CVE-2026-12345
    statement: No fixed base image yet. Tracked in INTROPY-123.
    expired_at: 2027-01-31
```

- `statement` says why we skip it and where the fix is tracked.
- `expired_at` is at most 45 days ahead. After that date the CVE blocks again.
- The entry is reviewed like any other change.

## License

[MIT](LICENSE)
