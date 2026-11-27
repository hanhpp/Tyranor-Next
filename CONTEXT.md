# Tyranor Next: Domain Context

Tyranor Next is a multi-engine visual novel (Galgame) aggregation launcher for Android. This context defines the project terms used by the game library, the runtime environment, and the app-side tools.

Related documents: [SPEC.md](SPEC.md) · [ARCHITECTURE.md](ARCHITECTURE.md) · [AGENTS.md](AGENTS.md)

## Engines and Runtimes

**Game Duration (游戏时长)**:
The cumulative time a built-in engine game launched from Tyranor Next runs in the foreground, including loading, the title menu, auto-play, and in-game video; background and lock-screen time do not count. It is independent of the "Recently opened" (最近打开) record and does not mean the player is interacting continuously or that the game has successfully shown its first frame.
_Avoid_: online duration, process uptime, save duration

**Engine (引擎, EngineType)**:
The game library's classification that separates game runtime families from external launch categories.
_Avoid_: game genre, format

**Built-in Engine (内置引擎)**:
An engine runtime distributed with the app that needs no external installation (Kirikiroid2 / krkrsdl3, ONScripter, Artemis, Siglus (siglus_rs Rust runtime), RealLive / AVG32 / UK2 (siglus_rs game_launcher software-rendering runtime), FVP (rfvp Rust runtime), System35 (xsystem35), System4 (xsystem4, shares libSDL2x with System35), SystemNNN, Ethornell / BGI (experimental integration, compatibility not yet accepted), CMVS (cmvs-rs Rust runtime, NativeActivity + loader), Tyrano web shell). RPG Maker MV/MZ is carried by the built-in Web runtime environment.
_Avoid_: prebuilt engine, bundled engine

**Runtime Pack (引擎运行库包)**:
The distribution unit in which `NativeRuntimePack` packages the large precompiled libraries per engine family (`libsiglus` / `librfvp` / `libethornell` / `libkrkrsdl3` / the IJK trio / System35/4 / `libcmvs_android` / `libsystemnnn`) into `assets/engine-runtime/<pack>.zip.xz`, unpacked on the first launch of the corresponding engine into `files/engine_runtime/<pack>/` so that the host can dlopen it by absolute path; `libSDL3.so` and `libSDL2_mixer_xs35.so` are not part of the runtime pack and still ship in the APK `lib/`.
_Avoid_: runtime module, built-in engine, native plugin

**Ethornell / BGI (ETHORNELL)**:
An experimental built-in engine family carried by the ethornell-rs reimplementation, supporting scanning, launching, settings, and save backup/restore/delete; saves live in `savedata` inside the game directory, and the old private saves serve only as a one-time migration source. This capability does not amount to full compatibility with commercial games or interoperability with PC saves.
_Avoid_: Winlator BGI plugin, full BGI support

**System3.x / System4 (XSYS35 / XSYS4)**:
Two generations of AliceSoft engines, each an independent engine type (XSYS35 for System 3.x, XSYS4 for System 4): the directory characteristics, launch arguments, and settings all differ, so they are not merged into one class.
_Avoid_: System3/4, AliceSoft engine

**SystemNNN (SYSTEMNNN)**:
A visual novel engine family developed by tinyan. The built-in implementation in Tyranor Next is carried by Emberfall.
_Avoid_: Emberfall standalone player, third-party runtime module

**Visual Novel Engine Group (视觉小说引擎组, Framebuffer engines)**:
The collective name for the three software-rendering engines (RealLive, AVG32, UK2) carried by the game_launcher runtime library besides Siglus: the engine emits an RGBA framebuffer frame by frame, the host `FramebufferGameActivity` copies it into a Bitmap for presentation and forwards pointer/keyboard/text input; text encoding (NLS) follows the global/per-game setting.
_Avoid_: software-rendering engine, game_fb engine

**External Engine Module (外置 APK 引擎模块)**:
An engine runtime distributed as a separate Android app and installed by the user separately, used to carry games such as Ren'Py, RPG Maker RGSS, Ruffle (SWF / Flash), and MAGES.; it is managed by fixed package names and a static registry, and is a different system from the dynamically discovered "third-party APK runtime module". The module runs the game, while the main app manages scanning, install state, the launch protocol, and, on Android 11 and above, the game-directory saves for Ren'Py; Ren'Py 8.5.0 and 8.5.3 are separately selectable versions with the same package name, and only one of them can be installed on a device at a time.
_Avoid_: plugin, engine DLC, third-party APK runtime module (a different system)

**MAGES. Engine (MAGES. 引擎, EngineType.IMPACTO)**:
The visual novel engine of MAGES. (formerly 5pb.) (SC3 scripts, such as Memories Off 6, Chaos;Child, Robotics;Notes); Tyranor runs such games by carrying the open-source reimplementation impacto through the external Impacto host APK. "impacto" is the project / host name, not the engine name; code identifiers such as `EngineType.IMPACTO` follow the project name.
_Avoid_: treating Impacto as the engine name (in the UI and docs the engine name is always written MAGES.)

**MAGES. Language Variant (MAGES. 语言变体)**:
One of the three launch profiles that the same Windows/Steam "Memories Off 6" data maps to by text language (Japanese, Simplified Chinese, Traditional Chinese); the three form one variant family. The host isolates saves by "profile + directory", so switching variants is equivalent to switching to a different save.
_Avoid_: language pack, language patch

**MAGES. Host Detection Rules (MAGES. 识别规则)**:
The list of entries that decides which MAGES. profile a game directory corresponds to; it is maintained by the MAGES. host and provided to the main app; when the host does not provide it, the main app uses its own built-in directory table (sources and fallback in SPEC, ARCHITECTURE).
_Avoid_: treating the built-in directory table as the only source

**Unsupported MAGES. Game (暂不支持的 MAGES. 游戏)**:
A game library entry whose directory layout looks like a MAGES. game but that no profile matches completely; it enters the library as usual and a run is attempted with the profile specified by the detection rules, which does not mean it can run.
_Avoid_: unrecognised game, unknown-engine game

**Third-party APK Runtime Module (第三方 APK 运行时模块)**:
A standalone APK installed by the user that uses the `com.tyranor.runtime.` package-name prefix and declares `com.tyranor.runtime.action.LAUNCH`, receives a game folder path, and runs the game itself. The main app is responsible for discovery, enabling, scanning, and hand-off, and, per the module's optional declarations, provides per-game configuration and unified save management inside the game directory.
_Avoid_: plugin, external engine (when meaning JoiPlay), external APK engine module (when meaning the JoiPlay registry system)

**Runtime Module Binding (运行时模块绑定)**:
The relationship recorded by `ScanGame.runtimeModulePackage` between a game and the package name of a third-party APK runtime module; after the module is uninstalled or disabled the game degrades to `UNKNOWN`, but the last known package name is preserved for rescan merge and recovery, and after a reinstall or enabling it can only be recovered through a rescan.
_Avoid_: manual binding, module alias, externalModuleAlias

**Runtime Module Scan Descriptor (模块扫描描述)**:
The `extensions` / `markers` (and `match`) that a third-party runtime module declares in its own `res/raw/tyranor_runtime.json`; this is the only source of traits from which the main app automatically scans that module's games, it takes precedence over built-in detection in directories that allow module matching, and on a miss the built-in rules supplement it.
_Avoid_: built-in trait library, plugin manifest, manual binding

**Runtime Module Settings Descriptor (模块设置描述)**:
The per-game setting items, types, constraints, and defaults declared by a third-party APK runtime module; user overrides take precedence over module defaults and do not inherit the global engine configuration.
_Avoid_: module global settings, JoiPlay settings

**Runtime Module Save Descriptor (模块存档声明)**:
The fixed save subdirectory inside the game directory declared by a third-party APK runtime module; it is the capability basis for that module's games to join the unified file-save management. It does not mean relocating saves or authorisation to access the module's private data.
_Avoid_: global save directory, save redirection

**Runtime Module File Import Descriptor (模块文件导入声明)**:
The import target inside the game directory declared by a third-party APK runtime module; after the user picks a file and confirms, the main app adds the file to that target or overwrites it. It is not a launch configuration or a save declaration.

**PC Game (PC 游戏, added manually)**:
A Windows program the user adds to the game library manually and that runs through the external Winlator, not limited to recognised visual novel engine families. Its run parameters belong to the Winlator settings domain.
_Avoid_: unknown engine, Winlator game

**Android Game (安卓游戏, added manually)**:
An Android game record the user adds to the game library manually from installed apps; it belongs to the external app entry.
_Avoid_: app shortcut, external emulator game

**External Emulator Jump (外置模拟器跳转)**:
A launch mode in which a standalone emulator or compatible runtime environment installed separately by the user carries the game, including PPSSPP, Eden, and Winlator.
_Avoid_: external module (when meaning the JoiPlay external APK engine module), third-party APK runtime module, built-in engine

**Engine Web Shell (引擎网页壳, Tyranor Web runtime)**:
The built-in Web runtime, carrying web-form games such as TyranoBuilder, WebOther, VN, and RPG Maker MV/MZ; all these engines share one web shell version (Tyranor-2.3.4, shipped inside the original reverse-engineered app).
_Avoid_: Chrome, NW.js environment

**TynMV / TynMZ**:
The engine version code names newly introduced in TyranorNext for RPG Maker MV / MZ (TynMV-0.1/0.2, TynMZ-0.1), distinct from the web shell version built into the original reverse-engineered app. In the engine page popup the reimplementation series is shown merged as "TyranorNext-0.1/0.2", while the engine settings dropdown lists them one by one under the Tyn names.
_Avoid_: v0/v1/v2 (old numbering)

**Engine Kernel (引擎内核, Kernel)**:
The replaceable underlying runtime within the same engine family (the KiriKiri family: Kirikiroid2 and krkrsdl3), selectable in the engine settings.
_Avoid_: renderer, backend

**Shared SDL2 Runtime Library (SDL2 共享运行库, libSDL2x / app32)**:
The SDL2 2.32.10 native library (`libSDL2x.so`) shared by System35 and System4 and its renamed Java layer (`org.libsdl.app32`), coexisting with, and not replacing, the ONS SDL2 2.26.3 (`libSDL2.so` / `org.libsdl.app`).
_Avoid_: patched SDL, a second SDL

**Patch Overlay (补丁 overlay)**:
The virtual `patch.tjs` overlay directory generated when launching a KiriKiri game to support scenarios such as Steam plugins; the behaviour is controlled by the "Auto / Force / Off" (自动/强制/关闭) mode.
_Avoid_: patch, Hook

**Autopatch Policy (autopatch 策略)**:
The decision policy for idempotently patching the necessary files (system.ini, list_windows, movie, etc.) before Artemis launches: "Ask on launch / Auto / Off" (启动时询问/自动/关闭), carried by the shared confirmation dialog; **off by default** (`ART_PATCH_DEFAULT`, so that paths with no dialog do not become equivalent to automatic patching).
_Avoid_: automatic patch, ask toggle

**Title Feedback (标题回写)**:
The engine host parses the game title inside the engine process and writes it to the shared prefs (`<engine>_title.<pathHash>`), and the main app conditionally imports it as the game title when the library loads; it overwrites only when the title still equals the directory name registered before launch (the user has not renamed it); both Siglus and System35 use this protocol; System4 does not use it, and its title is parsed from the ini `GameName` during scanning.
_Avoid_: automatic renaming, metadata scraping

**Quality Filter Chain (画质滤镜链)**:
The quality-processing assembly method shared by the engines, in which the user combines repair, sharpening, and upscaling filters in order and can remove an individual filter or configure its parameters; the actual execution capability depends on the selected kernel's frame output entry point, and a per-game custom chain is preserved when switching back to follow global.
_Avoid_: Anime4K mode (when meaning the whole chain), fixed upscale preset

**Host Dirty-Frame Static Reuse (宿主脏帧静态复用)**:
The static-frame output reuse strategy of the quality filter chain: when the host, by its registered dirty-frame decision boundary, determines that the picture content has not changed, the render geometry and binding parameters are unchanged, and the bounded consecutive-reuse limit (60 frames) has not been reached, it directly reuses the previous frame's filter output.
_Avoid_: GPU probe skip, async one-frame lag cache

**CNN Execution Pipeline (CNN 执行管线)**:
The unified execution architecture of multi-pass convolution and separable resampling inside `com.core.gl`, composed of a core executor, stateless transformers, a planning layer, and a host bridge; it refers specifically to that executor architecture, not to any upscaling model or algorithm family in general.
_Avoid_: CNN pipeline, upscale pipeline (when meaning that executor), Anime4K pipeline

**Raw Frame Filter Bridge (原始帧滤镜桥接)**:
The host integration route that intercepts the host's native drawing and lends the game's raw frame texture to the shared filter chain for filter processing (currently used for native texture bridging such as Kirikiroid2 1.3.4/1.3.9).
_Avoid_: texture replacement

**Filter Preset Categories (滤镜预设分类)**:
Groups the assemblable filters by algorithm family; families with presets offer a second-level choice, while a single filter is added directly; the filter chain stores the concrete preset or custom parameters, as well as the order.
_Avoid_: filter group (when meaning a single algorithm category), category node

**Filter Contribution (滤镜贡献)**:
A filter capability that can be added or removed independently, containing the concrete preset, user-adjustable parameters, and a display marker; the shared filter chain is assembled from the contributions already provided.
_Avoid_: registered enum, model scale (when meaning the whole contribution)

**Texture Row Order (纹理行序)**:
The logical coordinate row direction (top-left or bottom-left) declared by a filter descriptor; the shared executor adapts sampling and phase to the difference between the descriptor's `topLeftCoordinates` and the host's physical row order, and the full contract is in `docs/graphics-filter-coordinates.md`.
_Avoid_: Y flip (when meaning the whole adaptation contract), upside-down image

**Game Raw Frame (游戏原始帧)**:
The picture after the game stage is composited but before it is scaled to the display area, including the text and UI composited at that time; when no trustworthy size can be obtained, the screen frame is not marked as a raw frame.
_Avoid_: screenshot, display resolution (when meaning the raw input)

**Size-Limited Stage Output (尺寸限制舞台输出)**:
An integration approach that outputs the complete composited picture at the game's logical pixel scale and then lets the display layer run the filter chain and fit the screen; when content overlaid outside the stage is preserved it may include canvas padding, and the filter input size is the canvas actually processed. Screen frames from before the size is trustworthy do not count as game raw frames.
_Avoid_: downsampled screenshot, only changing the monitored resolution

**Proportional Upscale Target (等比放大目标)**:
The largest processed output size that fits within the current screen surface while keeping the input frame's proportions; the fit mode uses that size directly, while filters at a fixed native scale may be scaled again by the display layer.
_Avoid_: fixed double, stretching width and height separately

**Artemis Quality Enhancement (Artemis 画质增强)**:
The ability to run the quality filter chain on the complete composited stage frame of a supported Artemis kernel; the input includes the text and UI composited at that time, and the supported scope varies by kernel version.
_Avoid_: CNN upscale, asset replacement

**Siglus Quality Enhancement (Siglus 画质增强)**:
The ability to run the shared quality filter chain on the complete stage frame that Siglus has composited but not yet scaled to the screen; the input includes text and UI, and the stage size and the asset resolution are understood separately.
_Avoid_: asset upscale, engine replacement

**Quality Performance Monitoring (画质性能监测)**:
Shows the filter input, the actual processed output, and the display area sizes, plus the display frame rate and the available processing time; it is selectable only when the current kernel supports it and the filter chain is enabled.
_Avoid_: configured resolution, engine loop frame rate


## Game Library

**Bookshelf (书架)**:
The fourth card style on the games page, presenting the game library on a single shelf row; tapping the centre game box opens the book, and a long press enters the collection room.
_Avoid_: game box style (the setting item is named "Bookshelf" (书架))

**Game Box (游戏盒)**:
A game card box on a bookshelf plank, with the cover on the front and a spine visible when turned sideways; it is not a separate card style.

**Opened Book (翻开的书)**:
The game action screen that appears after tapping the centre game box. It shares the action definitions with the game action drawer and supports paging inside the book to present subsequent actions.

**Collection Room (藏书阁)**:
The multi-tier cabinet view of the bookshelf, offering standing spine rows and cover display; you can search, filter, and sort games there, then pick one to return to the bookshelf.

**Game Scan (游戏扫描, EngineScanner)**:
The process of traversing an authorised directory, deciding the engine type, and producing scan candidates (ScanGame); the result is persisted as the game library.
_Avoid_: import, indexing

**Scan Candidate (扫描候选, ScanGame)**:
A single game record produced by one scan/load: title, directory URI or entry file URI, engine, launch target, and auxiliary fields such as cover/metadata/external module alias/third-party runtime module package name.
_Avoid_: game entry, GameItem

**Launch Target (启动目标, launchTarget)**:
The launch payload interpreted by engine semantics: the automatically detected file path / ROM file name / external module entry file name (e.g. SWF) / the directory sentinel of a manually added PC game / the package name of a manually added Android game; where applicable it can be overridden by the per-game setting "Launch file" (启动文件) (launchFile).
_Avoid_: entry file (when confused with launchFile)

**External Module Alias (外置模块别名, externalModuleAlias)**:
In the JoiPlay external APK engine module system, the internal identifier saved by records of different sub-runtimes or external modules under the same engine (such as `internal.rpgmxp`, Ruffle's `internal.flash`): RPG Maker uses it to choose the sub-runtime; Ren'Py now decides by the per-game version setting, and Ruffle mainly uses it as a scan marker. It does not carry the package name of a third-party APK runtime module (for the latter see "Runtime Module Binding" (运行时模块绑定)).
_Avoid_: module ID, runtime module binding

**File-Type External Entry (文件型外置入口, launchEntryIsFile)**:
The launch form in which an external module game record points to a single entry file rather than a directory (currently Ruffle SWF): scanning uses the entry file URI as the record identity, resolves its parent directory before launch, and then hands it to the module as `folder` + `execFile`.
_Avoid_: single-file game (when confused with a manually added single-file record), directory-type external entry

**Recent Games / Quick Launch (最近游戏 / 快捷启动)**:
The two aggregations on the game library's default home page: recently opened is sorted by open time in reverse order, and quick launch is the at most three games the user pins to the home page. On the tablet layout the recent game covers in the upper row grow gradually as they approach the first position, and the lower row holds three quick launch card slots side by side.
_Avoid_: history, favourites

**Sort Key (排序键, GameSortKeys)**:
The implementation shared by the two title-sorting paths: a lowercased title key plus an optional 【】/[] tag key; the Room precomputed column and the UI in-memory sort share it so that results stay consistent.
_Avoid_: sort mode (when mixed up with the GAME_SORT_* enums)

**Deleted Cleanup (已删清理, cleanupDeletedGame)**:
The cleanup action that removes game library records no longer present on disk after a scan.
_Avoid_: delete, cleanup

**Game Library Facade (游戏库门面, GameLibraryFacade)**:
The game library integration facade split out of EngineScanner: it holds the in-memory caches and revision numbers of games/recent/quick/scan roots and provides synchronous "cache first, persistence queued" writes; EngineScanner keeps only scanning and engine detection.
_Avoid_: Scanner cache, library repository (Repository means the persistence layer)

**Quick Start (快速入门)**:
The feature onboarding guide for first-time users, helping them get familiar with the app's main screens and feature entries.
_Avoid_: welcome page, demo page (Quick Start does not create a separate page)

**Onboarding Coach (教练层)**:
The first-use guide layer overlaid on the real main screen, made up of anchors on the current page's real controls, a focus overlay, connector lines, and a tooltip bubble; it does not replace the main navigation pages, and on completion or skip it only removes the overlay and preserves the main screen state.
_Avoid_: guide page, tutorial page (the coach layer switches with main screen navigation)

## Privacy and Security

**App Lock (应用锁)**:
A process-level launcher lock: after the app goes to the background or the screen turns off, a timer runs by the unlock-delay tier, and returning to the foreground first draws the pattern to unlock; a cold start always requires unlocking. It covers only the main screen and secondary pages, not the engine host process or the running game picture.
_Avoid_: app password, launch password (App Lock is a pattern plus an optional device credential)

**Secure Screen (安全屏幕)**:
Window-level screenshot protection (FLAG_SECURE): the main screen, secondary pages, and all standalone windows set it together when the switch is on or App Lock is active, and the system blanks recent-task snapshots and system screenshots.
_Avoid_: screenshot-blocking switch (the settings page copy may say "Secure screen" (安全屏幕))

**Pattern Credential (图案凭据)**:
The unlock credential of App Lock: the 3×3 point sequence the user draws is salted and hashed in **actual press order** (no shape normalisation, so skipped-point / back-sweep variants are different credentials), and the salt and hash are stored encrypted with Keystore AES/GCM in a separate prefs; the three states absent / readable / present but unreadable are handled distinctly.
_Avoid_: password hash, app lock password

**Privacy Lock Gate (解锁门)**:
The in-process overlay covering the launcher pages while App Lock is active (not a navigation page, no top bar), carrying the pattern pad, quick unlock with the device credential, and the recovery entry for when the credential is unreadable; during the locked period the page stops drawing and leaves the accessibility tree.
_Avoid_: lock screen page, unlock page

**Custom Background Image (自定义背景图)**:
The local image selected in the app settings, laid above the appearance style's own background and below the theme colour particles; it is held by a process-level cache, decoded with sampling budgeted by the screen's long edge and the process heap ratio, and handles EXIF orientation.
_Avoid_: wallpaper, theme background

## Settings System

**App / Engine / Per-Game Three-Level Settings (应用/引擎/单游戏三级设置)**:
Settings are split into three scopes: app settings (AppSettingsStore, global), engine settings (EngineSettingsStore, per engine family), and per-game settings (PerGameSettingsStore, overriding per game); at launch the per-game override takes effect before the global value.
_Avoid_: settings priority, global settings

**Effective Settings Resolution (生效设置解析, EngineSettingsResolver / EffectiveEngineSettings)**:
The single resolution entry for the three-level settings: the Resolver reads the global and per-game overrides from the two Stores, the pure-function layer EffectiveEngineSettings applies the merge rules such as whitelists and kernel fallback, and launch and saves consume only the ResolvedEngineSettings result.
_Avoid_: settings merge, overlay layer

**Engine Settings Kind (引擎设置种类, EngineSettingsKind)**:
The categories of engine global settings (KRKR / ONS / ARTEMIS / RPG_MAKER / TYRANO / RENPY / RUFFLE / SIGLUS / FRAMEBUFFER / FVP / XSYS35 / XSYS4 / ETHORNELL / CMVS / PPSSPP / WINLATOR), each providing parameter items specific to that engine family; the entry is the long "Global engine settings" (全局引擎设置) button at the bottom of the engine page entry popup, and there is no longer a separate engine settings entry page.
_Avoid_: engine settings tab

**Run Mode (运行模式, Winlator Run Mode)**:
The three-state value of the per-game Winlator settings: "Follow global" (跟随全局) (default, uses the global parameters directly), "Follow container" (跟随容器) (uses global as the baseline, clears the six graphics/run parameters, never writes back to the container, and inherits then overrides the container ID/name), and "Custom" (自定义) (overrides with the entered parameters). The mode key is `winlator_mode`; old records are inferred by the 1.61 `null / "" / value` semantics and the saved value then governs (empty string = explicitly not dispatched, different from "not overridden"); saving a mode switch does not delete the values filled in for the other mode. "Use container config" (按容器配置) in a parameter row is a single-item empty-value semantic, not a run mode.
_Avoid_: global/container/custom tiers (easily confused with appearance tiers), follow container configuration (parameter-level copy)

**Nav Style (导航样式)**:
The bottom navigation bar currently offers three tiers: "Classic MD" (formerly "Default" (formerly "Default"), a Material3 navigation bar; under retro glass it is a floating rounded glass bar), "Liquid glass · Classic" (a frosted glass bar, the default style of the three appearance themes; no selected pill, the label shows below the icon, and the selected icon keeps the classic MD bottom-up fill color change; the bar width matches the lens tier and the corner radius follows the app corner radius setting), and "Liquid glass · Lens" (a refracting lens, which must be selected explicitly); when nothing is chosen manually, default, retro glass, and white mist glass all use Liquid glass · Classic. Manual selection takes precedence over the appearance style, and switching appearance does not overwrite the selection; for the side form on tablets/large windows see "Side rail".
_Avoid_: bottom bar appearance, theme, default navigation (renamed to "Classic MD" (经典 MD))

**Appearance Style (外观风格)**:
Shown in the app settings page as "Appearance theme"; the visual style choice has three tiers: "Default" (default), "Retro glass" (formerly "Glass" (glass)), and "White mist glass" (white mist glass); retro glass uses a dark background, translucent frosted glass containers, and a 0.5dp stroke; white mist glass uses a blurred image base, 70% white-silk bright list items, and dark body text; both disable Appearance mode (the hue wheel remains available), with `AppThemeColors.appearanceStyle` / `isGlass` / `isMilkGlass` as the single source of truth.
_Avoid_: glass theme, Theme (when mixed up with nav style/appearance mode)

**Retro Glass (复古玻璃)**:
The second tier of the appearance style (the persisted value is still `glass`, and the display name was renamed from "Glass" (玻璃)): a three-stop vertical black-grey gradient + a white top glow + a theme-colour diagonal ambient light; cards are an 80% dark glass film.
_Avoid_: glass (when appearing alone it means this tier)

**White Mist Glass (白雾玻璃)**:
The third tier of the appearance style (the display name was renamed from "Milk white glass" (乳白玻璃); the persisted value is still `milk_glass`, and internal identifiers such as `MILK_GLASS` / `MilkSurface` are preserved to avoid data migration): a runtime 64dp Gaussian-blurred image base + 38% darkening + a theme-colour ambient light; the default Liquid glass · Classic bottom bar uses bright glass with a light theme tint; page items are 70% white silk (`MilkSurface`, target L≈211), item body text is dark (`TextColor`), and the page top bar/empty state use near-white (`PageTextColor`); popup/drawer panels use the same page base image + 50% white silk (`MilkGlassPanelBackground`), and their items use `DialogItemSurface` (`MilkItemOnPanel` 45% white silk, about L215 after compositing, the same brightness as page items); no 0.5dp glass stroke or shadow is used, and the corner radius still takes the unified app corner radius.
_Avoid_: milk white glass (old display name), Milk glass (old English name)

**Tools Page (工具页)**:
A top-level page in the main navigation, gathering the Kirikiroid2 native interface, unpack/repack, WebDAV save sync, input and gamepad, engine module management, and privacy management settings entries.
_Avoid_: magic tools side rail, tools drawer

**Side Rail (平板侧栏)**:
The side form of the main navigation on tablets or large windows, occupying its own layout width, controlled by the app setting "Tablet side rail" (平板侧边栏) and enabled by default. The rail extends vertically flush with the edge, the navigation items are vertically centred, the two corners facing the content area follow the app corner radius, and the material changes with the appearance style.
_Avoid_: navigation drawer (NavigationDrawer), sidebar (when confused with a drawer)

**Appearance Mode (外观模式, Appearance)**:
The light/dark/follow-system theme choice (shown in the app settings as "Light/dark mode" (深浅色切换)); the effective value has `AppSettingsStore.isDarkEffective()` as its single source of truth. Retro glass fixes dark and white mist glass fixes light content, and both tiers grey out this setting.
_Avoid_: dark mode (when meaning only one of them)

**App Corner Radius (应用圆角)**:
The corner radius value shared by default by cards, items, popups, and drawers, applicable to the default appearance, retro glass, and white mist glass.
_Avoid_: component corner radius, card corner radius (when meaning only one of them)

**Custom Game Card Corner Radius (游戏卡片单独圆角)**:
The independent corner radius shared by the waterfall, grid, and cover flow cards on the games page. This setting is off by default, and when it is off the three card types follow the app corner radius.

**Cards per Row (每行卡片数)**:
The column-count setting shared by "Grid" (网格) and "Waterfall" (瀑布) on the games page, saved separately for narrow and wide screens. "List" (列表) (cover flow) does not use this setting.

**Floating Particles (背景粒子)**:
The decorative graphics on the default appearance style's page background that change colour with the hue wheel, offering "Rising bubbles" (气泡上升) or "Button waterfall" (按键瀑布).
_Avoid_: live wallpaper, particle effects (when meaning only this background)

**Rising Bubbles (气泡上升)**:
A background particle style in which round light dots drift slowly upwards; it is the default option.

**Button Waterfall (按键瀑布)**:
A background particle style in which triangle, circle, square, and cross gamepad button shapes drift downwards.

**Three-Language Support (三语言支持)**:
The three `strings.xml` sets for zh / ja / en are forced to have identical keys and values by tooling (`checkHardcodedUiStrings`), and hard-coding CJK copy in Kotlin sources is forbidden.
_Avoid_: multilingual, internationalisation (this project means exactly the hard three-language consistency)

**Version Options (引擎版本选项)**:
The version dropdown items in the engine settings, provided as an `id → display name` list (auto + concrete versions); the jump page/popup share the same data source to guarantee the same order.
_Avoid_: version list (when confused with popup items)

## Covers

**Cover Source (封面来源)**:
The data sources for obtaining covers (VNDB / 未萌NextMoe / Hikarinagi / Bangumi / Steam / Local / Custom), with a customisable order and source credentials; Hikarinagi, Bangumi, and 未萌NextMoe support web authorisation (Bangumi also supports a personal access token, and 未萌NextMoe directory covers can also be read anonymously without login), while VNDB supports an optional personal access token.
_Avoid_: image source, wallpaper source

**Cover Scraping (封面抓取)**:
The flow that obtains cover metadata for the game library in bulk or on demand; existing manual entry bindings take priority, and only when a binding is missing is it completed from scraping results.
_Avoid_: download cover, cover update

**Manual Binding (手动绑定, Bind Candidate)**:
The action in which the user selects a work from the candidate search results and confirms that it associates covers and a remote entry with the game; it carries the corresponding work identifier and metadata title per source.
_Avoid_: pick cover, replace

**Cover Drill-down (两级封面选择)**:
The flow, for sources where one work has several covers (未萌NextMoe), of first selecting the work in the work candidate list and then choosing from the available covers; for sources that do not support this flow, tapping a candidate binds it directly.
_Avoid_: two-stage selection, multi-image selection

## Play Status

**Entry Binding (条目绑定)**:
The persisted relationship that associates a game library entry with a remote work entry (covering VNDB / Bangumi / Hikarinagi / 未萌NextMoe). A manual binding is explicitly confirmed by the user after searching; a bulk scrape fills it automatically from the first hit only when the corresponding source has no binding yet.
_Avoid_: association, binding (in the general sense of UI control binding)

**Play Status Sync (游玩状态同步)**:
The remote play-status operation the user triggers manually: for all four sources VNDB, Hikarinagi, 未萌NextMoe, and Bangumi it supports reading the remote status back and writing it explicitly (Bangumi reads a single collection back through `GET /v0/users/{username}/collections/{subject_id}`, normalising 404 to "not collected" (未收藏), and handles read 401/403 and the write path separately; entry binding is shared by the four sources).
_Avoid_: progress sync (no site has a per-chapter progress concept), achievement sync

**Cover Cache (封面缓存, CoverImageCache / CoverThumbnailLoader)**:
Stores the obtained cover files and the decoded thumbnails for reuse by game cards.
_Avoid_: image loader (a generic concept, not listed here)

## Saves and Data

**Save Location Resolution (存档位置解析, Save Location)**:
The rule that resolves the game save directory by "engine family + per-game scoped switch + availability fallback" (GameSaveManager.resolveSaveLocation).
_Avoid_: save path

**Mirror-Forced Save (SD 强制镜像存档)**:
Kirikiri games on removable storage have their saves fixed in the app-exclusive SAF mirror directory, the independent save switch does not change the location, and saves placed manually in the game directory must be imported through save management. Here mirror means the SAF mirror directory of the source game files and differs from "Save Mirror (存档镜像, ZIP import/export)", and user-visible copy uses "SAF mirror directory" (SAF 镜像目录) to delimit the context.
_Avoid_: SD card save interop, automatic migration, ZIP save mirror

**Save Mirror (存档镜像)**:
The backup capability that exports / imports the game save directory as a zip (exportToZip / importFromZip), including file-count and size upper-bound protection.
_Avoid_: backup

**Standard Save Format / Tyranor Save Format (标准存档格式 / Tyranor 存档格式, RPG Maker MV/MZ)**:
The two file-name forms of the same save content: the standard format (JoiPlay/PC compatible, `global|config|fileN` + `.rpgsave`/`.rmmzsave`) and the Tyranor format. For MV the Tyranor format is the engine-deterministic hash name `key_<sha256(key)>.bin` (keys such as `RPG File3`); legacy names `RPG FileN.bin` are read first by the engine but still supported. For MZ the keys are pure ASCII (`fileN`), the engine always reads and writes `fileN.bin`, and hash names **must not** be used. The two are byte-identical in content and differ only in file name; the hash-name key space is limited, so an export can be reversed back to the standard name.
_Avoid_: encoding

**Save Format Conversion (存档格式转化, RPG Maker MV/MZ)**:
When MV/MZ launches, if a standard-format save is detected in the **engine-effective save directory** (the independent save switch off means `<game root>/savedata` and on means the app external directory, from the same source as the engine host's resolveSaveDirectory; historical `Savedata/` is also supported), the user is asked and then, by file-name mapping, purely renamed (not re-encoded) to the Tyranor format and written back to the effective directory; if the target already exists it is skipped and not overwritten, the source file is moved into `original/` in its own directory as a record, and hash saves that cannot be reversed keep their original names. Implemented in the app layer only (engine save reads and writes are unchanged).
_Avoid_: transcoding, migration (migration means only a directory location change), hard-coding `<game root>/savedata` (the independent save switch is on by default, and hard-coding would break the feature under the default configuration)

**Save Interop (存档互通)**:
When enabled, MV/MZ saves sync bidirectionally and automatically between "the standard side `<content root>/save`" and "the Tyranor side's effective save directory" (decided by the independent save switch, with detection/conversion/sync all from the same source): once before launch and once on returning to the foreground (after exit the process is force-killed 500ms later with no callback, hence the foreground fallback and the wait for the session process to exit). The standard side accepts both `save` / `Save` spellings (identical slot content counts as an equivalent copy, and inconsistent unselected copies are isolated into `deleted/`); importing an archive strips the outer folder wrapper. Per slot the newer one wins, and when mtime is equal the content hashes must match for it to be skipped; a slot deleted on the Tyranor side moves the corresponding standard-side file into `<standard side>/deleted/`; a missing standard side is re-exported. An app-private sync manifest distinguishes "created" from "deleted", and a corrupt manifest aborts sync (no file is changed). Controlled by a global/per-game switch, off by default.
_Avoid_: backup (different from save mirror)

**Save Version (存档版本)**:
The immutable save content in save sync (WebDAV) that is uniquely identified by the entry's relative path and the content bytes.
_Avoid_: save backup (meaning save mirror), snapshot (in the general sense)

**Pending Save Activation (待处理版本激活)**:
A save version activation the user has explicitly chosen but whose switch result is not yet fully confirmed; it keeps the restore state of that choice so that the user's intent is not lost after an interruption.
_Avoid_: temporary version, unfinished sync

**Save Sync (存档同步, WebDAV)**:
Uploads save versions across devices through WebDAV and pulls only each game's current latest cloud version; the current active save switches only after the user explicitly activates a local version. The external Winlator run protection for YURIS lasts until the user explicitly confirms in save management that the game has exited, and returning to the foreground or recreating the main process is not evidence of exit.
_Avoid_: interop (means only the two sides of MV/MZ on-device), cloud backup, cloud sync (generic)

**Sync Identity (同步身份)**:
The identity rule that associates the same game record on different devices with the same cloud directory; the save management page shows it as "Cloud game identity" (云端游戏标识).
_Avoid_: game ID, cross-device ID

**Cloud Retention (云端保留上限)**:
The global setting value that limits the number of cloud save versions per game in save sync (WebDAV).
_Avoid_: quota, global limit

## Input Remapping

**Input Remap (输入重映射)**:
The unified input component under the engine module `com.core.input`: it normalises input sources such as the virtual pad / physical gamepad / (later) physical keyboard into a canonical key space (keyboard segment = Android keycode, 1000 segment = mouse buttons, 2000 segment = functional actions) and then injects them into the target engine through one `InputSink` per host. Web-based hosts are wired up through `InputRemapController.installWeb`, replacing the original `__touch_pad.js` injection implementation (that asset has been deleted).
_Avoid_: touch pad (the old name, meaning the retired JS implementation), virtual keyboard (use "Virtual pad" (虚拟按键) when meaning the pad layer's appearance)

**Virtual Pad (虚拟按键)**:
The native pad layer overlaid on the game picture (`VirtualPadView`, a custom-drawn View): it renders buttons and direction controls according to the current **pad profile**, and handles hit testing, pressed states, and edit mode (drag / scale / add or remove / rebind / show or hide), with the edit UI also natively implemented (`VirtualPadEditPanel`). Tapping the floating ball toggles visibility and a long press enters editing.
_Avoid_: soft keyboard, IME, game's own buttons

**Pad Profile (按键方案, PadProfile)**:
One virtual pad layout (button list + direction control configuration), stored in `<filesDir>/input/profiles/<id>.json` and shared by in-game editing and the settings page; coordinates are normalised to the full viewport (0..1, with out-of-bounds placement allowed from -0.1..1.1), and `size` is a ratio of the screen's short edge. The profile directory is shared app-wide, so migration output from the old touch pad is named separately as `migrated-<game scope>-*` and pointed to by a per-game override written for that game; `default` is a built-in profile (editable, not deletable).
_Avoid_: layout file, preset (preset is an old implementation term)

**Gamepad Map (手柄映射, GamepadMap)**:
The mapping table from the physical gamepad's 16 logical buttons (A/B/X/Y, START/SELECT, L1/R1, L2/R2, L3/R3, the four D-Pad directions) and the four-direction emulation of the two sticks → multi-key output (which may include mouse buttons), stored in `<filesDir>/input/gamepad_map.json`; stick emulation has a dead zone and hysteresis, and `autoKeep` means "hold while pressed" (press again to release). The host hands events to `InputRouter`, and a hit mapping is consumed.
_Avoid_: controller, JoyKey

**Input Switches (输入开关, input_pad_enabled / input_gamepad_enabled / input_profile_id)**:
The global/per-game setting keys for the virtual pad, gamepad mapping, and profile selection: global values are stored in `tyranor_prefs`, and per-game overrides are stored as same-named fields in the `game_overrides` blob (absent = follow global). The "three-place literal anchoring" applies only to these three **keys** (the 3 `KEY_*` in the engine `InputConfigStore`, `EngineSettingsStore` / `PerGameSettingsStore`, and `GameOverridePartitions`); the migration marker `input_legacy_migrated` is defined only on the app side. The global default of the virtual pad is tiered by engine (MV/MZ on, Tyrano/VN/WebOther off when not explicitly set), and gamepad mapping is on by default for all Web hosts. See `docs/输入重映射与手柄映射方案.md` for details.
_Avoid_: touch settings, button switches

## Archive Unpack / Pack

**Archive Unpack / Pack (拆封包)**:
A standalone tool page in settings (`ui/archive`): it scans the XP3 archives under the selected directory, previews entries as a master/detail list, and unpacks the whole archive into a folder of the same name (a same name is refused, with no automatic renaming); packing compresses the selected directory into a same-named `.xp3` beside it (0 = stored plaintext, 1 to 9 = zlib level). The Rust implementation (`engine/rust`) and the `ArtemisPfsUnpacker` in the Artemis launch chain (launch patch only, pure Kotlin) do not depend on each other.
_Avoid_: unzip (system archive semantics), packaging

**Archive Scan (归档扫描, ArchiveScanner)**:
The recursive XP3 probe of the selected directory tree on the unpack/repack page: decided only by the `.xp3` extension, with upper bounds on depth and count; a real path is preferred (safUriToPath), and on mapping failure it falls back to a DocumentFile traversal.
_Avoid_: game scan (EngineScanner semantics)

**Archive Staging (归档暂存, ArchiveStaging)**:
The bridging mechanism that, when a SAF `content://` cannot be mapped to a real path, copies the input into `cacheDir/archive_staging` as an intermediary and then writes the unpacked output back into the directory tree; stale staging is cleared once at the top of the page.
_Avoid_: cache (generic)

**KSD mode-2 Implicit Decoding (KSD mode-2 隐性解码)**:
When unpacking small XP3 entries it also unwraps the inner Kirikiri KSD mode-2 wrapper (`FE FE 02 FF FE` header) so that exported script text can be edited directly; the krkrsdl3 engine TextStream natively supports that wrapper, so unwrapping or not does not affect running the game, and there is no separate entry.
_Avoid_: KSD unpack feature (no such standalone feature)

## UI Conventions

**Performance Profiler (性能分析器)**:
A single-line floating layer that can be placed at the top or centred at the bottom, showing the input and final display sizes; the filter short names and scale factors sit in proportion bars with fixed colours per category, the default post-stage scaling is shown as a connected grey Resize swatch, and the data refreshes at the selected preset interval; it counts GPU time only, and when GPU measurement is unavailable it keeps the state of having no data.
_Avoid_: debug data (when meaning size and integration-state diagnostics), passing CPU time off as GPU time

**Navigation Item (功能跳转条目, AppNavItem)**:
The unified "feature navigation row" component (left icon + title/summary + right arrow), and hand-built Row/Column assembly is forbidden; page item containers use NavWhite (grey background, white card), and items inside popups pass DialogItemSurface (inverse to the popup background, a bright glass surface under the glass styles).
_Avoid_: ListItem, hand-written item

**Secondary Type Scale (二级字号规范)**:
Item body text uses bodyMedium (small size) and titles use titleMedium Bold (title size); the QuickLaunchCard game name is exempt because it has a background cover and a dark scrim, and uses titleLarge Bold.
_Avoid_: arbitrary font sizes, item using title

**Tab Row (标签栏, SlidingTabRow)**:
The unified component for a horizontal single-select tab bar, supporting both equal-width and content-width horizontal scrolling forms and marking the selected item with a separate background indicator. All appearance styles on the engine page use this component; new tab/category rows must reuse it.
_Avoid_: hand-written indicator, self-assembled TabRow

**Liquid Glass Navigation (液态玻璃导航, LiquidGlassNavigationBar)**:
A rounded navigation form floating above the content that samples the page content for background blur (Android 12+, recording the content layer through backdrop); it is the "Liquid glass · Classic" (液态玻璃 · 经典) tier.
_Avoid_: frosted glass, transparent navigation

**Liquid Glass · Lens (液态玻璃 · 透镜)**:
The third tier of the nav style (formerly "Liquid glass enhanced" (液态玻璃增强)): `ui/common/glass/` holds the **independent implementation** of this style, with three-layer sampling + a refracting lens + press-and-drag, and the optical / motion parameters were tuned from real measurements in this project and then fixed in `GlassBottomBarSpec`; the option is not offered below Android 13, and when that value is read it is normalised to "Liquid glass · Classic" (液态玻璃 · 经典).
_Avoid_: Liquid glass 2.0, enhanced glass

**Floating Button Nav (悬浮按钮导航)**:
A style in which a draggable round liquid glass button unfolds the navigation items along an arc; it is currently disabled for the time being.
_Avoid_: FAB navigation, floating menu

**Main Screen Resident Compositions (主界面常驻组合)**:
The resident host strategy in which the main screen's visible tabs (Home / Games / Engines / Tools / Settings; four pages after "Show home page" (显示首页) is turned off) each keep their composition and list state during switching.
_Avoid_: lazily loaded page, Fragment

**UI Motion (界面动效)**:
One app-wide system of UI visual feedback and transitions, with no optional tiers.
_Avoid_: performance mode, render mode, enhanced / normal tiers (cancelled), animations on / off

**Hint Capsule (提示胶囊)**:
A short in-app hint bar shown centred at the top of the currently available window, falling back to a system hint when there is no available window host.
_Avoid_: notification bar, system notification

**Home Style (首页样式)**:
The two forms of the home page: "Default" (默认) (recently opened + quick launch) and "Web" (网页) (the built-in WebView shows the address the user chose: the presets Kun Gal, Yiqi Meng, Kotori, or a custom one). Switched in the app settings and taking effect immediately; only http/https loads inside the WebView, http(s) downloads go to the system browser, and for main-frame non-http(s) links only whitelisted schemes (mailto/tel etc.) go to the system while the rest are blocked; the Web home page pauses JS and page media when the home page is not in the foreground or the app goes to the background, to avoid background battery drain.
_Avoid_: home page, start page

**Game Sheet Header (档案卡, GameSheetHeader)**:
The unified information header at the top of the game action drawer: the left side shows a 3:4 cover drawn the same way as in the list, and the right side shows, in order, the engine name badge, the game name, and below a dashed divider the play statistics (for built-in engines the cumulative duration / last played / most recent, and for externally run games the last played time plus the note "External run, not timed" (外置运行, 不计时)).
_Avoid_: save card (easily confused with a game save)

## Architecture Conventions

**Three-Layer Architecture (三层架构)**:
The fixed dependency direction of `UI interaction layer (ui) → feature abstraction layer (core) → underlying engine layer (engine)`; core must not depend on Compose components, and engine must not care about app pages.
_Avoid_: flat packages, circular dependencies

**Unified Dialog (统一弹窗, AppAlertDialog)**:
The component that UI dialogs must use (a Material3 AlertDialog wrapper); using the native AlertDialog directly is forbidden.
_Avoid_: AlertDialog, Dialog

**Launch Contract (启动契约, LaunchContract)**:
The single constant source for the App → engine host Intent extras keys and fixed values defined by the engine module; the app-side EngineLauncher and the engine-side host Activity must both reference it, and bare strings are forbidden.
_Avoid_: extras convention, Intent protocol

**Launch Result (启动结果, LaunchResult)**:
The unified sealed result of an engine launch (Success / typed Failure); core provides only the error type, the UI layer maps the localised copy, and exceptional scenarios use a GameSaveException-style protocol with error codes. `Dispatched` from a third-party runtime module only means the Intent has been handed off, not that the game has started or can run.
_Avoid_: error strings, return value copy

**Screen Host (页面宿主, AppScreenActivity / AppScreenScaffold)**:
The screen host shared by secondary pages, unifying the page's language, theme, background, system bars, and exit behaviour.
_Avoid_: BaseActivity, Scaffold shell

**FIFO Persistence Command Queue (FIFO 持久化命令队列)**:
Two serial queues: MainLibraryViewModel's Channel queue serialises the game library commands the UI initiates (scan/delete/search etc.), avoiding disk reads and writes during composition and later commands overwriting earlier ones; GameLibraryRepository.writeScope's single-thread write queue is the only serialisation guarantee point for all persisted writes (including GameLibraryFacade's synchronous facade writes) reaching storage.
_Avoid_: thread pool, async race
