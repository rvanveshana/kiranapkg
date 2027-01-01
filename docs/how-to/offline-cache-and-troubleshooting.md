# How to Use the Offline Cache and Troubleshoot Errors

Inspect or purge the shared archive cache, run air-gapped offline builds, and resolve common kpkg errors including SHA-256 mismatches, rate limits, and PATH warnings.

Every remote archive downloaded by `kpkg` is cached once under `<KPKG_HOME>/cache/` and verified on every reuse. This guide covers cache management, `--offline` workflows, and concrete fixes for the most common diagnostics.

## Inspect and clean the shared cache

List all cached archive filenames and their byte sizes:

```bash
kpkg cache list
```

Running `kpkg cache` without a subcommand defaults to `list`. Example output:

```text
Shared Cache (/home/dev/.local/kirana/cache): 2 file(s), 4189312 bytes
  kiranalint-v0.6.1-kiranalint-linux-x86_64.tar.gz  (3842048 bytes)
  kiranavec-v0.1.1-kiranavec-kirana-pkg.tar.gz  (347264 bytes)
```

To reclaim disk space or force clean downloads on the next install, clear the cache directory:

```bash
kpkg cache clean
```

Expected output:

```text
[INFO]  Cleared shared package cache at /home/dev/.local/kirana/cache
```

Clearing the cache does **not** remove installed packages in `.kirana/deps/` or `<KPKG_HOME>/global/`.

## Work offline (`--offline`)

Pass `--offline` to guarantee zero network access for `add`, `sync`, and `search`:

```bash
# Populate cache while online (or copy KPKG_HOME/cache from a build host)
kpkg sync

# Later, in an air-gapped environment or offline container:
kpkg sync --offline
```

What works and what does not under `--offline`:

- **Works offline**:
  - `kpkg search --offline` (searches the 11 built-in official catalog packages; skips remote custom registries).
  - `kpkg add path:../my-lib --offline` and `kpkg sync --offline` for `path:` dependencies.
  - Direct HTTPS archive URLs (`https://...tar.gz`) whose archive file is already present in `<KPKG_HOME>/cache/` (still verified against `kirana.lock` SHA-256).
- **Fails offline**:
  - Any uncached archive triggers `[ERROR E_OFFLINE_MISS]`.
  - Any `git+https://` source triggers `[ERROR E_OFFLINE_GIT]`.
  - Registry (`kiranavec`) and `github:owner/repo` installs still query the GitHub Releases API to resolve release tags before checking the cache; if no network is reachable, they report `[ERROR E_NETWORK]`. For strictly air-gapped machines, vendor local copies with `path:` or direct archive URLs pre-warmed into `KPKG_HOME/cache`.

## Troubleshoot common errors and warnings

### `E_CHECKSUM` — SHA-256 verification failed

```text
[ERROR E_CHECKSUM] SHA-256 verification failed for 'kiranavec-kirana-pkg.tar.gz' (corrupted or tampered archive).
        detail: expected=a4f9... actual=91cd...
        hint:   Re-run with --force to re-download, or verify the release checksum on the upstream repository.
```

`kpkg` automatically deletes the mismatched file from `<KPKG_HOME>/cache/` before exiting. Common causes and fixes:

1. **Interrupted download or stale cache file**: Re-run with `--force` (`kpkg sync --force` or `kpkg add <pkg> --force`).
2. **Upstream archive re-uploaded at the same URL**: Inspect the upstream release checksum. If the change is legitimate, run `kpkg update` to re-pin the new digest in `kirana.lock`.

### `E_RATE_LIMIT` — GitHub API rate limit reached

```text
[ERROR E_RATE_LIMIT] GitHub API rate limit reached (HTTP 403) while querying 'rvanveshana/kiranalint'.
        hint:   Set environment variable GITHUB_TOKEN (or GH_TOKEN) to increase the limit from 60 to 5,000 req/hr.
```

Export a personal access token (no special scopes required for public repositories) or use `secrets.GITHUB_TOKEN` in GitHub Actions:

```bash
export GITHUB_TOKEN="ghp_..."
```

### `W_NOT_IN_PATH` — Global bin directory is not on `PATH`

Appears during `kpkg add -g` for CLI tools and during `kpkg doctor` when `<KPKG_HOME>/bin` is missing from `PATH`. Add the exact path printed in the `hint:` line to your user `PATH` (see [Tutorial 2: Global Tools and Embedded SDKs](../tutorials/02-global-tools-and-sdks.md#step-3-add-the-global-bin-directory-to-path)) and restart your shell.

### `E_UNSAFE_ARCHIVE` — Path traversal blocked

```text
[ERROR E_UNSAFE_ARCHIVE] Blocked unsafe archive containing path traversal entry '../evil.sh'.
        hint:   Do not install untrusted archives that attempt to write outside the package directory.
```

`kpkg` runs `tar -tf` (or `unzip -Z1`) before extracting and blocks any entry with `..`, leading `/`, leading `~`, or a Windows drive letter (`C:`). No files are written to staging or `.kirana/deps/`. Verify the archive was built with relative paths inside the package root.

### `E_INVALID_PACKAGE` — Directory is not a valid Kirana package

Triggered when an extracted archive, Git clone, or `path:` folder contains none of: a valid `kirana.json`, any `.krn` file (searched up to depth 2), a `boards/` + `hal/` SDK layout, a top-level `.dll`/`.so`/`.dylib`, or the expected tool binary. Check that the URL points to the package archive rather than an HTML redirect page, or add a `kirana.json` to the package root.

### `E_HASH_TOOL` or `E_EXTRACT` — Missing OS helper

- **Windows**: `kpkg` uses `C:\Windows\System32\tar.exe` (bsdtar, built into Windows 10/11) for archives and `certutil` (with PowerShell `Get-FileHash` fallback) for SHA-256. Explicitly preferring `System32\tar.exe` avoids Git Bash's GNU `tar` misinterpreting `C:\` / `D:\` drive letters as remote hostnames.
- **Linux / macOS**: Ensure `tar` (and optionally `unzip` for `.zip` files) plus `sha256sum` or `shasum` are installed and on `PATH`. Run `kpkg doctor` to verify.

### `E_LOCKFILE_PARSE` or `W_LOCKFILE_CORRUPT`

If `kirana.lock` was corrupted by a Git merge conflict, delete `kirana.lock` and regenerate it cleanly from `kirana.json`:

```bash
rm kirana.lock
kpkg sync
```

## Related guides

- [Diagnostics and Exit Codes](../reference/diagnostics-and-exit-codes.md) for the complete reference of every `E_*` and `W_*` code.
- [Architecture and Resolution Pipeline](../topics/architecture-and-resolution.md) for how caching, hashing, extraction, and rollback swaps work internally.
