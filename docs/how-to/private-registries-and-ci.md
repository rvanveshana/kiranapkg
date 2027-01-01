# How to Configure Private Registries and CI Workflows

Authenticate GitHub API requests, host a custom HTTPS registry index, cache downloads across CI builds, and run deterministic kpkg sync in GitHub Actions.

`kpkg` supports deterministic restores, structured `--json` output, and custom HTTPS package catalogs without requiring a proprietary registry server.

## Authenticate GitHub API requests (`GITHUB_TOKEN` / `GH_TOKEN`)

Unauthenticated GitHub API requests are limited to 60 requests per hour per IP address, which shared CI runners exhaust quickly (resulting in `[ERROR E_RATE_LIMIT]` on HTTP 403 or 429).

Set `GITHUB_TOKEN` (checked first) or `GH_TOKEN` in your environment:

```bash
export GITHUB_TOKEN="ghp_your_token_here"
kpkg sync
```

When either variable is set and non-empty, `kpkg` sends `Authorization: Bearer <token>` on GitHub Releases API calls (`https://api.github.com/repos/<owner>/<repo>/releases?per_page=30`). This raises the API quota to 5,000 requests/hour and allows `github:org/private-repo` resolution for repositories your token can read.

## Deterministic installs and caching in GitHub Actions

Use `KPKG_HOME` to isolate the shared cache inside the runner's temporary workspace and persist `<KPKG_HOME>/cache` with `actions/cache`:

```yaml
name: Build & Test

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/cache@v4
        with:
          path: ${{ runner.temp }}/kpkg-home/cache
          key: kpkg-${{ runner.os }}-${{ hashFiles('kirana.lock') }}
          restore-keys: |
            kpkg-${{ runner.os }}-

      - name: Restore Kirana dependencies
        env:
          KPKG_HOME: ${{ runner.temp }}/kpkg-home
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          kpkg sync
          kpkg doctor --json

      - name: Run tests
        run: kirana test
```

Why this pattern works reliably:

- `kpkg sync` pins every archive against its 64-character SHA-256 in `kirana.lock`. Even if a cached file is corrupted, `kpkg` detects the mismatch (`E_CHECKSUM`), deletes the corrupted cache entry, and fails the job rather than silently using bad files.
- Scoping the cache key with `hashFiles('kirana.lock')` invalidates the CI cache automatically whenever dependencies change.
- For fully offline build stages after a cache-warming step, run `kpkg sync --offline`.

## Parse `--json` output in CI scripts

Every `kpkg` subcommand supports `--json`, suppressing terminal log lines and printing a single JSON object to `stdout`. For example, to fail CI if `kpkg doctor` detects lockfile drift (`W_LOCK_DRIFT` is a warning and exits `0` by default):

```bash
kpkg doctor --json | jq -e '.ok == true and (.data.drift | length) == 0'
```

On Windows PowerShell:

```powershell
$rep = (kpkg doctor --json | ConvertFrom-Json)
if (-not $rep.ok -or $rep.data.drift.Count -gt 0) {
    Write-Error "Lockfile drift detected: $($rep.data.drift -join '; ')"
    exit 1
}
```

## Host a custom or private registry catalog

A custom Kirana registry is a static HTTPS JSON document served from any internal web server, S3/GCS bucket, or GitHub Pages site.

### 1. Publish `registry.json`

Serve a JSON object with a `"packages"` map matching the official catalog entry schema:

```json
{
  "schema_version": 1,
  "packages": {
    "company-auth": {
      "name": "company-auth",
      "repo": "mycompany/kirana-auth",
      "kind": "library",
      "default_scope": "project",
      "asset_kind": "pkg",
      "bin": "",
      "desc": "Internal SSO and token helper library.",
      "docs": "https://docs.mycompany.com/kirana-auth/"
    },
    "company-cli": {
      "name": "company-cli",
      "repo": "mycompany/kirana-cli",
      "kind": "tool",
      "default_scope": "global",
      "asset_kind": "platform",
      "bin": "company-cli",
      "desc": "Internal deployment helper CLI.",
      "docs": "https://docs.mycompany.com/kirana-cli/"
    }
  }
}
```

### 2. Configure per-project in `kirana.json`

Add one or more HTTPS URLs to the `"registries"` array in `kirana.json`:

```json
{
  "name": "factory-app",
  "version": "1.0.0",
  "registries": [
    "https://packages.mycompany.com/kirana/registry.json"
  ],
  "dependencies": {
    "company-auth": "^1.2.0"
  }
}
```

### 3. Or configure globally with `KPKG_REGISTRY_URL`

Set `KPKG_REGISTRY_URL` to apply a custom catalog across all projects without editing individual manifests:

```bash
export KPKG_REGISTRY_URL="https://packages.mycompany.com/kirana/registry.json"
kpkg search
kpkg add company-auth
```

### Precedence and failure handling

- `kpkg` starts from the 11 built-in official packages, then merges each URL in `kirana.json` `"registries"` in order, and finally merges `KPKG_REGISTRY_URL` if set. Later entries override earlier entries with the same package name.
- Custom registry URLs must start with `https://`. Plain `http://` URLs are skipped with `[WARN W_INSECURE_REGISTRY]`.
- If a custom registry returns a non-2xx HTTP status (`W_REGISTRY_HTTP`) or is unreachable (`W_REGISTRY_UNREACHABLE`), `kpkg` warns and continues using the official catalog and local cache instead of crashing.
- Passing `--offline` skips all remote custom registry requests immediately.

## Related guides

- [Offline Cache and Troubleshooting](../how-to/offline-cache-and-troubleshooting.md) for air-gapped CI builds and fixing `E_RATE_LIMIT` or `E_CHECKSUM`.
- [Sources and Catalog Reference](../reference/sources-and-catalog.md) for all catalog fields and environment variables.
- [Diagnostics and Exit Codes](../reference/diagnostics-and-exit-codes.md) for the complete `--json` envelope schema.
