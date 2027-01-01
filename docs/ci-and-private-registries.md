# CI Workflows & Private Registries

`kpkg` is built for deterministic CI pipelines and private enterprise or team package catalogs.

## Using `kpkg` in GitHub Actions

```yaml
- name: Restore Kirana dependencies
  env:
    GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
  run: |
    kpkg sync
    kpkg doctor --json
```

Passing `GITHUB_TOKEN` (or `GH_TOKEN`) automatically raises GitHub's API rate limit from 60 requests/hour to 5,000 requests/hour and enables access to private GitHub repositories via `github:org/private-pkg`.

### Caching Across CI Runs

Point `KPKG_HOME` to a directory persisted by `actions/cache`:

```yaml
- uses: actions/cache@v4
  with:
    path: ${{ runner.temp }}/kpkg-home/cache
    key: kpkg-${{ runner.os }}-${{ hashFiles('kirana.lock') }}

- name: Sync packages
  env:
    KPKG_HOME: ${{ runner.temp }}/kpkg-home
    GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
  run: kpkg sync
```

## Custom & Private Registries

You can extend the official package catalog with one or more private HTTPS registry index files — either per-project in `kirana.json` or globally via `KPKG_REGISTRY_URL`.

### 1. Declare in `kirana.json`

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

### 2. Or set via environment variable

```bash
export KPKG_REGISTRY_URL="https://packages.mycompany.com/kirana/registry.json"
kpkg search
```

### 3. Registry JSON Schema

A custom registry endpoint serves a simple static JSON document:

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
    }
  }
}
```

If a custom registry URL is temporarily unreachable, `kpkg` emits `[WARN W_REGISTRY_UNREACHABLE]` with the underlying network detail and continues serving the official catalog and local cache cleanly.
