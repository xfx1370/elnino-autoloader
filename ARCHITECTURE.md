# Architecture

This fork builds a single self-contained installer ELF for the **ElNino** exploit
chain (PS5 firmware 14.00-14.42). It does not use the upstream Wobkot/Relapse
runtime: the ElNino page lives under `frontend/elnino/` and carries its own WebKit
and kernel implementation plus a bundled `elfldr.elf`.

The shared native installer helpers (app installation, browser launch, WebKit
data clearing, logging, raw DEFLATE) still come from
`third_party/ps5-webkit-remote-loader/installer/common`; `include/installer_config.h`
supplies this app's name, title ID, icon and log prefix.

## Components

```text
frontend/elnino/          ElNino page embedded in the installer and cached by the browser
  index.html              Entry page: loads src/main.js
  styles.css              Compact monochrome log UI
  project-logo.png        Homescreen icon and installer page logo
  elfldr.elf              Bundled ELF loader (listens on 127.0.0.1:9021)
  src/core.js             Logger, on-screen step list, timing marks, constants
  src/main.js             Firmware gate, script loader, chain driver, payload handoff
  src/firmware/           supported.js, impl.js, offsets/ and calibration/ per firmware
  src/webkit/             FontRanges / arbitrary R/W primitives and verdict resolution
  src/native/             boot.fast.js (kernel chain, embedded; the minified
                          boot.fast.min.js stays in source but is not staged)
                          rop.js/call.js/arena.js and src/userland.js remain
                          in source for reference but are no longer loaded or
                          staged (helpers are inlined in src/core.js)
frontend/installer-page/  Installer page served during caching (/install, /logs, repair)
frontend/pointer/         Homescreen entry: firmware + __complete__ check -> versioned page
payloads/autoload.elf     ps5-unified-autoloader v0.1.8 + embedded Payload Manager payload
src/main.c                Installer entry: embedded payload install, MHD server, browser launch
src/http_server.c         Routes and static file registry serving
tools/build_elnino_page.py  Stages frontend/elnino -> build/autoloader
tools/gen_embedded_autoload.py  Raw-DEFLATE compresses payloads/autoload.elf -> include/embedded_autoload.[ch]
tools/gen_version.py      Writes include/wkali_version.h and assets/param.json
tools/gen_file_registry.py  Builds compressed include/file_registry.[ch] from frontend/dist
assets/param.json.template  Homescreen app metadata (title ID ELNA00001, deeplink to /app/index.html)
```

## Installer flow

1. The installer ELF is sent to the already-jailbroken console through elfldr or
   Payload Manager. `src/main.c` starts, kills any stale `elna.elf` process, and
   inflates the embedded autoload payload to
   `/data/elnino_autoloader/autoload.elf` (raw DEFLATE via `puff` when compressed).
2. An MHD HTTP server starts on `127.0.0.1:18183` with an 8-thread pool and the
   PS5 browser is launched at `http://127.0.0.1:18183/?v=<version>&uid=<user>`.
3. The installer page has `manifest="/cache.appcache"` and immediately lets the
   browser cache every staged file under `/app/<version>/` (page, styles, logo,
   `elfldr.elf`, all chain scripts and firmware data, `__complete__` marker last).
   `http_server.c` removes the manifest attribute only when the requesting
   firmware is outside the supported range, which prevents AppCache from starting
   on unsupported consoles. `?fw=<version>` allows desktop preview.
4. When AppCache reports `cached` / `noupdate` / `updateready`, the installer page
   checks `/app/<version>/__complete__` equals the build version, then calls
   `/install`. The native helper creates/updates the homescreen app
   **ElNino eymenhuda's Fork** (`ELNA00001`), the server stops and notifies.
   The page tells the user to reboot and launch the app from the homescreen.
5. Other routes: `/version` (version + `X-User-Id`), `/logs?pos=` (native log
   tail for the installer page, `X-Log-Pos` header), `/clear-webkit-data`
   (clears browser data and relaunches the installer page once),
   `/exit` (stops the server).

Cache writes are validated with the `__complete__` marker, so a partial cache
never installs a shortcut. `SIMULATE=1|2` builds and
`tools/build_cache_corruption_test_elfs.sh` exist for hardware cache-repair tests.

## Runtime flow (homescreen app)

1. The app deeplink opens `/app/index.html` (`frontend/pointer/index.html`).
   It rejects firmware outside 14.00-14.42, fetches `/app/<version>/__complete__`
   and, if it matches the build version, replaces location with
   `/app/<version>/index.html`.
2. That page injects `src/main.js`. `main.js` loads `src/core.js` (logger writes
   to the on-screen console), detects the firmware from the PlayStation user agent
   (`major.minor`, minor parsed as hex) and checks it against `SUPPORTED_FIRMWARES`
   from `src/firmware/supported.js`.
3. For a supported firmware, `main.js` loads the matching
   `offsets/<fw>.js`, `calibration/<fw>.js`, `impl.js`, `webkit/arw.js`,
   `native/boot.fast.js` and `webkit/fontranges-entry.js` in parallel with
   ordered execution. Retired helper modules (`rop.js`, `call.js`, `arena.js`,
   `userland.js`) are not loaded; their boot helpers are inlined in `core.js`.
4. `fontranges_main()` runs the chain. Progress milestones are mirrored to the
   log via `screen_step()` (curated ~20-line step list; detailed probe logs are
   opt-in with `?livedetail=1` / `?liveall=1` to avoid DOM work during the
   heap-sensitive phase). The kernel chain includes an already-jailbroken
   short-circuit: `boot.fast.js` checks the persistent `security_flags` values
   (`p12AlreadyJb`) and reports `ALREADY_JAILBROKEN|secflags-preset` without
   re-patching when all four markers are already set.
5. On success (`result.ok`), the page shows the success banner and performs a
   top-level navigation to
   `http://127.0.0.1:9021/?uri=file:/data/elnino_autoloader/autoload.elf`
   (`?autoload=<url>` overrides the payload URL; `?noautoload=1`/`?nopld=1` skips
   the handoff). The offline AppCache page keeps the proven fixed 500 ms delay
   by default; `?readypoll=1` opts into `127.0.0.1:9021` fetch polling.
   elfldr loads and spawns that local ELF; no network is required.
6. The unified autoloader looks for `ps5_autoloader/autoload.txt` on
   `/mnt/usb0`-`/mnt/usb7` or `/data`: if found it loads the listed payloads
   (`@sync`, `!<ms>` supported); otherwise it starts the embedded Payload Manager.
7. On failure, `settle()` resolves with `ok: false`; the page logs the verdict
   and shows the restart banner. A failed exploit requires a full power cycle.

## Firmware support

`src/firmware/supported.js` is the authoritative list:
`14.00, 14.10, 14.20, 14.22, 14.23, 14.40, 14.42`. Each entry needs both
`offsets/<fw>.js` and `calibration/<fw>.js`. The installer page, pointer page
and `http_server.c` gate on the 14.00-14.42 range; the page additionally checks
the exact list and the matching `OFFSETS.firmware` / `GEOMETRY.firmware` fields.

## Build

`Makefile` builds `installer.elf` with the PS5 payload SDK
(`/opt/ps5-payload-sdk`, provided by the remote-loader `Dockerfile.sdk`):

- `make page`: run `tools/build_elnino_page.py` to copy `frontend/elnino/` into
  `build/autoloader/` and stamp the version/build time into the title.
- `make registry`: stage the installer page, logo, pointer page and ElNino page
  into `frontend/dist/`, write the version marker, and generate the compressed
  C file registry with `tools/gen_file_registry.py`.
- `make all` / `make installer.elf`: generate the embedded autoload payload
  (`tools/gen_embedded_autoload.py`), build the registry and compile/link/strip
  the installer ELF with the PS5 SDK.
- `make dev`: serve `build/autoloader/` on `127.0.0.1:8123` for browser testing.
- `make test`: run the local Python/Node test suites (no PS5 or SDK needed).
- `make clean`: remove generated pages, registry, embedded payload and ELF.

## Tests

`make test` requires Python 3 and Node.js (both present in CI):

- `tools/test_elnino_build.py` stages the ElNino page into a temporary tree and
  checks the required files, stamped title, fixed script URL, handoff defaults,
  no retired Wobkot files, the `supported.js` list against the
  `offsets/`/`calibration/` files and the `http_server.c` firmware range, and
  round-trips `tools/gen_embedded_autoload.py` in a temporary copy (raw-DEFLATE
  inflates back to `payloads/autoload.elf`).
- `tools/test_installer.js` runs `frontend/installer-page/index.html` and
  `frontend/pointer/index.html` in a Node `vm` sandbox: AppCache
  `cached`/`noupdate`/`updateready` install flow, incomplete-cache rejection,
  failure/repair flow, `__complete__` marker check, firmware gates across all
  supported 14.xx releases and rejected out-of-range releases, and the `?fw=`
  desktop preview path.

Exploit reliability itself still requires PS5 hardware.

Versioning: `WKAL_VERSION` in `include/wkali.h` is the base version;
`tools/gen_version.py` produces `WKAL_FULL_VERSION`, build time and
`assets/param.json` (app title `ElNino eymenhuda's Fork v<version>`). Bump
`WKAL_VERSION` when changing the cached frontend so WebKit AppCache refreshes.

## CI and release

`.github/workflows/build.yml` runs on pushes to `main`, pull requests and manual
dispatch:

1. checks out submodules recursively;
2. reads `WKAL_VERSION` from `include/wkali.h` and computes the
   `elnino-v<version>` tag;
3. runs `make test`;
4. builds `Dockerfile.sdk` with Docker Buildx and GitHub Actions layer cache;
5. runs `make clean all` with `BUILD_TYPE=stable` inside the SDK image;
6. uploads `installer.elf` as the `eymenhuda-elninoautoloader` artifact;
7. on `main` (push or manual dispatch only), if `elnino-v<version>` does not
   exist yet, copies the ELF to `eymenhuda-elninoautoloader.elf` and creates
   the release with `tools/release_notes.py`, which extracts the matching
   `## [v<version>]` section from `CHANGELOG.md`.

Pull requests and pushes that keep the same `WKAL_VERSION` never create or
overwrite a release. The legacy upstream host/pre-release workflows, PC setup
host build and Wobkot download scripts have been removed from this fork.
