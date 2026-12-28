# AGENTS.md

This file provides guidance to coding agents when working with code in this repository.

## What this is

A GNOME Shell extension (uuid `wifi-signal-plus@jalil.arfaoui.net`) that shows the WiFi generation (4/5/6/7) in the top bar and connection details (speed, channel width, modulation, signal, security, nearby APs) in a popup menu. Written in TypeScript, compiled to plain JS that runs under GJS inside the GNOME Shell process — there is no Node runtime at execution time, only during build/test/lint.

## Commands

```bash
npm run build           # tsc -> dist/, eslint --fix on dist/, copy metadata.json + stylesheet.css + icons into dist/
npm run install-extension  # build + install dist/ into ~/.local/share/gnome-shell/extensions/<uuid>
npm run reload          # install-extension, then disable/enable the extension via gnome-extensions
npm run nested:safe     # build + run a nested GNOME Shell (isolated XDG_DATA_HOME) to visually test — safest way to try UI changes
npm run watch           # tsc --watch

npm test                # vitest run
npm run test:watch      # vitest watch mode
npm run test:coverage   # vitest run --coverage
npx vitest run -t "name" src/wifiGeneration.test.ts   # run a single test by name

npm run lint             # eslint src/
npm run lint:fix
npm run format           # prettier --write src/**/*.ts
npm run format:check

npm run pack             # build + gnome-extensions pack -> zip for extensions.gnome.org submission
```

Dev dependencies (Node 22, `iw`, GNOME Shell tooling) are provided via Nix + direnv (`flake.nix`, `.envrc`); `direnv allow` sets up the shell.

There is no local GNOME Shell UI test harness other than `npm run nested:safe` — for UI changes, prefer that over claiming success from types/tests alone.

## Architecture

**Two independent data sources feed into one merged view of the connection**, and the split matters when tracing a bug:

- **NetworkManager (`gi://NM`)**, via `NM.Client` in `src/wifiInfo.ts`: SSID, BSSID, frequency, signal strength/percent, link bitrate, security flags, connection/device state. This is synchronous/event-driven (GObject signals on the device: `state-changed`, `notify::active-access-point`, `notify::last-scan`).
- **`iw` CLI**, spawned asynchronously via `Gio.Subprocess` in `src/wifiInfo.ts` (`executeIwLink`, `executeIwScanDump`) and parsed by pure functions in `src/wifiGeneration.ts`: WiFi generation (HT→4, VHT→5, HE→6, EHT→7 detected from MCS field names in `iw dev <iface> link` output), channel width, MCS index, spatial streams, guard interval. `iw` is optional — if the subprocess fails, `createEmptyIwLinkInfo()` is used and generation-specific fields stay `null`. Generation for *nearby* (non-connected) APs comes from `iw scan dump`, matched back to NetworkManager's AP list by BSSID via `generationMap`.

**Layering:**

- `src/types.ts` — the domain model. All units are modeled as branded (nominal) types (`SignalDbm`, `BitrateMbps`, `FrequencyMHz`, etc.) constructed via `asXxx()` helpers, specifically to prevent mixing up e.g. a percent and a dBm value at compile time. Also holds shared constants (generation/signal/speed thresholds, CSS class maps) and the `ConnectedInfo` / `DisconnectedInfo` / `ScannedNetwork` interfaces. Change domain constants (thresholds, generation labels) here, not in the consumers.
- `src/wifiGeneration.ts` — pure, GJS-free parsing/formatting logic: `parseIwLinkOutput`, `parseIwScanDump`, label/description/icon-filename lookups. No GObject/GJS imports, which is why it's the only file with tests (`wifiGeneration.test.ts`). Prefer adding new parsing logic here so it stays unit-testable.
- `src/wifiInfo.ts` — `WifiInfoService`: owns the `NM.Client`, watches device signals, runs the `iw` subprocesses, and merges both sources into the frozen `ConnectedInfo`/`ScannedNetwork` objects the UI consumes. Also has NM-specific helpers (frequency→channel/band, WPA/RSN flag decoding).
- `src/extension.ts` — the UI layer and extension lifecycle (`enable()`/`disable()`), built entirely from GNOME Shell's `St`/`Clutter`/`PopupMenu` widget APIs. Polls `WifiInfoService.getConnectionInfo()` on a timer (`REFRESH_INTERVAL_SECONDS`), plus a slower background scan timer that pauses while the popup menu is open (menu-open triggers an immediate refresh + AP/nearby-network update instead). The signal-strength history graph is drawn manually with a Cairo context on `repaint`. All state used across `enable`/`disable` is a class field explicitly reset to `null` in `disable()` — follow that pattern for any new state to avoid leaks across extension reloads. An `enableEpoch` counter guards against a stale async `init()` continuation running after a fast disable/enable cycle.

**Build pipeline**: `tsc` compiles `src/*.ts` → `dist/*.js` (ES2022 modules, GJS-flavored types from `@girs/*` packages), then ESLint auto-fixes the compiled output, then `metadata.json`, `stylesheet.css`, and `src/icons/` are copied into `dist/`. `dist/` (not `src/`) is what gets installed or packed — always test against a fresh `npm run build`, not stale `dist/` output. `tsconfig.build.json` excludes `*.test.ts` from the shipped build; `vitest` picks tests up straight from `src/` without going through `tsconfig.build.json`.

**Type declarations**: `src/ambient.d.ts` pulls in ambient types for the GJS/GNOME Shell APIs from the `@girs/*` packages — needed for `gi://*` and `resource://*` imports to typecheck.
