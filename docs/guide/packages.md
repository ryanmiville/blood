# Packages and First-Party Libraries

Each member of `workspace.blood` has a `package.blood`. Explore members, dependencies and `std` with `blood show` or `blood map`. Before writing helpers, try `blood pkg search [QUERY...]` offline and `blood pkg add NAME --dry-run`.

## Manifest (`package.blood`)

```blood
Package {
    name: "app"
    entry: "app.main" // `blood run` starts this
    deps: [
        Dep { name: "regex", source: .Blood }
        Dep { name: "http", source: .Blood, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
    ]
    test_deps: [Dep { name: "verify", source: .Blood }]
    grants: [
        Grant { via: ["http", "schedule"], caps: [.Clock] }
        Grant { via: ["http", "tls"], caps: [.Fs] }
        Grant { via: ["http", "tls.io"], caps: [.Fs, .Net] }
    ]
}
```

Only `name` is required: <=128 ASCII letters, digits, `_`, `-`, `.`; each segment starts with a letter or `_` (not `_` or a Windows device name; fetched: `[a-z][a-z0-9_]*`).

- **Programs & scripts:** each `pub fn main()` is a program (`blood run app.tools.main`); `entry` is default (other `main`s can't `provide { std.Unsafe }`). `blood run script.blood -- args` runs an isolated `std`-only script (`std` needs `std-store`, no `pkg/` deps; inside a package without `src:`, give it a `namespace`, `unloaded`, or its own `package.blood`). A member in `deps` can't `provide { std.sys.Host }` in `main` or carry `needs` in a binary-entry `main` unless at `.` or its `name` equals or is the longest dot-segment prefix of root `package.blood`'s `entry` (no `-` to `_` folding); its `entry` is only a default.
- **Sources:** `.Blood` fetches at your compiler's `vX.Y.Z` tag. `.Path { path: "../shared" }` names a workspace folder relative to this package; without `source`, find the member by name. `.Git { url, tag | branch | rev, path? }` names a repository (`path` picks a subfolder). `package.lock` pins contents.
- **Capabilities:** `caps` limits host access to `.Fs .Net .Process .Env .Stdio .Tty .Clock .Random .Db .Scheduler`, or `[]` for none (omitted: all locally, none when fetched). `std.perf.now_ns()` needs no `.Clock`, and `dbg` needs no `.Stdio`. `caps` bounds what the package may `provide`, what its `main`s may need, and what you grant to deps. Tests also get `test_caps`. For a workspace dep, your `caps` and its `Dep.caps` must both cover what it declares and passes on (`test_caps` count in `test_deps`).
- **Set `caps` on every workspace member to limit it** (omitted allows all even if `Dep.caps` is `[]`). `caps` does not block caller-passed `needs { std.sys.Env }`.
- `blood check` rejects ungranted access in downloads. Direct deps get the intersection of `Dep.caps` and their own `caps`. Only transitive deps can have a `Grant`. Start `via` at the direct dep. `blood pkg add` prints missing flags and grants before editing. Add grants and rerun with the flags, or add both snippets and run `blood pkg lock`.
- **`grants`** go in `workspace.blood`, or standalone `package.blood`. Keep one `Grant` per target (last name in `via`), merge `caps`, `allow_ffi` and `allow_callbacks`, and root `via` in `deps` outside tests; `via` only covers missing `caps` on its final parent and `allow_ffi` along that chain. Fetched `grants` are ignored and their `test_deps` aren't fetched.
- **C code** needs `ffi`, `allow_ffi` or `allow_callbacks`: see `blood guide ffi`.
- **Windows:** PE `VERSIONINFO` uses `name` and SemVer `version` (parts `<= 65535`). Optional `windows: Windows { icon, product, description, company, copyright }` needs no `ffi` or `rc.exe`: strings (non-empty, `<= 512` UTF-16 units) map to `ProductName`, `FileDescription`, `CompanyName`, `LegalCopyright`; `icon` is a package-relative `.ico` (`<= 64` images, 4 MiB, group 1).
- **Other fields:** `trust`, `version`, `src`, `batches`, `unloaded`, and `toolchain` (standalone). A name can't be in both `deps` and `test_deps`.

## Workspace and tests

```blood
Workspace { members: ["app", "pkg/*"] }
```

`members` is required (`pkg/*` one level, `pkg/**` all). `grants`, `toolchain` and `default` (inert) are optional. Checks and tests cover all members by default. Start with `blood new [PATH]` (`--lib`, `--workspace`), then `blood test`.

Put tests in a sibling `foo_tests.blood` (`*_spec.blood`, `tests.blood` and inline `test` also work). Without `batches`, test files get their own batch (skipped by builds). With it, add `Batch { name: "tests", marks: [.Test, .Leaf], include: [...], exclude: [...] }` (first match wins; paths from workspace or package root; `*` crosses subfolders).

## `blood pkg`

```sh
blood pkg search [QUERY...] # offline catalog (omit for all)
blood pkg add csv # first-party (--dry-run previews)
blood pkg add github:owner/repo@v1.0.0 # tag or 40/64-hex SHA
blood pkg add ../local-lib # workspace member
blood pkg remove NAME [--test] [--dry-run] # prunes grants
blood pkg update [NAME] [--dry-run] [--offline]
blood pkg lock [--offline]
blood pkg fetch [--offline]
blood pkg why NAME
blood pkg info NAME # package.lock/workspace only
```

`add` also takes `--name`, `--test`, `--path`, `--hash`, `--caps`, `--allow-ffi`, `--allow-callback IDENT`, `--dry-run` and `--offline`; a Git URL takes one of `--tag`, `--branch` or `--rev`.

`.Blood` pins the release tag (`csv@ref`, `--tag`/`--branch`/`--rev` refused). Between releases, pin direct deps to a full lowercase SHA via `.Git { url: "https://github.com/anomalyco/blood.git", rev: "SHA", path: "pkg/http" }` (keeping `caps`/`grants`), then `blood pkg lock`; siblings follow.

**Publishing:** no central registry. Run `blood new mylib --lib`, push to Git and tag (`git tag v0.1.0 && git push --tags`). Others add `github:owner/mylib@v0.1.0` (`--path` for a subfolder). Put programs like examples in their own workspace member. A `main` in the library package needs its access granted wherever fetched, and one providing a host layer like `std.tasks.PoolTasks` is refused there.

## Compiler version

`toolchain: "X.Y.Z"` pins the compiler (no `v`; if too old, the error names the oldest allowed). Put it in `workspace.blood`, or standalone `package.blood`. `blood` searches upward, switches before loading, and prompts before downloading.

```sh
blood toolchain use X.Y.Z # pin
blood toolchain install X.Y.Z # download
blood toolchain default X.Y.Z # set ~/.blood/bin/blood
blood toolchain list # * marks current version
```

`BLOOD_TOOLCHAIN=X.Y.Z` overrides the pin; `BLOOD_TOOLCHAIN=local` ignores it. `BLOOD_TOOLCHAIN_AUTO=1` skips asking, even with no terminal. Otherwise it fails without a terminal, in CI, or under agents; `=0`, `BLOOD_OFFLINE=1`, `--offline` and `--frozen` always refuse. Downloads and `default` don't work on Windows yet: [install each version yourself](../releasing.md#use-a-release-in-another-repository).

Blood's own packages lock to `refs/tags/vX.Y.Z`, so run `blood pkg update` after changing `X.Y.Z`.

## Environment variables

- `BLOOD_TOOLCHAIN_REPO=owner/repo` selects the compiler and package repo (default `anomalyco/blood`). Compiler downloads fall back to `BLOOD_RELEASE_REPO`.
- `BLOOD_PKG_OFFICIAL_REPO` changes the URL (`https://` or absolute clone path), keeping the `.Blood` tag.
- `BLOOD_PKG_CACHE` defaults to `~/.cache/blood/v1/pkgs` (`%LOCALAPPDATA%\blood\cache\v1\pkgs` on Windows).
- `BLOOD_PKG_ALLOW_LOCAL=1` enables `file://` deps in fetched packages for testing.
- `BLOOD_STD_STORE`: precompiled `std` (default: `std-store` beside `blood`). `0`, lowercase `off`/`none`, or blank disables it until unset or set to a path: with local `std/package.blood`, matching POSIX `build`/`run` stages `std/` instead; elsewhere (and for single-file `blood run`), there is no `std` fallback. Paths are ignored on version switch; off values stay set.

Keep these set for `check`/`test`/`build` too. Private GitHub repos: `gh auth login` and `gh auth setup-git`.

See `blood guide std`, `blood guide language`, `blood guide ui` and the [catalog](../../pkg/README.md).

<!-- include: pkg/README.md -->
