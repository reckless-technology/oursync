# Engineering notes

Working detail for OurSync that `CLAUDE.md` points at: the guided setup, how the tests and the coverage gate work, the
icon, and the traps that cost time. Read the section you need, not the whole file.

## Setup, tests, coverage, icon

**`oursync setup` is one guided run** (2026-11-19): it opens six console pages with `xdg-open`
(only with a display and no `SSH_CONNECTION`), finds the downloaded `client_secret_*.json` in
`xdg-user-dir DOWNLOAD`, validates it with `oursync check-client` (Desktop `installed` only; a
`web` client is refused), consents, and checks the remote with `rclone about`. The user fills in the Branding
page (name `OurSync`, home page and privacy page on recklesstechnology.com, that authorized domain,
no logo) and publishes the app ("In production") *before* the client exists, so there is no
test-user step; **that ordering was confirmed against a real fresh project on 2026-11-20**, provided
Branding is filled in first (Publish app is disabled until it is). The access_denied diagnosis says
what blocks that button and tells the user to publish or add themselves as a test user. The
sequence is only proven against the stub: a real consent needs Jonny's click-through.

**There are three kinds of test, and only the first two run in CI.** `tools/script-tests.sh` runs
`rclone/oursync`, `oursync-setup`, `oursync-nemo` and `install.sh` against stubs placed first on
`PATH` in a temporary directory: a fake `rclone` whose "Drive" is a directory and whose remote
configuration is one INI file (`rclone config file` says where), and fakes of `mountpoint`, `fusermount3`, `systemctl`,
`notify-send`, `xdg-open`, `xdg-user-dir`
and `gtk-update-icon-cache`. `HOME` and every `XDG_*` variable point into the same
directory. It checks the scripts' own logic and the arguments they give rclone: the rclone floor,
which paths are accepted, the refresh rule (Drive wins, a locally newer copy is a conflict and is
never overwritten), the mount flags, that the control password never reaches a command line, and
what `install.sh` places. It cannot show that real rclone, a real mount or Google's consent behave as
the stub does; `tools/rclone-floor-test.sh` checks rclone itself, and `tools/acceptance-test.sh` and
`tools/live-write-test.sh` need a real Drive and a mount, so they are run by hand on
the maintainer's laptop. A change to a script's behavior changes the stub's expectations in the same
commit, and a new command comes with a case in `script-tests.sh`.

**Coverage is gated at 92 % of the lines in `rclone/`**, measured with kcov 43 by
`tools/coverage.sh` and run as the `coverage` job in `build.yml`. It was 95.8 % when the gate was set
(2026-11-19, kcov 43, 430 lines in the four scripts; 94.29 % of 630 lines after the guided setup, measured again
2026-11-21).
kcov is not packaged for Ubuntu 24.04, so the
job builds the v43 tag and caches it; `coverage.sh` refuses any other version, because the gate
depends on what kcov counts as a line. Nothing is excluded with a marker: the mount, control-port and
consent paths all run against the stubs. What the percentage cannot show is that those paths work
against the real thing. The lines that stay uncovered are `case` patterns and the initializer of the
`flags` array, which kcov does not report as executed even when they are, and the last two lines of
the `setup` dispatch, which `exec` replaces before kcov records them. kcov leaves a script that never
ran out of its report, so `coverage.sh` also fails if any script in `rclone/` is missing from it. The
report is the `oursync-coverage` artifact of the run. To run it locally, build kcov v43 (cmake, g++,
libdw-dev, libelf-dev, libcurl4-openssl-dev, binutils-dev, libssl-dev, zlib1g-dev) and put it on `PATH`.

**The icon is Jonny's artwork, and the committed PNGs are the deliverable.** `icons/source/` holds
what he supplied — a dark circle on white — and `tools/make-icons.py` finds the circle, cuts it out
with an anti-aliased alpha and writes the seven hicolor sizes. The PNGs are committed so a package
build needs neither Python nor Pillow. The icon installs under the name `oursync`, which is what
`oursync-nemo` hands to `notify-send`: rename it and every pin notification silently falls back to
a blank placeholder.

**It cannot be tested on Windows.** It needs `/dev/fuse` and a real mount. Real-Drive tests run by hand on the
maintainer's Linux Mint laptop (its address is in the maintainer's private notes, not here). His own installation is
live there, with `~/Drive` mounted and `oursync-mount.service` running, so work in a directory of your own, change no
system settings, clean up, and never reconfigure the installation as a side effect of a test.
`tools/rclone-floor-test.sh` sets its own `RCLONE_CONFIG`, which is why it is safe to run beside it.

**A pin test that does not mark the local copy proves nothing.** The VFS cache will serve a
previously-read file at local-disk speed whether or not it is pinned, and the bytes are identical,
so both timing and checksums agree with either answer. Use a file never read through the mount,
append a marker to the local copy, invalidate, and compare. This was got wrong once already.

**Run a new checker where the answer is already known.** The floor test failed six of fourteen
checks against rclone 1.76 — a version known to work — because its fixture gave a local directory
upstream a trailing colon (`/tmp/x/cloud:`), which resolves to nothing and leaves a silent
one-upstream union, and because it grepped for `"forgot"` where rclone answers `"forgotten"`. Both
bugs would have read as "1.60 is too old" had it been run there first.

## Traps with rclone, Drive and the package

- **`vfs/forget` cannot make a new pin visible; only `vfs/refresh` can.** Measured on 1.76.0,
  2026-11-18, five runs of each and deterministic. A pin copies the file to local disk behind the
  mount's back, and the mount's object for that path was resolved when only the remote upstream held
  it, so every later save follows that stale object and goes only to Drive. A forget drops a cached
  listing; only a *re-read* rebuilds the union object. `vfs/forget` fails aimed at the file
  (`file=`), at the parent (`dir=`) and at everything — and with no argument it answers
  `{"forgotten":[]}` and forgets **nothing**, so "forget everything" is not available. A remount
  also fixes it, which is what locates the staleness. Use the parent directory, non-recursively:
  `recursive=true` from the root re-lists the whole of Drive at 100 quota units a listing. The root
  is addressed by omitting `dir`, because `dir=""` answers "file does not exist".
- **A scope change needs a new token.** Google binds the scope to the token, so editing
  `scope = drive` in the configuration changes nothing by itself. `oursync setup` does it in two
  steps for a reason: `rclone config update ... config_refresh_token=false --non-interactive`
  changes only the configuration, so a failure leaves a working remote, and then
  `rclone config reconnect` replaces the token. Verified on rclone 1.60.1 and 1.76.0.
- **rclone's OAuth consent wants a browser on the same machine.** Over ssh, answer Y anyway and
  tunnel the port: `ssh -L 53682:localhost:53682 user@host`. Answering N works too and prints what
  to run elsewhere.
- **Google-native documents have no hash and report `Size: -1`.** Anything comparing copies must
  cope with a missing hash rather than treating it as a difference.
- **`modifiedTime` can be in the future, and is in this Drive.** Seven 1 GiB DVD `.VOB` files
  created in July 2026 report `2036-02-07T01:58:15.000Z` — ten years ahead, read straight from the
  API, because Drive stores whatever `modifiedTime` an upload supplies and that rip carried the
  disc's own. Anything assuming `modifiedTime <= now` or resolving conflicts by "newest wins" will
  be wrong about these files for a decade. `oursync refresh` compares two copies of *one* file,
  which both carry the same odd time, so it is unaffected — that is why the comparison is written
  that way rather than against the clock.
- **A 403 is not one error.** `rateLimitExceeded` and `userRateLimitExceeded` are retryable;
  `storageQuotaExceeded` is terminal; `downloadQuotaExceeded` is undocumented, real, and per-file.
  The reason must be parsed from the body; the status code does not distinguish them.
- **Quota is metered in units, not requests**: 325,000 per user per minute, a download costing 200
  and a list 100. Small, frequent reads are disproportionately expensive, which is why the refresh
  timer runs every five minutes rather than every thirty seconds.
- **`prompt=consent` is required as well as `access_type=offline`.** Without it, a second
  authorization of the same client returns no refresh token at all. This has already cost time on
  the YouTube project in this workspace.
- **Benchmarks must refuse a busy machine.** `tools/range-fetch-bench.sh` checks for `fastchess`
  *and* `Runner.Worker` *and* the load average, immediately before the first sample, and records the
  load on every row. A whole wired campaign was once taken on a CI machine during another
  session's CI because the machine was checked once, half an hour earlier, when it was idle.
- **A failed transfer reads as infinite speed.** `speed.cloudflare.com/__down` caps below 100 MiB
  and answers `403`, then `429`, with a one-byte body; divided by a near-zero time that reported
  416 MB/s on a 511 Mbit link. Every timed transfer asserts the bytes it received.
