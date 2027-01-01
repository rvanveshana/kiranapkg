# Diagnostics and Exit Codes Reference

Complete catalog of every kpkg exit code, terminal format, --json output envelope, and every E_*, W_*, and I000 diagnostic code.

Every `kpkg` subcommand emits structured diagnostics through `diag.DiagLog`, ensuring identical codes and hints in both terminal output and `--json` mode.

## Process exit codes

| Exit Code | Meaning | Triggered by |
|---|---|---|
| `0` | Success (including runs with `[WARN]` advisories) | Command completed without any recorded errors (`res["ok"] == true`), or `--help` printed. |
| `1` | Runtime or operation failure | Any error recorded during execution (network error, checksum mismatch, missing manifest, invalid package, extraction failure, etc.). |
| `2` | CLI usage error | Unknown flag, missing value for `--as` or `--dir` (`E_CLI_USAGE`), or unrecognized subcommand (`E_UNKNOWN_COMMAND`). |

## Terminal output format

In default (non-JSON) mode, `DiagLog` formats every message consistently:

```text
[INFO]  <message>
        hint: <optional follow-up tip>

[WARN <CODE>] <message>
        detail: <optional underlying OS/HTTP/parser error>
        hint:   <actionable suggestion>

[ERROR <CODE>] <message>
        detail: <optional underlying OS/HTTP/parser error>
        hint:   <concrete recovery step>
```

## Machine-readable `--json` envelope

Every command run with `--json` prints exactly one JSON object to `stdout` (even when exiting `1` or `2`):

```json
{
  "ok": true,
  "command": "doctor",
  "version": "0.1.0",
  "data": {},
  "diagnostics": {
    "errors": 0,
    "warnings": 1,
    "infos": 4,
    "items": [
      {
        "level": "warn",
        "code": "W_NOT_IN_PATH",
        "message": "Global bin directory '/home/dev/.local/kirana/bin' is not on PATH.",
        "detail": "",
        "hint": "Add it to PATH so tools installed with 'kpkg add -g' can be run directly."
      }
    ]
  }
}
```

Note that `E_CLI_USAGE` (exit `2`) emits `{"ok": false, "command": "", "diagnostics": {...}}` (omitting `version` and `data`), and `E_UNKNOWN_COMMAND` (exit `2`) emits `{"ok": false, "command": "<cmd>", "data": {}, "diagnostics": {...}}`.

Informational messages recorded via `diag.info()` always carry `"level": "info"` and `"code": "I000"`.

---

## Error codes (`E_*`)

### CLI & argument errors

| Code | Exit | Source | Cause & Resolution |
|---|---|---|---|
| `E_CLI_USAGE` | `2` | `main.krn` / `cli.krn` | Unknown flag or missing value for `--as` or `--dir`. Run `kpkg --help`. |
| `E_UNKNOWN_COMMAND` | `2` | `main.krn` | Unrecognized subcommand. Valid commands: `init`, `search`, `add`/`install`, `sync`, `update`, `remove`/`rm`, `list`/`ls`, `doctor`, `cache`, `version`. |
| `E_MISSING_ARG` | `1` | `commands.krn` | Required `<spec>` missing for `kpkg add` or `<name>` missing for `kpkg remove`. |
| `E_UNKNOWN_SUBCMD` | `1` | `commands.krn` | Unknown subcommand passed to `kpkg cache` (must be `list` or `clean`). |

### Specifier & catalog errors

| Code | Exit | Source | Cause & Resolution |
|---|---|---|---|
| `E_INVALID_SPEC` | `1` | `sources.krn` | Empty specifier, missing directory after `path:`, or malformed `github:owner/repo`. |
| `E_INVALID_NAME` | `1` | `sources.krn` | Package name or `--as` alias violates `[A-Za-z0-9._-]`, length 1–64, or contains `..` / slashes / spaces. |
| `E_INVALID_VERSION` | `1` | `sources.krn` | Invalid SemVer range expression after `@` (e.g., compound range or non-numeric component). |
| `E_INSECURE_URL` | `1` | `sources.krn` | Plain `http://` or `git+http://` URL refused. Switch to `https://` or `path:`. |
| `E_UNSUPPORTED_URL` | `1` | `sources.krn` | Direct `https://` URL does not end in `.tar.gz`, `.tgz`, or `.zip`. Prefix Git repositories with `git+`. |
| `E_UNKNOWN_PACKAGE` | `1` | `installer.krn` | Registry name not found in official or custom catalogs; hint includes closest bigram typo match (`Did you mean ...?`) when found. |

### Network & GitHub Releases errors

| Code | Exit | Source | Cause & Resolution |
|---|---|---|---|
| `E_NETWORK` | `1` | `registry.krn` | Could not connect to `api.github.com`. Check network/proxy or use cached/local packages. |
| `E_REPO_NOT_FOUND` | `1` | `registry.krn` | GitHub returned HTTP 404 for `<owner>/<repo>`. Verify spelling or set `GITHUB_TOKEN` for private repos. |
| `E_RATE_LIMIT` | `1` | `registry.krn` | GitHub API returned HTTP 403 or 429. Export `GITHUB_TOKEN` or `GH_TOKEN` (raises limit from 60 to 5,000 req/hr). |
| `E_HTTP_STATUS` | `1` | `registry.krn` | Unexpected non-2xx HTTP status from GitHub API. |
| `E_NO_RELEASES` | `1` | `registry.krn` | Repository has zero published GitHub Releases. Install via `git+https://github.com/<owner>/<repo>.git`. |
| `E_VERSION_NOT_FOUND` | `1` | `registry.krn` | No non-draft release tag satisfies the requested SemVer range. Hint lists available tags. |
| `E_NO_ASSET` | `1` | `registry.krn` | Matched release has no archive asset or `tarball_url` for the host platform/arch. |
| `E_DOWNLOAD` | `1` | `installer.krn` | Both native `kirana.http.download_file()` and fallback `curl -fsSL` failed to fetch the archive. |

### Cache, integrity, extraction & validation errors

| Code | Exit | Source | Cause & Resolution |
|---|---|---|---|
| `E_OFFLINE_MISS` | `1` | `installer.krn` | `--offline` is set and the required archive is not present in `<KPKG_HOME>/cache/`. Run online once to populate cache. |
| `E_OFFLINE_GIT` | `1` | `installer.krn` | `--offline` is set for a `git+https://` source. Run online or switch to `path:`. |
| `E_GIT_CLONE` | `1` | `installer.krn` | `git clone --depth 1` failed (missing `git`, invalid URL/ref, auth failure, or 120s timeout). |
| `E_PATH_NOT_FOUND` | `1` | `installer.krn` | Directory specified in `path:<dir>` does not exist directly or relative to `--dir`. |
| `E_HASH_TOOL` | `1` | `installer.krn` | OS SHA-256 helper failed (`certutil`/PowerShell on Windows, `sha256sum`/`shasum` on Unix). |
| `E_CHECKSUM` | `1` | `installer.krn` | Archive SHA-256 did not match `kirana.lock` `pinned_sha` or upstream `SHA256SUMS.txt`. Corrupted cache file is deleted automatically; retry with `--force` or verify upstream. |
| `E_UNSAFE_ARCHIVE` | `1` | `installer.krn` | Pre-extraction scan detected `..`, leading `/`, leading `~`, or Windows drive letter (`C:`). Blocked before writing files. |
| `E_EXTRACT` | `1` | `installer.krn` | `tar -xf` (or `unzip -q -o` fallback) failed or archive was empty. |
| `E_INVALID_PACKAGE` | `1` | `installer.krn` | Extracted or local directory has no valid `kirana.json`, `.krn` sources, `boards/`+`hal/` SDK, native `.dll`/`.so`/`.dylib`, or expected tool binary. |

### Manifest & lockfile I/O errors

| Code | Exit | Source | Cause & Resolution |
|---|---|---|---|
| `E_NO_MANIFEST` | `1` | `manifest.krn` / `commands.krn` | Project-scoped command run without `kirana.json`. Run `kpkg init` or pass `-g`. |
| `E_MANIFEST_READ` | `1` | `manifest.krn` | Could not read `kirana.json` (permissions or I/O error). |
| `E_MANIFEST_FORMAT` | `1` | `manifest.krn` | `kirana.json` root JSON value is not an object (`{ ... }`). |
| `E_MANIFEST_PARSE` | `1` | `manifest.krn` | Malformed JSON syntax in `kirana.json`. |
| `E_MANIFEST_WRITE` | `1` | `manifest.krn` | Could not write `kirana.json`. Check permissions or file locks. |
| `E_LOCKFILE_PARSE` | `1` | `lockfile.krn` | Malformed JSON syntax in `kirana.lock`. Delete `kirana.lock` and run `kpkg sync`. |
| `E_LOCKFILE_WRITE` | `1` | `lockfile.krn` | Could not write `kirana.lock`. Check directory permissions. |

---

## Warning codes (`W_*`)

Warnings do not set `ok: false` and do not cause a non-zero exit code on their own.

| Code | Source | Meaning & Recommended Action |
|---|---|---|
| `W_MANIFEST_EXISTS` | `manifest.krn` | `kpkg init` found an existing `kirana.json` and preserved it. Pass `--force` to overwrite. |
| `W_NO_MATCHES` | `commands.krn` | `kpkg search <query>` matched zero catalog entries (terminal mode). |
| `W_NOT_INSTALLED` | `commands.krn` | `kpkg remove` target is not installed in the requested scope. |
| `W_MISSING_TOOL` | `commands.krn` | `kpkg doctor` could not run `kirana`, `tar`, or `git` on `PATH`. |
| `W_NOT_IN_PATH` | `commands.krn` / `installer.krn` | `<KPKG_HOME>/bin` is not present on `PATH`. Add it to invoke `-g` CLI tools directly. |
| `W_LOCK_DRIFT` | `commands.krn` | `kirana.json` and `kirana.lock` disagree on declared packages. Run `kpkg sync`. |
| `W_LOCKFILE_CORRUPT` | `lockfile.krn` | `kirana.lock` is missing a valid `"packages"` dict and will be regenerated on `kpkg sync`. |
| `W_NO_CHECKSUM` | `installer.krn` | Upstream release or direct URL had no `SHA256SUMS.txt`; computed SHA-256 is pinned in `kirana.lock`. |
| `W_SHA_FETCH` | `installer.krn` | Fetching `SHA256SUMS.txt` failed; computed SHA-256 will be recorded in `kirana.lock`. |
| `W_INSECURE_REGISTRY` | `registry.krn` | Custom registry URL did not start with `https://` and was skipped. |
| `W_REGISTRY_HTTP` | `registry.krn` | Custom registry returned a non-2xx HTTP status and was skipped. |
| `W_REGISTRY_UNREACHABLE` | `registry.krn` | Network failure reaching custom registry; official catalog and cache remain usable. |

## Related guides

- [Offline Cache and Troubleshooting](../how-to/offline-cache-and-troubleshooting.md) for step-by-step remediation recipes.
- [CLI Commands Reference](../reference/cli-commands.md) for every command's JSON `data` schema.
