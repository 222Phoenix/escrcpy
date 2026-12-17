# Escrcpy troubleshooting notes

These notes record the local CachyOS customizations and experiments for the Motorola Razr Plus 2025, so future work can build on verified results and avoid repeating failed approaches.

Last updated: 2026-12-17

## Environment

- Host: ThinkPad T14s Gen 2 Intel, CachyOS
- Phone: Motorola Razr Plus 2025 (`arcfox_gu25`)
- Escrcpy installed under: `/usr/lib/escrcpy`
- Installed application archive: `/usr/lib/escrcpy/app.asar`
- Working unpacked tree used for patching: `~/escrcpy-patch/clean`
- Phone's working direct ADB endpoint at time of testing: `192.168.8.147:44591`
- System scrcpy version: 5.1
- Escrcpy embedded server compatibility workaround: `/usr/lib/escrcpy/extra/common/wscrcpy/scrcpy-server` symlinks to `scrcpy-server-v4.1`. Do not change this as part of unrelated UI work.

## Current verified status

- Direct-IP phone entry `192.168.8.147:44591` appears as the connected device in Escrcpy.
- Selecting it starts mirroring successfully.
- **Standalone (separate-window) mirror height is fixed** by setting `--window-height` to `9999` in `~/.config/escrcpy/config.json` under `scrcpy.global`. This requests an intentionally oversized window height so the standalone mirror can use the full available screen height. The working `--window-width` is `1496`.
- This configuration fix applies to the standalone mirror; it did **not** fix the embedded mirror height.
- Unwanted TLS/mDNS-style `adb-...` entries are hidden from the Escrcpy device list.
- Embedded mirroring still does not fill the available window height. This is the remaining known issue.

## Working device-list patch: hide `adb-...` IDs

File in the unpacked tree:

`~/escrcpy-patch/clean/dist/assets/use-window-state-sync-Cco2UmNt.js`

The `Kn()` function obtains the ADB device list. The working change adds a filter before mapping the entries:

```js
async function Kn(){return(await window.$preload.adb.getDeviceList()||[]).filter(e=>!e.id.startsWith(`adb-`)).map(e=>({...e,id:e.id,ip:(e.id.match(/^(\\d{1,3}(?:\\.\\d{1,3}){3}):\\d+$/)||[])[1],status:e.type,name:Un(e),wifi:[`:`,`_adb-tls-connect`].some(t=>e.id.includes(t)),remark:Wn(e.id)}))}
```

The exact minimal modification is:

```js
getDeviceList()||[]).filter(e=>!e.id.startsWith(`adb-`)).map(e=>
```

This is a UI-list filter only. It does not disable ADB mDNS discovery or remove the underlying ADB transports. Direct IP entries remain available.

### Packaging and installation performed

- Backup of prior installed archive: `/usr/lib/escrcpy/app.asar.before-hide-adb`
- Temporary archive: `/tmp/escrcpy-hide-adb.asar`
- Packaged from: `~/escrcpy-patch/clean`
- Extracted verification tree: `/tmp/escrcpy-hide-adb-check`
- Verified that the extracted packaged asset contains `filter(e=>!e.id.startsWith(`adb-`))`.
- Installed by copying the temporary archive to `/usr/lib/escrcpy/app.asar`.

After installation, the user confirmed only the direct `192.xxx` device showed as connected and mirroring worked.

For future repackaging, verify the target asset inside the archive before replacing the installed archive. Keep a backup of the currently working `app.asar`.

## Refresh versus Auto Discover

- **Refresh** updates Escrcpy's device list from devices ADB already knows about; it is not an active network scan.
- **Auto Discover** actively looks for Wi-Fi ADB discovery advertisements (mDNS). It can reveal TLS-style `adb-...` IDs; the UI filter above hides those IDs from the device list.
- For this setup, prefer opening Escrcpy and using the direct-IP device. If it is missing, try Refresh; if still missing, use Auto Discover or reconnect the direct endpoint with `adb connect 192.168.8.147:44591`, then Refresh.

## Embedded mirror height: remaining issue

Goal: make the embedded mirror/video surface fill the available height while preserving aspect ratio and without breaking standalone mirroring.

The relevant investigation target identified so far is the fit-size logic in:

`~/escrcpy-patch/clean/dist/assets/use-start-app-BGsqJC8M.js`

Earlier inspection indicated that the shared `fitSize` calculation uses contain-style fitting and that saved dimensions can override calculated dimensions. The next step is to trace how the embedded mirror supplies its container dimensions and how the fit-size result is applied. Do not assume the standalone and embedded modes share the same final sizing constraints.

### Failed experiments — do not repeat without new evidence

1. Changing the `.scrcpy-view` CSS from `relative size-full` to `h-full w-auto max-w-full` broke both embedded and standalone behavior. The known-good class is `relative size-full`.
2. Replacing `.workArea` with `.bounds` broke both modes. Do not repeat.
3. Changing the main-process sizing policy to `policy: "axis", axis: "height"` broke window sizing. This experiment was rolled back.
4. A prior height-test archive `~/escrcpy-patch/app-height-test.asar` is experimental/broken; do not use it.
5. Do not alter the working device-list filter or standalone sizing while investigating embedded sizing.

### Current known-good configuration to preserve

In `~/.config/escrcpy/config.json`:

- `common.autoConnect`: `false`
- `scrcpy.global` includes:
  - `--display-id`: `0`
  - `--stay-awake`: `true`
  - `--keep-active`: `true`
  - `--turn-screen-off`: `true`
  - `--power-off-on-close`: `true`
  - `--window-width`: `1496`
  - `--window-height`: `9999` (**the specific standalone full-height fix**)
  - `--window-x`: `0`
  - `--window-y`: `0`
  - `--display-ime-policy`: `local`
  - `--no-audio`: `true`

The user confirmed standalone mirror full-height behavior with `--window-height: 9999`. Preserve this setting; do not mistake it for a fix to the embedded mirror.

## Working method for future changes

- Make one targeted change at a time.
- Back up the exact file before editing.
- Verify the edited source, then verify the repackaged archive contains the change.
- Keep the current working archive backed up before installation.
- Test both embedded and standalone modes after any shared sizing/CSS change.
- The user prefers one shell command per assistant response, waiting for pasted output before giving the next command.
