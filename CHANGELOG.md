# Changelog

All notable changes to this project will be documented in this file.

## [v1.0.8] - 2026-12-31

### Added
* Third-party notice and credit for **Galberik** by **Andrew-dll** (MIT License) covering the bundled ElNino `userland.js` and `arena.js` native helper files, which entered through the upstream BreadJS/elnino repository. See `THIRD_PARTY_NOTICES.md`.

### Changed
* Synced the embedded ElNino frontend with the `test2` branch final state (`54a525b`):
  - Enlarged the donor pool from 48 to 128 pages (2 MB), then to two 2 MB donor pools (128 + 128 = 256 pages) with `p12fdPageVa(i)` mapping and 256-page initial/retry scans (`03debc8`, `5cfa2a3`, `ebc84ce`).
  - Added in-run fd-table reclaim retry on `P12FD_ENTRY_MISS`: grow to 8192 then 16384 entries and rescan before failing; candidate generation widens (`maxK` 6/12/24, `maxFd` 0x83c/0x1000/0x2000); the page scanner uses 32-bit half-word reads and the compact `ENTRY_MISS` summary (`none|pages=256|firstAll=...`).
  - Bounded retry waits: one 50 ms settle after each grow, 2 ms for retry page scans, and one 100 ms settle after a successful retry before F_GETFL/forge.
  - Switched fd reclaim to atomic single-chain `close(tgtFd)` + `pipe2(pipeFds, 0)` with `p12fd-pipe2 trace`, and added high-fd candidate preference (`fd > 32`, fallback to all candidates).
  - Fixed the `gpuwait` timespec conversion (real milliseconds; default 20 ms); wait defaults are `wait=2 ms`, `copywait=2 ms`, `spin=3 ms`.
  - Pinned the WebContent thread to CPU 9 before fd-table reclaim via `cpuset_setaffinity` syscall 488 (16-byte mask) and added the `p12fd-cpupin` screen step (`7dc89c2`).
  - Freed both 2 MB donor pools and added a 10 ms settle before the reclaim dup; kept `p12v2_fd` open for `pipe2`; logged `ftB2` (`ea212d0`).
  - Filled every page of both 2 MB donor shm files with PAT using one 128-entry `writev` before mmap/COW/free (replacing the four-page `pwrite` fills) and verified the full `0x200000` byte write for both donors (`ac8061c`).
  - Bounded FontRanges forge sprays to the last 8 cycles (`FR_SPRAY_KEEP`) and released `fr_spray`/`fr_keep` after `SETJMP_CAPTURE` (`FR-RELEASE`) (`775fcf8`).
  - Added detailed per-probe/redirect timing marks, per-wait requested/actual counters and wait/work breakdown in `core.js`/`fontranges-entry.js`; FontRanges yield/stage defaults are 15/15 ms.
  - Added direct logger markers for `P12FD_CPUPIN`, `P12FD_FREE_RECLAIM` (`ftB`/`ftB2`), `P12FD_RETRY1/2_GROW`, `P12FD_RETRY1/2_SCAN`, `FR-RELEASE`, `P12FD_DONOR_FILL|donor=1|2` and `P12FD_SCAN0|payPages=...` (`514249d`, `1469c8a`).
* Switched the autoloader page to stage and load the readable `boot.fast.js` directly; removed `boot.fast.min.js` from the repository and staged page; updated build/test docs accordingly.
* Removed hardcoded Payload Manager v0.6.6 wording from the frontend handoff comment and docs; the autoloader now describes the bundled Payload Manager payload generically.
* Bumped WKAL_VERSION from 1.0.7 to 1.0.8.

## [v1.0.8-prerelease06] - 2026-12-31

### Changed
* Ported `ac8061c` from the elnino `test2` branch: fill every page of both 2 MB donor shm files with PAT using one 128-entry `writev` before mmap/COW/free (upstream stability parity; replaces the old four-page `pwrite` fills).
* Ported `1469c8a` from the elnino `test2` branch: direct log markers `P12FD_DONOR_FILL|donor=1|2` and `P12FD_SCAN0|payPages=...` so the full-donor fill and initial scan state are visible in captured page logs.
* Removed hardcoded Payload Manager v0.6.6 wording from handoff comments/docs; the autoloader may launch a different or self-updated Payload Manager build. The elnino test2 handoff log line was likewise made version-agnostic.
* Not included (reverted in test2): fine-scan sub-page attempts, the `?p12fdsimmiss=1` simulation hook, default-on `livedetail`, and the `?p12fdretry=1` force-retry hook.
* Kept autoloader-specific behavior: readable `boot.fast.js`, 500 ms Payload Manager handoff delay, offline AppCache `index.html`, and `file:/data/elnino_autoloader/autoload.elf` handoff.
* Bumped WKAL_VERSION from 1.0.8-prerelease05 to 1.0.8-prerelease06.

## [v1.0.8-prerelease05] - 2026-12-31

### Changed
* Synced `frontend/elnino/src` from the elnino `test2` branch final state (`54a525b`):
  - `7dc89c2`: pin the WebContent thread to CPU 9 before fd-table reclaim (`cpuset_setaffinity` syscall 488, 16-byte mask) and show the `p12fd-cpupin` screen step
  - `ea212d0`: free both 2 MB donor pools and settle 10 ms before the reclaim dup; keep `p12v2_fd` open for `pipe2`; log `ftB2`
  - `775fcf8`: bound FontRanges forge sprays to the last 8 cycles and release `fr_spray`/`fr_keep` after `SETJMP_CAPTURE` (`FR-RELEASE`)
  - `514249d`: direct `logger.info` markers for `P12FD_CPUPIN`, `P12FD_FREE_RECLAIM` (ftB/ftB2), `P12FD_RETRY1/2_GROW`, `P12FD_RETRY1/2_SCAN` and `FR-RELEASE`
* Not included (reverted in test2): default-on `livedetail` changes and the `?p12fdretry=1` force-retry hook.
* Kept autoloader-specific behavior: readable `boot.fast.js`, 500 ms Payload Manager handoff delay, offline AppCache `index.html`, and `file:/data/elnino_autoloader/autoload.elf` handoff.
* Bumped WKAL_VERSION from 1.0.8-prerelease04 to 1.0.8-prerelease05.

## [v1.0.8-prerelease04] - 2026-12-31

### Changed
* Restored the default Payload Manager handoff delay from 15000 ms back to **500 ms** after the v1.0.8-prerelease03 test cycle (the 15 s delay was only for photographing the success log). `?plddelay=<ms>` / `?autoloaddelay=<ms>` and `?readypoll=1` still work.
* Bumped WKAL_VERSION from 1.0.8-prerelease03 to 1.0.8-prerelease04.

## [v1.0.8-prerelease03] - 2026-12-30

### Changed
* Synced `boot.fast.js` from the elnino `test2` branch (commits `03debc8`, `5cfa2a3`, `ebc84ce`):
  - added in-run fd-table reclaim retry on `P12FD_ENTRY_MISS` (upstream `0219c32`): grow to 8192 then 16384 entries and rescan 256 pages before failing
  - added a second 2 MB donor pool (128 + 128 = 256 pages), `p12fdPageVa(i)` mapping, 256-page initial/retry scans and dual-pool forge/restore/write/active-page handling
  - switched the page scanner to 32-bit half-word reads and compacted the ENTRY_MISS summary (`none|pages=256|firstAll=...`)
  - bounded retry waits: one 50 ms settle after each grow, normal 2 ms wait for retry page scans, one 100 ms settle after a successful retry before F_GETFL/forge
* Kept autoloader-specific behavior: readable `boot.fast.js`, 15 s Payload Manager handoff, offline AppCache `index.html` and `file:/data/elnino_autoloader/autoload.elf` handoff.
* Bumped WKAL_VERSION from 1.0.8-prerelease02 to 1.0.8-prerelease03.

## [v1.0.8-prerelease02] - 2026-12-30

### Changed
* Increased the default Payload Manager handoff delay from 500 ms to **15000 ms (15 s)** so the successful jailbreak log stays on screen long enough for testers to photograph it. `?plddelay=<ms>` / `?autoloaddelay=<ms>` still override the delay and `?readypoll=1` still polls elfldr.
* Bumped WKAL_VERSION from 1.0.8-prerelease01 to 1.0.8-prerelease02.
* Restored the original GitHub Actions workflow triggers/runner after the local-build investigation.

## [v1.0.8-prerelease01] - 2026-12-30

### Changed
* Synced the embedded ElNino frontend from the stable local-server test branch:
  - donor pool enlarged from 48 to 128 pages (2 MB)
  - atomic single-chain `close(tgtFd)` + `pipe2(pipeFds, 0)` with `p12fd-pipe2 trace`
  - high-fd candidate preference (`fd > 32`) to avoid low-fd pipe slot races
  - fixed `gpuwait` timespec (now real milliseconds; default 20 ms)
  - wait=2 ms, copywait=2 ms, spin=3 ms, FontRanges yield/stage 15/15 ms defaults
  - detailed per-stage `[time]` instrumentation and wait/work counters
* Kept autoloader-specific `index.html` (offline AppCache-safe script load) and `main.js` handoff to `file:/data/elnino_autoloader/autoload.elf`.
* Switched the autoloader page to stage and load the readable `boot.fast.js` directly; removed the regenerated `boot.fast.min.js` from the staged page (and from the repository), matching the test branch's default.
* Bumped WKAL_VERSION from 1.0.7 to 1.0.8-prerelease01.

## [v1.0.7] - 2026-12-27

### Changed
* Synced the embedded ElNino page with the latest fork optimizations:
  parallel script loading with ordered execution, minified
  `boot.fast.min.js` default boot, inlined boot helpers so `rop.js`,
  `call.js`, `arena.js` and `userland.js` are no longer loaded, and dead
  native diagnostics removed.
* Added detailed phase timing marks and the final `[time] counters:` summary
  (`frStage`, wait/spin calls, probe/beacon counts).
* Kept the v1.0.6-safe wait/yield defaults on every firmware: `wait=1`,
  `copywait=1`, `spin=2`, FontRanges yield/stage delays 10 ms. Faster tuning
  (0/2 ms waits, 3 ms yields) caused `P12FD_UCRED_MISMATCH` /
  `P12FD_PIPE_BUF_FAIL` on 14.42 and intermittent `P12FD_PIPE_FP_BAD` on
  14.23, so it remains available only through URL overrides.
* Autoloader handoff keeps the fixed 500 ms delay by default (explicit
  `?autoloaddelay=`/`?plddelay=` still overrides); elfldr polling is available
  as an opt-in diagnostic with `?readypoll=1` but is not the default on the
  offline AppCache page, where a blocked probe could delay the handoff by 5 s.
* Staged page now embeds only `boot.fast.min.js`; the readable source and
  retired helper modules are excluded from the AppCache page.
* Frontend version bumped to 1.0.7 so WebKit AppCache refreshes the pages.

## [v1.0.6] - 2026-12-26

### Changed
* Compact autoloader UI: rem-based scale clamped to 8-10 px, smaller logo,
  title and credits, tighter page padding and gaps.
* More room for logs: removed the console max-height cap, reduced log font size,
  line height, bottom padding and scrollbar width.
* Installer page redesigned to match the autoloader: black monochrome theme,
  monospace font, compact scale, logo/title/credits header, console-style
  status/progress/log panel and matching repair dialog.
* Install-complete instructions (reboot, open from homescreen, you can close
  this page) are shown in a large bordered banner.
* Frontend version bumped to 1.0.6 so WebKit AppCache refreshes the pages.
* Moved the local cache server to port 18183 to avoid stale PS5-LiteJB
  AppCache entries.

## [v1.0.5] - 2026-12-25

### Changed
* Faster ElNino jailbreak chain: FontRanges redirect yield 80 -> 10 ms
  (`?fryield=`), stage delays 100 -> 10 ms (`?frdelay=`), kernel wait default
  1 ms (`?wait=`) and spin cap 2 ms (`?spin=`).
* Autoload handoff delay reduced from 3000 ms to 500 ms
  (`?autoloaddelay=` / `?plddelay=`).
* Optional live detailed probe/timing logging with `?livedetail=1` (after the
  FontRanges handoff) or `?liveall=1` (from the start); off by default to keep
  the exploit stable.

## [v1.0.4] - 2026-12-25

### Changed
* Switched the embedded payload back to the original Payload Manager v0.6.6
  stock theme (no UI theme overrides).

## [v1.0.3] - 2026-12-25

### Changed
* Switched the embedded payload from Payload Manager NG to the original
  Payload Manager v0.6.6, rebuilt with the PS5 Payload SDK (`dfcd88c`,
  firmware 1.00-14.42) and a minimal monochrome UI.
* Installer asset renamed to `eymenhuda-elninoautoloader.elf`.

## [v1.0.2] - 2026-12-24

### Changed
* Embedded the unified autoloader (Payload Manager NG v0.7.8) in the installer
  and wrote it to `/data/elnino_autoloader/autoload.elf`.
* The cached page now hands the payload to elfldr with a local `file:/` URI;
  the post-jailbreak handoff works fully offline.

## [v1.0.1] - 2026-12-24

### Changed
* Updated `frontend/elnino` with upstream ElNino 14.42 support by BreadJS
  (offsets `14.42.js`, boot/FontRanges `14.40 || 14.42` branches, commits
  `3a15add` and `d5c21ce`).
* Branding: **ElNino eymenhuda's Fork** title, project logo icon, rewritten
  README, installer asset named `eymenhuda-elninoautoloader.elf` and updated
  release notes.

## [v1.0.0] - 2026-12-24

### Added
* Offline ElNino autoloader fork for PS5 firmware 14.00-14.42: the ElNino page
  is embedded in the installer ELF, cached by the PS5 browser (AppCache) and
  installed as a homescreen app (title ID `ELNA00001`, process name `elna.elf`).
* Self-contained ElNino frontend under `frontend/elnino/` with its own
  WebKit/kernel chain, bundled `elfldr.elf`, firmware offsets and calibrations,
  and offline AppCache-safe script loading.
* Automatic payload handoff after a successful chain via elfldr on
  `127.0.0.1:9021`, with `?noautoload=1` / `?autoloaddelay=` / `?autoload=`
  diagnostics.
* Installer page, pointer page and HTTP server firmware gate updated to
  14.00-14.42; GitHub Actions build workflow (`build.yml`).

## [v0.9.0] - 2026-12-07

### Dependencies
* Updated Wobkot to [`728f988`](https://github.com/ufm42/wobkot/tree/728f988)
  - Relapse now works fully offline.
* Updated [ps5-unified-autoloader](https://github.com/itsPLK/ps5-unified-autoloader) to v0.1.8
  - includes bundled [Payload Manager](https://github.com/itsPLK/ps5-payload-manager) v0.6.6
* Updated [ps5-elfldr](https://github.com/itsPLK/ps5-elfldr) to v0.28

### Changed
* Dropped the Poops payload; Wobkot Relapse is the only kernel exploit.

## [v0.8.4] - 2026-11-23

### Dependencies
* Updated Wobkot to [`452046e`](https://github.com/ufm42/wobkot/tree/452046e)
  - Added Relapse support for FW 3.00, 3.10, 3.20, 4.00, 4.02, 4.03, 4.50, and 4.51.

This expands supported firmware to **3.00–13.60**.

## [v0.8.3] - 2026-11-21

### Dependencies
* Updated Wobkot to [`8abe4a9`](https://github.com/ufm42/wobkot/tree/8abe4a9)
  - Updated offsets for FW 5.00, 5.02, 5.10, 5.50, 6.00, 6.02, and 6.50.

## [v0.8.2] - 2026-11-20

* Fixed FW 5.xx being rejected by the Wobkot adapter before exploitation.

### Dependencies
* Updated [ps5-webkit-remote-loader](https://github.com/itsPLK/ps5-webkit-remote-loader)
  to commit [`073718c`](https://github.com/itsPLK/ps5-webkit-remote-loader/tree/073718c) (v0.3.1).

## [v0.8.1] - 2026-11-20

### Dependencies
* Updated Wobkot to [`38ad28e`](https://github.com/ufm42/wobkot/tree/38ad28e)
  - Added Relapse support for FW 5.00, 5.02, 5.10, and 5.50.
  - Updated offsets for FW 6.00, 6.02, 13.40, and 13.60.

This expands supported firmware to **5.00–13.60**.

## [v0.8.0] - 2026-11-20

* **Migrated to Wobkot**: Now uses [ufm42's Wobkot](https://github.com/ufm42/wobkot)
  base and Relapse implementation as the preferred exploit,
  with Poops used automatically as the fallback where appropriate.
  This expands supported firmware to **6.00–13.60**.

### Dependencies
* Updated [ps5-webkit-remote-loader](https://github.com/itsPLK/ps5-webkit-remote-loader)
  to commit `2c87626`.

## [v0.7.1] - 2026-11-08

* **Fixed Poops stability**: A stability fix for Relapse in v0.7.0 was unintentionally affecting Poops, causing slower runs and more kernel panics.
* **Cleaned up Poops logging**: Poops now shows cleaner, less noisy output.

### Dependencies
* Updated [ps5-webkit-remote-loader](https://github.com/itsPLK/ps5-webkit-remote-loader) to v0.2.2

## [v0.7.0] - 2026-11-06

Most of this release is changes in [ps5-webkit-remote-loader](https://github.com/itsPLK/ps5-webkit-remote-loader), the shared base this project builds on. Main changes:

* **Switched Relapse to [notmaj0r](https://github.com/notmaj0r)'s [Lua implementation](https://github.com/notmaj0r/remote_lua_loader)**: Adapted to run through the remote loader's new Lua runtime (LuaK1t)
* **Fixed freezes/hangs during loading**: Resolved several causes of the loader hanging or freezing mid-load in the shared exploit runner.
* **Modular AppCache loading**: Replaced the monolithic single-file HTML bundle (with payloads inlined as base64) with a modular architecture staged into AppCache, cutting build artifact sizes substantially (`host.py` ~11.9MB → ~3.7MB, installer `.elf` ~3.9MB → ~2.1MB).
* **Automatic exploit selection**: Automatically selects the best exploit based on firmware version and network status:
  - **FW > 12.00 and FW <= 13.60**: Relapse (Poops does not support > 12.00)
  - **FW == 9.05**: Poops (Relapse does not support 9.05)
  - **Active network connection**: Relapse
  - **Offline (FW <= 12.00)**: Poops (works without active network connection)

### Dependencies
* Updated [ps5-webkit-remote-loader](https://github.com/itsPLK/ps5-webkit-remote-loader) to v0.2.0
* Updated [ps5-unified-autoloader](https://github.com/itsPLK/ps5-unified-autoloader) to v0.1.7

## [v0.6.2] - 2026-10-28

- Updated [ps5-unified-autoloader](https://github.com/itsPLK/ps5-unified-autoloader) to v0.1.6
  - includes bundled [Payload Manager](https://github.com/itsPLK/ps5-payload-manager) v0.6.3
- Updated [ps5-elfldr](https://github.com/itsPLK/ps5-elfldr) to v0.27
- Updated [ps5-webkit-remote-loader](https://github.com/itsPLK/ps5-webkit-remote-loader) to v0.1.2
  - Added Relapse support for FW 11.40 (credit: [@tidewell](https://github.com/tidewell), [@notmaj0r](https://github.com/notmaj0r))
## [v0.6.1] - 2026-10-08

* **9.05, 11.40 & 11.60**: Added missing offsets to fix Poops support.
  *(Note: Relapse remains unsupported on 9.05 and 11.40)*

## [v0.6.0] - 2026-10-07

### Unified Architecture & Upstream Remote Loader Base
* **Single Shared Base**: WebKit Autoloader is now built on top of [ps5-webkit-remote-loader](https://github.com/itsPLK/ps5-webkit-remote-loader), unifying the userland exploit runner, ROP primitives, and payload pipeline across both Poops and Relapse.
* **Developer Iteration & Contributions**: Developers looking to experiment with, test, or improve Poops or Relapse can now do so easily in [ps5-webkit-remote-loader](https://github.com/itsPLK/ps5-webkit-remote-loader) by loading payloads over the network (port 9027). Any improvements made in that repo can be contributed upstream to directly benefit both projects.

### Dropped umtx2 (FW <= 5.50)
* **Dropped Legacy umtx2 Support**: Support for firmwares 1.00–5.50 via umtx2 has been dropped in this release. That path was not receiving updates and was blocking development and architectural changes.
* **Future Lower Firmware Support**: Support for lower firmwares may be added back in the future if it is added to [ps5-webkit-remote-loader](https://github.com/itsPLK/ps5-webkit-remote-loader). Contributions to bring lower firmware support to the new unified base are welcome!

### Exploit & Stability Improvements
* **Relapse Stability**: Stability and reliability improvements for the Relapse chain.

---
For changelogs of previous releases, see [GitHub Releases](https://github.com/itsPLK/ps5-webkit-autoloader/releases).

