# Tutorial 2: Global Tools and Embedded SDKs

Install KiranaLang CLI tools and the kirana-embedded SDK globally with kpkg, configure your shell PATH, and verify toolchain health with kpkg doctor.

Project dependencies live inside `.kirana/deps/`, but developer CLI tools (`kiranalint`, `kiranadoc`, `kiranareport`) and shared SDKs (`kirana-embedded`) are typically installed once per user machine. In this tutorial, you will install them into global scope, add `<KPKG_HOME>/bin` to your `PATH`, and confirm everything with `kpkg list -g` and `kpkg doctor`.

## Step 1: Install global CLI tools

Use `-g` (or `--global`) with `kpkg add`:

```bash
kpkg add -g kiranalint
kpkg add -g kiranadoc
kpkg add -g kiranareport
```

When you run `kpkg add kiranalint` outside any directory containing `kirana.json`, `kpkg` sees that `kiranalint` has `"default_scope": "global"` in the official catalog and installs it globally automatically:

```text
[INFO]  No kirana.json in current directory; installing tool 'kiranalint' globally.
[INFO]  Downloading kiranalint@v0.6.1 (kiranalint-windows-x86_64.zip)...
[INFO]  Verified SHA-256 checksum (7d1e04b9f2c1...).
[WARN W_NOT_IN_PATH] Global bin directory is not on your PATH.
        hint:   Add 'C:\Users\you\AppData\Local\kirana\bin' to your PATH so you can run 'kiranalint.exe' directly.
[INFO]  Installed kiranalint@v0.6.1 (global) -> C:\Users\you\AppData\Local\kirana\global\kiranalint\v0.6.1
```

Inside a project directory that contains `kirana.json`, always pass `-g` explicitly so the tool is installed globally rather than as a project dependency.

For each global tool, `kpkg`:

1. Extracts the platform-specific release archive under `<KPKG_HOME>/global/<name>/<version>/`.
2. Copies the executable (`<bin>.exe` on Windows, `<bin>` with `chmod +x` on Linux/macOS) into `<KPKG_HOME>/bin/`.
3. Records metadata (`name`, `version`, `kind`, `source`, `resolved`, `sha256`, `path`, `bin`) in `<KPKG_HOME>/global/installed.json`.

## Step 2: Install the Embedded SDK

Install `kirana-embedded` globally so every firmware project and the KiranaLang VS Code Extension can find board maps, pin catalogs, HAL modules, and RTOS drivers in the standard LocalData directory:

```bash
kpkg add -g kirana-embedded
```

`kirana-embedded` uses `"asset_kind": "sdk"` in the official catalog, so `kpkg` prefers the platform-appropriate SDK archive (`.zip` on Windows, `.tar.gz` on Linux/macOS) and validates that both `boards/` and `hal/` directories are present before swapping it into `<KPKG_HOME>/global/kirana-embedded/<version>/`.

Because `kirana-embedded` is an SDK rather than a CLI executable (`bin: ""`), nothing is copied into `<KPKG_HOME>/bin/`.

## Step 3: Add the global `bin/` directory to `PATH`

If `kpkg add -g` or `kpkg doctor` printed `[WARN W_NOT_IN_PATH]`, find the exact directory path with:

```bash
kpkg version
```

Your global bin path is `<home>/bin`. Configure it once for your platform:

### Windows (PowerShell)

Add `%LOCALAPPDATA%\kirana\bin` permanently to your user `PATH`:

```powershell
$bin = Join-Path $env:LOCALAPPDATA "kirana\bin"
$cur = [Environment]::GetEnvironmentVariable("Path", "User")
if ($cur -notlike "*$bin*") {
    [Environment]::SetEnvironmentVariable("Path", "$cur;$bin", "User")
}
```

Open a new terminal window so the updated `PATH` takes effect.

### Linux and macOS (bash / zsh)

Add `~/.local/kirana/bin` (or `$XDG_DATA_HOME/kirana/bin` if `XDG_DATA_HOME` is set) to `~/.bashrc` or `~/.zshrc`:

```bash
export PATH="$HOME/.local/kirana/bin:$PATH"
```

Reload your shell configuration (`source ~/.bashrc` or `source ~/.zshrc`).

## Step 4: Verify global installations and run `kpkg doctor`

List all globally installed packages along with their versions, kinds, and install paths:

```bash
kpkg list -g
```

Expected output:

```text
Global Packages (4) in /home/dev/.local/kirana/global:
  kiranalint@v0.6.1  [tool]  /home/dev/.local/kirana/global/kiranalint/v0.6.1
  kiranadoc@v0.3.0  [tool]  /home/dev/.local/kirana/global/kiranadoc/v0.3.0
  kiranareport@v0.2.0  [tool]  /home/dev/.local/kirana/global/kiranareport/v0.2.0
  kirana-embedded@v0.4.0  [sdk]  /home/dev/.local/kirana/global/kirana-embedded/v0.4.0
```

Now run `kpkg doctor`:

```bash
kpkg doctor
```

Expected output when everything is configured:

```text
[INFO]  Tool 'kirana' available: kirana 0.17.1
[INFO]  Tool 'tar' available: bsdtar 3.7.4
[INFO]  Tool 'git' available: git version 2.47.0
[INFO]  Global bin directory is on PATH: /home/dev/.local/kirana/bin
```

You can now invoke the installed CLI tools directly from any directory:

```bash
kiranalint --kdoc --strict src tests
kiranadoc --config kiranadoc.json --out site
```

## Step 5: Upgrade or remove a global package

To upgrade a globally installed tool to a newer release, run `kpkg add -g` again (with `--force` if you want to bypass any cached archive of the same tag):

```bash
kpkg add -g kiranalint@v0.7.0
```

To uninstall a global tool or SDK and remove its executable from `<KPKG_HOME>/bin/` and its entry from `global/installed.json`:

```bash
kpkg remove -g kiranareport
```

Expected output:

```text
[INFO]  Removed global package 'kiranareport'.
```

## Next steps

- Install third-party packages from GitHub, GitLab, HTTPS archives, or local folders in [Install from Git, URLs, and Local Paths](../how-to/install-from-git-urls-and-local.md).
- Understand the complete directory layout and isolation variables in [Scopes, Lockfile, and SemVer](../topics/scopes-lockfile-and-semver.md).
- Check every diagnostic warning `kpkg doctor` can report in [Diagnostics and Exit Codes](../reference/diagnostics-and-exit-codes.md).
