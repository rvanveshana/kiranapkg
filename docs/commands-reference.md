# CLI Commands & Diagnostics

Every `kpkg` command works cleanly in both interactive terminal mode and machine-readable `--json` mode.

## Command Summary

| Command | Description | Common Flags |
|---|---|---|
| `kpkg init [name]` | Creates a starter `kirana.json` in the target folder. | `--force`, `--dir`, `--json` |
| `kpkg search [query]` | Searches official and custom registries by name, kind, or description. | `--offline`, `--json` |
| `kpkg add <spec>` | Installs a package from registry, GitHub, Git, HTTPS archive, or local path. | `-g`, `-D`, `--as`, `--offline`, `--force`, `--dir`, `--json` |
| `kpkg sync` | Installs and verifies every dependency listed in `kirana.json` & `kirana.lock`. | `--offline`, `--force`, `--dir`, `--json` |
| `kpkg update` | Re-resolves latest versions matching `kirana.json` ranges and updates `kirana.lock`. | `--dir`, `--json` |
| `kpkg remove <name>` | Removes a package from project scope (or global scope with `-g`). | `-g`, `--dir`, `--json` |
| `kpkg list` | Displays project and global installed packages with paths and versions. | `-g`, `--dir`, `--json` |
| `kpkg doctor` | Verifies `kirana`, `tar`, `git`, `PATH`, and `kirana.json`/`kirana.lock` drift. | `--dir`, `--json` |
| `kpkg cache [list\|clean]` | Lists cached archive files and sizes, or wipes the shared cache. | `--json` |
| `kpkg version` | Prints `kpkg` version, OS/arch, and active `KPKG_HOME`. | `--json` |

## Exit Codes

- `0` — Command succeeded (possibly with `[WARN]` advisories).
- `1` — Operation failed (network error, checksum mismatch, invalid package, missing manifest, etc.).
- `2` — CLI usage error (unknown command, unknown flag, or missing flag value).

## Diagnostic Format & Codes

In terminal mode, `kpkg` formats every message consistently:

```text
[INFO]  Downloading kiranalint@v0.1.1 (kiranalint-windows-x86_64.zip)...
[WARN W_NOT_IN_PATH] Global bin directory is not on your PATH.
        hint:   Add 'C:\Users\you\AppData\Local\kirana\bin' to your PATH so you can run 'kiranalint.exe' directly.
```

```text
[ERROR E_UNKNOWN_PACKAGE] Package 'kirnalint' was not found in the registry.
        hint:   Did you mean 'kiranalint'? Run 'kpkg search' to view official packages, or install any repo with 'kpkg add github:owner/repo'.
```

### Common Error & Warning Codes

| Code | Level | Meaning & Resolution |
|---|---|---|
| `E_UNKNOWN_PACKAGE` | Error | Package not in registry; suggests close typos (`Did you mean ...?`). |
| `E_INSECURE_URL` | Error | Plain `http://` URL refused; switch to `https://` or `path:`. |
| `E_UNSUPPORTED_URL` | Error | Direct HTTPS URL is not `.tar.gz`/`.tgz`/`.zip`; use `git+https://` for Git repos. |
| `E_CHECKSUM` | Error | SHA-256 mismatch against `SHA256SUMS.txt` or `kirana.lock`; re-run with `--force`. |
| `E_UNSAFE_ARCHIVE` | Error | Archive contains `..`, absolute path, or drive letter (Zip-Slip blocked). |
| `E_INVALID_PACKAGE` | Error | Extracted archive/directory is not a valid Kirana package/tool/SDK. |
| `E_NO_MANIFEST` | Error | Project command run without `kirana.json`; run `kpkg init` or pass `-g`. |
| `E_MANIFEST_PARSE` | Error | Malformed JSON syntax in `kirana.json`. |
| `E_RATE_LIMIT` | Error | GitHub API rate limit reached; export `GITHUB_TOKEN` or `GH_TOKEN`. |
| `E_OFFLINE_MISS` | Error | `--offline` requested for an uncached archive; run online once first. |
| `W_NO_CHECKSUM` | Warn | Upstream archive lacked `SHA256SUMS.txt`; computed SHA-256 locked locally. |
| `W_NOT_IN_PATH` | Warn | Global `bin/` directory is not yet in `PATH`. |
| `W_LOCK_DRIFT` | Warn | `kirana.json` and `kirana.lock` disagree; run `kpkg sync`. |
| `W_MISSING_TOOL` | Warn | Optional or required helper (`kirana`, `tar`, `git`) missing from `PATH`. |

## Machine-Readable `--json` Schema

Every command with `--json` prints a single JSON object to `stdout`:

```json
{
  "ok": true,
  "command": "list",
  "version": "0.1.0",
  "data": { "...": "..." },
  "diagnostics": {
    "errors": 0,
    "warnings": 0,
    "infos": 0,
    "items": []
  }
}
```
