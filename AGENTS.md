# Project: assassins-creed-brotherhood-android

Static recompilation of **Assassin's Creed: Brotherhood** (PC, Steam, AppID 48190) for Android arm64.
x86 `ACBSP.exe` (SteamStub 3.1 decrypted at lift & load time) + `binkw32.dll` → C (pcrecomp `lift32`)
→ NDK clang → `libacbrecomp.so`, with an own Win32 runtime, an offline Ubisoft Uplay PC loader
(`upc_r1_loader.dll`), Direct3D 9 → DXVK-Native 1.9.2b → Vulkan and DirectSound 8 → AAudio.
No Wine, no Box64, no emulator.

Status: **work in progress** — the port boots and plays on a Galaxy Tab S8 Ultra (see below). The AOT
host build boots the original entry point, brings up the CRT, the engine singletons, threads,
settings INI and the Uplay client layer.

## Device status (Galaxy Tab S8 Ultra, SM-X900, Android 16, Adreno 730)

Verified with `out/AssassinsCreedBrotherhood-Android-0.1.12.apk` + the full game folder on the SD card:

- boots through `UBI_LOGO` → `Warning_Disclaimer` → Animus title screen → main menu → profile
  creation → `Previously_On.bik` recap → **playable 3D scene** (`MASS EXODUS`, stock Qualcomm driver
  `512.615.98`, Vulkan 1.1.128), full 3D world/castle/terrain/characters intact via DXVK `SCALED`
  vertex format emulation (`UBYTE4`, `SHORT2`, `SHORT4` fetched as `UNORM`/`SNORM` and rescaled in VS
  via `VertexScaledAttrs` spec constant), audio mixing, savegame I/O, and working touch controls.
- **Performance (PGO `config/hot_files.txt` 220 files at `-O2` + `config/hot_order.txt` 2,100 hot
  symbols, High graphics, `MASS EXODUS` 3D scene)**: `720p` (`1154×720`) **30.1–33.5 fps**
  (`29.3–32.6 ms`, +26% from PGO alone, +60–70% vs `0.1.11` native), `900p` (`1442×900`)
  **24.5–26.4 fps**, `Native` (`2960×1848`) **19.6 fps** (GPU fillrate limit at 5.47 MP).
- **Resolution & graphics presets**: `AC_RESOLUTION=native|900|720|540` (*Auflösung*) and
  `AC_GRAPHICS=ingame|high|medium|low` (*Grafikqualität*) are synced into `ACBrotherhood.ini`
  (`sync_ini_settings` in `android/native/jni_main.c`) and applied via `ANativeWindow_setBuffersGeometry`
  (`gfx/dxvk9/android_wsi.cpp`).
- **Adaptive UMA DXVK config & no sampler override**: `jni_main.c` writes `d3d9.maxAvailableMemory`
  (`512 / 1024 / 2048 MB` by device RAM, plus `d3d9.evictManagedOnUnlock=True` &
  `dxvk.numCompilerThreads=2` on ≤ 6.5 GB RAM) into `dxvk-ac.conf` — deliberately **omitting**
  `d3d9.samplerAnisotropy`, because forcing AF smears ACB's bloom/glow and bands the pause-menu blur.
  Use `DXVK_CONFIG_FILE` for custom experiments.
- **Lazy JIT parity**: `jit/` is synced with AC1/AC2's clean-room `acjit-v4` Cranelift ARM64 JIT
  (preserving ACB's `ce_table.rs` Cheat Engine `.CT` integration).
- Game data lives in the app's files dir on the **removable** volume
  (`/storage/<SD>/Android/data/ch.plum.acbrecomp/files/AssassinsCreedBrotherhood`); `gameDir()`
  prefers a removable copy when one is installed, so a ~6.5 GB folder does not need the internal
  volume (which is nearly full on a gaming tablet).
- `Android/data/<pkg>` on the SD card is writable from `adb shell` (FUSE owner `root:media_rw`), so
  files can be pushed with `nc -l -p <port> > …` on the device and `cat file | nc <ip> <port>` from
  the build host — no `adb push` needed.
- **Controls**: the pad→keyboard bridge follows `DefaultBindings.map` (`[KeyboardMouse2]`): D-pad =
  weapon bar (`2/3/4/1`), `PROFILE` (RT) = RMB, `PUNCH` (X) = LMB (direct toggle with 90 ms hold
  floor, no `-20000` corner-homing camera fling), `INV` (RB) = `Q`, `HEAD` (Y) = `E`, `GENTLE` (B) =
  `SHIFT`, `LT` = `F`, `CAM`/`CENTER` = `C`, `MOVIE` (LS) = `9`, `FEET` (A) = `SPACE`, `CONFIRM` =
  `ENTER` (`VK_RETURN` for menus). Right-screen drag sends proportional relative mouse deltas
  (`nativeMouseRel` → `tm_input_mouse_rel`). `TM_PAD_KEYS=0` disables the bridge.
- **Vulkan driver**: the bundled Mesa Turnip hangs on this content
  (`VK_ERROR_DEVICE_LOST` a few seconds into the title screen, one guest thread spinning at 100 %);
  the stock Qualcomm driver renders the identical scene cleanly with DXVK `SCALED` vertex emulation.
  `auto` therefore only selects Turnip for **Adreno 6xx**; Adreno 7xx/8xx keep the stock driver.
  `AC_VK_DRIVER=system|turnip|auto` still overrides it, and the launcher exposes the same setting.

## Host debugging aids (desktop loop)

- `AC_TRACE=ON` build (`work/build-trace`) records the last 1024 entered guest functions per thread;
  `ExitProcess` and every crash dump print them (`enter[NN]`, newest first).
- The SIGSEGV/SIGBUS reporter (`host/main_host.c`) prints the faulting guest VA, the current guest
  function, the **host pc** and its module offset, then a symbolised `backtrace`.
- `-DAC_GUEST_DEBUG=ON -DAC_GUEST_DEBUG_FILES="recomp_s01_0092.c;..."` compiles just those guest
  files with `-g`, so `addr2line -f -e work/build-trace/achost <offset>` names the exact lifted line
  (guest code is `-g0` by default: a full-gen `-g` build is several GB).
- `AC_FRAME_CHECK=1` logs the back buffer's mean luma per frame (`[FCHK] n lr ul dlr dul`), which is
  how "the window is white" is separated from "the window is stale".
- `DXVK_HUD=fps` puts the frame counter into the captured screenshot (`tools/hostgo.sh <log> <s> <n>`).
- `DM_D3DX_LOG=1` logs D3DX texture queries; the D3D9 bridge logs `CreateTexture`/`CreateCubeTexture`
  with format, usage, pool, status and the calling guest function (`from %08x`).

## Source and legal boundary
- Supported build: PC Steam (`port/ref-hashes.sha256`). Keep your own game copy outside git
  (`ref/` is gitignored).
- Never commit or publish game files, unpacked EXEs, generated C (`gen/`), `work/`, `out/`, `.so`
  or APKs. The repo holds only own code, tools, patches and address-only function catalogs.
- Run `python3 tools/audit_clean_tree.py` before committing.

## Layout
- `runtime/` portable Win32 runtime: `runtime/src/steamstub.c` (transparent on-load SteamStub 3.1
  AES-256-CBC `.text` decryption), `runtime/src/acb_uplay.c` (offline `upc_r1_loader.dll` client:
  `UPLAY_Start/Update/Quit`, product list, overlapped operations, pipe stubs in guest memory),
  `runtime/src/acb_win32.c` (extra kernel32/advapi32 virtual registry/shell32/version/dbghelp/
  oleaut32 shims and console-input and IOCP stubs), `runtime/src/ac_*.c` (D3DX9 constant tables,
  DirectSound 8, Bink glue).
- `gfx/d3d9/` guest COM bridge + `d3d9_glue.cpp` (vtable thunks).
- `gfx/dxvk9/` DXVK 1.9.2b D3D9-only build + Android WSI.
- `host/` Linux x86-64 debug host (Xvfb + lavapipe), `android/` app (package `ch.plum.acbrecomp`).
- `tools/unpack_steamstub.py` decrypts SteamStub 3.1 `.text` into `work/ACBSP.unpacked.exe` for
  cataloging/lifting. `tools/eh_funcs.py` + `tools/eh_patch_gen.py` maintain the C++-try-block
  table (`config/eh_wrap.txt`, `runtime/src/eh_table.inc`); `run_lift.py` applies it while lifting.
- `tools/relift.sh` re-lifts all shards in parallel, `tools/post_lift.py` instruments the `int3`
  debug breaks (`RECOMP_INT3()`), verifies the EH wraps and reports unresolved-ITAIL sites.

## Build
- Full build-it-yourself APK (Docker): `./build.sh "/path/to/Assassin's Creed Brotherhood"` (or a ZIP).
- Developer loop (local overrides in `work/local.env`, see `tools/env.sh`):
  - Unpack: `python3 tools/unpack_steamstub.py ref/ACBSP.exe work/ACBSP.unpacked.exe`
  - Seeds/catalog: `python3 tools/reloc_seeds.py`, `python3 tools/merge_seeds.py`,
    `python3 tools/run_lift.py catalog work/ACBSP.unpacked.exe work/seeds.json work/catalog.json`
  - Lift: `tools/relift.sh` (8 shards) or `python3 tools/run_lift.py lift work/ACBSP.unpacked.exe work/catalog.json gen --shard i/8`
  - After lifting: `python3 tools/post_lift.py` (int3 instrumentation + EH/wrap checks)
  - Lift extra / Bink: `tools/add_extra.sh`, `python3 tools/lift_dll.py binkw32.dll bk 18000000`
  - Host: `cmake -S host -B work/build-host -G Ninja -DGEN_DIR=/w/gen && ninja -C work/build-host achost`
  - Run host: `tools/hostgo.sh <logname> [seconds] [shot_every]` (Xvfb + lavapipe, `AC_ENV="K=V ..."`)
  - Android `.so`: `ANDROID_SDK=/sdk tools/build_android_so.sh /w/gen`
  - APK: `tools/build_apk.sh` → `out/AssassinsCreedBrotherhood-Android-<ver>.apk`
  - Device: `tools/device.sh install|data|run|log|shot|sh|stop`

## Debug switches (host)
- `DM_UPLAY_LOG=1` — trace the Uplay loader; `DM_UPLAY_START_FAIL=1` — report "no client".
- `TM_TRACE=1` — log every import call with its guest caller.
- `TM_HEAP_LOG=1` — log heap arenas and allocations ≥ 4 KB with the guest caller.
- `TM_HEAP_ZERO=1`, `TM_HEAP_NOREUSE=1` — allocator diagnostics.
- Crash dumps print the guest registers, the icall ring and the last entered functions
  (`-DAC_TRACE=ON` builds keep a 64-entry function ring).
