# Changelog

## 0.1.14 — 2026-12-06
- **True parallel multi-core guest execution (`TM_PARALLEL_GUEST=1`, default ON for Lazy JIT)**
  (`runtime/src/core.c`, `runtime/src/k32_core.c`, `runtime/src/com.c`, `runtime/src/loader.c`,
  `runtime/src/k32_file.c`, `runtime/src/acb_win32.c`, `gfx/d3d9/d3d9_bridge.cpp`,
  `gfx/d3d9/d3d9_glue.cpp`, `jit/src/arena.rs`, `jit/src/lib.rs`, `jit/src/helpers.rs`,
  `jit/src/lower.rs`, `jit/src/cache.rs`):
  - Profiling Open World gameplay on AYN Odin 3 (`1920×1080`) revealed that `ACBSP.exe`'s 4 Anvil
    worker `TaskThread`s accounted for **38.5 s** of CPU time vs **34.2 s** on the main/render
    thread — all serialized onto a single CPU core by the cooperative `tm_machine_lock`, starving
    the Adreno 830 GPU at 25% utilization (`27.4–29.2 fps`, `31.8–34.4 ms/frame`).
  - Enabled true preemptive multi-core execution across all guest threads in Lazy JIT mode (with
    `TM_PARALLEL_GUEST=0` override available), adding:
    - Full ARM64 `SeqCst` hardware atomic lowering (`ac_jit_lock_rmw` + `UNALIGNED_ATOMIC_LOCK`)
      for `LOCK ADD/SUB/INC/DEC/NEG/NOT/AND/OR/XOR/BTS/BTR/BTC`, implicit-lock `XCHG [mem], reg`,
      and real `fence` (`dmb ish`) lowering for `MFENCE`/`SFENCE`/`LFENCE`.
    - Concurrent-safe page-isolated `WxArena::emit_live()` so runtime JIT compilation never strips
      `PROT_EXEC` from pages executing on sibling threads.
    - Lock-free atomic `CRITICAL_SECTION` fast path (`__atomic_compare_exchange_n` + short ARM64
      `yield` spin), real `SeqCst` `Interlocked*` shims, mutex-protected SLists/INI/registry/IOCP/COM
      and D3D9 bridge dispatch, and acquire/release shim-table visibility.
  - **Eliminated per-backedge cooperative yield polling in JIT loops** (`jit/src/lower.rs`):
    Removed `[cpu+72]` load/add/store/branch + `call_indirect(YieldCheck)` from every backward
    branch, keeping ARM64 caller-saved SIMD/GPR registers live across inner loops.
  - **Smart dead-at-RET EFLAGS (`acjit-v7`)** (`jit/src/lower.rs`, `jit/src/cache.rs`):
    Eliminates dead flag computation and `OFF_EFLAGS` flush/reload on normal x86-32 C/C++ function
    epilogues (`add esp, N; ret`, etc.) while preserving EFLAGS on tiny asm thunks (≤ 16 insns) and
    explicit flag-returning comparisons (`cmp`/`test`/`bt`/`ucomis*`/`sahf`/`stc`/`clc`). Shrinks
    on-device JIT code cache by **-33%** (`91 MB` → `61 MB`) and auto-prunes stale `acjit-v*.bin`
    caches on startup.
  - **Targeted sync wakeups & leaner yielding** (`runtime/src/core.c`, `runtime/src/k32_core.c`):
    Added `tm_sync_wake_n()` so `ReleaseSemaphore(h, n)`, auto-reset `SetEvent`, `ReleaseMutex`,
    `LeaveCriticalSection`, and `WakeConditionVariable` wake only the needed waiter(s) instead of
    triggering a 4-thread thundering herd, and replaced tight `Sleep(0)` `sched_yield()` syscalls
    with 7× ARM64 `yield` hints before yielding to the kernel.
  - **Fixed background CPU spin & accurate frame timing / ADPF reporting**
    (`gfx/d3d9/d3d9_glue.cpp`, `Launcher.java`, `res/values*/strings.xml`):
    - Paused `TestCooperativeLevel`/`Reset` cleanly on `g_paused`, dropping background CPU usage
      from `96%` spin to **`0.0%` (`0 running, 46 sleeping`)** with instant clean resume.
    - Separated `ft_work_start` (post-limiter sleep) from Present-to-Present wall time and added
      per-window `p50/p95/p99/max` frametime logging.
    - Promoted **60 fps** to the default launcher frame rate (`60|30`) across all 5 locales.
  - **Verified AYN Odin 3 Open World (`1920×1080`, High/In-game, Lazy JIT `acjit-v7`)**:
    - Uncapped: `27.4–29.2 fps` (`31.8–34.4 ms`) → **`72.5–73.3 fps`** (`13.5–13.7 ms`, **+155% / 2.55×**).
    - Default 60 fps cap (incl. camera panning & crowds): **locked `60.0 fps`**
      (`p50=16.7 ms`, `p95=17.2 ms`, `p99=17.4–17.7 ms`, `max=17.4–19.3 ms`, GPU 51%).

## 0.1.13 — 2026-12-06
- **Fixed blank in-game UI button prompts & enabled native XInput Xbox 360 Controller prompts**
  (`runtime/src/dinput8.c`, `runtime/src/input.c`, `runtime/src/k32_file.c`):
  - Implemented `IDirectInputDevice8::EnumObjects` and `GetObjectInfo` for keyboard (`GUID_Key`
    scancode names), mouse (`GUID_Button` + axes), and joystick devices, and propagated `wide`
    interface mode in `CreateDevice`. Previously `EnumObjects` was a no-op stub, leaving all 256
    keyboard and 8 mouse button name slots empty so HUD & tutorial prompts rendered as blank white
    circles.
  - Enabled `ACBSP.exe`'s built-in native XInput Xbox 360 controller path (`DIPROP_VIDPID`
    `0x046D:0xC242`, bypassing the missing Windows WMI `IsXInputDevice` check) so gamepads and the
    on-screen TouchPad now render native Xbox 360 HUD button icons (`Y`, `X`, `B`, `A`, `LT/RT`,
    `LB/RB`, `LS/RS`) with full analog sticks, triggers, and rumble instead of generic DirectInput
    `Button 0 / Button 2` labels.
  - Added `[Input] SelectedInput` auto-default (`Controller (XBOX 360 For Windows)`) to
    `GetPrivateProfileStringW` (matching `GetPrivateProfileStringA`) when a gamepad or TouchPad is
    connected and no choice is saved yet in `ACBrotherhood.ini`.
  - Auto-yield `pad_keys_bridge` in `input.c` while `ACBSP.exe` is actively polling native
    `XInputGetState(0)` to avoid duplicate keyboard/mouse input, and feed TouchPad camera drags into
    the XInput right stick when no physical right stick is moved.

## 0.1.12 — 2026-12-06
- **Profile-guided AOT optimization (`config/hot_files.txt`, `config/hot_order.txt`)**:
  Recorded a 15,009-sample `simpleperf` profile of live 3D gameplay (`MASS EXODUS`, Galaxy Tab S8
  Ultra) showing 57.6% CPU in `-O1` lifted guest code spread across 410 MB of `.text`. Generated
  `config/hot_files.txt` (top 220 generated C files covering 95.7% of lifted guest CPU → compiled at
  `-O2`) and `config/hot_order.txt` (2,100 hottest raw ELF symbols packed tightly at the start of
  `.text` via LLD `--symbol-ordering-file`, keeping the top hot runtime/D3D9/guest functions within
  ~28 KB). Cut `720p` 3D frame time from `36.6–41.3 ms` (`24.5–26.8 fps`) to `29.3–32.6 ms`
  (**30.1–33.5 fps**, +26% pure CPU speedup from PGO alone, +60–70% over `0.1.11` native).
- **Resolution scaling (`Native | 900p | 720p (Balanced) | 540p (Performance)`) & widescreen INI sync**
  (`Launcher.java`, `MainActivity.java`, `res/values*/strings.xml`, `android/native/jni_main.c`,
  `gfx/dxvk9/android_wsi.cpp`):
  Ported full AC2 resolution scaling and `ANativeWindow_setBuffersGeometry` surface scaling across
  all 5 launcher locales (`EN/DE/FR/IT/ES`). `sync_ini_settings()` keeps `DisplayWidth`/`DisplayHeight`
  and `AC_GRAPHICS` synchronized in `ACBrotherhood.ini` (and creates it on first launch at the exact
  device aspect ratio). Removed legacy 5:4 PC modes from `android_wsi.cpp`.
- **Priority-ordered cooperative `tm_machine_lock` with starvation-free yield + fast wait path**
  (`runtime/src/core.c`, `runtime/src/thread.c`, `runtime/src/k32_core.c`):
  Elevated-priority threads (`priority > 0`, e.g. DARE audio streaming) jump ahead of normal waiters
  so audio buffers never starve during heavy frames; normal and below-normal threads share FIFO
  priority `0` and explicit yields (`tm_machine_yield`) enqueue strictly at the tail (`prio -1`) so
  a polling main thread (`sub_00B9A150`) can never starve `Loading` (`DataPC.forge`). Deferred
  `tm_now_ns()` (`clock_gettime`) in `tm_wait_multiple` to finite blocking waits only.
- **Low-RAM memory & UMA DXVK parity + Mali DXT fallback + logging hygiene**
  (`runtime/src/mem.c`, `android/native/jni_main.c`, `gfx/d3d9/dxt_decode.h`,
  `gfx/d3d9/d3d9_locks.inc`, `gfx/d3d9/d3d9_bridge.cpp`):
  - `VirtualFree(..., MEM_DECOMMIT)` now returns pages immediately via `madvise(MADV_DONTNEED)`,
    `MEM_RELEASE` avoids faulting host pages before discarding, and transparent hugepages are
    disabled on ≤ 6.5 GB devices (`g_use_hugepages`).
  - Adaptive UMA `dxvk-ac.conf`: sets `d3d9.maxAvailableMemory` (`512 / 1024 / 2048 MB` by device
    RAM) plus `d3d9.evictManagedOnUnlock=True` and `dxvk.numCompilerThreads=2` on ≤ 6.5 GB devices
    (deliberately omitting `d3d9.samplerAnisotropy` to preserve ACB's bloom/menu blur).
  - Ported AC2's zero-allocation sub-rect CPU DXT1/3/5 decoder (`decodeDXTRectInto`) and gated
    per-texture `CreateTexture`/`CreateCubeTexture` logging behind `DM_D3DX_LOG=1` (eliminating
    synchronous `fflush()` disk stalls during streaming).
- **Clean-room Lazy JIT engine (`acjit-v5`) + ACB fixes** (`jit/src/*.rs`, `runtime/src/eh.c`,
  `GameImporter.java`, `AndroidManifest.xml`, `AcbNexusMods*.java`, `tools/build_all.sh`,
  `.github/workflows/build-lazy-apk.yml`):
  - Ported the `acjit` Cranelift ARM64 JIT (`LastCmp` fusion, inline NEON SSE, inline x87, fast
    probe-0 calls) while keeping ACB's `ce_table.rs` Cheat Engine `.CT` integration.
  - Fixed a deterministic `MASS EXODUS` 3D-load SIGSEGV in `sub_00439EE0`: `ACBSP.exe` has helpers /
    thunks that rely on arithmetic EFLAGS surviving `CALL`/`RET`, so `FlowControl::Return` now
    conservatively preserves and flushes EFLAGS at `RET` (bumped cache format to `acjit-v5` so older
    caches auto-invalidate); also fixed XMM sync around `MMX_CVTPI2PS`/`CVTPS2PI`/`CVTTPS2PI`.
  - Fixed AC2 template leftovers: `runtime/src/eh.c` `.text`/`.rdata` bounds (`0x00401000..0x02772000`),
    `GameImporter.java` (`ACBSP.exe` SHA-256 + `dlc/` + `.csv`), `AndroidManifest.xml` & Nexus Mods
    client (`assassinscreedbrotherhood`), `tools/build_all.sh`, `build.sh`, and GitHub Actions workflow.
  - Packed `port/catalog/ACBSP.json.xz` (387,585 functions, 8.1 MB) and passed `tools/audit_clean_tree.py`.
- **Verified live on AYN Odin 3 (Snapdragon 8 Elite, Adreno 830, Android 15, High graphics, `MASS EXODUS`)**:
  - **Clean-Room Lazy JIT `0.1.12-lazy`** (`Native` `1920×1080`): **60.0 fps locked** (`16.5 ms`, `Present 0.2 ms`) with 60 fps cap; **70.1–70.9 fps** (`13.9–14.1 ms`) uncapped (`40,222 cached functions`)
  - **Expert AOT `0.1.12`** (`Native` `1920×1080`): **92.3–94.1 fps** (`10.5–10.7 ms`, `Present 0.1 ms`) uncapped
- **Verified live on Galaxy Tab S8 Ultra (SM-X900, Android 16, Adreno 730, High graphics, `MASS EXODUS`)**:
  - **Expert AOT `0.1.12`**:
    - `720p` (`1154×720`): **30.1–33.5 fps** (`game+D3D 29.3–32.6 ms`, `Present 0.5–0.7 ms`)
    - `900p` (`1442×900`): **24.5–26.4 fps** (`game+D3D 37.2–40.1 ms`, `Present 0.7–0.8 ms`)
    - `Native` (`2960×1848`): **19.6 fps** (`game+D3D 50.4 ms`, GPU fillrate limit at 5.47 MP)
  - **Clean-Room Lazy JIT `0.1.12-lazy`** (`0 lifted symbols`):
    - `720p` (`1154×720`): **26.7–27.8 fps** (`game+D3D 35.5–37.0 ms`, `Present 0.5 ms`), full cold-boot
      JIT compilation + Bink intros + Animus menu + playable `MASS EXODUS` 3D Vault verified live

## 0.1.11 — 2026-12-06
- **Fixed smeared bottom strip and diagonal black corner cut on non-16:9 screens** (`gfx/d3d9/d3d9_bridge.cpp`):
  `drawQuadAsTriangle()` converted every 4-vertex `DrawPrimitiveUP(TRIANGLESTRIP, 2)` parallelogram
  into a single oversized triangle (`v0, v0+2(v1-v0), v0+2(v2-v0)`), including ACB's 16:9 letterboxed
  final blit (`y = ±0.901` on 16:10 `2960×1848`). Because that quad does not reach the bottom of the
  viewport, the oversized triangle spilled into the bottom 91 px with `UV.y > 1.0` (`CLAMP_TO_EDGE`
  vertical smear) and its hypotenuse sliced a black triangle off the bottom-right corner.
  `drawQuadAsTriangle()` now only rewrites true full-viewport NDC quads (`width ≈ 2.0, height ≈ 2.0`
  in clip space), leaving letterboxed/pillarboxed/sub-viewport quads as exact 2-triangle strips.

## 0.1.10 — 2026-12-06
- **3D world and character models fixed on Qualcomm Adreno 730+ stock drivers** (`gfx/dxvk9/prepare.py`,
  `work/dxvk9-source/src/{d3d9,dxso}/*`): stock Qualcomm Adreno 730 Vulkan drivers (`512.615.98`,
  Vulkan 1.1.128) report `bufferFeatures=0x0` (`VK_FORMAT_FEATURE_VERTEX_BUFFER_BIT = False`) for all
  `*SCALED` vertex formats (`R8G8B8A8_USCALED` / `UBYTE4`, `R16G16_SSCALED` / `SHORT2`,
  `R16G16B16A16_SSCALED` / `SHORT4`). ACB uses `SHORT4` for static world/castle/terrain positions and
  `UBYTE4` for skinned bone indices/normals, so passing `SCALED` straight to Vulkan made castles,
  cliffs, ground and sky disappear and detached character hands/hoods. DXVK now detects missing
  `SCALED` vertex-buffer support at device creation, fetches those attributes as `UNORM`/`SNORM`, and
  rescales + rounds them in the vertex shader via spec constant slot `VertexScaledAttrs` (zero cost on
  GPUs with native `SCALED` support). Existing installs automatically invalidate stale DXVK pipeline
  caches once on upgrade (`.dxvk_scaled_v1` in `android/native/jni_main.c`).
- **Smooth analog touch camera drag + fixed touch button bindings** (`TouchPad.java`, `MainActivity.java`,
  `android/native/jni_main.c`, `runtime/src/input.c`):
  - Right-screen drag now sends proportional relative mouse deltas (`nativeMouseRel` →
    `tm_input_mouse_rel`, including buffered DirectInput mouse events) instead of routing through the
    digital arrow-key deadzone.
  - Fixed `pk_mouse_bit()` so `PUNCH` (LMB) and `PROFILE` (RMB) toggle mouse buttons directly without
    triggering `-20000, -20000` corner homing (eliminating the camera-fling spike on first attack) and
    keep a 90 ms minimum hold floor so quick finger taps are never lost between frames.
  - Aligned `pad_keys_bridge()` to `DefaultBindings.map` (`[KeyboardMouse2]`): `PROFILE` (RT) → RMB,
    `INV` (RB) → `Q`, `HEAD` (Y) → `E`, `GENTLE` (B) → `SHIFT`, `LT` → `F`, `CAM`/`CENTER` → `C`,
    `MOVIE` (LS) → `9`, `PUNCH` (X) → LMB, `FEET` (A) → `SPACE`, D-pad → `2/3/4/1`.
  - `CONFIRM` now sends `ENTER` (`VK_RETURN`) so menus (`PRESS ENTER`, `STORY MODE`, `Load`, `RESUME`)
    can be navigated completely by touch without accidentally opening the Facebook sync dialog.
- **Audio & Present pacing fixes synced from AC2** (`gfx/d3d9/d3d9_glue.cpp`, `runtime/src/ac_dsound.c`):
  released the guest machine lock across `Present()` (`TM_BLOCKING_BEGIN/END` + `tm_machine_yield`),
  raised the AAudio buffer floor (`max(burst * 6, 1536)`), and kept a 20 ms DirectSound write-cursor
  ahead margin.
- **Verified live on Galaxy Tab S8 Ultra (SM-X900, Android 16, Adreno 730, stock driver `512.615.98`)**:
  `Emulating unsupported SCALED vertex formats (UBYTE4=1, SHORT2=1, SHORT4=1)` active, full Animus
  3D lattice/DNA helix, full Viana castle/cliffs/sky/soldiers and intact Ezio & Cesare character
  models, working `CONFIRM` (Enter) / `PAUSE` / `PUNCH` / analog camera drag, zero `VK_ERROR`.

## 0.1.9 — 2026-12-06
- **The weapon-bar buttons no longer spin the camera.** The pad→keyboard bridge mapped the D-pad to
  the arrow keys, but the game's own `DefaultBindings.map` (`[KeyboardMouse2]`) binds
  `PadUp/Right/Down/Left` to the **number keys 2/3/4/1** — the weapon bar — and only
  `RightStick*` to the arrows. Every tap on MEDS/BLADE/SWORD/FISTS therefore rotated the camera at
  full speed (which is how the view ended up buried in a character). The bridge now follows that
  file exactly: D-pad → `2 3 4 1`, `Button4` (HEAD/Y) → `SHIFT`, `ShoulderRight1` (RB) → **right
  mouse button**, `StickRight` (CAM) → `C` (center camera), `StickLeft` → `9`, `CameraActivator`
  → `CTRL`.
- **Camera drag is not pinned at 100 % any more** (`TouchPad.java`): the drag velocity was divided by
  1.2 px/ms, so *any* movement meant full deflection. 8 px/ms is full deflection now, so a slow drag
  turns slowly.
- **Verified on the Galaxy Tab S8 Ultra (SM-X900, Android 16, Adreno 730)**: walking, attacking,
  camera drag and the camera-centre button all work; tapping MEDS/BLADE/SWORD/FISTS now only switches
  the weapon and leaves the camera where it is (before, every tap rotated the view at full speed and
  buried it in a body or a wall). 22–23 fps in the intro brawl, no driver errors.

## 0.1.8 — 2026-12-05
- **Smeared glow/blur artifacts: the forced 16x anisotropic filtering is gone.** The app always
  wrote `d3d9.samplerAnisotropy = 16` into `dxvk-ac.conf`, which overrode *every* sampler — including
  the bloom/glow and menu-blur passes whose samplers the game deliberately sets to point/linear.
  Bright effects came out as long streaky smears and the pause menu background as stair-stepped
  bands. Without the override the same screens are clean (verified on the tablet). A `dxvk.conf` can
  still be supplied explicitly through `DXVK_CONFIG_FILE`.
- **Graphics quality preset in the start screen** (`Graphics quality`: *In-game / High / Medium /
  Low (performance)*, localized EN/DE/FR/IT/ES). It writes `EnvironmentQuality`, `TextureQuality`,
  `ShadowQuality`, `ReflectionQuality`, `CharacterQuality`, `PostFX` in `ACBrotherhood.ini` before
  the game starts (`android/native/jni_main.c`, `AC_GRAPHICS`), so post-processing (the source of
  most remaining artifacts on the stock Qualcomm driver) or shadows can be turned off without
  going through the in-game Options page — and it stays in the game's own configuration.
- Start screen no longer calls itself *AC II / Assassin's Creed II*: title, subtitles and the import
  texts now say **ACB / Assassin's Creed: Brotherhood (PC)**.

## 0.1.7 — 2026-12-05
- **The touch controls now drive the game.** Root cause: the engine's controller profile is
  "Keyboard and Mouse" (its `CUSTOMIZE CONTROLS` page lists no pad at all) and pad support is the
  DirectInput action-mapping API (`IDirectInput8::EnumDevicesBySemantics` / `BuildActionMap`),
  which the runtime stubs out — the pad is enumerated, acquires and delivers state, but the game
  never binds an action to it. `runtime/src/input.c` now translates every pad into the keys of the
  game's own default keyboard bindings (`pad_keys_bridge`, `TM_PAD_KEYS=0` disables): left stick →
  `W/A/S/D`, right stick and d-pad → arrow keys (camera), A → `SPACE` (legs/climb), X → left mouse
  button (attack), B → `E` (interact), Y → `Q` (weapons), LB → `F` (lock target), LS → `C` (center
  camera), RT → `SHIFT` (high profile/sprint), LT → `CTRL` (walk), START → `ESC`, BACK → `TAB`.
  Verified on the tablet: walking, camera, attack. The pad itself stays visible to DirectInput and
  XInput, so a future action-mapping implementation can take over without touching the game.
- **No more soft keyboard over the game**: `TextSink` was focusable, so the framework gave it focus
  on the first key event and the IME popped up over the lower screen — swallowing the game's keys.
  Focus (and with it the IME) is now only taken while the keyboard button is toggled on.
- `DInputDevice8::EnumDevicesBySemantics` / `ConfigureDevices` are logged instead of silently
  succeeding (they show the engine's action-mapping calls in `logcat`).

## 0.1.6 — 2026-12-05
- **Runs on the Galaxy Tab S8 Ultra (SM-X900, Android 16, Adreno 730)**: full game folder on the SD
  card, boot through `UBI_LOGO` → `Warning_Disclaimer` → Animus title screen → Main Menu → `ENTER
  NAME` new profile → `Previously_On.bik` recap → **playable 3D scene at 20–35 fps** (2960×1848,
  game+D3D 33–48 ms, Present 0.3 ms per frame), audio mixing (`mix peak 0.427`), savegame I/O and
  the on-screen touch pad all working; original entry point `0x00C7F0C6`, no crashes.
- **Game data may live on the SD card** (`MainActivity.gameDir()`): the app now prefers an installed
  copy in `getExternalFilesDirs()[1]` (removable volume) over the internal one. The full folder is
  ~6.5 GB, which does not fit next to other games on a tablet; the app may read its own files dir on
  the SD card without any storage permission, so no `MANAGE_EXTERNAL_STORAGE` is needed.
- **Bundled Mesa Turnip hangs on the ACB title screen** on an Adreno 730:
  `DxvkSubmissionQueue: Command submission failed: VK_ERROR_DEVICE_LOST` ~5 s after the first title
  frame, with one guest thread spinning at 100 % and the picture frozen. The stock Qualcomm driver
  renders the same scene at 20–35 fps, so `isTurnipAutoGpu()` (`android/native/vk_driver.cpp`) now
  auto-selects Turnip only for **Adreno 6xx** (stock 6xx drivers are Vulkan 1.1/1.2 and draw ACB
  wrong); Adreno 7xx/8xx keep the stock driver. `AC_VK_DRIVER=system|turnip|auto` overrides it.
- `build/Dockerfile` added (copied from the AC2 project) — `build.sh` needs it to create the
  `ac2-build` image with NDK 27.3.13750724 and CMake 3.31.6.

## 0.0.1 — work in progress (Assassin's Creed: Brotherhood)
- **New project from the AC2 Android codebase**: Steam AppID 48190 (`ACBSP.exe`, 47.8 MB, PE32,
  base 0x400000, 880,406 base relocations, 337 imports, MSVC 2010 CRT statically linked).
- **Toolchain brought up for ACB**:
  - `tools/unpack_steamstub.py` decrypts the SteamStub 3.1 payload (`.text` 0x1F7CC00 bytes at
    RVA 0x1000, OEP 0x00C7F0C6) into `work/ACBSP.unpacked.exe`.
  - `tools/reloc_seeds.py` + `tools/merge_seeds.py` → 160,465 lift seeds (HIGHLOW relocation
    targets plus 157 exports).
  - `tools/run_lift.py catalog` → 387,585 functions after 13 discovery rounds (1470 s);
    `tools/run_lift.py lift` in 8 shards → 1048 `recomp_*.c` files (2.0 GB) with 0 lift failures.
  - `tools/eh_funcs.py` regenerated the C++-try-block table (63 functions, 34,359 FuncInfos);
    new `tools/eh_patch_gen.py` applies it to an already lifted `gen/` tree.
- **Runtime work for ACB**:
  - `runtime/src/acb_uplay.c`: offline Uplay PC loader (`upc_r1_loader.dll`) — `UPLAY_Start/Update/
    Quit/GetNextEvent`, `UPLAY_PRODUCT_GetProductList/ReleaseProductList`,
    `UPLAY_HasOverlappedOperationCompleted/GetOverlappedOperationResult`, product list placed in
    guest memory, `\\.\pipe\\` RPC stubs. `DM_UPLAY_LOG=1` traces every entry with its guest caller.
  - `runtime/src/acb_win32.c`: virtual registry (persisted to `<user_dir>/registry.ini`, seeded
    with `HKLM\\SOFTWARE\\Ubisoft\\Assassin's Creed Brotherhood[\\GameUpdate]`), console-input
    and IOCP stubs, `shell32` known-folder paths, `version.dll` ANSI trio, `oleaut32` by ordinal,
    `dbghelp` stubs.
  - `runtime/src/k32_file.c`: real `WritePrivateProfileString*` plus the wide
    `GetPrivateProfile*` variants the engine uses for `ACBrotherhood.ini`.
  - `runtime/src/ac_d3dx9.c`: `D3DXGetShaderConstantTableEx` (d3dx9_42/43) shares the constant-table
    builder with the existing `D3DXGetShaderConstantTable`.
- **Fixes found while bringing the host up**:
  - The Uplay exports are **`__cdecl`**: every caller in `ACBSP.exe` ends in `add esp, N` after the
    call (`0x40D2B2` after `UPLAY_Start`, `0x4F8AE8` after `UPLAY_PRODUCT_GetProductList`, ...).
    The shims now return through `RETC()` and never pop arguments; the earlier `RET(value, nargs)`
    forms drifted the guest stack by 8-12 bytes per call and killed the engine's service-object
    construction (`sub_00447A40`, guest null dereference at `[ebx+4]`).
  - `third_party/pcrecomp` `disasm32.jump_table_targets`: a switch table is read until 256 entries
    and, past that, only while the arms stay beside the dispatching `jmp` (that bound keeps
    recursive descent from walking following data as code). Large switch tables (326 arms in
    `sub_00AB1970`) lost their trailing arms, so a runtime dispatch hit
    `ITAIL to unresolved guest VA 00AB1C43` mid-renderer.
  - `int3` (a debug break/assert in the original image) now goes through `RECOMP_INT3()` and logs
    the guest caller (`runtime/src/core.c: tm_int3`) instead of silently returning, see
    `tools/post_lift.py`.
  - **`UPLAY_Update()` returns 1.** The frame pump at `0x004467D0` calls it and, on 0, posts
    `PostQuitMessage(1)`: the game shut down after its first frame. Non-zero means "client alive,
    no shutdown request" and the engine drains `GetNextEvent()` instead.
  - **`D3DXCheckTextureRequirements` substitutes a format for "any"**: AC Brothers passes
    `0x7FFFFFFF` (its own "no format chosen yet" sentinel) for the 4096x1024 shadow-map target and
    relies on D3DX to pick one, as the documentation prescribes for `D3DFMT_UNKNOWN`. Creating a
    render target with that value failed, and the wrapper object the engine then built dereferenced
    the missing texture (guest null read in `sub_00B3ACF0`). Both are mapped to `A8R8G8B8` now.
  - `binkw32.dll` is lifted with the game (`tools/lift_dll.py binkw32.dll bk 18000000`, 684
    functions) and replaces the "no video" stub, so the intro/cinematic decoder is the game's own.
- **Host status** (Linux x86-64, Xvfb + lavapipe): boots the original entry point through the CRT,
  creates the `Gear::AsynchDevice`, `Loading` and `SaveGameManagerBackgroundThread` threads, reads
  the engine settings INI, constructs the Uplay client wrapper, brings up the Direct3D 9 device
  through the DXVK bridge, plays the `UBI_LOGO`/`Warning_Disclaimer` sequence and **renders the
  game's own disclaimer screen** (Assassin insignia, "INSPIRED BY HISTORICAL EVENTS AND
  CHARACTERS...", `www.uplay.com/help`) at 45-77 fps on llvmpipe. After it the engine starts loading
  the title screen and the frame rate collapses to <1 fps (3 s per frame), so the loading path - the
  forge reader, the `-O0` guest decompressors, or the file/IOCP layer - is what to measure next.

## 0.1.5-lazy — 2026-12-04
- **Redesigned ACB On-Screen Touch Gamepad Layout (`TouchPad.java`)**:
  - Replaced the generic Xbox circle overlay with an ACB-native puppeteering touch layout:
    - **Left side**: `PAUSE` (`START`), `MAP` (`BACK`), `CAM` (`RS` / Parkour Mode), `CONFIRM` (`A`), vector crosshair target-lock (`LT`), and double-ring left analog stick.
    - **Right side**: quick-weapon bar (`MEDS` / `BLADE` / `SWORD` / `FISTS` mapped to D-pad), utility row (`INV` = `RB`, `MOVIE` = `LS`, `CENTER` = `LB`), and lower-right puppeteering cluster (`PROFILE` High-Profile toggle = `RT`, `HEAD` = `Y`, `PUNCH` = `X`, `GENTLE` = `B`, `FEET` = `A`), plus free-screen camera drag.

## 0.1.4-lazy — 2026-12-04
- **SELinux-Safe Auto-Turnip Detection for Adreno 6xx/7xx (`android/native/vk_driver.cpp`, fixes #2)**:
  - On Android 13/14+ OEM ROMs (such as Realme UI / ColorOS on Realme GT Neo 3T Snapdragon 870 / Adreno 650, OnePlus, Xiaomi, Samsung), SELinux blocks reading `/sys/class/kgsl/kgsl-3d0/gpu_model`, causing `Auto (Turnip)` to fall back silently to the broken stock Qualcomm Vulkan driver (flat gray environment, black face/mouth depth patches, blurry CPU DXT fallback textures).
  - Added a universal SELinux-safe system `libvulkan.so` `vkGetPhysicalDeviceProperties` probe (`vendorID == 0x5143` Qualcomm + `"Adreno ... 6xx/7xx"`) whenever kgsl sysfs is unreadable, while keeping Adreno 8xx and non-Qualcomm GPUs on the System driver.
  - Also logs the detected GPU model & chosen Vulkan driver directly into `acbrecomp.log` (`Copy Log`) for instant diagnostics.

## 0.1.3-lazy — 2026-12-04
- **Vortex-Style Android Mod Manager & Nexus Mods Hub (ported from Skyrim SE64 Android)**:
  - Added full in-app **Mod Manager** (`AcbModManagerDialog`, `AcbModCatalog`) accessible directly from the Launcher (`MODS` button with active mod badge, localized EN/DE/FR/IT/ES): supports `.CT`, `.zip`, `.forge`, `.asi`, and folder imports, priority load order (`▲`/`▼`), Profiles, Deploy/Purge, Conflict & VFS inspector, and per-script/option toggles (`Scripts .CT` tab).
  - Added built-in **★ Nexus Mods Hub & Direct Downloader** (`AcbNexusModsClient`, `AcbNexusModsDialog`, `nxm://assassinscreedii/...` deep-link handler): curated ACB essentials led by **#132 Definitive ACB Parkour Mod**, Trending/Updated/New feeds, direct Mod-ID/URL lookup, optional API Key for 1-tap Premium CDN downloads, and an integrated Nexus Browser WebView that catches Free/Slow/Manual downloads automatically.
- **Native On-Device Cheat Engine `.CT` AutoAssembler Engine & Virtual Mod VFS Overlay (`jit/src/ce_table.rs`, `runtime/src/k32_file.c`, `runtime/src/core.c`, `runtime/src/thread.c`)**:
  - Clean-room XML `.CT` parser + 2-pass x86-32 AutoAssembler powered by `iced-x86::Encoder` that assembles `[ENABLE]` scripts directly into a 4 MiB guest code-cave arena and patches guest PE hooks before `ac_jit_init` (with separate mod-salted ARM64/x86-64 JIT disk cache keys so vanilla and modded profiles never collide).
  - Added `SSE_HADDPS`/`HADDPD`/`HSUBPS`/`HSUBPD` lowering in `jit/src/mmx.rs` + `lower_fp.rs`.
  - Clean-room virtual `"EaglePatchACB.asi"` `PadProxyPC::Update` bridge + live 16-button XInput sync (`buttonA..buttonRS`) so **Definitive ACB Parkour Mod (`Definitive_ACB_v10.CT`, Nexus #132)** works out of the box with both physical controllers and on-screen touch controls — zero PC Cheat Engine or external DLLs required.
  - Non-destructive VFS file overlay (`<userDir>/mods/deployed/`) checked ahead of base game files for `.forge` / `Videos/` / `SoundData/` / `Resources/` overrides.
  - **Verified live on both Host x86-64 Lazy JIT and iPlay 60 Mini Turbo ARM64 (Snapdragon 6 Gen 1 / Adreno 710, Turnip Vulkan 1.4.335)**: **42 / 42** AutoAssembler scripts (**294** hooks, 392 KB code caves, 179/179 Cranelift-compiled cave functions, 16/16 live XInput button symbols) assembled and ran cleanly with **0** errors.

## 0.1.2-lazy — 2026-12-04
- **Bundled Mesa Turnip v26.0.0-R8 GMEM + `libadrenotools` for Qualcomm Adreno 6xx/7xx (`android/native/vk_driver.cpp`)**:
  - Live hardware testing on **iPlay 60 Mini Turbo (Snapdragon 6 Gen 1 / Adreno 710, driver `512.615.84`)** uncovered severe GMEM binning / tile-duplication & UI static-noise artifacts in Qualcomm's proprietary Vulkan 1.1 driver under DXVK 1.9 (reproduced identically in both AOT and Lazy JIT builds).
  - Bundled BSD-2-Clause `libadrenotools` + open-source MIT **Mesa Turnip v26.0.0-R8 GMEM** (`libvulkan_turnip.so`, Vulkan 1.4.335, with Adreno 710/720 descriptors) into the clean-room Lazy JIT APK (`7.9 MB`, **0** lifted game symbols, 16 KiB ELF alignment).
  - `AC_VK_DRIVER=auto` (default) detects `Adreno6*`/`Adreno7*` via `/sys/class/kgsl/kgsl-3d0/gpu_model`, probes `vkEnumeratePhysicalDevices` (`count > 0`) for guaranteed safe fallback to the system Vulkan driver on any unsupported GPU, and switches `AC_VSYNC=0` (MAILBOX) on Turnip while leaving Adreno 8xx (Odin 3) and non-Qualcomm GPUs on the System driver with `AC_VSYNC=1`.
  - Added **Vulkan Driver** (`Auto (Turnip) | Turnip | System`) selector to Launcher Settings in EN/DE/FR/IT/ES; bumped `versionCode = 3`, `versionName = "0.1.2"`.
  - **Verified live on hardware (iPlay 60 Mini Turbo, Snapdragon 6 Gen 1 / Adreno 710, Android 14)**: Auto-selects `Turnip Adreno (TM) 710 (Driver 25.99.99, Vulkan 1.4.335)`, completely eliminating all UI/bloom/3D tile-duplication artifacts; full end-to-end Lazy JIT cold + warm cache boot (25,617+ cached ARM64 functions) through SteamStub 3.1, Bink cinematics (27–29 fps with audio), Animus 2.0 Title Screen, Main Menu, Story Mode, and real-time 3D Abstergo gameplay.

## 0.1.1-lazy — 2026-12-03
- **Clean-Room On-Device x86-32 → ARM64 Cranelift Lazy JIT Edition (`jit/`)**:
  - Builds a **4.0 MB** clean-room ARM64 Android APK (`out/AssassinsCreedBrotherhood-Android-0.1.1-lazy.apk`, **0** lifted game symbols, 16 KiB ELF `LOAD` alignment `0x4000`, `apksigner verify` PASS) requiring **zero** game files at build time (`./build.sh --lazy` and GitHub Actions workflow `.github/workflows/build-lazy-apk.yml`).
  - Rust `iced-x86` + Cranelift ARM64/x86-64 JIT backend with native 128-bit NEON SIMD, full x87 FPU + MMX, dead-flag elimination, return-address-matching trampoline for jump tables/tail calls/C++ EH (`eh_table.inc`, 250 wrappers), and on-device JIT of `binkw32.dll`.
  - Integrates transparently with the SteamStub 3.1 in-memory `.text` unpacker (excluding `.bind` from code bounds so `code_lo..code_hi` stays tightly within `.text` `0x00401000..0x01CA5000`).
  - Strict W^X arena (`mmap RX -> RW -> RX` + ARMv8 icache flush) with persistent ASLR-safe relocatable disk cache (`acjit-v1`).
  - Updated localized Launcher UI (EN/DE/FR/IT/ES) with `Lazy JIT` subtitle badge, live on-device compile/cache progress (`Lazy JIT: X compiled · Y cached`), **Clear JIT Cache** with size readout, and **Copy Log (100 Lines)**.
  - Verified end-to-end on unmodified Steam `ACBSP.exe` + `binkw32.dll`: Boot #1 cold JIT compiled **25,436** functions (46.9 MB cache) through SteamStub 3.1 unpack, CRT, Orbit R2 + ServerBox, DirectSound, DXVK D3D9, `UBI_LOGO.bik`, `Warning_Disclaimer.bik`, and Animus 2.0 Title Screen; Boot #2 warm cache loaded all **25,436** functions cleanly at **55.9–57.3 fps** during Bink playback with audio (`mix peak 0.166`).
  - AArch64 cross-codegen sweep compiled all **25,465 / 25,465** reached functions (`25,300` EXE + `165` `binkw32.dll`) to **35.7 MB** native ARM64 machine code in **22.09 s** (**0** errors); Rust unit tests **2/2 PASS**.

## 0.1.1 — 2026-12-03
- **Flash UI / Textbox & Thumbnail Fix (`pcrecomp` patch `0028`)**:
  - `fcom`/`fcomp`/`fucom`/`fucomp`/`fcompp`/`fucompp`/`ftst` now write only the x87 FPU status word (`_fpu_cmp`) without clobbering CPU `EFLAGS` (`_flag_state`/`_flag_k`). Previously, MSVC schedules placing `fucomp` between an integer `cmp` and `jcc` caused Flash's `_width` vs `_height` dispatcher (`sub_017F6460`) to misroute `_width` assignments into the `_height` branch—stretching dynamic textboxes (`SUBJEKT 16/17`, HUD prompts, save dates) vertically and squishing savegame thumbnails (`64×192` → full 16:9).
  - Also routes Capstone's `fcomip`/`fucomip` mnemonics to `simd_comi_eflags`.
- **Extra Function Catalog (`91` functions)**:
  - Added the 2 remaining relocation-referenced `.text` functions (`0x01034500`, `0x00C14210`), fixing the post-birth `ICALL to unresolved guest VA 01034500` crash.

## 0.1.0 — 2026-12-03
- Initial build-it-yourself Android (arm64) static recompilation port of **Assassin's Creed II (PC, Steam)**:
  - **SteamStub 3.1 support**: transparent AES-256-CBC `.text` decryption at lift time (`tools/unpack_steamstub.py`) and runtime (`runtime/src/steamstub.c`, `loader.c`) so the user's unmodified `ACBSP.exe` runs directly.
  - **Static lift (`pcrecomp lift32`)**: 294,302 main-EXE functions + 89 extra jump-table functions + 250 C++ EH try-block wrappers + lifted `binkw32.dll` (684 functions / 72 exports), 0 lift failures.
  - **Offline Ubisoft Orbit R2 + ServerBox (`runtime/src/acb_uplay.c`)**: all 22 `MgOrbitdll*` exports, local savegames (`Saves/<prod>/<id>.sav`), and virtual ServerBox named pipe resolving active `MissionStepScene`, `MissionStepCoordinator`, and `MissionStepWhiteRoomActivator` subscribers (`CompletedOutput` / `FailureOutput`) to avoid Animus white-screen stalls.
  - **Lifter & D3D9 fixes**:
    - Patch `0027` (`or`/`xor` + ordering `jcc` lifting) fixing signed 64-bit `_alldiv`/`_allrem` and Main Menu Flash UV corruption.
    - Synchronous D3D9 occlusion queries enabled by default (`AC_SYNC_QUERY=0` to opt out) eliminating movement flicker in 3D scenes.
    - `GetModuleFileName` / `GetModuleHandle` reporting `ACBSP.exe` and Wwise `CoCreateInstance` / APC file I/O support.
  - **Android app (`ch.plum.acbrecomp`)**: Vulkan 1.1+ via DXVK 1.9.2b native, AAudio output, Xbox/gamepad & touch controls, in-app game data importer.
