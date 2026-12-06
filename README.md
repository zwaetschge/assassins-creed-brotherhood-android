# Assassin's Creed: Brotherhood (PC) – Android port

The PC version of **Assassin's Creed: Brotherhood** (Steam, AppID 48190) as a native Android app
(arm64), playable offline with local savegames. Two editions are built from the same codebase:

- **Lazy JIT Edition (Direct Clean-Room APK, no PC build required):** Download the clean-room APK
  (**zero** copyrighted game code or assets, includes bundled MIT Mesa Turnip v26.0.0-R8 for Adreno
  6xx GPUs) from [Releases](https://github.com/zwaetschge/assassins-creed-brotherhood-android/releases)
  or build it with `./build.sh --lazy`. Import your legally owned **PC Steam Assassin's Creed:
  Brotherhood** folder or ZIP in the launcher; SteamStub 3.1 decrypts transparently in memory and an
  on-device Rust `iced-x86` + Cranelift ARM64 JIT (`acjit-v5`) compiles encountered x86 functions
  from `ACBSP.exe` and `binkw32.dll` into a persistent ASLR-safe cache.
- **Expert AOT Edition (Build it yourself, maximum performance):** Ahead-of-time static
  recompilation (`./build.sh "/path/to/Assassin's Creed Brotherhood"`) translates all 387,585 x86
  functions to C and compiles them natively for ARM64 with Clang `-O1`/`-O2` (profile-guided
  `config/hot_files.txt` + LLD `config/hot_order.txt`) + register-ABI + ThinLTO.

In both modes a custom Win32 runtime replaces kernel32/user32/advapi32/shell32/Winsock/DirectInput/
XInput/DirectSound, an offline loader replaces the Ubisoft Uplay PC client (`upc_r1_loader.dll`),
Direct3D 9 runs on Vulkan through DXVK-Native (including `SCALED` vertex-format emulation for
Qualcomm Adreno 730+ stock drivers), and audio goes through AAudio. No emulator, no Wine, no Box64.
*Assassin's Creed* is a trademark of Ubisoft; this project is not affiliated with or endorsed by
Ubisoft or Valve.

*Deutsche Version: [README.de.md](README.de.md)*

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="docs/images/vatican-vault.jpg" alt="Ezio in the Vatican Vault on Galaxy Tab S8 Ultra (720p High, 30-33 fps)"><br><sub>Vatican Vault real-time 3D gameplay on Galaxy Tab S8 Ultra (720p High, 30–33 fps)</sub></td>
    <td width="50%"><img src="docs/images/ezio-closeup.jpg" alt="Ezio close-up in the Vatican Vault"><br><sub>Real-time 3D character rendering via DXVK SCALED vertex emulation</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/title-screen.jpg" alt="Assassin's Creed: Brotherhood Animus 2.0 title screen"><br><sub>Animus 2.0 title screen</sub></td>
    <td width="50%"><img src="docs/images/animus-menu.jpg" alt="Animus Desktop pause menu with 3D DNA helix"><br><sub>Animus Desktop pause menu with 3D DNA helix</sub></td>
  </tr>
</table>

## Status & Performance

**v0.1.14** — verified live across intros (`binkw32.dll`), Animus title screen, main menu, profile
creation, savegames, audio, native XInput Xbox 360 HUD prompts, and playable 3D Open World scenes
(`MASS EXODUS`, Rome courtyard crowds, High graphics) on ARM64 Android devices:

| Device | Scene / Mode (`AC_RESOLUTION`) | Render size | Expert AOT (`0.1.12`) | Clean-Room Lazy JIT (`0.1.14-lazy`) |
| --- | --- | --- | --- | --- |
| **AYN Odin 3** (Snapdragon 8 Elite, Adreno 830, Android 15) | Open World, `Native` (default 60 fps cap) | `1920×1080` | **60.0 fps locked** | **60.0 fps locked** (`p50=16.7 ms, p99=17.4 ms`) |
| **AYN Odin 3** (Snapdragon 8 Elite, Adreno 830, Android 15) | Open World, `Native` (uncapped) | `1920×1080` | **92.3–94.1 fps** (vault) | **72.5–73.3 fps** (`13.5 ms`, **2.55×** vs `0.1.13`) |
| **Galaxy Tab S8 Ultra** (Snapdragon 8 Gen 1, Adreno 730, Android 16) | `720p (Balanced)` | `1154×720` | **30.1–33.5 fps** (`29.3–32.6 ms`) | **26.7–27.8 fps** (`0.1.12-lazy` baseline) |
| **Galaxy Tab S8 Ultra** (Snapdragon 8 Gen 1, Adreno 730, Android 16) | `900p` | `1442×900` | **24.5–26.4 fps** (`37.2–40.1 ms`) | — |
| **Galaxy Tab S8 Ultra** (Snapdragon 8 Gen 1, Adreno 730, Android 16) | `Native` | `2960×1848` | **19.6 fps** (GPU fillrate limit at 5.47 MP) | — |

Full progress is tracked in [`CHANGELOG.md`](CHANGELOG.md).

## Quick Start (Lazy JIT APK — No PC Build Needed)

1. Download and install `AssassinsCreedBrotherhood-Android-*-lazy.apk` from
   [Releases](https://github.com/zwaetschge/assassins-creed-brotherhood-android/releases) on your
   ARM64 Android device (Android 10+, Vulkan 1.1+).
2. Open **ACB Recomp → Import Game Data** and pick your legally owned **PC Steam Assassin's Creed:
   Brotherhood** folder or ZIP (~6.5 GB).
3. Recommended: in **Settings → Resolution**, select **`720p (Balanced)`** for 30+ fps on High
   graphics.
4. Tap **PLAY** (Boot #1 compiles encountered functions on-device into a persistent JIT cache; Boot
   #2+ starts directly from cache).

## Controls & Launcher Settings

Because Brotherhood's default profile is *Keyboard and Mouse* (pad actions use DirectInput action
mapping), `runtime/src/input.c` maps the on-screen touch pad and hardware gamepads directly to the
game's `DefaultBindings.map` (`[KeyboardMouse2]`) bindings:

| Touch / Pad | Binding | Action |
| --- | --- | --- |
| Left stick | `W A S D` | Move |
| Right-screen drag | Relative mouse (`nativeMouseRel`) | Smooth analog camera |
| `FEET` (A) | `SPACE` | Legs / jump / free-run |
| `PUNCH` (X) | Left mouse button | Attack |
| `PROFILE` (RT) | Right mouse button | High profile / sprint |
| `HEAD` (Y) | `E` | Head / Eagle Vision / interact |
| `GENTLE` (B) | `SHIFT` | Empty hand / gentle push |
| `INV` (RB) | `Q` | Weapon wheel |
| `MEDS` / `BLADE` / `SWORD` / `FISTS` (D-pad) | `2` / `3` / `4` / `1` | Quick weapons & medicine |
| `CAM` / `CENTER` (RS) | `C` | Center camera |
| Target lock (LT) | `F` | Lock target |
| `MOVIE` (LS) | `9` | Camera mode |
| `CONFIRM` | `ENTER` | Menu confirm |
| `PAUSE` (Start) / `MAP` (Back) | `ESC` / `TAB` | Pause menu / map |

`TM_PAD_KEYS=0` disables the bridge. The launcher (localized in **EN / DE / FR / IT / ES**) also
exposes **Resolution** (`Native | 900p | 720p | 540p`), **Graphics quality** (`In-game | High |
Medium | Low`), **Frame limit** (`30 | 60 fps`), **Vulkan driver** (`Auto` uses stock Qualcomm on
Adreno 7xx/8xx and Turnip on Adreno 6xx), and **Touch controls**.

## What you need

- Your legally owned PC copy of **Assassin's Creed: Brotherhood (Steam)** matching
  [`port/ref-hashes.sha256`](port/ref-hashes.sha256):
  - `ACBSP.exe`: `72fe53eb40cae0f17d8ea457a6e12694b32a3b41d0d88b8bf79169750556c174`
  - `binkw32.dll`: `ad55ec64a893f233ac648ac974562f53736003b17bfd14527e66b3ffc8c2cdcb`
- To build yourself: a machine with **Docker** (Linux, macOS, or Windows with WSL2); `--lazy` needs
  **~4 GB RAM / ~8 GB disk**, Expert AOT needs **≥ 32 GB RAM / ~40 GB disk**.
- To play: an arm64 Android device with **Vulkan 1.1+**, Android 10+, and **~7 GB free storage**.

## Build

```sh
./build.sh --lazy                                       # Clean-room Lazy JIT APK (no game files needed)
./build.sh "/path/to/Assassin's Creed Brotherhood"      # Expert AOT APK from PC game folder
#  or: ./build.sh "/path/to/AssassinsCreedBrotherhood.zip"
```

Result: `out/AssassinsCreedBrotherhood-Android-<version>-lazy.apk` or
`out/AssassinsCreedBrotherhood-Android-<version>.apk`.

## License

Own code, tools and runtime in this repository are MIT-licensed (`LICENSE`). Third-party
dependencies (`third_party/`) keep their own licenses (`THIRD_PARTY_NOTICES.md`). No game code or
game assets are part of this repository.
