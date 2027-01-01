# Package Sources & URLs

`kpkg` is not locked to a single central server. Anyone can host a valid KiranaLang package on GitHub, GitLab, Bitbucket, Gitea, a self-hosted HTTPS server, or a local folder — and install it directly.

## The 5 Supported Package Specifiers

| Source Type | Example | How `kpkg` Resolves It |
|---|---|---|
| Official / Custom Registry | `kpkg add kiranadb@^0.1.1` | Looks up repo in catalog, resolves highest matching release tag, picks OS/arch asset, verifies `SHA256SUMS.txt`. |
| GitHub Shorthand | `kpkg add github:owner/repo@v1.2.0` | Queries GitHub Releases for `owner/repo`, selects matching tag & asset, verifies checksum if present. |
| Arbitrary Git Repository | `kpkg add git+https://gitlab.com/org/lib.git#v1.0.0` | Runs shallow `git clone --depth 1`, validates package structure, locks exact Git commit SHA. |
| Direct HTTPS Archive | `kpkg add https://cdn.example.com/pkg-1.0.tar.gz` | Downloads archive over HTTPS, scans for path traversal, validates package, locks computed SHA-256. |
| Local Path | `kpkg add path:../my-shared-lib` | Validates local folder and copies it into `.kirana/deps/<name>` for monorepos and local development. |

## Automatic Package Naming & `--as`

When installing from a third-party URL or Git repository, `kpkg` inspects the downloaded package's `kirana.json`:

1. If `kirana.json` has a `"name"` field, `kpkg` uses that name automatically.
2. Otherwise, `kpkg` derives a clean name from the repository or archive filename.
3. Pass `--as <custom-name>` to override the local dependency name explicitly:

```bash
kpkg add https://releases.company.com/internal-sdk-2.3.tar.gz --as company-sdk
```

## What Makes a Valid Kirana Package?

Before placing any downloaded files into `.kirana/deps/` or global storage, `kpkg` validates the extracted staging directory. A valid Kirana package must contain at least one of:

- A valid `kirana.json` manifest
- One or more `.krn` source files
- An Embedded SDK layout (`boards/` + `hal/`)
- A native Kirana library (`.dll`, `.so`, or `.dylib`) or expected Kirana CLI tool binary

If someone passes a URL to a random HTML page or a non-Kirana ZIP file, `kpkg` rejects it cleanly with `[ERROR E_INVALID_PACKAGE]`, deletes the staging folder, and never touches your `kirana.json` or `.kirana/deps/`.

## Security Guarantees

- **HTTPS Only**: Plain `http://` URLs are rejected immediately with `[ERROR E_INSECURE_URL]`. Use `path:../...` for local offline testing.
- **Pre-Extraction Zip-Slip Guard**: Every archive is inspected with `tar -tf` before a single file is written. Entries containing `..`, leading `/`, `~`, or Windows drive letters (`C:`) are blocked with `[ERROR E_UNSAFE_ARCHIVE]`.
- **SHA-256 Integrity**: Official releases include `SHA256SUMS.txt`. Any byte mismatch deletes the corrupted file and aborts with `[ERROR E_CHECKSUM]`. Third-party archives without `SHA256SUMS.txt` emit `[WARN W_NO_CHECKSUM]` and lock the computed SHA-256 digest in `kirana.lock` so future `kpkg sync` runs catch silent upstream mutations.
