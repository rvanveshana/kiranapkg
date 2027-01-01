# CLI Commands Reference

Complete reference for every kpkg command, alias, global option, and --json response payload supported by KiranaPkg.

```text
kpkg <command> [arguments] [options]
```

Options may be placed before or after the subcommand and positional arguments. Running `kpkg` with no arguments prints help text and exits with status `0`.

## Global options

| Option | Short | Value | Default | Description |
|---|---|---|---|---|
| `--global` | `-g` | none | `false` | Operate on global user scope (`<KPKG_HOME>/global` and `<KPKG_HOME>/bin`). |
| `--dev` | `-D` | none | `false` | Save package under `devDependencies` and install into `.kirana/dev_deps/`. |
| `--as <name>` | — | string | `""` | Override the inferred package name (useful for direct archive URLs and Git repos). |
| `--dir <path>` | — | path | `cwd()` | Target a specific project directory instead of the current working directory. |
| `--json` | — | none | `false` | Suppress plain terminal prints and emit a single JSON envelope to `stdout`. |
| `--offline` | — | none | `false` | Never access the network; use built-in catalog and local archive cache only. |
| `--force` | — | none | `false` | Overwrite an existing `kirana.json` (`init`) or bypass cached archives (`add`, `sync`). |
| `--help` | `-h` | none | `false` | Print usage help and exit `0`. |
| `--version` | `-v` | none | — | Equivalent to `kpkg version`. |

Passing an unrecognized flag or omitting the value for `--as` or `--dir` emits `E_CLI_USAGE` and exits with status `2`.

---

## `kpkg init [name]`

Creates a starter `kirana.json` manifest in `--dir` (default: current directory).

- **Positional argument**: `name` (optional). Defaults to the basename of `abs_path(--dir)`, or `"kirana-app"` if empty or `"."`.
- **Flags**: `--force`, `--dir <path>`, `--json`.
- **Behavior**: If `kirana.json` already exists and `--force` is not set, emits `[WARN W_MANIFEST_EXISTS]` and leaves the file unmodified (`data.created = false`, exit `0`).
- **JSON `data`**:

```json
{
  "ok": true,
  "path": "/work/my-app/kirana.json",
  "name": "my-app",
  "created": true
}
```

---

## `kpkg search [query]`

Searches the built-in official catalog merged with any custom registries configured in `kirana.json` `"registries"` and `KPKG_REGISTRY_URL`.

- **Positional argument**: `query` (optional). Case-insensitive substring matched against each package's `name`, `kind`, and `desc`. Omit to list all packages.
- **Flags**: `--offline`, `--dir <path>`, `--json`.
- **Behavior**: In terminal mode, emits `[WARN W_NO_MATCHES]` when zero entries match. Under `--offline`, skips remote custom registry fetches.
- **JSON `data`**:

```json
{
  "query": "embedded",
  "packages": [
    {
      "name": "kirana-embedded",
      "repo": "rvanveshana/kirana-embedded",
      "kind": "sdk",
      "default_scope": "global",
      "asset_kind": "sdk",
      "bin": "",
      "desc": "Bare-metal MCU board maps, pin catalogs, HAL, drivers, and RTOS stacks.",
      "docs": "https://rvanveshana.github.io/kirana-embedded/latest/"
    }
  ]
}
```

---

## `kpkg add <spec>` (alias: `kpkg install <spec>`)

Installs a package from any of the five supported specifier formats into project scope (default) or global scope (`-g`).

- **Positional argument**: `spec` (required; emits `E_MISSING_ARG` if omitted).
- **Flags**: `-g`/`--global`, `-D`/`--dev`, `--as <name>`, `--dir <path>`, `--offline`, `--force`, `--json`.
- **Scope rules**:
  - `-g` installs into `<KPKG_HOME>/global/<name>/<version>/`, copies tool binaries into `<KPKG_HOME>/bin/`, and updates `<KPKG_HOME>/global/installed.json`.
  - `-D` installs into `.kirana/dev_deps/<name>/` and writes to `"devDependencies"` in `kirana.json`.
  - Without `-g` or `-D`: if no `kirana.json` exists and the package is a catalog entry with `"default_scope": "global"`, installs globally automatically; otherwise requires `kirana.json` (or fails with `E_NO_MANIFEST`).
- **Manifest & lockfile updates (project scope)**:
  - For registry specs with `"latest"`, records `"^<version>"` (leading `v` stripped) in `kirana.json`.
  - For explicit version ranges, GitHub/Git/HTTPS URLs, or `path:` specs, preserves the specified string.
  - Updates `kirana.lock` with exact `version`, `kind`, `scope`, `source`, `resolved`, `asset`, and `sha256`.
- **JSON `data`**:

```json
{
  "ok": true,
  "name": "kiranavec",
  "version": "v0.1.1",
  "kind": "library",
  "scope": "project",
  "source": "kiranavec",
  "resolved": "https://github.com/rvanveshana/kiranavec/releases/download/v0.1.1/kiranavec-kirana-pkg.tar.gz",
  "asset": "kiranavec-kirana-pkg.tar.gz",
  "sha256": "a4f9...",
  "path": "/work/my-app/.kirana/deps/kiranavec",
  "bin": ""
}
```

---

## `kpkg sync`

Restores and verifies all `"dependencies"` and `"devDependencies"` declared in `kirana.json` using pinned SHA-256 digests from `kirana.lock`.

- **Flags**: `--offline`, `--force`, `--dir <path>`, `--json`.
- **Behavior**:
  - Requires a valid `kirana.json` (`E_NO_MANIFEST` if absent).
  - Reads `kirana.lock` (creating a fresh v1 structure if absent).
  - Passes any 64-char locked SHA-256 as `pinned_sha`, failing with `E_CHECKSUM` if an archive's hash does not match.
  - Writes updated `kirana.lock` when one or more packages were installed.
- **JSON `data`**: `{"installed": [ <install result objects> ]}`.

---

## `kpkg update`

Re-resolves the newest release matching every SemVer constraint in `kirana.json`, re-downloads archives (`force = true`), clears old `pinned_sha` locks, and writes the updated `kirana.lock`.

- **Flags**: `--offline`, `--dir <path>`, `--json`.
- **Behavior**: Shares `cmd_sync(..., is_update=true)`. Verifies upstream `SHA256SUMS.txt` whenever published.
- **JSON `data`**: `{"installed": [ <install result objects> ]}`.

---

## `kpkg remove <name>` (alias: `kpkg rm <name>`)

Removes an installed package from project scope (default) or global scope (`-g`).

- **Positional argument**: `name` (required; emits `E_MISSING_ARG` if omitted).
- **Flags**: `-g`/`--global`, `--dir <path>`, `--json`.
- **Behavior**:
  - With `-g`: removes the executable listed in `installed.json["bin"]`, deletes `<KPKG_HOME>/global/<name>/`, and updates `installed.json`.
  - Without `-g`: requires `kirana.json`, removes `<name>` from `"dependencies"` and `"devDependencies"`, deletes `.kirana/deps/<name>` and `.kirana/dev_deps/<name>`, and removes `<name>` from `kirana.lock`.
  - If `<name>` is not installed, emits `[WARN W_NOT_INSTALLED]` and exits `0` with `data.removed = false`.
- **JSON `data`**: `{"removed": true, "name": "kiranavec", "scope": "project"}`.

---

## `kpkg list` (alias: `kpkg ls`)

Displays installed project dependencies (with on-disk presence check) and globally installed packages.

- **Flags**: `-g`/`--global`, `--dir <path>`, `--json`.
- **Behavior**:
  - Terminal mode with `-g` prints only global packages and their install paths.
  - Terminal mode without `-g` prints project packages (marking missing `.kirana/deps/<name>` folders with `missing (run 'kpkg sync')`) followed by global packages if any exist.
  - `--json` mode always returns both `project` and `global` maps regardless of `-g`.
- **JSON `data`**:

```json
{
  "home": "/home/dev/.local/kirana",
  "bin_dir": "/home/dev/.local/kirana/bin",
  "project": {
    "kiranavec": {
      "name": "kiranavec",
      "spec": "^0.1.1",
      "scope": "project",
      "installed": true,
      "version": "v0.1.1",
      "path": "/work/my-app/.kirana/deps/kiranavec"
    }
  },
  "global": {}
}
```

---

## `kpkg doctor`

Audits host toolchain availability, `PATH` configuration, and manifest/lockfile drift.

- **Flags**: `--dir <path>`, `--json`.
- **Checks performed**:
  1. Runs `kirana --version`, `tar --version`, and `git --version` (5-second timeout each); warns `W_MISSING_TOOL` if missing.
  2. Checks whether `<KPKG_HOME>/bin` is present in `PATH` (`W_NOT_IN_PATH` if missing).
  3. If `kirana.json` exists in `--dir`, runs bidirectional drift detection against `kirana.lock` (`W_LOCK_DRIFT` per discrepancy).
- **JSON `data`**:

```json
{
  "platform": "linux",
  "arch": "x86_64",
  "home": "/home/dev/.local/kirana",
  "bin_dir": "/home/dev/.local/kirana/bin",
  "bin_in_path": true,
  "tools": [
    {"tool": "kirana", "ok": true, "version": "kirana 0.17.1"},
    {"tool": "tar", "ok": true, "version": "tar (GNU tar) 1.35"},
    {"tool": "git", "ok": true, "version": "git version 2.47.0"}
  ],
  "drift": []
}
```

---

## `kpkg cache [list|clean]`

Inspects or purges the shared archive cache at `<KPKG_HOME>/cache/`.

- **Positional argument**: `list` (default when omitted) or `clean`. Any other value emits `E_UNKNOWN_SUBCMD` and exits `1`.
- **Flags**: `--json`.
- **JSON `data` (`list`)**: `{"action": "list", "cache_dir": "...", "files": [{"name": "...", "bytes": 1234}], "total_bytes": 1234}`.
- **JSON `data` (`clean`)**: `{"action": "clean", "cache_dir": "..."}`.

---

## `kpkg version` (or `-v` / `--version`)

Prints the `kpkg` version, host platform/architecture, and active `KPKG_HOME`.

- **Flags**: `--json`.
- **JSON `data`**: `{"version": "0.1.0", "platform": "linux", "arch": "x86_64", "home": "/home/dev/.local/kirana"}`.

## Related references

- [Manifest and Lockfile Reference](../reference/manifest-and-lockfile.md)
- [Sources and Catalog Reference](../reference/sources-and-catalog.md)
- [Diagnostics and Exit Codes](../reference/diagnostics-and-exit-codes.md)
