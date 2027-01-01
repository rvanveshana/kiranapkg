# Scopes, Lockfile Determinism, and SemVer

How kpkg separates project and global scopes, resolves KPKG_HOME across platforms, enforces SHA-256 lockfile integrity, and evaluates SemVer 2.0 ranges.

Understanding how scopes, the shared cache, `kirana.lock`, and SemVer constraints interact makes multi-project development and CI builds predictable.

## Storage scopes and directory layout

`kpkg` maintains two independent installation scopes backed by one shared download cache:

```mermaid
flowchart LR
    subgraph User["Shared User Data (KPKG_HOME)"]
        C["cache/\nVerified .tar.gz / .zip archives"]
        G["global/\n<pkg>/<version>/ + installed.json"]
        B["bin/\nActive CLI binaries on PATH"]
        S["staging/\nTemporary unpack & validation"]
    end
    subgraph Proj["Project Directory (--dir or cwd)"]
        M["kirana.json\nDeclared ranges & registries"]
        L["kirana.lock\nPinned versions, URLs & SHA-256"]
        D[".kirana/deps/<pkg>/\nRuntime dependencies"]
        DD[".kirana/dev_deps/<pkg>/\nDev dependencies (-D)"]
    end
    C -->|"Reuse & verify SHA-256"| S
    S -->|"kpkg add / sync"| D
    S -->|"kpkg add -D"| DD
    S -->|"kpkg add -g"| G
    G -->|"CLI tool executable"| B
```

### How `KPKG_HOME` is resolved

`paths.kpkg_home()` checks environment variables in strict order:

1. **`KPKG_HOME`** (if set and non-blank) — overrides the default on every OS.
2. **Windows**: `%LOCALAPPDATA%\kirana` -> `%USERPROFILE%\AppData\Local\kirana` -> `<cwd>\.kirana_home`.
3. **Linux / macOS**: `$XDG_DATA_HOME/kirana` -> `$HOME/.local/kirana` -> `<cwd>/.kirana_home`.

### How `kpkg add` chooses a scope

When you run `kpkg add <spec>`, scope resolution follows four deterministic rules:

1. `-g` / `--global` always selects `"global"`.
2. `-D` / `--dev` always selects `"project"` (targeting `.kirana/dev_deps/` and `devDependencies`).
3. If neither flag is passed and **no `kirana.json` exists** in the target directory, an official or custom registry package with `"default_scope": "global"` (such as `kiranalint`, `kiranadoc`, `kiranareport`, `kirana-embedded`, `kiranapkg`, or `kiranalang`) automatically installs globally with an `[INFO]` notice.
4. Otherwise, scope is `"project"`. If `kirana.json` is absent, `kpkg` aborts with `[ERROR E_NO_MANIFEST]` and suggests `kpkg init` or `-g`.

Note that running `kpkg add kiranalint` **inside** a directory that already has `kirana.json` without `-g` treats it as a project dependency. Always pass `-g` when you want a global tool installation inside a project workspace.

## Lockfile determinism and integrity

`kirana.lock` (schema version `1`) bridges human-editable version ranges in `kirana.json` and bit-for-bit reproducible installs:

- **On `kpkg add`**: Records the resolved tag, `kind`, `scope` (`"project"` or `"dev"`), original `source`, `resolved` download URL (or local path), `asset` name, and 64-character lowercase `sha256` digest (or Git commit SHA for `git+https://`, or `"local-path"` for `path:`).
- **On `kpkg sync`**: For every dependency in `kirana.json`, looks up its prior `sha256` in `kirana.lock`. If a 64-character hex digest is present (i.e. not `"local-path"`), it is passed as `pinned_sha` to `install_package()`. Even if the archive is served from `<KPKG_HOME>/cache/`, `kpkg` recomputes its SHA-256 and compares against `pinned_sha`. Any difference deletes the cached file and aborts with `E_CHECKSUM`.
- **On `kpkg update`**: Passes `pinned_sha = ""` and `force = true`, re-querying upstream releases against the SemVer ranges in `kirana.json`, verifying upstream `SHA256SUMS.txt` when available, and rewriting `kirana.lock` with the updated versions and hashes.
- **Drift detection (`kpkg doctor`)**: `detect_lock_drift()` checks both directions between `kirana.json` (`dependencies` + `devDependencies`) and `kirana.lock` (`packages`), warning with `W_LOCK_DRIFT` for every declared package missing from the lockfile and every locked package no longer declared in the manifest.

## SemVer 2.0 parsing and range matching

`semver.krn` implements a deterministic SemVer 2.0 parser and matcher with zero external dependencies.

### Version parsing (`parse_semver`)

- Trims surrounding whitespace and strips an optional leading `v` or `V` (`v0.7.1` and `0.7.1` are equivalent).
- Strips any `+build` metadata suffix (`1.2.3-rc.1+build5` normalizes to `1.2.3-rc.1`).
- Requires exactly three non-negative ASCII integer components (`major.minor.patch`).
- Preserves any `-prerelease` identifier in `pre`.

### Precedence (`compare_versions`)

1. Numeric comparison on `major`, then `minor`, then `patch`.
2. Stable release (`pre == ""`) always ranks higher than any pre-release of the same `major.minor.patch` (`1.0.0 > 1.0.0-rc.1`).
3. Two pre-releases on the same `major.minor.patch` are compared lexicographically by printable ASCII (`1.0.0-alpha.1 < 1.0.0-rc.1`).
4. If either string is not valid SemVer, falls back to ASCII comparison (`cmp_str`).

### Range operators (`satisfies`)

| Range syntax | Example | Matching rule |
|---|---|---|
| `""`, `"latest"`, `"*"` | `kiranavec@latest` | Any stable release (`pre == ""`). |
| Exact / `=` | `0.6.1`, `v0.6.1`, `=0.6.1` | `compare_versions(v, target) == 0`. |
| Caret (`^`) | `^1.2.0` | `>= 1.2.0` and `major == 1` (`1.x.x`). |
| Caret (`^0.x`) | `^0.6.1` | `>= 0.6.1` and `major == 0, minor == 6` (`0.6.x`). |
| Caret (`^0.0.x`) | `^0.0.3` | Exact match `0.0.3` only (`major == 0, minor == 0, patch == 3`). |
| Tilde (`~`) | `~0.6.1` | `>= 0.6.1` and same `major` and `minor` (`0.6.x`). |
| Relational | `>=0.6.0`, `>0.6.0`, `<=1.0.0`, `<1.0.0` | Standard SemVer precedence comparison. |

### Pre-release fallback in `pick_best_version()`

When resolving `"latest"`, `"*"`, or `""`, `pick_best_version()` selects the highest stable tag. If a repository has **only** pre-release tags (such as `v0.1.0-alpha.1` and `v0.1.0-rc.1`) and zero stable releases, `pick_best_version()` runs a fallback pass and selects the highest valid SemVer pre-release tag (`v0.1.0-rc.1`) instead of failing.

## Related guides

- [Manifest and Lockfile Reference](../reference/manifest-and-lockfile.md) for every field in `kirana.json` and `kirana.lock`.
- [Manage Dev Dependencies, Updates, and Removals](../how-to/manage-dev-deps-and-updates.md) for practical version-pinning workflows.
- [Architecture and Resolution Pipeline](../topics/architecture-and-resolution.md) for how `kpkg` caches and extracts packages.
