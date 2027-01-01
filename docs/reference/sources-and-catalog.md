# Sources, Official Catalog, and Environment Reference

Exact grammar for all five kpkg source specifiers, complete official package catalog table, custom registry schema, environment variables, and cache layout.

## Package specifier grammar

`sources.parse_source_spec()` evaluates specifiers in the following order:

| Precedence | Kind | Syntax | Examples | Rejections |
|---|---|---|---|---|
| 0 | Guard | `http://...`, `git+http://...` | — | Always rejected (`E_INSECURE_URL`). |
| 1 | `path` | `path:<dir>` | `path:../shared-lib`, `path:/opt/lib` | Empty path (`E_INVALID_SPEC`). |
| 2 | `github` | `github:<owner>/<repo>[@<range>]` | `github:acme/http`, `github:acme/http@v1.0.0`, `github:acme/http@^1.0.0` | Missing owner or repo (`E_INVALID_SPEC`). Optional `.git` suffix on `<repo>` is stripped. |
| 3 | `git` | `git+https://<url>[#<ref>]` or `https://<url>.git[#<ref>]` | `git+https://gitlab.com/org/lib.git#main` | Fails under `--offline` (`E_OFFLINE_GIT`). |
| 4 | `archive` | `https://<url>.(tar.gz\|tgz\|zip)[?<query>]` | `https://cdn.example.com/pkg-1.0.tar.gz` | Any other `https://` extension (`E_UNSUPPORTED_URL`). |
| 5 | `registry` | `<name>[@<range>]` | `kiranavec`, `kiranalint@^0.6.1`, `kiranadb@~0.6.0` | Bad identifier (`E_INVALID_NAME`), bad range (`E_INVALID_VERSION`). |

### Valid package name rules (`is_valid_pkg_name`)

- Length: `1` to `64` characters inclusive.
- Allowed characters: ASCII letters (`A-Z`, `a-z`), digits (`0-9`), hyphen (`-`), underscore (`_`), and dot (`.`).
- Forbidden: `.`, `..`, any substring containing `..`, forward slash (`/`), backslash (`\`), and space (` `).

---

## Official built-in catalog

`registry.official_catalog()` ships 11 curated RV Anveshana packages directly inside `kpkg` (available even under `--offline`):

| Name | Repository | Kind | Default Scope | Asset Kind | CLI Binary | Description |
|---|---|---|---|---|---|---|
| `kiranalang` | `rvanveshana/kiranalang` | `runtime` | `global` | `toolchain` | `kirana` | KiranaLang core compiler, VM, native AOT, WASM, embedded & LSP toolchain. |
| `kiranapkg` | `rvanveshana/kiranapkg` | `tool` | `global` | `platform` | `kpkg` | Official KiranaLang package manager (kpkg) for tools, libs, and SDKs. |
| `kiranalint` | `rvanveshana/kiranalint` | `tool` | `global` | `platform` | `kiranalint` | KEP-001 style and KEP-002 KDoc static analyzer and linter. |
| `kiranadoc` | `rvanveshana/kiranadoc` | `tool` | `global` | `platform` | `kiranadoc` | Fast static documentation generator for KiranaLang projects and APIs. |
| `kiranareport` | `rvanveshana/kiranareport` | `tool` | `global` | `platform` | `kiranareport` | HTML, canonical JSON, and JUnit XML test report generator. |
| `kirana-embedded` | `rvanveshana/kirana-embedded` | `sdk` | `global` | `sdk` | *(none)* | Bare-metal MCU board maps, pin catalogs, HAL, drivers, and RTOS stacks. |
| `kiranaui` | `rvanveshana/kiranaui` | `native-library` | `project` | `platform` | *(none)* | Native reactive GPU desktop UI library for KiranaLang. |
| `kiranadb` | `rvanveshana/kiranadb` | `native-library` | `project` | `platform` | *(none)* | Async SQLite ORM and LRU BlobCache library for KiranaLang. |
| `kiranaimg` | `rvanveshana/kiranaimg` | `native-library` | `project` | `platform` | *(none)* | RAW/EXIF decoding, color grading, and AI tensor image pipeline. |
| `kiranaonnx` | `rvanveshana/kiranaonnx` | `native-library` | `project` | `platform` | *(none)* | Local GPU/CPU ONNX inference bridge and ModelHub for KiranaLang. |
| `kiranavec` | `rvanveshana/kiranavec` | `library` | `project` | `pkg` | *(none)* | Pure-Kirana vector similarity search, pHash, and temporal clustering. |

---

## Custom registry JSON schema

Custom registries configured via `kirana.json` `"registries"` or `KPKG_REGISTRY_URL` must be served over `https://` and return a JSON object containing `"packages"`:

```json
{
  "schema_version": 1,
  "packages": {
    "<package-name>": {
      "name": "<package-name>",
      "repo": "<github-owner>/<github-repo>",
      "kind": "library | native-library | tool | sdk | runtime",
      "default_scope": "project | global",
      "asset_kind": "pkg | platform | sdk | toolchain",
      "bin": "<executable-stem-or-empty>",
      "desc": "<short description>",
      "docs": "https://..."
    }
  }
}
```

---

## Environment variables

| Variable | Platform | Purpose |
|---|---|---|
| `KPKG_HOME` | All | Overrides the shared Kirana LocalData root (`cache/`, `global/`, `bin/`, `staging/`). Highest precedence. |
| `GITHUB_TOKEN` | All | Bearer token sent to GitHub Releases API (5,000 req/hr and private repo access). Checked before `GH_TOKEN`. |
| `GH_TOKEN` | All | Fallback GitHub Bearer token if `GITHUB_TOKEN` is unset or empty. |
| `KPKG_REGISTRY_URL` | All | Single HTTPS URL of a custom registry JSON merged after `kirana.json` `"registries"`. |
| `LOCALAPPDATA` | Windows | Default parent for `%LOCALAPPDATA%\kirana` when `KPKG_HOME` is unset. |
| `USERPROFILE` | Windows | Fallback parent for `%USERPROFILE%\AppData\Local\kirana` if `LOCALAPPDATA` is unset. |
| `XDG_DATA_HOME` | Linux / macOS | Default parent for `$XDG_DATA_HOME/kirana` when `KPKG_HOME` is unset. |
| `HOME` | Linux / macOS | Fallback parent for `$HOME/.local/kirana` when `KPKG_HOME` and `XDG_DATA_HOME` are unset. |
| `PATH` / `Path` | All | Inspected by `paths.is_dir_in_path()` during `kpkg add -g` and `kpkg doctor`. |

---

## Cache and storage layout

| Directory / File | Windows Default | Linux / macOS Default | Purpose |
|---|---|---|---|
| Data root (`KPKG_HOME`) | `%LOCALAPPDATA%\kirana` | `~/.local/kirana` | Unified Kirana LocalData directory. |
| Archive cache | `<KPKG_HOME>\cache\` | `<KPKG_HOME>/cache/` | Downloaded `.tar.gz`/`.tgz`/`.zip` files named `<name>-<tag>-<asset>` (non-package chars replaced with `_`). |
| Global packages | `<KPKG_HOME>\global\<pkg>\<ver>\` | `<KPKG_HOME>/global/<pkg>/<ver>/` | Versioned global tools, libraries, and `kirana-embedded` SDK. |
| Global index | `<KPKG_HOME>\global\installed.json` | `<KPKG_HOME>/global/installed.json` | Metadata map for all globally installed packages. |
| Global executables | `<KPKG_HOME>\bin\` | `<KPKG_HOME>/bin/` | Active CLI binaries copied on `kpkg add -g`. Add to `PATH`. |
| Temporary staging | `<KPKG_HOME>\staging\` | `<KPKG_HOME>/staging/` | Scratch extraction and Git clone directory, cleaned after install. |
| Project runtime deps | `<project>\.kirana\deps\<pkg>\` | `<project>/.kirana/deps/<pkg>/` | Project runtime dependencies (`.gitignore` this folder). |
| Project dev deps | `<project>\.kirana\dev_deps\<pkg>\` | `<project>/.kirana/dev_deps/<pkg>/` | Project dev dependencies installed with `-D`. |

## Related references

- [CLI Commands Reference](../reference/cli-commands.md)
- [Manifest and Lockfile Reference](../reference/manifest-and-lockfile.md)
- [Private Registries and CI Workflows](../how-to/private-registries-and-ci.md)
