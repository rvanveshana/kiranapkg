# Manifest and Lockfile Reference

Complete field-by-field schema reference for kirana.json, kirana.lock (schema v1), and the global installed.json index maintained by kpkg.

All three JSON files are formatted deterministically by `manifest.format_json_pretty()` using 2-space indentation, compact empty containers (`{}` and `[]`), and a trailing newline.

## `kirana.json` (Project Manifest)

Located at `<project_dir>/kirana.json`. Created by `kpkg init` and updated in place by `kpkg add` and `kpkg remove` while preserving all unrelated top-level keys (such as `embedded`, `scripts`, or custom metadata).

### Field reference

| Field | Type | Required | Description |
|---|---|---|---|
| `name` | `string` | Recommended | Package or project identifier (`[A-Za-z0-9._-]`, max 64 chars). Used automatically when another project installs this directory or archive unless overridden with `--as`. |
| `version` | `string` | Recommended | Semantic version of the project (e.g., `"0.1.0"`). Used as fallback version when installing from a local path or untagged archive. |
| `description` | `string` | Optional | Short human-readable description of the project. |
| `entry` | `string` | Optional | Entrypoint `.krn` file (starter default: `"src/main.krn"`). |
| `paths` | `object` | Optional | Source, test, and dependency directory map consumed by `kirana`. |
| `paths.src` | `string` | Optional | Source root (starter default: `"src"`). |
| `paths.tests` | `string` | Optional | Test directory (starter default: `"tests"`). |
| `paths.deps` | `string` | Optional | Runtime dependency directory (starter default: `".kirana/deps"`). |
| `paths.devDeps` | `string` | Optional | Development dependency directory (starter default: `".kirana/dev_deps"`). |
| `registries` | `array<string>` | Optional | Ordered list of custom HTTPS registry JSON URLs merged onto the official catalog. Non-HTTPS URLs are skipped with `W_INSECURE_REGISTRY`. |
| `dependencies` | `object` | Optional | Map of `<pkg_name>: <spec_or_range>` for runtime packages installed into `.kirana/deps/<pkg_name>/`. |
| `devDependencies` | `object` | Optional | Map of `<pkg_name>: <spec_or_range>` for development packages installed into `.kirana/dev_deps/<pkg_name>/`. |

### Complete example

```json
{
  "name": "sensor-gateway",
  "version": "0.3.0",
  "description": "Telemetry collector and vector index service.",
  "entry": "src/main.krn",
  "paths": {
    "src": "src",
    "tests": "tests",
    "deps": ".kirana/deps",
    "devDeps": ".kirana/dev_deps"
  },
  "registries": [
    "https://packages.mycompany.com/kirana/registry.json"
  ],
  "dependencies": {
    "kiranavec": "^0.1.1",
    "kiranadb": "~0.6.1",
    "kirana-http": "github:acme/kirana-http@v1.2.0",
    "protocol": "git+https://gitlab.com/team/protocol.git#v2.0.0",
    "company-sdk": "https://releases.mycompany.com/sdk-1.0.tar.gz",
    "shared-math": "path:../shared-math"
  },
  "devDependencies": {
    "kiranareport": "^0.6.1"
  }
}
```

### How dependency values are resolved during `kpkg sync`

For each key/value pair `<pkg_name>: <spec_str>` in `dependencies` and `devDependencies`:

- If `<spec_str>` starts with `github:`, `git+`, `https://`, or `path:`, `kpkg` parses `<spec_str>` directly with `alias_name = <pkg_name>`.
- Otherwise, `kpkg` constructs `<pkg_name>@<spec_str>` and resolves it as a registry package with SemVer range `<spec_str>`.

---

## `kirana.lock` (Deterministic Lockfile)

Located at `<project_dir>/kirana.lock`. Commit this file to version control alongside `kirana.json`.

### Top-level fields

| Field | Type | Description |
|---|---|---|
| `schema_version` | `integer` | Lockfile schema version (currently `1`). |
| `packages` | `object` | Map of `<pkg_name>` to locked package metadata objects. |

### Per-package entry fields (`packages.<name>`)

| Field | Type | Description |
|---|---|---|
| `version` | `string` | Resolved release tag (`"v0.1.1"`), Git ref/short SHA, `"url"`, or `"local"`. |
| `kind` | `string` | Validated package kind: `"library"`, `"native-library"`, `"tool"`, or `"sdk"`. |
| `scope` | `string` | `"project"` (for `dependencies`) or `"dev"` (for `devDependencies`). |
| `source` | `string` | Original specifier string recorded when the package was added. |
| `resolved` | `string` | Concrete download URL, Git clone URL, or resolved local filesystem path. |
| `asset` | `string` | Downloaded archive filename (e.g., `"kiranavec-kirana-pkg.tar.gz"`), `"git"`, or `"path"`. |
| `sha256` | `string` | 64-character lowercase SHA-256 hex digest for archives, full Git commit SHA for `git+https://`, or `"local-path"` for `path:`. |

### Complete example

```json
{
  "schema_version": 1,
  "packages": {
    "kiranavec": {
      "version": "v0.1.1",
      "kind": "library",
      "scope": "project",
      "source": "kiranavec",
      "resolved": "https://github.com/rvanveshana/kiranavec/releases/download/v0.1.1/kiranavec-kirana-pkg.tar.gz",
      "asset": "kiranavec-kirana-pkg.tar.gz",
      "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
    },
    "shared-math": {
      "version": "local",
      "kind": "library",
      "scope": "project",
      "source": "path:../shared-math",
      "resolved": "../shared-math",
      "asset": "path",
      "sha256": "local-path"
    }
  }
}
```

### Lockfile corruption recovery

- If `kirana.lock` is valid JSON but lacks a `"packages"` object, `load_lockfile()` emits `W_LOCKFILE_CORRUPT` and returns an empty v1 lockfile so `kpkg sync` can regenerate it.
- If `kirana.lock` contains malformed JSON (e.g. unresolved Git merge markers), `load_lockfile()` emits `E_LOCKFILE_PARSE` and aborts; delete `kirana.lock` and run `kpkg sync` to recreate it cleanly.

---

## `<KPKG_HOME>/global/installed.json` (Global Package Index)

Maintained automatically by `installer.load_global_index()` and `installer.save_global_index()` whenever global packages are installed (`kpkg add -g`) or removed (`kpkg remove -g`).

Each top-level key is a globally installed package name mapped to:

| Field | Type | Description |
|---|---|---|
| `name` | `string` | Installed package name. |
| `version` | `string` | Installed version or release tag. |
| `kind` | `string` | Detected kind (`"tool"`, `"sdk"`, `"library"`, or `"native-library"`). |
| `source` | `string` | Original CLI specifier string. |
| `resolved` | `string` | Resolved download URL, Git URL, or local directory path. |
| `sha256` | `string` | Verified SHA-256 digest, Git commit SHA, or `"local-path"`. |
| `path` | `string` | Full installation directory (`<KPKG_HOME>/global/<name>/<version>`). |
| `bin` | `string` | Full path to the installed executable in `<KPKG_HOME>/bin/`, or `""` for non-CLI packages. |

### Example

```json
{
  "kiranalint": {
    "name": "kiranalint",
    "version": "v0.6.1",
    "kind": "tool",
    "source": "kiranalint",
    "resolved": "https://github.com/rvanveshana/kiranalint/releases/download/v0.6.1/kiranalint-linux-x86_64.tar.gz",
    "sha256": "7d1e04b9f2c1...",
    "path": "/home/dev/.local/kirana/global/kiranalint/v0.6.1",
    "bin": "/home/dev/.local/kirana/bin/kiranalint"
  }
}
```

## Related references

- [CLI Commands Reference](../reference/cli-commands.md)
- [Scopes, Lockfile, and SemVer](../topics/scopes-lockfile-and-semver.md)
- [Diagnostics and Exit Codes](../reference/diagnostics-and-exit-codes.md)
