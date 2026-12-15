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
- `.github/` — CI and release workflows, and the shared CVE scan
- `.trivyignore.yaml` — CVEs the image scan skips for now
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

## Releasing

Only admins can release. A release starts when an admin pushes a version tag:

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
7. **Create the GitHub release** with generated release notes. Release candidates are marked as pre-releases.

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
