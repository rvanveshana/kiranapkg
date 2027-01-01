# Architecture and Resolution Pipeline

How kpkg parses package specifiers, resolves GitHub releases and assets, verifies SHA-256 digests, blocks Zip-Slip traversal, validates packages, and swaps directories safely.

`kpkg` is written in pure KiranaLang across 13 focused modules in `src/` and compiles to a single native binary via `kirana build src/main.krn` while also running identically on the Kirana bytecode VM.

## Module architecture

Each module owns a single responsibility with explicit boundaries:

| Module | Responsibility |
|---|---|
| `main.krn` | CLI entrypoint, command/alias dispatch (`install`, `rm`, `ls`), `--json` serialization, exit codes `0`/`1`/`2`. |
| `cli.krn` | Flag and positional argument parser (`parse_cli_args`) and formatted help output (`usage_text`). |
| `commands.krn` | High-level subcommand handlers returning uniform `{ok, command, version, data, diagnostics}` envelopes. |
| `sources.krn` | Specifier parser for all 5 source kinds, HTTPS enforcement, package name validation, bigram typo suggestions. |
| `semver.krn` | SemVer 2.0 parser, comparator, range validator, `satisfies()`, and `pick_best_version()`. |
| `registry.krn` | Built-in 11-package catalog, custom HTTPS registry merging, GitHub Releases API and asset selection. |
| `installer.krn` | Cached downloader (`kirana.http` + `curl` fallback), SHA-256 verification, Git/path installers, rollback swap, global store. |
| `archive.krn` | OS-native SHA-256 hashing, `SHA256SUMS.txt` parsing, pre-extraction Zip-Slip audit, safe extraction, package validation. |
| `manifest.krn` | `kirana.json` loading, validation, starter creation, mutation helpers, and zero-recursion 2-space JSON pretty-printer. |
| `lockfile.krn` | Schema-v1 `kirana.lock` persistence and bidirectional manifest/lockfile drift detection. |
| `paths.krn` | Cross-platform `KPKG_HOME` resolution, `.kirana/deps` layout, recursive FS ops, VM/AOT-safe `run_os_cmd()`, `PATH` check. |
| `diag.krn` | `DiagLog` collector streaming `[INFO]`/`[WARN]`/`[ERROR]` with `detail:`/`hint:` lines or buffering for `--json`. |
| `strutil.krn` | Locale-independent prefix/suffix, digit/hex64, package character, ASCII comparison, and sorting helpers. |

## End-to-end installation pipeline

Every `kpkg add`, `kpkg sync`, and `kpkg update` installation flows through the same security-first pipeline:

```mermaid
flowchart TD
    A["CLI or manifest specifier"] --> B["parse_source_spec()"]
    B -->|"http:// or git+http://"| X1["Reject: E_INSECURE_URL"]
    B -->|"kind = path"| P1["Validate local dir"]
    B -->|"kind = git"| G1["Shallow git clone --depth 1 into staging"]
    B -->|"kind = registry / github"| R1["GitHub Releases API + pick_best_version()"]
    B -->|"kind = archive"| D1["Check KPKG_HOME/cache"]
    R1 --> D1
    D1 -->|"Cache miss"| D2["Download via kirana.http (fallback: curl)"]
    D1 -->|"Cache hit"| H1["compute_sha256()"]
    D2 --> H1
    H1 --> H2{"Verify pinned_sha or SHA256SUMS.txt"}
    H2 -->|"Mismatch"| X2["Delete cached file & abort: E_CHECKSUM"]
    H2 -->|"Match or warn W_NO_CHECKSUM"| S1["inspect_archive_safety() (tar -tf / unzip -Z1)"]
    S1 -->|"Unsafe entry"| X3["Block before write: E_UNSAFE_ARCHIVE"]
    S1 -->|"Safe"| E1["extract_archive() into staging + unwrap single root"]
    P1 --> V1["validate_kirana_package()"]
    G1 --> V1
    E1 --> V1
    V1 -->|"Invalid"| X4["Clean staging & abort: E_INVALID_PACKAGE"]
    V1 -->|"Valid"| W1["Rollback-safe directory swap into target"]
    W1 -->|"project scope"| M1["Update kirana.json + kirana.lock"]
    W1 -->|"global scope"| M2["Install bin (if tool) + update global/installed.json"]
```

## Key design decisions

### 1. Security checks run before extraction or mutation

- **HTTPS enforcement**: `parse_source_spec()` rejects `http://` and `git+http://` before any network client is called (`E_INSECURE_URL`). Custom registries in `load_catalog()` enforce `https://` (`W_INSECURE_REGISTRY`).
- **Pre-extraction Zip-Slip guard**: `extract_archive()` always runs `inspect_archive_safety()` first using `tar -tf` (or `unzip -Z1` fallback for `.zip`). Any path starting with `/` or `~`, containing a drive specifier (`C:`), or containing a `..` segment aborts with `E_UNSAFE_ARCHIVE` before `dest_dir` is even created.
- **Staging isolation**: Archives and Git clones unpack into `<KPKG_HOME>/staging/` and pass `validate_kirana_package()` before touching `.kirana/deps/` or `<KPKG_HOME>/global/`.

### 2. Platform-safe subprocess and archive tooling

- **Windows `bsdtar`**: On Windows, `archive.tar_bin()` checks for `C:\Windows\System32\tar.exe` and invokes it directly instead of relying on `PATH`. This prevents MSYS/Git Bash GNU `tar` from misinterpreting Windows drive letters (`D:\...`) as remote SSH hostnames.
- **Download fallback**: `_download_to_file()` tries `kirana.http.download_file()` first with a 120-second timeout and automatically falls back to `curl -fsSL -A kpkg/0.1.0` for complex CDN or S3 redirect chains.
- **Closed stdin & bounded timeouts**: `paths.run_os_cmd()` closes `stdin` immediately after spawning a subprocess and enforces explicit millisecond timeouts (5s for `doctor` checks, 30s for hashing/inspection, 60s for extraction, 120s for downloads/clones) using `kirana.process` primitives that behave identically in VM and Native AOT modes.

### 3. Single-root unwrapping and package classification

GitHub source tarballs and many release archives wrap all files inside a single top-level directory (for example `acme-kiranavec-a1b2c3d/`). After extraction, `extract_archive()` unwraps a single top-level directory automatically **unless** its name is one of six reserved package subfolders: `src`, `lib`, `boards`, `bin`, `include`, or `arch`.

`validate_kirana_package()` then classifies the package root in strict priority order:

1. `"tool"` — when an `expected_bin` stem matches a file at `<root>/<bin>[.exe]` or `<root>/bin/<bin>[.exe]`.
2. `"sdk"` — when both `boards/` and `hal/` subdirectories exist.
3. `"library"` — when `kirana.json` exists or any `.krn` file is found within depth 2 (excluding `.git`).
4. `"native-library"` — when a top-level `.dll`, `.so`, or `.dylib` file exists.

### 4. Asset selection strategy on GitHub Releases

When resolving a GitHub release via `resolve_github_release()`, `_pick_release_asset()` inspects all release assets for `SHA256SUMS.txt` (case-insensitive) and then selects the download archive according to `asset_kind`:

1. `"sdk"`: Prefers assets containing `"sdk"` ending in `.zip` (Windows) or `.tar.gz` (Linux/macOS), then any `.tar.gz`/`.zip`.
2. `"pkg"`: Prefers assets containing `"kirana-pkg"` ending in `.tar.gz` or `.zip`.
3. Platform suffix match (`"platform"`, `"toolchain"`, and fallback): Matches host suffixes in order — Windows (`windows-<arch>.zip`, `windows-x86_64.zip`, `win-<arch>.zip`), Linux (`linux-<arch>.tar.gz`, `linux-x86_64.tar.gz`), macOS (`macos-<arch>.tar.gz`, `darwin-<arch>.tar.gz`).
4. Generic archive fallback: Any `.tar.gz`, `.tgz`, or `.zip` asset.
5. Source tarball fallback: GitHub's auto-generated `tarball_url` (`source-<tag>.tar.gz`).

### 5. Rollback-safe directory replacement

When installing into an existing destination directory, `_swap_dir_safe()` copies the existing tree to `<dest>.kpkg_bak`, removes `<dest>`, copies the staged package via `copy_tree()` (skipping `.git`), and deletes the backup on success. If the copy fails partway through, it restores `<dest>.kpkg_bak` back to `<dest>` before re-raising the error.

## Related guides

- [Scopes, Lockfile, and SemVer](../topics/scopes-lockfile-and-semver.md) for scope isolation, lockfile determinism, and SemVer range semantics.
- [Sources and Catalog Reference](../reference/sources-and-catalog.md) for exact specifier grammar and catalog metadata.
