# KiranaPkg (`kpkg`)

Official package manager for the **KiranaLang** ecosystem — written in pure KiranaLang and compiled to a single, fast native binary.

`kpkg` manages both **project-local dependencies** (`.kirana/deps` and `.kirana/dev_deps`, tracked in `kirana.json` and `kirana.lock`) and **global user tools & SDKs** (`kiranalint`, `kiranadoc`, `kiranareport`, `kirana-embedded`), with a shared SHA-256 download cache across all projects.

## Why `kpkg`?

- **Five Package Sources Out of the Box**: Install from the curated official catalog, any GitHub repo (`github:owner/repo`), any Git server (`git+https://...` — GitLab, Bitbucket, Gitea, private servers), any direct HTTPS archive (`.tar.gz`, `.tgz`, `.zip`), or a local directory (`path:../my-lib`).
- **Deterministic & Verified**: Verifies `SHA256SUMS.txt` when published, blocks Zip-Slip / path traversal before extracting, checks that downloaded archives are genuine Kirana packages, and locks exact versions and SHA-256 digests in `kirana.lock`.
- **Crystal-Clear Diagnostics**: Every failure, warning, or edge case prints a stable diagnostic code (`[ERROR E_...]`, `[WARN W_...]`, `[INFO]`), plain-English explanation, and an actionable `hint:` telling you how to fix it.
- **IDE & CI Ready**: Every single command supports `--json` for structured output (used by the KiranaLang VS Code Extension) and `--offline` for air-gapped builds.

## Quick Start

```bash
# 1. Initialize a Kirana project manifest
kpkg init my-app

# 2. Search official packages
kpkg search

# 3. Install a library into your project (.kirana/deps + kirana.json + kirana.lock)
kpkg add kiranavec

# 4. Install ecosystem CLI tools and the Embedded SDK globally
kpkg add -g kiranalint
kpkg add -g kiranadoc
kpkg add -g kirana-embedded

# 5. Install any third-party Kirana package from GitHub, GitLab, HTTPS archive, or disk
kpkg add github:acme/kirana-http@v1.0.0
kpkg add git+https://gitlab.com/team/my-utils.git#main
kpkg add https://releases.example.com/my-pkg-v0.2.0.tar.gz --as my-pkg
kpkg add path:../shared-lib

# 6. Restore all dependencies on a teammate's machine or in CI
kpkg sync

# 7. Check environment health and lockfile drift
kpkg doctor
```

## Storage Layout

| Scope | Windows | Linux / macOS |
|---|---|---|
| Shared download cache | `%LOCALAPPDATA%\kirana\cache\` | `~/.local/kirana/cache/` |
| Global tools & SDKs (`-g`) | `%LOCALAPPDATA%\kirana\global\` | `~/.local/kirana/global/` |
| Global executables (`-g`) | `%LOCALAPPDATA%\kirana\bin\` | `~/.local/kirana/bin/` |
| Project runtime deps | `.kirana/deps/<pkg>/` | `.kirana/deps/<pkg>/` |
| Project dev deps (`-D`) | `.kirana/dev_deps/<pkg>/` | `.kirana/dev_deps/<pkg>/` |

Override the shared user data directory anywhere (for CI or isolated testing) with `KPKG_HOME`.

## Documentation

Full guides, CLI reference, diagnostic codes, and private registry setup:
- **Docs Portal**: [https://rvanveshana.github.io/kiranapkg/latest/](https://rvanveshana.github.io/kiranapkg/latest/)

## Building & Testing Locally

```bash
kirana test
kirana build src/main.krn -o dist/kpkg
kiranalint --kdoc --strict src tests
```

---
**Author:** Ravikirana Byadarahalli · **Sponsor:** [RV Anveshana](https://rvanveshana.com)
