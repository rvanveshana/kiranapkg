# KiranaPkg (`kpkg`)

Official package manager for the **KiranaLang** ecosystem — written in pure KiranaLang and compiled to a single native binary.

`kpkg` manages both **project-local dependencies** (`.kirana/deps` and `.kirana/dev_deps`, tracked in `kirana.json` and `kirana.lock`) and **global user tools & SDKs** (`kiranalint`, `kiranadoc`, `kiranareport`, `kirana-embedded`), backed by a shared SHA-256 download cache across all projects.

- **Docs Portal:** [https://rvanveshana.github.io/kiranapkg/latest/](https://rvanveshana.github.io/kiranapkg/latest/)
- **Source Code:** [https://github.com/rvanveshana/kiranapkg](https://github.com/rvanveshana/kiranapkg)

## First steps

```bash
# 1. Initialize a Kirana project manifest
kpkg init my-app

# 2. Search official and custom catalogs
kpkg search

# 3. Install a library into your project (.kirana/deps + kirana.json + kirana.lock)
kpkg add kiranavec

# 4. Install ecosystem CLI tools and the Embedded SDK globally
kpkg add -g kiranalint
kpkg add -g kiranadoc
kpkg add -g kirana-embedded

# 5. Install from GitHub, any Git server, an HTTPS archive, or a local directory
kpkg add github:acme/kirana-http@v1.0.0
kpkg add git+https://gitlab.com/team/my-utils.git#main
kpkg add https://releases.example.com/my-pkg-v0.2.0.tar.gz --as my-pkg
kpkg add path:../shared-lib

# 6. Restore all locked dependencies on another machine or in CI
kpkg sync

# 7. Audit toolchain availability, PATH, and lockfile drift
kpkg doctor
```

---

## Documentation

### Tutorials
Step-by-step hands-on guides for getting productive with `kpkg`:

- [Tutorial 1: Your First Project with kpkg](docs/tutorials/01-first-project.md) — Initialize `kirana.json`, add a library, inspect `kirana.lock`, and restore with `kpkg sync`.
- [Tutorial 2: Global Tools and Embedded SDKs](docs/tutorials/02-global-tools-and-sdks.md) — Install `kiranalint`, `kiranadoc`, `kiranareport`, and `kirana-embedded` globally, configure `PATH`, and run `kpkg doctor`.

### How-to guides
Focused recipes for real-world workflows and problem solving:

- [Install from GitHub, Git URLs, HTTPS Archives, and Local Paths](docs/how-to/install-from-git-urls-and-local.md) — Install third-party packages, override names with `--as`, and develop local packages.
- [Configure Private Registries and CI Workflows](docs/how-to/private-registries-and-ci.md) — Set `GITHUB_TOKEN`, cache `KPKG_HOME/cache` in GitHub Actions, parse `--json`, and host a static HTTPS `registry.json`.
- [Manage Dev Dependencies, Updates, and Removals](docs/how-to/manage-dev-deps-and-updates.md) — Separate `-D` dev dependencies, pick caret/tilde/pinned ranges, upgrade with `kpkg update`, and fix lockfile drift.
- [Use the Offline Cache and Troubleshoot Errors](docs/how-to/offline-cache-and-troubleshooting.md) — Inspect/clean the cache, run `--offline` builds, and resolve `E_CHECKSUM`, `E_RATE_LIMIT`, `W_NOT_IN_PATH`, and `E_UNSAFE_ARCHIVE`.

### Topic guides
Architectural explanations of how `kpkg` works under the hood:

- [Architecture and Resolution Pipeline](docs/topics/architecture-and-resolution.md) — Module layout, release asset selection, SHA-256 verification, pre-extraction Zip-Slip guard, package validation, and rollback-safe swaps.
- [Scopes, Lockfile Determinism, and SemVer](docs/topics/scopes-lockfile-and-semver.md) — Project vs. global storage, `KPKG_HOME` resolution, lockfile pinning, and SemVer 2.0 matching rules.

### Reference
Complete technical specifications grounded directly in the codebase:

- [CLI Commands Reference](docs/reference/cli-commands.md) — Every subcommand (`init`, `search`, `add`/`install`, `sync`, `update`, `remove`/`rm`, `list`/`ls`, `doctor`, `cache`, `version`), every flag, and `--json` response schemas.
- [Manifest and Lockfile Reference](docs/reference/manifest-and-lockfile.md) — Field-by-field schemas for `kirana.json`, `kirana.lock` (v1), and `<KPKG_HOME>/global/installed.json`.
- [Sources, Official Catalog, and Environment Reference](docs/reference/sources-and-catalog.md) — Specifier grammar, all 11 built-in official catalog packages, environment variables, and cache/storage layout.
- [Diagnostics and Exit Codes Reference](docs/reference/diagnostics-and-exit-codes.md) — Exit codes (`0`/`1`/`2`), JSON envelope format, and every `E_*`, `W_*`, and `I000` diagnostic code.

### API reference
Full module-level API documentation is generated directly from KEP-002 `##` docstrings in `src/*.krn` on the [KiranaPkg Docs Portal](https://rvanveshana.github.io/kiranapkg/latest/) (`archive`, `cli`, `commands`, `diag`, `installer`, `lockfile`, `main`, `manifest`, `paths`, `registry`, `semver`, `sources`, `strutil`).

---

## Storage Layout

| Scope | Windows | Linux / macOS |
|---|---|---|
| Shared download cache | `%LOCALAPPDATA%\kirana\cache\` | `~/.local/kirana/cache/` |
| Global tools & SDKs (`-g`) | `%LOCALAPPDATA%\kirana\global\` | `~/.local/kirana/global/` |
| Global executables (`-g`) | `%LOCALAPPDATA%\kirana\bin\` | `~/.local/kirana/bin/` |
| Project runtime deps | `.kirana/deps/<pkg>/` | `.kirana/deps/<pkg>/` |
| Project dev deps (`-D`) | `.kirana/dev_deps/<pkg>/` | `.kirana/dev_deps/<pkg>/` |

Override the shared user data root anywhere (for CI caching or isolated test runs) with `KPKG_HOME`.

## Building & Testing Locally

```bash
kirana test
kirana build src/main.krn -o dist/kpkg
kiranalint --kdoc --strict src tests
kiranadoc --config kiranadoc.json --out site
```

---
**Author:** Ravikirana Byadarahalli · **Sponsor:** [RV Anveshana](https://rvanveshana.com)
