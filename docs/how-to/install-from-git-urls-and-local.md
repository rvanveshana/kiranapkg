# How to Install from GitHub, Git URLs, HTTPS Archives, and Local Paths

Install third-party or in-development KiranaLang packages from GitHub releases, arbitrary Git hosts, direct HTTPS tarballs or zips, and local directories.

`kpkg` is not limited to the 11 packages in the official catalog. You can install any valid KiranaLang package hosted on GitHub, GitLab, Bitbucket, Gitea, a self-hosted HTTPS server, or your own filesystem.

## Install from any GitHub repository (`github:owner/repo`)

Use `github:<owner>/<repo>` to resolve a repository's published GitHub Releases:

```bash
# Latest stable release
kpkg add github:acme/kirana-http

# Specific release tag or SemVer range
kpkg add github:acme/kirana-http@v1.2.0
kpkg add github:acme/kirana-http@^1.0.0
```

How `kpkg` resolves `github:` specifiers:

1. Queries `https://api.github.com/repos/<owner>/<repo>/releases?per_page=30` (skipping draft releases).
2. Selects the highest tag matching the constraint (or `"latest"` when omitted).
3. Chooses the best release asset matching your OS and architecture (`windows-x86_64.zip`, `linux-x86_64.tar.gz`, `macos-aarch64.tar.gz`, etc.), falling back to any `.tar.gz`/`.tgz`/`.zip` asset, and finally to the release's `tarball_url` (`source-<tag>.tar.gz`).
4. Verifies `SHA256SUMS.txt` if published alongside the release assets. If absent, `kpkg` emits `[WARN W_NO_CHECKSUM]` and pins the locally computed SHA-256 in `kirana.lock`.

If the repository has no published GitHub Releases yet, `kpkg` reports `[ERROR E_NO_RELEASES]` and hints to install via `git+https://...` instead.

## Install from any Git server (`git+https://...`)

Use `git+https://` (or any `https://...repo.git` URL) for GitLab, Bitbucket, Gitea, Codeberg, self-hosted Git servers, or GitHub repos without releases:

```bash
# Default branch
kpkg add git+https://gitlab.com/team/kirana-utils.git

# Specific branch or tag via #ref
kpkg add git+https://gitlab.com/team/kirana-utils.git#main
kpkg add git+https://git.company.com/core/protocol.git#v2.1.0
```

Behavior to keep in mind:

- `kpkg` runs `git clone --depth 1` (with `--branch <ref>` when `#<ref>` is specified) into `<KPKG_HOME>/staging/`, with a 120-second timeout and closed `stdin` so Git never hangs on interactive credential prompts.
- The resolved commit hash from `git rev-parse HEAD` is recorded in `kirana.lock` under `"sha256"`, and `.git` metadata is stripped when copying into `.kirana/deps/<name>/`.
- Git installs require network access; running with `--offline` fails immediately with `[ERROR E_OFFLINE_GIT]`.
- Plain `git+http://` URLs are rejected with `[ERROR E_INSECURE_URL]`.

For private Git servers, configure Git credential helpers or `.netrc` before invoking `kpkg`.

## Install from a direct HTTPS archive URL

Point `kpkg add` directly at any `.tar.gz`, `.tgz`, or `.zip` archive hosted over HTTPS (query parameters such as signed S3/GCS URLs are supported):

```bash
kpkg add https://releases.example.com/my-pkg-v0.2.0.tar.gz
kpkg add "https://artifacts.example.com/pkg.zip?token=abc" --as my-pkg
```

Validation and security checks applied to every direct archive:

1. **HTTPS enforcement**: Plain `http://` URLs fail immediately with `[ERROR E_INSECURE_URL]`.
2. **Extension check**: URLs whose path (ignoring `?query`) does not end in `.tar.gz`, `.tgz`, or `.zip` fail with `[ERROR E_UNSUPPORTED_URL]`.
3. **Pre-extraction Zip-Slip scan**: Every archive member is listed with `tar -tf` (or `unzip -Z1`) before extraction. Any `..`, leading `/`, `~`, or Windows drive letter (`C:`) aborts with `[ERROR E_UNSAFE_ARCHIVE]`.
4. **Package validation**: After single-root directory unwrapping, `kpkg` verifies the directory contains `kirana.json`, `.krn` source files, a `boards/`+`hal/` SDK layout, a native library (`.dll`/`.so`/`.dylib`), or a tool binary; otherwise it aborts with `[ERROR E_INVALID_PACKAGE]`.
5. **Lockfile pinning**: Because direct archive URLs have no companion `SHA256SUMS.txt`, `kpkg` emits `[WARN W_NO_CHECKSUM]` on first install and pins the computed SHA-256 in `kirana.lock`. Future `kpkg sync` runs fail with `[ERROR E_CHECKSUM]` if the upstream file changes silently.

## Install from a local directory (`path:...`)

Use `path:` when developing a library alongside an application or sharing internal packages inside a monorepo:

```bash
# Relative to the project directory
kpkg add path:../shared-lib

# Absolute path
kpkg add path:/opt/kirana-libs/math-core
```

How `path:` installs work:

- `kpkg` checks the given path directly first, then resolves it relative to `--dir` (the project directory). If neither exists as a directory, it fails with `[ERROR E_PATH_NOT_FOUND]`.
- The directory is validated as a Kirana package and copied into `.kirana/deps/<name>/` (or `.kirana/dev_deps/<name>/` with `-D`), excluding `.git/`.
- `kirana.lock` records `"version": "local"`, `"asset": "path"`, and `"sha256": "local-path"`.
- Local path installs work completely offline (`kpkg add path:../shared-lib --offline` and `kpkg sync --offline`).
- Because files are copied (not symlinked), re-run `kpkg sync` after editing files in `../shared-lib` to refresh `.kirana/deps/<name>/`.

## Control the installed package name with `--as`

By default, `kpkg` resolves the installed directory and `kirana.json` dependency key in this order:

1. If you pass `--as <name>`, that exact name is always used (validated against `[A-Za-z0-9._-]`, max 64 chars, no `..` or slashes).
2. Otherwise, if the extracted package has a valid `kirana.json` with a valid `"name"` field, `kpkg` uses that manifest name.
3. Otherwise, `kpkg` falls back to the name inferred from the repo, archive filename (with `.tar.gz`/`.tgz`/`.zip`/`.git` stripped), or local folder basename.

```bash
kpkg add https://releases.company.com/internal-sdk-2.3.tar.gz --as company-sdk
```

This writes `"company-sdk": "https://releases.company.com/internal-sdk-2.3.tar.gz"` in `kirana.json` and installs it to `.kirana/deps/company-sdk/`.

## Related guides

- [Sources and Catalog Reference](../reference/sources-and-catalog.md) for the full specifier grammar and name-inference rules.
- [Architecture and Resolution Pipeline](../topics/architecture-and-resolution.md) for details on archive unwrapping and package validation.
- [Private Registries and CI Workflows](../how-to/private-registries-and-ci.md) for authenticating private GitHub repositories and custom indexes.
