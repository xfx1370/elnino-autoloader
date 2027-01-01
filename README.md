# ElNino eymenhuda's Fork Autoloader

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support%20my%20work-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/eymenhuda)

An offline homescreen autoloader for PS5 firmware **14.00 - 14.42**, combining:

- **[ElNino](https://github.com/BreadJS/elnino)** - [eymenhuda's fork](https://github.com/eymenhuda/elnino) as the WebKit + kernel exploit chain, and
- **[ps5-webkit-autoloader](https://github.com/itsPLK/ps5-webkit-autoloader)** as the installer / AppCache framing.

The ElNino page is embedded inside the installer ELF, cached by the PS5 browser (AppCache), and installed on the homescreen as **ElNino eymenhuda's Fork**. Launching the app runs the whole ElNino jailbreak from the local cache - **no PC, DNS or web server required**.

After the jailbreak succeeds and elfldr is listening on `127.0.0.1:9021`, the page hands off to the bundled **ps5-unified-autoloader** payload (`/data/elnino_autoloader/autoload.elf`), which either runs your `autoload.txt` list or opens the embedded **Payload Manager**.

## Download

- Release page: [elnino-v1.0.8](https://github.com/eymenhuda/elnino-autoloader/releases/tag/elnino-v1.0.8)
- Installer ELF: [`eymenhuda-elninoautoloader.elf`](https://github.com/eymenhuda/elnino-autoloader/releases/download/elnino-v1.0.8/eymenhuda-elninoautoloader.elf)

## Features

- **Firmware 14.00 - 14.42** support (14.00, 14.10, 14.20, 14.22, 14.23, 14.40 and 14.42 offsets/calibrations bundled).
- **Fully offline chain**: the ElNino page is embedded in the installer, verified by AppCache, and served from the local cache afterwards. Cache-busting query strings and the remote `breadjs.github.io` fallback were removed so offline loading always hits the cache.
- **Faster boot**: the chain scripts load in parallel with ordered execution, the readable `boot.fast.js` source is embedded directly (matching the ElNino test branch), unused helper modules are no longer loaded, and the waits use the tuned test defaults (`wait=2`, `copywait=2`, `spin=3`, `gpuwait=20`, FontRanges yield/stage 15 ms). The P12FD stage fills both 2 MB donor shm files with PAT before free, pins WebContent to CPU 9 before the reclaim, frees both donors with a 10 ms settle, retries fd-table reclamation in-run (8192 then 16384 entries) on `ENTRY_MISS`, and logs `P12FD_DONOR_FILL` / `P12FD_SCAN0` markers; FontRanges forge sprays are bounded and released after handoff.
- **Homescreen app** named **ElNino eymenhuda's Fork**, with the project's `project-logo.png` as its icon (512x512) and the installer page logo.
- **Fully offline payload handoff**: the installer writes the bundled unified autoloader + Payload Manager to `/data/elnino_autoloader/autoload.elf`; after the chain succeeds the page passes it to elfldr with a local `file:/` URI. It runs `ps5_autoloader/autoload.txt` if present, otherwise launches the Payload Manager.
- **Self-contained installer**: exposes the cached page over `127.0.0.1:18183`, serves `/install` and shuts down after installing. Uses title ID `ELNA00001` so it does not collide with the upstream Wobkot autoloader app.
- **Diagnostics without required parameters**: sensible defaults work out of the box; optional URL switches are listed below.
- **No Wobkot / Relapse dependency**: only the lean ElNino page files are staged into the installer.

## Install (on the PS5)

While the console is already jailbroken (Payload Manager / elfldr running):

1. Send `eymenhuda-elninoautoloader.elf` to the PS5 via elfldr or Payload Manager.
2. The browser opens and caches the ElNino page; the **ElNino eymenhuda's Fork** app is added to the homescreen and the installer exits by itself.
3. Reboot the PS5 once.
4. Launch **ElNino eymenhuda's Fork** from the homescreen. The ElNino chain runs automatically; when it finishes, the autoloader payload starts.

If an exploit attempt fails, fully power-cycle the PS5 (standby/restart is not enough) before trying again.

## Payloads (`autoload.txt`)

The installer embeds `payloads/autoload.elf` (ps5-unified-autoloader v0.1.8 with the bundled Payload Manager payload, rebuilt with PS5 Payload SDK `dfcd88c` for firmware 1.00 - 14.42) and writes it to `/data/elnino_autoloader/autoload.elf`.

After the ElNino chain succeeds, the page hands that local file to elfldr:

```
http://127.0.0.1:9021/?uri=file:/data/elnino_autoloader/autoload.elf
```

The payload looks for `ps5_autoloader/autoload.txt` on a USB drive (`/mnt/usb0` - `/mnt/usb7`) or in `/data`:

- **File found** - listed payloads are loaded (same format as upstream unified-autoloader; `@sync` and `!<ms>` delays supported).
- **No file** - the embedded **Payload Manager** starts so you can send ELFs from a PC.

The ElNino chain and the final payload handoff both work without internet access.

### Diagnostics (optional URL switches)

Append to the app's library URL (or to the ElNino page URL when testing in a browser). Defaults work without any parameters.

| Parameter | Default | Effect |
| :-------- | :-----: | :----- |
| `?noautoload=1` or `?nopld=1` | off | Stop after the jailbreak, stay on the result page |
| `?autoloaddelay=<ms>` or `?plddelay=<ms>` | `500` | Wait before handing off to elfldr (0-60000) |
| `?readypoll=1` | off | Opt-in diagnostic: poll `127.0.0.1:9021` before the handoff instead of the fixed delay |
| `?probe9021=1` | off | Diagnostic: probe elfldr after the chain and log the result |
| `?autoload=<url>` | `file:/data/elnino_autoloader/autoload.elf` | Override the autoloader payload ELF URL |
| `?livedetail=1` | off | Stream detailed probe/timing logs after the heap-sensitive FontRanges phase |
| `?liveall=1` | off | Stream detailed logs from the very start (may affect exploit stability) |
| `?timing=0` | on | Silence the `[time]` phase summary |
| `?fryield=<ms>` / `?frdelay=<ms>` | `15` / `15` | FontRanges redirect yield / stage delay (0-500) |
| `?wait=<ms>` / `?copywait=<ms>` / `?spin=<ms>` / `?gpuwait=<ms>` | `2` / `2` / `3` / `20` | Kernel wait default, GPU-copy wait safety floor, spin cap and GPU DMA wait |

ElNino's own timing/tuning switches are also documented in the [ElNino fork README](https://github.com/eymenhuda/elnino#url-options-fork-additions).

## What changed from upstream ps5-webkit-autoloader

- **v1.0.8:** synced with the ElNino `test2` branch final state: readable `boot.fast.js` embedded directly (no `boot.fast.min.js`), dual 2 MB donor pools (256 pages) with full PAT fills via one 128-entry `writev`, in-run fd-table reclaim retry on `P12FD_ENTRY_MISS` (8192 then 16384 entries), WebContent CPU 9 pinning before reclaim, bounded FontRanges forge sprays with post-handoff release, `wait=2` / `copywait=2` / `spin=3` / `gpuwait=20` / FontRanges 15 ms defaults, and direct `P12FD_*` / `FR-RELEASE` log markers. Handoff remains a fixed 500 ms by default and the embedded Payload Manager wording is version-agnostic.
- **v1.0.7:** synced with the latest ElNino fork optimizations: parallel ordered script loading, minified `boot.fast.min.js` default boot (only the minified boot is embedded in the installer), inlined boot helpers with retired `rop.js`/`call.js`/`arena.js`/`userland.js` loads removed, detailed phase timing marks and `[time]` counters, the proven v1.0.6-safe wait/yield defaults kept (`wait=1`, `copywait=1`, `spin=2`, FontRanges yield/stage `10 ms`; faster values remain opt-in via URL overrides after `P12FD_PIPE_FP_BAD`/`P12FD_UCRED_MISMATCH` showed the 0/2 ms and 3 ms tuning was unstable), and opt-in elfldr ready-poll diagnostic (`?readypoll=1`; the fixed 500 ms handoff delay remains the default for the offline AppCache app); frontend version bumped to 1.0.7.
- **v1.0.6:** compact autoloader UI (smaller rem-based scale, smaller logo/title/credits, tighter padding) and a log panel that fills the screen; installer page restyled to match (black monochrome theme, monospace font, console-style status/log panel and repair dialog); install-complete instructions highlighted in a bordered banner; frontend version bumped so AppCache refreshes.
- **v1.0.5:** faster ElNino jailbreak (tighter kernel/FontRanges waits, URL-tunable timing), opt-in live probe/timing logging (`?livedetail=1`), and 500 ms elfldr handoff delay.
- **v1.0.4:** switched the embedded payload back to the original **Payload Manager v0.6.6** stock theme (no UI theme overrides).
- **v1.0.3:** switched the embedded payload from Payload Manager NG to the original **Payload Manager v0.6.6**, rebuilt with the PS5 Payload SDK (`dfcd88c`, firmware 1.00-14.42) and a minimal monochrome UI.
- **v1.0.2:** embedded the unified autoloader and installed it to `/data/elnino_autoloader/autoload.elf`; the page now uses `file:/` handoff, fully offline.
- **v1.0.1:** updated `frontend/elnino` with upstream ElNino 14.42 support by BreadJS (offsets `14.42.js`, boot/FontRanges `14.40 || 14.42` branches, commits `3a15add` and `d5c21ce`).
- **v1.0.0:** replaced the Wobkot/Relapse `frontend/autoloader` page with the self-contained **ElNino** frontend under `frontend/elnino/` (own WebKit/kernel chain, bundled `elfldr.elf`, offsets/calibrations for 14.00-14.42), renamed the app to **ElNino eymenhuda's Fork** (title ID `ELNA00001`, process name `elna.elf`), rewrote the installer page and pointer page for 14.00-14.42, and added the offline fallback-free ElNino page casing (fixed AppCache paths, no cache-busting query strings).
- Installer port moved from 18181 to `18183` to avoid a stale PS5-LiteJB AppCache; earlier builds used 18182.

## Repository layout

```
frontend/elnino/            Embedded ElNino page (index.html, styles.css, logo, src/, elfldr.elf)
frontend/installer-page/    Browser installer page served by the installer ELF
frontend/pointer/           Homescreen app entry page (firmware check + cache marker check)
payloads/autoload.elf       Bundled ps5-unified-autoloader v0.1.8 with the embedded Payload Manager payload
payloads/*.js               Upstream legacy payload helpers (not used by the ElNino page)
tools/build_elnino_page.py  Stages the ElNino page into build/autoloader
tools/gen_embedded_autoload.py  Compresses payloads/autoload.elf into embedded_autoload.[ch]
tools/gen_file_registry.py  Builds the compressed file registry embedded in the installer
tools/gen_version.py        Version header + assets/param.json (app title from param.json.template)
src/                        Installer C sources (HTTP server + embedded payload writer)
include/                    Headers (wkali.h, installer_config.h, generated registry/version)
assets/                     param.json.template, committed icon0.png / icon.ico (from project-logo.png)
.github/workflows/build.yml Docker SDK build + release upload
```

## Build and tests

No local Docker is required. Every push to `main`, pull request and manual dispatch runs **GitHub Actions - Build ElNino Autoloader**, which:

1. checks out the repository with submodules (`third_party/ps5-webkit-remote-loader` supplies the shared installer helpers and SDK Dockerfile),
2. reads the version from `WKAL_VERSION` in `include/wkali.h` (`elnino-v<version>` tag),
3. runs the local test suites (`make test`, Python 3 + Node.js),
4. builds the SDK Docker image (with GitHub Actions layer cache) and runs `make clean all` (`BUILD_TYPE=stable`),
5. uploads `installer.elf` as a build artifact,
6. on `main`, if the `elnino-v<version>` release does not exist yet, publishes `eymenhuda-elninoautoloader.elf` to it with release notes taken from the matching `CHANGELOG.md` section.

Pull requests never publish a release. To publish a new version, bump `WKAL_VERSION`, add a matching `## [v<version>]` section to `CHANGELOG.md` and push to `main`; pushes that do not change the version leave the existing release untouched.

The build can also be started manually from the Actions tab (`workflow_dispatch`).

Local checks (Linux / macOS / WSL or the SDK container; needs Python 3 and Node.js): `make test` (ElNino page staging, firmware data, embedded payload, installer/pointer flows). See [ARCHITECTURE.md](ARCHITECTURE.md) for the architecture and test details.

## Troubleshooting

- **"Unsupported firmware" on the installer page** - the installer only supports 14.00-14.42; update the console or use the appropriate exploit.
- **App not on homescreen after installer exits** - make sure the console was rebooted once after install.
- **Chain failed** - power-cycle the PS5 completely and launch the app again.
- **Jailbreak succeeds but payloads not loaded** - make sure `ps5_autoloader/autoload.txt` is in the USB root or `/data`. With no file, Payload Manager should open instead. No internet connection is needed for the handoff.
- **Stuck on result page** - verify you are not using `?noautoload=1`/`?nopld=1` and that the delay is sufficient (`?autoloaddelay=5000`).

## Support my work

If this autoloader saved you time or helped you out, you can buy me a coffee. It goes toward more testing, hardware time and keeping the project free for everyone.

[Buy Me a Coffee](https://buymeacoffee.com/eymenhuda)

## Credits

- **BreadJS**, **Ascend**, **GK1899** - ElNino
- **eymenhuda** - ElNino fork (speed/timing tuning, autoloader integration) and this autoloader
- **itsPLK** - ps5-webkit-autoloader, ps5-unified-autoloader, ps5-elfldr
- **ufm42, soniciso1, john-tornblom** and contributors - upstream WebKit / Relapse / SDK work
- **sidharthify**, **n13ldo** and ElNino contributors - firmware 14.00 / 14.40 support
- **Andrew-dll (Galberik)** - original author of the bundled ElNino `userland.js` and `arena.js` native helper files (MIT License; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md))

## License

GPL-3.0 - see [LICENSE](LICENSE). Third-party MIT-licensed portions from Galberik/Andrew-dll are documented in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
