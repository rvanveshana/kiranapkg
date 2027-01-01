# How to Manage Dev Dependencies, Updates, and Removals

Separate runtime and development dependencies, choose between pinned and caret version constraints, upgrade safely with kpkg update, and remove packages cleanly.

Keeping runtime dependencies separate from test, lint, and reporting packages keeps production deployments minimal while still locking every development dependency in `kirana.lock`.

## Add runtime vs. development dependencies

By default, `kpkg add` installs into runtime project scope (`.kirana/deps/<name>/` and `"dependencies"` in `kirana.json`). Pass `-D` (or `--dev`) for packages needed only during testing, linting, or documentation builds:

```bash
# Runtime dependency -> .kirana/deps/kiranavec + kirana.json "dependencies"
kpkg add kiranavec

# Development dependency -> .kirana/dev_deps/kiranareport + kirana.json "devDependencies"
kpkg add -D kiranareport
```

Both runtime and development entries are written to `kirana.lock` with `"scope": "project"` or `"scope": "dev"`, and `kpkg sync` restores both sections automatically.

To run commands against a project outside your current working directory (useful in monorepos or automation scripts), pass `--dir`:

```bash
kpkg add -D kiranareport --dir ./services/billing
kpkg sync --dir ./services/billing
```

## Choose between caret, tilde, and exact constraints

When you install a registry package without specifying a version (`kpkg add kiranavec`), `kpkg` resolves `"latest"` and records a caret range (`^<version>`) in `kirana.json`. You can supply an explicit constraint at install time:

```bash
# Caret: compatible updates within the leftmost non-zero digit
kpkg add kiranavec@^0.1.0     # allows 0.1.x, blocks 0.2.0
kpkg add github:acme/http@^1.2.0  # allows 1.x.x, blocks 2.0.0

# Tilde: patch updates only (locks major and minor)
kpkg add kiranadb@~0.6.1      # allows 0.6.x (>= 0.6.1), blocks 0.7.0

# Exact version pin: never changes on kpkg update
kpkg add kiranaui@0.6.1
kpkg add kiranaui@=0.6.1

# Relational bounds
kpkg add kiranavec@>=0.1.0
```

Compound constraints separated by spaces or `||` (such as `>=0.1.0 <0.3.0`) are not supported and fail with `[ERROR E_INVALID_VERSION]`. Use a single operator (`^`, `~`, `=`, `>=`, `<=`, `>`, `<`) or an exact version tag.

## Upgrade packages with `kpkg update` vs. `kpkg sync`

`kpkg sync` and `kpkg update` share the same reconciliation loop with one critical difference:

| Command | Honors `kirana.lock` SHA-256 pin? | Re-downloads cached archive? | When to use |
|---|---|---|---|
| `kpkg sync` | Yes (fails on `E_CHECKSUM` if mismatched) | No (unless `--force`) | Fresh checkouts, CI builds, restoring deleted `.kirana/` |
| `kpkg update` | No (clears `pinned_sha`) | Yes (`force = true`) | Intentionally pulling newer compatible releases and refreshing `kirana.lock` |

Workflow for safely updating dependencies:

```bash
# 1. Resolve newest compatible versions matching kirana.json ranges
kpkg update

# 2. Review exact version and SHA-256 changes in kirana.lock
git diff kirana.lock

# 3. Verify tests and lint pass with the updated packages
kirana test
kpkg doctor
```

If you need to cross a breaking boundary (for example from `^0.1.0` to `0.2.0` or from `^1.0.0` to `2.0.0`), update the version constraint by running `kpkg add <pkg>@^0.2.0` or editing `kirana.json` and running `kpkg sync`.

## Remove packages safely

Use `kpkg remove` (or alias `kpkg rm`) to uninstall a dependency from a project:

```bash
kpkg remove kiranareport
```

`kpkg remove` cleans up all four locations automatically:

1. Removes the key from `"dependencies"` and/or `"devDependencies"` in `kirana.json`.
2. Deletes `.kirana/deps/<name>` and `.kirana/dev_deps/<name>` if present.
3. Removes `<name>` from `kirana.lock`.
4. Leaves `<KPKG_HOME>/cache/` untouched so other projects using that archive keep their cached copy.

To remove a globally installed tool or SDK, pass `-g`:

```bash
kpkg remove -g kiranalint
```

If the specified package is not installed, `kpkg remove` does not fail your script; it emits `[WARN W_NOT_INSTALLED]` and exits with status `0`.

## Fix manifest and lockfile drift

If someone manually edited `kirana.json` (adding or removing a key) without updating `kirana.lock`, `kpkg doctor` reports `[WARN W_LOCK_DRIFT]`:

```text
[WARN W_LOCK_DRIFT] 'kiranadb' is declared in kirana.json (dependencies) but missing from kirana.lock.
        hint:   Run 'kpkg sync' to synchronize kirana.lock and .kirana/deps.
```

Run `kpkg sync` to install any newly added entries and update `kirana.lock`. Note that if you manually deleted a package from `kirana.json` while leaving it in `kirana.lock`, remove the stale entry cleanly by running `kpkg remove <name>` (or delete `kirana.lock` and run `kpkg sync` to regenerate it from `kirana.json`).

## Related guides

- [Scopes, Lockfile, and SemVer](../topics/scopes-lockfile-and-semver.md) for full caret/tilde matching rules and pre-release behavior.
- [CLI Commands Reference](../reference/cli-commands.md) for all flags accepted by `add`, `sync`, `update`, and `remove`.
- [Manifest and Lockfile Reference](../reference/manifest-and-lockfile.md) for the exact `kirana.json` and `kirana.lock` schemas.
