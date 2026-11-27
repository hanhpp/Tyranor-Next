<p align="center">
  <img src="screenshots/index1.png" alt="Tyranor Next" width="900" />
</p>

**Language**: English | [中文](zh/README.md)

A multi-engine visual novel (galgame) emulator for Android, built as a **reverse-engineered rewrite of the Tyranor emulator**. See [SPEC.md](SPEC.md) for the exact features and compatibility boundaries.

An iOS version is planned. HarmonyOS devices can install it through Zhuoyitong (卓易通).
The design aims to be light, simple and fast, without extra features that add clutter.

QQ group: 364439133. Thanks to [@安音](https://www.pixiv.net/users/8182248) for drawing the project's logo mascot!

Default theme (light)
<p align="center">
  <img src="screenshots/index2.png" alt="Tyranor Next" width="900" />
</p>

Three theme styles (light and dark variants not shown)
<p align="center">
  <img src="screenshots/index3.png" alt="Tyranor Next" width="900" />
</p>

Personalisation settings (partial)
<p align="center">
  <img src="screenshots/index4.png" alt="Tyranor Next" width="900" />
</p>

More extensions (partial; for third-party plugin support see [docs/第三方APK运行时模块接入指南.md](docs/第三方APK运行时模块接入指南.md), the guide to integrating third-party APK runtime modules)
<p align="center">
  <img src="screenshots/index5.png" alt="Tyranor Next" width="900" />
</p>

Image upscaling (shared filter chain; screenshot from an older configuration)
<p align="center">
  <img src="screenshots/index6.png" alt="Tyranor Next" width="900" />
</p>

## Thanks to all contributors! Let's become the light together!

<a href="https://github.com/Weiss-UltimateSavior/Tyranor-Next/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=Weiss-UltimateSavior/Tyranor-Next" />
</a>

## What it supports

### Engines and game types

| Game type | Typical detection markers | Runtime |
| --- | --- | --- |
| Kirikiri / Kirikiri2 | `.xp3`, `startup.tjs` | Kirikiroid2 / krkrsdl3 native runtime |
| ONScripter | `nscript.dat`, `.nsa` | ONScripter native runtime |
| Artemis | `system.ini`, `.pfs` | Artemis native runtime |
| SiglusEngine | `Gameexe.dat`/`Gameexe.ini`, `Scene.pck` (at the root or in `Data/`) | Siglus native runtime (siglus_rs) |
| RealLive | a valid `SEEN.TXT` (all 10,000 directory entries are checked), or `Gameexe.ini` plus a non-empty `SEEN####.TXT` | built-in visual novel runtime (game_launcher) |
| AVG32 | `Gameexe.ini` plus `SEEN.TXT` (`PACL`) or `SEEN###.TXT` (`TPC32`) | built-in visual novel runtime (game_launcher) |
| UK2 (PC-98) | `UK2.CFG`, `*.MES` (with a `<< UK2 TEXT Ver1.00 >>` header) | built-in visual novel runtime (game_launcher) |
| FVP | `*.hcb`/`*.bch` scripts, resource packs such as `graph.bin`/`voice.bin` | built-in FVP native runtime (rfvp) |
| CMVS | `data/pack/script.cpz` plus `start.ps3/ps2/pss`; the launch configuration can be chosen in per-game engine settings | built-in CMVS native runtime (cmvs-rs, supports typing save notes in game) |
| System35 | `*.ALD` (`SA.ALD` and others; at the root or in `GAMEDATA/`), `System39.ain`/`System39.ini`/`*.wai`/`*.bgi`/`*.alk` | built-in System3.x runtime (xsystem35) |
| System4 | `System40.ini` or `AliceStart.ini` (at the root; `*.ain` is a supporting marker) | built-in System4 runtime (xsystem4) |
| SystemNNN | `spt/sys.spt` in the game directory (case-insensitive) | built-in [SystemNNN-Emberfall 0.8.1](https://github.com/PorisRora/SystemNNN-Emberfall) (ARM64) |
| Ethornell / BGI | `system.arc` at the root (with a BGI boot marker, and not clashing with UK2) | built-in Ethornell / BGI runtime (`libethornell.so`) |
| YU-RIS | `yscfg.dat`, `pac/*.ypf`, `YS*.DLL`, `.ymv` | external Winlator (winlator-cn) |
| CatSystem2 | combinations of `config/startup.xml`, `*.int`, `*.cst`, `*.hg3`, `*.kcs` | external Winlator (winlator-cn) |
| PC (added by hand) | "Add PC game" in the game page's top bar: choose a directory and the launch exe | external Winlator (winlator-cn) |
| TyranoBuilder | `index.html`, `tyrano/` | built-in Tyrano web runtime |
| RPG Maker XP | `.rgssad`, `Game.ini` plus `Data/*.rxdata` | external RPGM APK module |
| RPG Maker VX | `.rgss2a`, `Game.ini` plus `Data/*.rvdata` | external RPGM APK module |
| RPG Maker VX Ace | `.rgss3a`, `Game.ini` plus `Data/*.rvdata2` | external RPGM APK module |
| mkxp-z | user selection / internal alias `internal.mkxp-z` | external RPGM APK module |
| RPG Maker MV | `www/`, `js/rpg_core.js` | built-in web runtime (Tyranor-2.3.4 / TynMV-0.1 / TynMV-0.2) |
| RPG Maker MZ | `www/`, `js/rmmz_core.js` | built-in web runtime (Tyranor-2.3.4 / TynMV-0.2) |
| VN | `globalData.vndata` | built-in web runtime |
| WebOther | a generic `index.html` web game | built-in web runtime |
| Ren'Py | `.rpa`, `game/script.rpy`, `game/options.rpy`, `renpy/` plus `.rpy/.rpyc` | external RenPy APK module (8.5.0 / 8.5.3 / 7.7.1; 8.5.0 and 8.5.3 share a package name, so the selected version is downloaded and installed) |
| Ruffle / Flash | a top-level `.swf`; a leaf directory with a root `index.html/index.htm` and a single SWF | external Ruffle APK module |
| MAGES. (impacto) | profiles are matched by exact letter case, with rules taken first from the installed host. Upstream profiles look at root entries (for example `mo6tw`: `SYSTEM.CPK`, `SCRIPT.cls`); the Windows/Steam release of *Memories Off 6* looks at the root `game.exe` and at `script.cpk`, `mes00.cpk` in `data/`; the Steam release of STEINS;GATE looks at `Game.exe` and at `script.mpk`, `system.mpk` in `USRDIR/`. Directories that look like MAGES. but match no profile are listed as "not yet supported" and can still be tried | external [Impacto host APK](https://github.com/SIRENA-Core/Tyranor-Next-MAGES/releases) (tap through from the engine page to download; Windows/Steam releases need host 0.2.0, STEINS;GATE needs 0.3.0 or later) |
| PSP | `.pbp`, `.cso`, `.iso`, `.chd` | external PPSSPP emulator |
| Nintendo Switch | `.nsp`, `.xci`, `.nca`, `.nro` | external Eden emulator |

### Platform and file requirements

- Android 8.0 (API 26) or later.
- Native engine libraries currently ship for `arm64-v8a` only, so the device must be 64-bit ARM.
- Game directories must be in local storage Android can access, and granted through the system file picker (SAF). Engines that need to read shared storage directly ask for permission when it is missing: Android 8 to 10 use the system storage permission, Android 11 and later use "All files access". On Android 10, the Downloads entry can resolve already indexed local game directories through MediaStore.
- Real compatibility depends on the engine version a game uses, its packing or encryption, and its script features; specially modified releases may need adjusted engine settings or patches.

## Contributing

Contributions to development and maintenance are welcome!

Before opening a pull request, you must read and follow the [contribution guide](./CONTRIBUTING.md).
Pull requests that do not meet it may be rejected.
Code must match the project's overall style and must not introduce new problems.
Before submitting, review your change with the review process described in the project's AGENTS.md.
Code that is obviously AI slop at a glance will be rejected.

## Architecture

Development and maintenance docs: [repository rules](AGENTS.md) · [architecture](ARCHITECTURE.md) · [feature spec and acceptance checklist](SPEC.md) · [domain glossary](CONTEXT.md) · [changelog](CHANGELOG.md). Topic proposals and the `.archify/` diagrams keep the context they were generated in; for current behaviour, the source code and the architecture and spec documents above are authoritative.

## Visual documentation

`.archify/` ships a set of interactive diagrams generated from the current code and checked automatically (schema validation plus a real browser rendering check). Each is a self-contained HTML file: open it in a browser to zoom, search or focus nodes, switch between light and dark themes, and export images. Each directory also keeps the editable `candidate.json` source data and the validation receipts, so the archify skill can re-render them.

| Diagram | Type | Covers |
| --- | --- | --- |
| [System overview](.archify/架构图-系统总览-20261006-022735/architecture-overview.html) | architecture | the three layers, the main process versus the engine process family, external modules and emulators, online service integration |
| [Engine runtimes and native plugins](.archify/架构图-引擎运行时-20261006-022735/architecture-engine-runtime.html) | architecture | plugin supply chain, host and JNI bridge, prebuilt runtime libraries, Rust XP3 and the web shell |
| [Feature map](.archify/功能图-应用功能地图-20261006-022735/architecture-feature-map.html) | feature map | six feature domains by 18 capabilities, with the implementing components |
| [Game scanning and import](.archify/流程图-游戏扫描入库-20261006-022735/workflow-scan-import.html) | flow | SAF authorisation, directory traversal, the engine detection priority chain, incremental merge and Room storage |
| [Game launch orchestration](.archify/流程图-游戏启动编排-20261006-022735/workflow-launch-orchestration.html) | flow | four-way dispatch (Android / emulator / external module / built-in engine) and pre-launch confirmation |
| [KiriKiri launch sequence](.archify/时序图-KiriKiri启动-20261006-022735/sequence-kirikiri-launch.html) | sequence | plugin readiness, SAF mirroring, Intent, JNI bridge, TVP ready: the whole chain |
| [Game library data and cover pipeline](.archify/数据流图-游戏库与封面-20261006-022735/dataflow-library-covers.html) | data flow | collection, detection, Room as the source of truth, prefs mirror, cover cache and its consumers |
| [RPG Maker MV/MZ save lifecycle](.archify/生命周期图-存档互通-20261006-022735/lifecycle-save-interop.html) | lifecycle | sync, format conversion, delayed return to the foreground, abort and other states |

## Building

```bash
# Build the debug APK
./gradlew assembleDebug --no-daemon
```

Output goes to `app/build/outputs/apk/debug/`. Requires an Android SDK (local platform `android-37.0`).

CI uses JDK 17; the engine module also needs the Android 36 platform, Build Tools 37.0.0, NDK 28.0.13004108 and CMake 3.22.1. On Windows use `./gradlew.bat`. JVM regression tests run with `./gradlew testDebugUnitTest --no-daemon`; the full check commands and device acceptance limits are in [AGENTS.md](AGENTS.md#build). A normal Gradle build uses the committed runtime libraries and does not rebuild every native engine.

## Directory layout

```
app/
├── src/main/java/com/tyranor/next/
│   ├── core/      feature layer: scanning, launch, engine modules, covers, play state, saves, patches, unpacking, config, authorisation, networking (shared HTTP layer), updates
│   ├── ui/        UI layer: main screen, game page, settings, dialogs, shared components
│   └── theme/     Compose / Miuix theme, tint, light and dark handling
├── src/main/assets/rtp/    the app's own RTP resources
├── src/main/nativeplugins/ plugin manifests and app-only plugin sources
├── build/generated/assets/ build-generated engine/ shared scripts and nativeplugins/ plugin assets (.zip.xz)
├── schemas/                Room schema (committed with the code)
└── src/{test,androidTest,releaseProbe}/ JVM, device and release-probe tests

engine/
├── src/main/java/          engine hosts, bridge code and runtime entry points
├── src/main/cpp/           locally compiled native/JNI code and graphics bridge
├── src/main/assets/        engine resources and the source of shared engine scripts
├── src/main/nativeplugins/ source of shared native plugin .so files
├── src/main/jniLibs/       prebuilt native runtime libraries (arm64-v8a)
├── src/test/              JVM regressions and the Node web-bridge harness
└── rust/                   Rust source for XP3 unpacking (XP3 parsing and KSD mode-2 implicit decoding; licence in LICENSE.usefulunpack)

buildSrc/, tools/, .github/workflows/  build checks, tools and CI
docs/, .archify/                     topic proposals, review records and visualisations
```

## License

This project is released under the **GNU General Public License v2.0** (GPL-2.0-only); see [LICENSE](LICENSE).

The `engine/` runtimes are a reverse-engineered rewrite of the Tyranor emulator, and upstream includes GPL-2.0 projects such as Kirikiroid2 and ONScripter, so the whole project is distributed under GPL-2.0. Derivative works must follow GPL-2.0 and ship complete source with every release. Third-party dependencies such as Miuix are used under their own licences; code- and asset-level third-party notices are collected in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

| Runtime | Upstream | License | Provenance and licence text |
| --- | --- | --- | --- |
| Siglus / RealLive / AVG32 / UK2 | [siglus_rs](https://github.com/xmoezzz/siglus_rs) | MPL-2.0 | upstream repository |
| FVP | [rfvp](https://github.com/xmoezzz/rfvp) | MPL-2.0 | upstream repository |
| Ethornell / BGI | [ethornell-rs](https://github.com/xmoezzz/ethornell-rs) | MPL-2.0 | [source origin and licence](engine/src/main/assets/licenses/ethornell/upstream-source.txt), [local patches](tools/ethornell/patches/README.md) |
| CMVS | [cmvs-rs](https://github.com/Weiss-UltimateSavior/cmvs-rs) | MIT OR Apache-2.0 | `tools/cmvs/` |
| SystemNNN | [SystemNNN-Emberfall](https://github.com/PorisRora/SystemNNN-Emberfall) (the original SystemNNN is by tinyan) | GPL-2.0-only | [corresponding source and build record](engine/src/main/assets/licenses/systemnnn/ffmpeg-source.txt), [attribution and licence](engine/src/main/assets/licenses/systemnnn/upstream-source.txt) |
| System35 | [xsystem35-sdl2](https://github.com/kichikuou/xsystem35-sdl2) | GPL-2.0-or-later | `engine/xsystem35/BUILD.md`, `engine/xsystem35/licenses/` |
| System4 | [xsystem4](https://github.com/nunuhara/xsystem4) / [libsys4](https://github.com/nunuhara/libsys4) | GPL-2.0-or-later | `engine/xsystem4/BUILD.md`, `engine/xsystem4/licenses/` |
| Anime4K shaders | [bloc97/Anime4K](https://github.com/bloc97/Anime4K) | MIT | `engine/src/main/assets/anime4k/` |
| VN-SR C08 / C12 / C16 | [AAAA1111-Lab/VN-SR](https://github.com/AAAA1111-Lab/VN-SR) | MIT | [VN-SR filter set](docs/vnsr-filters.md) |

The System35 and System4 sources come from their respective forks at pinned commits; the build scripts, patch records and the full licence texts of static dependencies (SDL2, freetype, libwebp, libsndfile and others) are in the BUILD.md files and `licenses/` directories listed above.

The System4 runtime includes libjpeg-turbo; as the IJG licence requires, the distribution documentation states: **This software is based in part on the work of the Independent JPEG Group.** (Original text in `engine/xsystem4/licenses/README.ijg`; licence notes in `engine/xsystem4/licenses/libjpeg-turbo-LICENSE.md`.)

## Acknowledgements
- [Kirikiroid2](https://github.com/zeas2/Kirikiroid2): the Kirikiroid2 engine
- **The Tyranor emulator**: the basis for the reverse-engineered rewrite of this project's engine runtimes and core architecture
- [Artemis-Compat](https://github.com/Weiss-UltimateSavior/artemis-compat): an in-house compatibility core
- [siglus_rs](https://github.com/xmoezzz/siglus_rs) (MPL-2.0): Rust rewrite and multi-platform port of SiglusEngine / RealLive / AVG32 / UK2, the runtime for those four engines
- [rfvp](https://github.com/xmoezzz/rfvp) (MPL-2.0): Rust rewrite and multi-platform port of the FVP engine, the FVP runtime
- [xsystem35-sdl2](https://github.com/kichikuou/xsystem35-sdl2) (GPL-2.0-or-later): open-source reimplementation of the AliceSoft System 3.x engine (SDL2 port), the System35 runtime; depends on [SDL2](https://github.com/libsdl-org/SDL) / [SDL2_mixer](https://github.com/libsdl-org/SDL_mixer) (zlib), [freetype](https://freetype.org/) (FTL/GPLv2), [libwebp](https://chromium.googlesource.com/webm/libwebp) (BSD-3-Clause)
- [xsystem4](https://github.com/nunuhara/xsystem4) and [libsys4](https://github.com/nunuhara/libsys4) (GPL-2.0-or-later): open-source reimplementation of the AliceSoft System 4 engine and its underlying library, the System4 runtime; the Android build follows [xsystem4-android](https://github.com/kichikuou/xsystem4-android) (kichikuou) as a factual reference only. Depends on [libsndfile](https://github.com/kichikuou/libsndfile) (LGPL-2.1-or-later, `xsystem4` branch) and others; see "License"
- **RinneMobile**: reference and implementation for game scanning and detection, SAF path mapping, independent save mapping, krkrsdl3 and several other features
- [Miuix](https://github.com/compose-miuix-ui/miuix): settings UI component library
- [Anime4K](https://github.com/bloc97/Anime4K) (bloc97, MIT): real-time upscaling for KRKR games (line-reconstruction CNN shaders)
- [OnscripterYuri](https://github.com/YuriSizuku/OnscripterYuri): the ONS engine
- [UsefulUnpack](https://github.com/znso4pa/usefulunpack) (znso4pa, MIT): Rust implementation of XP3 / KSD unpacking (source of `lib.rs` / `common.rs` / `ksd.rs` in `engine/rust`; licence in `engine/rust/LICENSE.usefulunpack`)
