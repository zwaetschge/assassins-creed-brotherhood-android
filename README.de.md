# Assassin's Creed: Brotherhood (PC) – Android-Port

Die PC-Version von **Assassin's Creed: Brotherhood** (Steam, AppID 48190) als native Android-App
(arm64), offline spielbar mit lokalen Spielständen. Aus demselben Quellcode entstehen zwei
Editionen:

- **Lazy-JIT-Edition (Clean-Room-APK, kein PC-Build nötig):** Lade die Clean-Room-APK (**keinerlei**
  urheberrechtlich geschützter Spielcode oder Assets, inkl. MIT-lizenziertem Mesa Turnip v26.0.0-R8
  für Adreno-6xx-GPUs) aus den
  [Releases](https://github.com/zwaetschge/assassins-creed-brotherhood-android/releases) oder baue
  sie mit `./build.sh --lazy`. Importiere deinen legal erworbenen **PC-Steam-Ordner** (oder eine
  ZIP) von *Assassin's Creed: Brotherhood* im Launcher; SteamStub 3.1 wird transparent im Speicher
  entschlüsselt und der On-Device-JIT (`acjit-v5`, Rust `iced-x86` + Cranelift ARM64) kompiliert
  erreichte x86-Funktionen aus `ACBSP.exe` und `binkw32.dll` in einen persistenten, ASLR-sicheren
  Cache.
- **Experten-AOT-Edition (Selbstbau, maximale Leistung):** Statische Ahead-of-Time-Rekompilierung
  (`./build.sh "/pfad/zu/Assassin's Creed Brotherhood"`) übersetzt alle 387.585 x86-Funktionen nach
  C und kompiliert sie nativ für ARM64 mit Clang `-O1`/`-O2` (profilgeführt über
  `config/hot_files.txt` + LLD `config/hot_order.txt`) + Register-ABI + ThinLTO.

In beiden Modi ersetzt eine eigene Win32-Runtime kernel32/user32/advapi32/shell32/Winsock/
DirectInput/XInput/DirectSound, ein Offline-Loader ersetzt den Ubisoft-Uplay-PC-Client
(`upc_r1_loader.dll`), Direct3D 9 läuft über DXVK-Native auf Vulkan (inkl. `SCALED`-Vertexformat-
Emulation für Qualcomm-Adreno-730+-Systemtreiber) und Audio läuft über AAudio. Kein Emulator, kein
Wine, kein Box64. *Assassin's Creed* ist eine Marke von Ubisoft; dieses Projekt steht in keiner
Verbindung zu Ubisoft oder Valve.

*English version: [README.md](README.md)*

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="docs/images/vatican-vault.jpg" alt="Ezio in der Vatikan-Gruft auf dem Galaxy Tab S8 Ultra (720p Hoch, 30-33 fps)"><br><sub>Echtzeit-3D-Gameplay in der Vatikan-Gruft auf dem Galaxy Tab S8 Ultra (720p Hoch, 30–33 fps)</sub></td>
    <td width="50%"><img src="docs/images/ezio-closeup.jpg" alt="Ezio-Nahaufnahme in der Vatikan-Gruft"><br><sub>Echtzeit-3D-Charakterrendering über DXVK SCALED-Vertex-Emulation</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/title-screen.jpg" alt="Assassin's Creed: Brotherhood Animus-2.0-Titelbildschirm"><br><sub>Animus-2.0-Titelbildschirm</sub></td>
    <td width="50%"><img src="docs/images/animus-menu.jpg" alt="Animus-Desktop-Pausenmenü mit 3D-DNA-Helix"><br><sub>Animus-Desktop-Pausenmenü mit 3D-DNA-Helix</sub></td>
  </tr>
</table>

## Status & Leistung

**v0.1.14** — live verifiziert über Intros (`binkw32.dll`), Animus-Titelbildschirm, Hauptmenü,
Profilerstellung, Spielstände, Audio, native XInput-Xbox-360-HUD-Symbole und spielbare 3D-Open-World-Szenen
(`MASS EXODUS`, Rom-Innenhof mit Menschenmengen, Grafikqualität *Hoch*) auf ARM64-Android-Geräten:

| Gerät | Szene / Modus (`AC_RESOLUTION`) | Render-Auflösung | Experten-AOT (`0.1.12`) | Clean-Room Lazy JIT (`0.1.14-lazy`) |
| --- | --- | --- | --- | --- |
| **AYN Odin 3** (Snapdragon 8 Elite, Adreno 830, Android 15) | Open World, `Nativ` (Standard 60-fps-Limit) | `1920×1080` | **60,0 fps stabil** | **60,0 fps stabil** (`p50=16,7 ms, p99=17,4 ms`) |
| **AYN Odin 3** (Snapdragon 8 Elite, Adreno 830, Android 15) | Open World, `Nativ` (ohne Limit) | `1920×1080` | **92,3–94,1 fps** (Gruft) | **72,5–73,3 fps** (`13,5 ms`, **2,55×** ggü. `0.1.13`) |
| **Galaxy Tab S8 Ultra** (Snapdragon 8 Gen 1, Adreno 730, Android 16) | `720p (Ausgewogen)` | `1154×720` | **30,1–33,5 fps** (`29,3–32,6 ms`) | **26,7–27,8 fps** (`0.1.12-lazy` Basis) |
| **Galaxy Tab S8 Ultra** (Snapdragon 8 Gen 1, Adreno 730, Android 16) | `900p` | `1442×900` | **24,5–26,4 fps** (`37,2–40,1 ms`) | — |
| **Galaxy Tab S8 Ultra** (Snapdragon 8 Gen 1, Adreno 730, Android 16) | `Nativ` | `2960×1848` | **19,6 fps** (GPU-Fillrate-Limit bei 5,47 MP) | — |

Der vollständige Fortschritt steht in [`CHANGELOG.md`](CHANGELOG.md).

## Schnellstart (Lazy-JIT-APK — ohne PC-Build)

1. `AssassinsCreedBrotherhood-Android-*-lazy.apk` aus den
   [Releases](https://github.com/zwaetschge/assassins-creed-brotherhood-android/releases) laden und
   auf dem ARM64-Android-Gerät (Android 10+, Vulkan 1.1+) installieren.
2. **ACB Recomp → Spieldaten importieren** öffnen und den legal erworbenen **PC-Steam-Ordner** oder
   eine ZIP-Datei von *Assassin's Creed: Brotherhood* (~6,5 GB) auswählen.
3. Empfehlung: unter **Einstellungen → Auflösung** **`720p (Ausgewogen)`** für stabile 30+ fps auf
   *Hoch* wählen.
4. Auf **SPIELEN** tippen (beim ersten Start kompiliert der On-Device-JIT erreichte Funktionen in den
   persistenten Cache; ab dem zweiten Start wird direkt aus dem Cache gestartet).

## Steuerung & Launcher-Einstellungen

Da Brotherhood standardmäßig das Profil *Tastatur und Maus* verwendet (Gamepad-Aktionen laufen über
DirectInput Action Mapping), übersetzt `runtime/src/input.c` das Touch-Pad und physische Gamepads
direkt auf die Standard-Belegung aus `DefaultBindings.map` (`[KeyboardMouse2]`):

| Touch / Pad | Tastenbelegung | Aktion |
| --- | --- | --- |
| Linker Stick | `W A S D` | Bewegen |
| Rechte Bildschirmhälfte ziehen | Relative Maus (`nativeMouseRel`) | Flüssige analoge Kamera |
| `FEET` (A) | `LEERTASTE` | Beine / Springen / Klettern |
| `PUNCH` (X) | Linke Maustaste | Angriff |
| `PROFILE` (RT) | Rechte Maustaste | Hohes Profil / Sprinten |
| `HEAD` (Y) | `E` | Kopf / Adlerauge / Interagieren |
| `GENTLE` (B) | `UMSCHALT` | Leere Hand / Sanft drücken |
| `INV` (RB) | `Q` | Waffenrad |
| `MEDS` / `BLADE` / `SWORD` / `FISTS` (Steuerkreuz) | `2` / `3` / `4` / `1` | Schnellauswahl Waffen & Medizin |
| `CAM` / `CENTER` (RS) | `C` | Kamera zentrieren |
| Ziel anvisieren (LT) | `F` | Ziel fixieren |
| `MOVIE` (LS) | `9` | Kameramodus |
| `CONFIRM` | `ENTER` | Menü bestätigen |
| `PAUSE` (Start) / `MAP` (Back) | `ESC` / `TAB` | Pausenmenü / Karte |

`TM_PAD_KEYS=0` schaltet die Übersetzung ab. Der Launcher (lokalisiert in **DE / EN / FR / IT / ES**)
bietet außerdem **Auflösung** (`Nativ | 900p | 720p | 540p`), **Grafikqualität** (`Im Spiel | Hoch |
Mittel | Niedrig`), **Bildrate** (`30 | 60 fps`), **Vulkan-Treiber** (`Auto` nutzt auf Adreno
7xx/8xx den Systemtreiber und auf Adreno 6xx Turnip) und **Touch-Steuerung**.

## Voraussetzungen

- Deine legal erworbene PC-Kopie von **Assassin's Creed: Brotherhood (Steam)** passend zu
  [`port/ref-hashes.sha256`](port/ref-hashes.sha256):
  - `ACBSP.exe`: `72fe53eb40cae0f17d8ea457a6e12694b32a3b41d0d88b8bf79169750556c174`
  - `binkw32.dll`: `ad55ec64a893f233ac648ac974562f53736003b17bfd14527e66b3ffc8c2cdcb`
- Für eigene Builds: **Docker** (Linux, macOS oder Windows mit WSL2); `--lazy` braucht ca.
  **4 GB RAM / 8 GB Speicher**, der Experten-AOT-Build **≥ 32 GB RAM / ~40 GB Speicher**.
- Zum Spielen: ARM64-Android-Gerät mit **Vulkan 1.1+**, Android 10+ und ca. **7 GB freiem Speicher**.

## Build

```sh
./build.sh --lazy                                       # Clean-Room-Lazy-JIT-APK (ohne Spieldateien)
./build.sh "/pfad/zu/Assassin's Creed Brotherhood"      # Experten-AOT-APK aus dem PC-Spielordner
#  oder: ./build.sh "/pfad/zu/AssassinsCreedBrotherhood.zip"
```

Ergebnis: `out/AssassinsCreedBrotherhood-Android-<version>-lazy.apk` oder
`out/AssassinsCreedBrotherhood-Android-<version>.apk`.

## Lizenz

Eigener Code, Werkzeuge und Runtime stehen unter der MIT-Lizenz (`LICENSE`). Drittanbieter-
Komponenten (`third_party/`) behalten ihre jeweiligen Lizenzen (`THIRD_PARTY_NOTICES.md`). Dieses
Repository enthält keinerlei Spielcode oder Spieldaten.
