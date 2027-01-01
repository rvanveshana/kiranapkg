# Overview & Quickstart

`kpkg` (**KiranaPkg**) is the official package manager for KiranaLang. Instead of manually downloading ZIP files, setting library paths, or copying `.krn` folders between repositories, `kpkg` installs, verifies, caches, and locks every Kirana tool, library, and embedded SDK from one command.

## How KiranaLang Finds Installed Packages

KiranaLang's module loader (`kirana.json` → `paths.deps` and `paths.devDeps`) automatically searches:

- `.kirana/deps/<package>/` for runtime project dependencies
- `.kirana/dev_deps/<package>/` for test/build/lint development dependencies

When you run `kpkg add kiranavec`, `kpkg` downloads and verifies the package, installs it into `.kirana/deps/kiranavec`, records `"kiranavec": "^0.1.1"` in `kirana.json`, and locks its exact release tag, download URL, and SHA-256 digest in `kirana.lock`.

You can immediately import the library in your `.krn` source files with zero extra configuration.

## Your First 5 Minutes with `kpkg`

### 1. Create a project manifest

```bash
mkdir hello-kirana
cd hello-kirana
kpkg init hello-kirana
```

This creates a clean `kirana.json`:

```json
{
  "name": "hello-kirana",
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

### 2. Browse the official catalog

```bash
kpkg search
kpkg search embedded
```

`kpkg` ships with the curated official catalog covering all RV Anveshana packages:

- **Tools (default global)**: `kiranalint`, `kiranadoc`, `kiranareport`, `kiranapkg`, `kiranalang`
- **Embedded SDK (default global)**: `kirana-embedded` (8 MCU board maps, pin catalogs, HAL, RTOS stacks, drivers)
- **Libraries (default project)**: `kiranaui`, `kiranadb`, `kiranaimg`, `kiranaonnx`, `kiranavec`

### 3. Install project libraries and global tools

```bash
# Project runtime dependency -> .kirana/deps/kiranavec
kpkg add kiranavec

# Project development dependency -> .kirana/dev_deps/kiranareport
kpkg add -D kiranareport

# Global CLI tool -> ~/.local/kirana/bin/kiranalint (or %LOCALAPPDATA%\kirana\bin\)
kpkg add -g kiranalint

# Global Embedded SDK -> ~/.local/kirana/global/kirana-embedded/<version>/
kpkg add -g kirana-embedded
```

### 4. Inspect installed packages and health

```bash
kpkg list
kpkg list -g
kpkg doctor
```

If your global `bin/` folder is not on `PATH` yet, `kpkg doctor` (and `kpkg add -g`) prints a clear `[WARN W_NOT_IN_PATH]` with the exact directory to add.
