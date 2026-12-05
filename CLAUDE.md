# CLAUDE.md

Guidance for Claude Code working in this repository; this covers what is specific to OurSync. Working practice
(identity, hooks, formatting, evidence, push policy) is in the `reckless-working-practice` skill, loaded before any
commit, format, test run or install; `reckless-releases` applies too, before any release step. This file wins where it
differs.

## What this is

Google Drive as a filesystem on Linux Mint: streamed at `~/Drive`, synchronized both ways, with
chosen files kept on local disk. It is **shell scripts over `rclone`**, in [`rclone/`](rclone/),
packaged from [`debian/`](debian/), and that is the whole product. GPLv3 only, public repository.

Read [`rclone/README.md`](rclone/README.md) and [docs/plan.md](docs/plan.md) first.

**Public repository (GPLv3): nothing private goes in it** (no machine names, local paths or private repositories'
internals, in files, commits or issues).

## It was going to be a Go daemon, and measurement killed that

[docs/design.md](docs/design.md) specifies a FUSE daemon with a database, a change-feed poller and a fetch pool. **It
was not built and must not be.** Its central claim, that one stream would not fill a fast downlink, was measured against
the real Drive and is false: a single range request averages 65.5 MB/s over Wi-Fi, parallel requests show no effect that
clears the spread, and `rclone mount` keeps up at 62.3. The acceptance bar is 60 (Jonny). Every figure, with its machine
and date and the runs that were void, is in [docs/measurements.md](docs/measurements.md): read it before proposing
anything that assumes throughput is a problem.

**That retired the daemon's architecture, not the product's scope.** The brief is a Drive for desktop equivalent:
streaming by default, chosen files mirrored, two-way sync. A read-only benchmarking token once hardened into a README
*limitation*; it was scope dropped without asking. Do not narrow the brief to what the current configuration permits.
The design document is kept as research (its Drive API survey is sound), not as a plan.

## Decisions not to reopen without reading why

- **No client ID ships in this repository. Ever.** A restricted scope in a distributed app needs
  OAuth verification plus an annual third-party security assessment. Each user brings their own
  Cloud project under Google's personal-use exemption. See [docs/plan.md](docs/plan.md).
- **There is no delta upload, and no amount of cleverness finds one.** Verified 2026-11-16 against
  `files.update`, the resumable protocol, the revisions resource and the whole v3 method list: no
  write-at-offset, no append, no patch, no block or signature endpoint, no revision-from-diff.
  Google's *own* client has done differential uploads since October 2024 through something
  undocumented, which is why this keeps looking possible. Measured against the real corpus it costs
  little: of 40 files over 100 MB touched in a year, almost none were genuinely edited.
- **`search_policy=epall`, not `ff`.** `ff` races the upstreams by response time; `epall` takes the
  first in *configured* order. Local disk usually wins a race and sometimes does not, and "usually"
  is not what a pin means.
- **`:writeback` is not used.** It copies the whole file to local disk on first read, which is
  caching everything — and the corpus is larger than the disk. It looks like exactly the right flag
  and is exactly the wrong one.
- **`:nc` on the local upstream.** It is not only about accidents: it is what makes a file created
  in the mount land in Drive rather than on local disk, since the local upstream is excluded from
  the CREATE category entirely.
- **A pin is a cache of Drive, not a replica.** That is what settles the sync direction: Drive wins,
  `oursync refresh` pulls, and a locally-newer differing copy is a *conflict* that is reported and
  never overwritten. Anything that resolves a conflict silently is wrong here.
- **The mount's read-only flag is derived from the remote's scope, not hard-coded.** A read-only
  token with a writable mount fails part-way through a save; the derivation makes it fail at once.
- **Credentials never go on a command line.** `--rc-pass` published the mount control password to
  every account on the machine through `ps` and `/proc/*/cmdline`; it goes through `RCLONE_RC_PASS`
  instead, which `/proc/*/environ` restricts to the owner. **The same goes for the OAuth
  `client_secret`**: `rclone config create ... client_secret=...` puts it in rclone's argv, so
  `oursync setup` appends the remote to rclone's configuration file itself (found with `rclone
  config file`) and runs only `rclone config reconnect`, which takes everything from the file.
  Checked against real rclone 1.76.0, 2026-11-19: no secret in any rclone argument. An encrypted
  configuration is refused, not worked around.
- **The Go foundation is gone**, deleted when the repository went public. Its `Makefile` built
  `./cmd/oursyncd`, which never existed.

## Working on it

Shell, so `shellcheck -S style` and plain POSIX-ish bash. There is no compile step.

```sh
./rclone/install.sh                 # per-user install from a checkout, then runs oursync setup
tools/rclone-floor-test.sh          # does this rclone do everything OurSync asks? (no network)
tools/script-tests.sh               # the shipped scripts against a stub rclone (no network, no FUSE)
tools/coverage.sh                   # the same under kcov 43, failing under the line-coverage gate
tools/build-deb.sh                  # the package, into build/deb/
python3 tools/make-icons.py         # only when icons/source/ changes
```

**Three kinds of test, only the first two run in CI**: `tools/script-tests.sh` (scripts against stub `rclone` and
friends), `tools/rclone-floor-test.sh` (rclone itself), and `tools/acceptance-test.sh` / `tools/live-write-test.sh` (a
real Drive and mount, run by hand). **A change to a script's behavior changes the stub's expectations in the same
commit, and a new command comes with a case in `script-tests.sh`.** **Coverage is gated at 92 % of the lines in
`rclone/`** (kcov 43, `tools/coverage.sh`). **It cannot be tested on Windows**: it needs `/dev/fuse` and a real mount.
Jonny's own installation is live on the maintainer's machine at `~/Drive`: never stop, unmount or reconfigure it as a
side effect of a test. Detail: [docs/engineering.md](docs/engineering.md).

**A pin test that does not mark the local copy proves nothing** (the VFS cache serves a previously read file at
local-disk speed, pinned or not): use a file never read through the mount, append a marker to the local copy,
invalidate, and compare. **Run a new checker where the answer is already known**, or its bugs read as findings.

## Rules that stay here

- **Debian packaging on Mint** (build on Mint and not only in CI; `UBUNTU_CODENAME` from `/etc/os-release`, sourced in
  a subshell; no Essential dependency; `debian/rules clean` removes only `build/staged`; `build-essential`
  installed, not `-d`): the `reckless-working-practice` skill, `references/tooling-gotchas.md`,
  "Debian packaging on Mint". Here the
  codename is read in `tools/build-deb.sh`, and `build/staged` is the only thing the clean target may remove.
- **Never walk `$HOME` while `~/Drive` is mounted** (`lsof +D ~/Drive`, `find ~`; use `find "$HOME" -xdev` and
  `/proc/*/fd`, and kill a stray remote `find` by pid): every stat on the mount goes to the network and spends quota.
- **Never name a variable `RCLONE_<anything>` unless you mean the flag**: `reckless-working-practice`,
  `references/tooling-gotchas.md`, "A tool that reads its flags from an environment prefix turns your variable into an
  argument". Ours was `RCLONE_VERSION` in `release.yml`, now `TARGET_RCLONE`; the control-port password goes through
  `RCLONE_RC_PASS` on purpose.
- **`apt install ./oursync.deb` installs Recommends (`nemo`, `libnotify-bin`)** and took 32 minutes on 2026-11-18:
  use `--no-install-recommends` unless the Nemo integration is under test. The reasoning is in
  `reckless-working-practice`, `references/tooling-gotchas.md`, "`apt install ./pkg.deb` installs Recommends".
- **`--inplace` is load-bearing and it moved the dependency floor seven minor versions.** Without
  it the VFS uploads to `<name>.<hash>.partial` and renames, making a save a *create*, which `:nc`
  keeps out of the local upstream. It does not exist before rclone 1.63, and the union does not
  carry an update to both upstreams before 1.67, so the floor is **1.67 or newer, excluding
  1.68.0**, which cannot parse `rc_addr` from the environment — the one place OurSync must use the
  environment, since a password on a command line is readable through `ps`. Not monotonic, so it is
  not a single `>=`: `require_usable_rclone` enforces it in the program and `Depends: rclone` is
  unversioned, because PATH decides which rclone runs and dpkg cannot see one installed from
  rclone.org into `/usr/local/bin`. **Run the floor test against old rclone after any mount-flag
  change** — the `--inplace` regression existed for a day because the test had only been re-run on
  the current version.
- **A union upstream that is a local path takes no trailing colon.** The colon belongs on a remote
  *name* (`gdrive-own:`). `/path:nc` is a path with a modifier; `/path:` is a remote that does not
  exist, and the union silently carries on with one upstream.

## CI and releases

The repository is public, so every job runs on a **GitHub-hosted** image and none of this competes
for the organization's self-hosted machines. `build.yml` is shellcheck, the package (built,
lintian'd, installed, exercised, removed), the rclone floor test against both the version apt
ships and the current one, and the coverage job. `release.yml` follows the house pattern: a tag `vMAJOR.MINOR` or a
dispatch builds `MAJOR.MINOR.BUILD` from `tools/version.sh` and leaves a **draft** release with the
`.deb` and its checksum. Publishing it is Jonny's step, as everywhere else in the organization.

## Before you...

All in [docs/engineering.md](docs/engineering.md) unless named; read the section, not the file.

| Before you... | Read |
|---|---|
| run or change `oursync setup` | "`oursync setup` is one guided run" |
| change a script, its stubs or the coverage gate | "three kinds of test", "Coverage is gated" |
| change the icon | "The icon is Jonny's artwork" |
| touch pin or refresh, `vfs/` calls, scopes, tokens, OAuth, file times, 403s or quota | "Traps with rclone..." |
| benchmark or time a transfer | [docs/measurements.md](docs/measurements.md), then the benchmark traps |
| change the mount, the union or the floor | [docs/plan.md](docs/plan.md), `tools/rclone-floor-test.sh` |
| propose anything from the daemon design | [docs/design.md](docs/design.md) (research only), `docs/measurements.md` |
| claim parity with Drive for desktop | [docs/parity.md](docs/parity.md) |
