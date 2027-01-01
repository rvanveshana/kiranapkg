# Tutorial 1: Your First Project with kpkg

Initialize a KiranaLang project, install runtime dependencies with kpkg, inspect kirana.json and kirana.lock, and restore packages on a fresh checkout.

In this tutorial, you will create a new KiranaLang project from scratch, install a library from the official package catalog, examine the files `kpkg` writes, and verify that a teammate or CI runner can reproduce the exact same dependency tree with `kpkg sync`.

## Prerequisites

- KiranaLang (`kirana`) installed and on `PATH`.
- KiranaPkg (`kpkg`) installed and on `PATH`. Verify with:

```bash
kpkg version
```

Expected output (platform and home directory vary by OS):

```text
kpkg 0.1.0 (linux/x86_64) | home=/home/dev/.local/kirana
```

If you have not checked your environment yet, run `kpkg doctor` to confirm that `kirana`, `tar`, and `git` are available.

## Step 1: Create a project directory and manifest

Create a new directory and run `kpkg init` with the project name:

```bash
mkdir vector-notes
cd vector-notes
kpkg init vector-notes
```

Expected output:

```text
[INFO]  Created kirana.json for project 'vector-notes'.
        hint: Add packages with: kpkg add kiranavec
```

If you omit the `[name]` argument, `kpkg init` uses the current directory's basename (falling back to `"kirana-app"` if the basename cannot be inferred). If `kirana.json` already exists, `kpkg init` leaves it untouched and prints `[WARN W_MANIFEST_EXISTS]`; pass `--force` only when you explicitly want to overwrite it.

Open the generated `kirana.json`:

```json
{
  "name": "vector-notes",
  "version": "0.1.0",
  "description": "KiranaLang project.",
  "entry": "src/main.krn",
  "paths": {
    "src": "src",
    "tests": "tests",
    "deps": ".kirana/deps",
    "devDeps": ".kirana/dev_deps"
  },
  "dependencies": {},
  "devDependencies": {}
}
```

The `paths.deps` and `paths.devDeps` fields tell the KiranaLang module loader where to look for imported packages automatically. You do not need to configure include paths manually.

## Step 2: Search the official package catalog

Before installing a library, browse the built-in catalog with `kpkg search`:

```bash
kpkg search
```

Expected output lists all 11 official packages along with each package's kind (`runtime`, `tool`, `sdk`, `native-library`, or `library`) and default scope (`project` or `global`):

```text
KiranaLang Package Catalog (11 package(s)):
  kiranalang  [runtime, default=global]
    KiranaLang core compiler, VM, native AOT, WASM, embedded & LSP toolchain.
  kiranapkg  [tool, default=global]
    Official KiranaLang package manager (kpkg) for tools, libs, and SDKs.
  kiranalint  [tool, default=global]
    KEP-001 style and KEP-002 KDoc static analyzer and linter.
  ...
  kiranavec  [library, default=project]
    Pure-Kirana vector similarity search, pHash, and temporal clustering.
```

You can narrow results with a case-insensitive substring query that searches package name, kind, and description:

```bash
kpkg search vector
```

## Step 3: Add a runtime dependency

Install `kiranavec` into the project:

```bash
kpkg add kiranavec
```

`kpkg` performs the full resolution and verification pipeline:

```text
[INFO]  Downloading kiranavec@v0.1.1 (kiranavec-kirana-pkg.tar.gz)...
[INFO]  Verified SHA-256 checksum (a4f9c210e8b3...).
[INFO]  Installed kiranavec@v0.1.1 (project) -> /work/vector-notes/.kirana/deps/kiranavec
```

What changed on disk:

1. **`.kirana/deps/kiranavec/`** now contains the extracted, validated package files.
2. **`kirana.json`** records a caret constraint under `"dependencies"` derived from the resolved release tag (for example `"kiranavec": "^0.1.1"`).
3. **`kirana.lock`** locks the exact resolved tag, download URL, asset filename, scope, and 64-character SHA-256 digest:

```json
{
  "schema_version": 1,
  "packages": {
    "kiranavec": {
      "version": "v0.1.1",
      "kind": "library",
      "scope": "project",
      "source": "kiranavec",
      "resolved": "https://github.com/rvanveshana/kiranavec/releases/download/v0.1.1/kiranavec-kirana-pkg.tar.gz",
      "asset": "kiranavec-kirana-pkg.tar.gz",
      "sha256": "a4f9c210e8b3..."
    }
  }
}
```

4. **`<KPKG_HOME>/cache/`** retains the downloaded archive so subsequent installs or other projects using the same version reuse it without hitting the network again.

## Step 4: Write a Kirana program using the installed package

Create `src/main.krn`:

```kirana
# kirana: language=en
## Entrypoint verifying our vector-notes project setup.

def main():
    print("vector-notes ready with kiranavec installed in .kirana/deps/")

main()
```

Run it with KiranaLang:

```bash
kirana run src/main.krn
```

Inspect the project's dependency status at any time with `kpkg list`:

```bash
kpkg list
```

Expected output:

```text
Project Packages (1):
  kiranavec  ^0.1.1  [project, installed]
```

## Step 5: Verify reproducible restores with `kpkg sync`

In version control, commit `kirana.json` and `kirana.lock`, and ignore `.kirana/` in `.gitignore`:

```gitignore
.kirana/
```

Simulate a fresh clone by deleting `.kirana/` and restoring it from the lockfile:

```bash
rm -rf .kirana
kpkg list
```

`kpkg list` immediately flags the missing directory:

```text
Project Packages (1):
  kiranavec  ^0.1.1  [project, missing (run 'kpkg sync')]
```

Now restore dependencies using `kpkg sync`:

```bash
kpkg sync
```

Expected output:

```text
[INFO]  Using cached archive: kiranavec-v0.1.1-kiranavec-kirana-pkg.tar.gz
[INFO]  Verified SHA-256 checksum (a4f9c210e8b3...).
[INFO]  Installed kiranavec@v0.1.1 (project) -> /work/vector-notes/.kirana/deps/kiranavec
```

Because `kiranavec` is already present in `<KPKG_HOME>/cache/`, `kpkg sync` skips the download, still re-computes the archive's SHA-256 digest against the digest pinned in `kirana.lock`, and extracts a clean copy into `.kirana/deps/kiranavec/`.

Finally, run `kpkg doctor` to confirm that `kirana.json` and `kirana.lock` are aligned:

```bash
kpkg doctor
```

Look for:

```text
[INFO]  kirana.json and kirana.lock are in sync.
```

## Next steps

- Install global CLI tools (`kiranalint`, `kiranadoc`, `kiranareport`) and the `kirana-embedded` SDK in [Tutorial 2: Global Tools and Embedded SDKs](../tutorials/02-global-tools-and-sdks.md).
- Learn how to separate development dependencies and upgrade locked versions in [Manage Dev Dependencies and Updates](../how-to/manage-dev-deps-and-updates.md).
- Review every field in `kirana.json` and `kirana.lock` in the [Manifest and Lockfile Reference](../reference/manifest-and-lockfile.md).
