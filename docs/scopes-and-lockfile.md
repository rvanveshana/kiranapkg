# Scopes, Shared Cache & Lockfile

`kpkg` separates **project dependencies** from **global developer tools** while sharing one download cache across both so you never download the same release twice.

## Project Scope (Default)

When you run `kpkg add <pkg>` inside a directory containing `kirana.json`:

- Runtime packages install to `.kirana/deps/<name>/` and are recorded in `kirana.json` under `"dependencies"`.
- Development packages (`kpkg add -D <pkg>`) install to `.kirana/dev_deps/<name>/` and are recorded under `"devDependencies"`.
- Exact resolved versions, download URLs, and SHA-256 digests are written to `kirana.lock`.

Commit `kirana.json` and `kirana.lock` to Git, and add `.kirana/` to `.gitignore`. On a fresh checkout, teammates or CI run:

```bash
kpkg sync
```

`kpkg sync` restores every dependency using the locked SHA-256 digests in `kirana.lock`.

## Global Scope (`-g` / `--global`)

Use `-g` for tools and SDKs shared across all your Kirana projects:

```bash
kpkg add -g kiranalint
kpkg add -g kiranadoc
kpkg add -g kiranareport
kpkg add -g kirana-embedded
```

Global installations are placed under the unified Kirana LocalData directory:

- **Windows**: `%LOCALAPPDATA%\kirana\`
  - `global\<pkg>\<version>\` — full installed package or SDK
  - `global\installed.json` — machine-readable global package index
  - `bin\` — active CLI executables (`kiranalint.exe`, `kiranadoc.exe`, etc.)
- **Linux / macOS**: `~/.local/kirana/`
  - `global/<pkg>/<version>/`
  - `global/installed.json`
  - `bin/`

> **VS Code Integration**: The KiranaLang VS Code Extension automatically discovers `kpkg`, globally installed `kiranalint`, and `kirana-embedded` board maps in this exact LocalData directory.

## Shared Download Cache & Offline Mode

Every downloaded archive is stored once in `<KPKG_HOME>/cache/`.

- Re-installing the same version in another project reuses the cached file instantly and still re-verifies its SHA-256 hash.
- Pass `--offline` (`kpkg sync --offline`) to guarantee zero network access — ideal for air-gapped environments or reproducible CI containers.
- Inspect or clear the cache anytime:

```bash
kpkg cache list
kpkg cache clean
```

## Updating Versions & Checking Drift

- `kpkg sync` installs exact locked versions and fails if a cached or downloaded file does not match `kirana.lock`.
- `kpkg update` resolves the latest versions still matching the SemVer ranges in `kirana.json` (`^0.1.1`, `~0.6.0`, etc.) and refreshes `kirana.lock`.
- `kpkg doctor` checks whether `kirana.json` and `kirana.lock` have drifted out of sync and warns with `[WARN W_LOCK_DRIFT]`.
