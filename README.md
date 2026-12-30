<p align="center">
  <img src="assets/macrunner-icon.png" width="128" height="128" alt="MacRunner app icon">
</p>

<h1 align="center">MacRunner</h1>

<p align="center"><strong>Your Windows apps. Your Mac.</strong></p>

<p align="center">A native Mac app. HyperBridge, an x86 → ARM64 engine built on FEX-Emu, for Apple Silicon.</p>

<p align="center">
  <a href="#the-experience">The experience</a> ·
  <a href="HYPERBRIDGE.md">HyperBridge engine</a> ·
  <a href="#tested-games--engines">Tested games &amp; engines</a> ·
  <a href="#progress">Progress</a> ·
  <a href="https://github.com/MacRunnerApp/macrunner-app/issues/1">Vote for the next title</a> ·
  <a href="RELEASE_STATUS.md">Release status</a> ·
  <a href="#contributors--credits">Contributors &amp; credits</a>
</p>

---

MacRunner is built around a simple idea: **choose an app or game, add it to your library, and launch it from one familiar Mac interface.** The application brings together the runtime, graphics components, settings, and diagnostics needed to make that experience possible.

**HyperBridge is MacRunner's CPU engine:** an **x86-64 / x86 → ARM64 engine for Windows software on Apple Silicon**, built on [FEX-Emu](https://github.com/FEX-Emu/FEX) with MacRunner's own patch series. It is licensed under MIT; source for the versions up to the one in MacRunner 1.1.5 is published at [t0b1kent/hyperbridge](https://github.com/t0b1kent/hyperbridge). Wine provides Windows API compatibility, and Metal handles graphics through the relevant translation components. [Explore the engine, its current scope and roadmap →](HYPERBRIDGE.md)

**Current release: [MacRunner 1.1.8](https://github.com/MacRunnerApp/macrunner-app/releases/tag/v1.1.8), build 130, December 28, 2026.** Apple Silicon, macOS 26.5 or later. Signed with Developer ID and notarized by Apple. [Release notes and known issues](docs/RELEASE-1.1.8-EN.md).

MacRunner 1.1.8 improves 64-bit CPU translation and graphics processing, fixes Windows-only Steam games getting stuck on “Launching”, supports the new Steam app cache format, and adds a game preparation window. **Dark Souls III reached approximately 50–60 FPS** on an M1 Pro in tested scenes during development. Steam Play was verified with build 130 on a real client. [Watch the new Dark Souls III gameplay test (M1 Pro, max settings) →](https://youtu.be/q4S_-s4Hp0E)

Previous release, [1.1.7](docs/RELEASE-1.1.7-EN.md), fixes Windows-only games started from **Steam**, which closed right after launch, and gives them High resolution (Retina) by the same rules as the MacRunner library. The library now shows **total playtime** for each game and lets you choose **your own cover, banner and logo**. **Dark Souls III** gets a code cache: in the maintainer's tests it ran at **32 to 37 FPS** at 3024 × 1964 instead of 15 to 20. A code cache error in the 64-bit translator is fixed, and the interface is fully translated again in all 12 languages.

Earlier release, [1.1.6](docs/RELEASE-1.1.6-EN.md), added an optional **Steam integration**: turn on **Settings → Play Windows-only Steam games with MacRunner**, and Steam installs the Windows version of games that have no Mac version and starts them through MacRunner, while games with a Mac version stay native ([step by step](docs/RELEASE-1.1.6-EN.md#play-windows-only-games-from-your-steam-library)). For **Elden Ring** it adds HDR, a code cache that cut world stalls per session from 21 to 8 in our warm-cache test, and crash fixes. **Dark Souls III** no longer crashes when you open its settings with High resolution (Retina) on.

**In development:** Heroes of Might and Magic III Remake (Ubisoft Connect, DirectX 12) already starts and runs in our development build. Graphics flickering is still being fixed, so it is not claimed as supported in the current release.

Earlier, [1.1.5](docs/RELEASE-1.1.5-EN.md): automatic [cnc-ddraw](https://github.com/FunkyFr3sh/cnc-ddraw) (MIT) for older 32-bit DirectDraw games (Might and Magic VII runs, with profiles for VI and VIII), faster 32-bit HyperBridge code paths, Ubisoft Connect hang fixes, and early GPU-query submission in Direct3D 9, which raised a busy Gothic 3 town scene from **51.2 to 66.5 FPS** on an M1 Pro.

### 1.1.8: recorded performance

MacBook Pro M1 Pro, development tests leading to build 130 (scene-specific results):

| Game | Result | Conditions |
|---|---|---|
| Dark Souls III | **50–54 FPS** in the forest; **59–60 FPS** in the starting area | M1 Pro, development builds leading to 1.1.8. Previous freezes and stutters were no longer observed in the tested areas. Results vary by scene and settings. |
| Steam integration | Game launched via Steam Play and exited normally (exit 0) | Build 130, real Steam client; preparation window detected the actual game window. |

### 1.1.7: recorded performance

Maintainer runs, December 7, MacBook Pro M1 Pro, macOS 27.0; Metal HUD; the 64-bit translator of build 129 in a signed test app:

| Game | Result | Conditions |
|---|---|---|
| Dark Souls III | **32 to 37 FPS** at 3024 × 1964 (15 to 20 on 1.1.6) | New code cache; the GPU is now the limit. Closing the game can take minutes. |
| Elden Ring | Second launch took **99.6%** of the translated code from the new code cache | The first launch discarded the cache built by 1.1.6; the game quit normally. |

### 1.1.6: recorded performance

Maintainer runs, December 7, MacBook Pro M1 Pro, macOS 27.0; Metal HUD:

| Game | Result | Conditions |
|---|---|---|
| Elden Ring | **30 to 41 FPS** at 3024 × 1964, no noticeable open-world stalls | Build 127 (same engine as 128 except the screen resolution list); the GPU is the limit. On the build 128 engine, a second launch took 99.5% of the translated code from the code cache. |
| Dark Souls III | **15 to 20 FPS** at 3024 × 1964; settings open without a crash | Build 128 engine, High resolution (Retina) on. At 15 FPS the GPU needs about 19 ms of a 66 ms frame; the rest is CPU-side work, which we are working on. Closing the game can take minutes. |

### 1.1.5: recorded performance

Owner runs, November 26, MacBook Pro M1 Pro, macOS 27.0; Metal HUD log:

| Game | Result | Conditions |
|---|---|---|
| Gothic 3 (GOG), busy town scene with combat | **66.5 FPS** mean; 51.2 with early GPU-query submission turned off | Same build and save, about 5 minutes per run; GPU median 11.3 ms per frame. The scene changes during combat, so expect some variation. |
| Elden Ring | **about 40 FPS** with an external display connected; the game's **60 FPS** cap on the built-in display alone | GPU-limited: 24.5 ms of GPU time per frame at 40 FPS, the same on 1.1.4 and on the 1.1.5 engine. |
| Hollow Knight | Acceptance run of 43 s, no crashes in the log | Build-124 candidate with the same engine as 125; FPS not measured on 1.1.5. |
| Might and Magic VII | Plays with automatic cnc-ddraw | FPS not measured. |

### 1.1.0: recorded performance (earlier build)

Owner recordings, November 4, M1 Pro, macOS 27.0; gameplay HUD sampled every 0.5 s:

| Game | MacRunner mean FPS | Reference |
|---|---:|---|
| Elden Ring, 1920×1200 High | 44.81 | 24.84 — CrossOver Preview 20261015, Rosetta + D3DMetal |
| Hollow Knight 1.5.12620 | 118.66 at 3024×1964 | 119.71 — native Mac at 3024×1898 |

These are individual c32r recordings with different routes and pause durations; HK renders 3.48% more pixels in MacRunner. They are not controlled comparisons of the final signed package. A separate HK GPU comparison at 1280×720, capped at 60 FPS, measured **2.27 ms versus native 2.39 ms** in one scene. [Full tables and methodology](docs/PERFORMANCE-1.1.0-EN.md).

### First launch

On the first game launch after installation, MacRunner prepares the bottle for several minutes. The game compiles shaders during its first few minutes, which can cause stuttering. On the second launch, preparation is complete and cached shaders allow smoother play; new scenes may still compile shaders. For the best frame rates, close demanding background apps and disconnect your second monitor; both remained active in the owner's recordings.


Retina is a per-game toggle. Since 1.1.1, MacRunner selects Retina automatically (for games only since 1.1.4), supports fullscreen display modes and migrates the shader cache between engine versions. Updating the engine may still repeat bottle preparation and some shader compilation.


### DirectX 12 without Rosetta

Elden Ring (DirectX 12) runs on Apple Silicon without Rosetta — our own x86 translator (HyperBridge) and our own DX12 → Metal layer. As far as we know, this is a first: CrossOver Preview (FEX, no Rosetta) does not start Elden Ring. This was checked by the owner; its FEX bottles include only D3D10/11.


A separate [1.0.6-indiana experimental preview](https://github.com/MacRunnerApp/macrunner-app/releases/tag/v1.0.6-indiana) adds Indiana Jones and the Great Circle (GOG) through MoltenVK. Its M1 Pro check reported about 10–12 FPS at minimum settings, with rendering issues and a GPU hang that restarted the macOS session when firing a weapon. Save your work before trying it. It is based on 1.0.6 and is separate from the ordinary releases, including 1.0.9. [Test scope →](TESTED_GAMES.md#indiana-jones--106-indiana-experimental-preview)

## Tested games & engines

**Test Mac:** MacBook Pro · **Apple M1 Pro** (8-core CPU / 14-core GPU) · **32 GB unified memory** · **macOS 27.0**. [Full machine details below.](#development-mac)

**Latest release: [MacRunner 1.1.8](https://github.com/MacRunnerApp/macrunner-app/releases/tag/v1.1.8), build 130 (December 28).** Dark Souls III reached **50–54 FPS in the forest and 59–60 FPS in the starting area** on the M1 Pro during development for this release. The freezes and stutters seen in previous builds were no longer observed in those tested areas. Build 130 also passed a real Steam Play launch and normal exit, and 12 automated engine and launch tests. [Dark Souls III gameplay at maximum graphics settings](https://youtu.be/q4S_-s4Hp0E) · [Release notes](docs/RELEASE-1.1.8-EN.md).

**Historical results:** the Elden Ring performance figures are from 1.1.6 and earlier builds; Gothic 3, Might and Magic VII and Hollow Knight were checked on the 1.1.5 engine. The other rows retain their original test configurations. The final 1.0.8 build reached the main menus of Hollow Knight, ABZU, Divinity: Original Sin — Enhanced Edition, Stardew Valley and Heroes of Might and Magic III in unattended checks; 1.0.9 was accepted on test stands, without replaying games. Heroes of Might and Magic III Remake is still development-only. These observations are not a claim that every title has been retested on 1.1.8. [Exact test configurations →](TESTED_GAMES.md)

| Game | Game engine | Graphics path | Recorded result | FPS | Gameplay video |
| --- | --- | --- | --- | --- | --- |
| **Gothic 3** | Genome (Piranha Bytes) | Direct3D 9 → HyperBridge DX9 → Metal | **Working on 1.1.5** | **66.5** mean in a busy town with combat (51.2 without early GPU-query submission) | [Gameplay / comparison](https://youtu.be/zvbrCFuWwGU) |
| **Might and Magic VII** | In-house, 16-bit DirectDraw | DirectDraw → cnc-ddraw → OpenGL → Metal (Apple driver) | **Working on 1.1.5** | Not measured | — |
| **Heroes of Might and Magic III Remake** | Not recorded | DXMT-based DirectX 12 → Metal | **Starts in a development build**; graphics flicker, not in 1.1.5 | Not measured | — |
| **Hollow Knight** | Unity | DXMT → Metal | **Working**; 1.1.5 acceptance run (43 s) | **118.66** mean at 3024×1964 (1.1.0, November 4); **107–117** at a 120 Hz limit (1.0.3) | — |
| **Divinity: Original Sin — Enhanced Edition** | Divinity Engine | DXMT → Metal | **Working** | **100** | — |
| **Factorio** | Custom engine (Wube) | DXMT → Metal | **Working** | Not measured | — |
| **Vampire Survivors** | Unity (IL2CPP) | DXMT → Metal | **Working** | Not measured | — |
| **Hedon Bloodrite** | GZDoom | OpenGL → Metal (Apple driver) | **Working** | Not measured | — |
| **DOOM 64** | KEX (PC re-release) | OpenGL → Metal (Apple driver) | **Working** | Not measured | — |
| **Ion Fury** | Build / EDuke32 | Software rendering | **Working** | Not measured | — |
| **Dome Keeper** | Godot | OpenGL → Metal (Apple driver) | **Working** | Not measured | — |
| **WRATH: Aeon of Ruin** | DarkPlaces (Quake-derived) | OpenGL → Metal (Apple driver) | **Working** | Not measured | — |
| **Elden Ring** | FromSoftware in-house engine | DXMT-based DirectX 12 → Metal | **Working on 1.1.6**, with HDR and a code cache | **30–41** at 3024×1964 (1.1.6, GPU-limited); **about 40** with an external display, **60** (game cap) on the built-in display (1.1.5); **44.81** mean at 1920×1200 High (1.1.0) | [Earlier gameplay (1.1)](https://youtu.be/jsZmXRHxcSY) |
| **Dark Souls III** | FromSoftware in-house engine | DXMT → Metal (Direct3D 11) | **Working in tests for 1.1.8**; previous freezes and stutters not observed in the tested areas | **50–54** (forest), **59–60** (starting area) on the 1.1.8 development builds; **32–37** at 3024×1964 on 1.1.7; **15–20** on 1.1.6 | [1.1.8 gameplay (maximum settings)](https://youtu.be/q4S_-s4Hp0E) |
| **Indiana Jones and the Great Circle** | MachineGames Motor (id Tech-based) | Vulkan → MoltenVK → Metal | **Experimental preview ([1.0.6-indiana](https://github.com/MacRunnerApp/macrunner-app/releases/tag/v1.0.6-indiana)): played in a level** | **about 10–12** at minimum settings | [Experimental preview](https://youtu.be/ZiSB1zQ-kuo) |

**OpenGL → Metal** means the game uses OpenGL through Wine and Apple's Metal-backed OpenGL driver on the test Mac. This is a separate path from DXMT and D3DMetal. [How to read the graphics paths →](TESTED_GAMES.md#reading-the-graphics-paths)

**Working** means gameplay works in the tested configuration. **Indiana Jones and the Great Circle** is listed from the separate experimental 1.0.6-indiana preview (October 1, M1 Pro): launched from MacRunner and played in a level at about 10–12 FPS on minimum settings; ray tracing does not work, split frames and sky artifacts remain, and firing a weapon hung the GPU — [details and limits](TESTED_GAMES.md#indiana-jones--106-indiana-experimental-preview). Hollow Knight was checked on MacRunner 1.0.3 with HyperBridge engine 0015 on September 29; the other rows record checks of specific development configurations. **[Test dates, verified functions and remaining issues →](TESTED_GAMES.md)**

**The 1.1.8 Dark Souls III FPS values** come from scene-specific M1 Pro development tests recorded for the December 28 release ([conditions above](#118-recorded-performance)). **The 1.1.6 FPS values for Elden Ring and Dark Souls III** come from the maintainer's December 7 runs with the Metal HUD ([conditions above](#116-recorded-performance)). **The 1.1.5 FPS values for Gothic 3 and Elden Ring** come from the owner's November 26 runs with the Metal HUD log ([conditions above](#115-recorded-performance)). Hollow Knight's 1.0.3 FPS was measured on September 29, 2026 (1280×720, V-Sync on, King's Pass, Metal HUD log; [details](TESTED_GAMES.md#macrunner-103--hyperbridge-engine-0015)). **The remaining earlier FPS values are maintainer-reported gameplay observations on the test Mac**, reported on September 24, 2026; resolution, graphics settings, scene and sample duration have not yet been recorded for them. “Not measured” means a result is still pending, not zero FPS.

**Other dated observations, not gameplay-verified:** on 1.0.8 (October 5), ABZU, Stardew Valley and the 32-bit Heroes of Might and Magic III reach their main menus, and Heroes III's music plays. [What was and was not checked →](TESTED_GAMES.md#macrunner-108--october-5-checks)

**Why these games?** Together they exercise Unity, Godot, custom engines and Doom/Build/Quake-derived technology, across Direct3D 11, Direct3D 12, OpenGL and software rendering. This variety helps find issues shared by different kinds of games. Results remain title-specific. [Game engines and test coverage →](TESTED_GAMES.md#game-engines--test-coverage)

## Contributors & credits

| Person, tool or project | Role |
| --- | --- |
| **[t0b1kent](https://github.com/t0b1kent)** | Project creator and maintainer |
| **Jev** | Special thanks |
| **Claude · Anthropic** | AI assistance during development |
| **Codex · OpenAI** | AI assistance during development, review and validation |
| **Wine contributors** | Windows API compatibility |
| **HyperBridge** | MacRunner's CPU engine: FEX-Emu with MacRunner's patch series ([source](https://github.com/t0b1kent/hyperbridge)) |
| **FEX-Emu contributors** | The x86 → ARM64 emulator HyperBridge is built on |
| **DXMT contributors** | Direct3D 10/11 translation to Metal |
| **MacRunner DirectX 12 development** | DXMT-based DirectX 12 → Metal integration, shader and runtime work; [Elden Ring gameplay confirmed by the maintainer](TESTED_GAMES.md#elden-ring--tested--working) |
| **Apple Metal, Swift and SwiftUI teams** | Native graphics and application foundations |
| **All other upstream authors and maintainers** | [Dependency acknowledgements, component provenance and earlier runtime credits](CREDITS.md) |

These credits recognise people, development tools and upstream projects. GitHub's sidebar separately lists authors of commits to this public presentation repository. Acknowledgements do not imply affiliation or endorsement.

## The experience

| 1 · Choose | 2 · Add | 3 · Launch |
| --- | --- | --- |
| Pick the Windows app or game you want to use. | Keep your games and apps together in one library. | Start it from the app and follow its status in one place. |

### Made to feel at home on macOS

- **A native interface.** Built with SwiftUI, with a library, settings, and diagnostic tools inside a regular Mac app.
- **One place for your software.** Find your games and apps together in your MacRunner library.
- **A complete bundle.** The app, the Windows runtime, the HyperBridge engine and the graphics components ship together.
- **Updates designed to stay in sync.** The update system is being prepared to deliver that complete bundle through MacRunner.
- **12 interface languages.** Localization resources are included and checked for consistency.

## Progress

| Milestone | What it means |
| --- | --- |
| **HyperBridge engine in 1.0.9** | FEX-Emu `fd141ed6d` with MacRunner's patch series: 87 patches for the 64-bit translator, public in the [HyperBridge repository](https://github.com/t0b1kent/hyperbridge) and shipped in the release's source archive. This build was compiled on our own Mac; rebuilding it from the public repositories on a clean cloud machine is in progress (for 1.0.8 both translator modules had been rebuilt there and matched byte for byte). The loop comparison on the HyperBridge page is measured on this package. |
| **Native Mac app** | Release 1.1.8, build 130 (December 28): signed with Developer ID, notarized by Apple, with in-app updates, improved Steam integration, game preparation window, total playtime and custom game artwork. [Release notes](docs/RELEASE-1.1.8-EN.md). |
| **Compatibility fixes since 1.0.3** | 1.0.4 fixes a Wine-server mapping failure; 1.0.5 exposes crypto CPU features and fixes L3 reporting and executable loading; 1.0.6 updates exception handling, the x18 transition path and Hedon's graphics profile; 1.0.7 adds notarization, the 32-bit runtime and .NET 6 startup; 1.0.8 enables hardware memory ordering and faster startup defaults, fixes sound in two titles and lets the app start 32-bit programs; 1.0.9 makes integer division and scalar SSE arithmetic faster in the 64-bit translator and unaligned `lock` operations exact. [Release details →](RELEASE_STATUS.md) |
| **Automated application checks** | Launch status, installation, localization, packaging and update coordination are covered by passing checks. |
| **45,998 shaders** | The separate DirectX 12 development path passes native loading and parsing/reflection checks for this shader corpus. |
| **27 targeted GPU frames** | Geometry-shader tests pass, including indexed drawing. These are controlled tests, not full game validation. |

### Current focus: game checks and graphics

**Game checks on HyperBridge.** MacRunner 1.1.8 (December 28, build 130) is the current release. Dark Souls III performance and stuttering improvements have been observed in the tested scenes, and a Windows-only game launched and exited normally from the real Steam client. Historical stand and game checks retain their original configurations. Startup, gameplay, saving and clean exit require title-specific checks. Engine performance work is tracked on the [HyperBridge page](https://github.com/t0b1kent/hyperbridge).

**Next game focus: Monster Hunter Wilds.** Development is underway on Capcom's RE ENGINE; that work may also benefit Dragon's Dogma 2 and Devil May Cry 5, but each title needs its own validation. Indiana Jones and the Great Circle remains on hold. Elden Ring's earlier DirectX 12 gameplay and performance results retain their recorded scope; ray tracing remains experimental, not released. [Development update →](https://github.com/MacRunnerApp/macrunner-app/issues/1#issuecomment-8133746750)

**Windows x64 remains the main focus; 32-bit is experimental.** Since 1.0.8 the app can start 32-bit programs: Heroes of Might and Magic III reaches its main menu with music. Gameplay and wider 32-bit compatibility are not established, and x87 floating-point code is still slow. Native Windows ARM64 application support requires separate Wine validation. [Host and Windows architectures →](HYPERBRIDGE.md#host-and-windows-architectures)

**Signing and speed:** since 1.0.7 the app is signed with a Developer ID and notarized by Apple. 1.0.8 (October 5) uses the processor's hardware x86 memory-ordering mode by default: in Hollow Knight's menu the game used 23% less CPU time per frame than under 1.0.7 (alternating runs; run-to-run spread 0.9%). The frame rate there was already at the display's 120 Hz limit, so the gain is headroom rather than a higher number. 1.0.9 (October 7) shortens the translated code for integer division, read-modify-write instructions and scalar SSE arithmetic: in micro-loops `div` takes 0.92 ns instead of 2.09 ns, `idiv` 0.81 ns instead of 1.96 ns and an `addss` chain 0.94 ns instead of 1.57 ns (five alternating runs of both packages, fastest of each; the other 18 loops are unchanged). Its effect on game frame times has not been measured.

## How we test

Three offline stands help check a candidate before a game run. As of October 2, the CPU stand has checked 500,595 of 540,861 saved states from five titles; the 32-bit stand's first stage uses 616 states from four titles at two address-space bases; the graphics stand replays selected Direct3D 11 frames without Wine. On the final 1.0.8 build (October 5), the CPU stand again checked 500,595 states with no new mismatches. They expose specific defects and reference gaps, and do not certify whole-game compatibility or FPS. [Results, controls and coverage limits →](RELEASE_STATUS.md#how-we-test)

## How it works

**Architecture of the MacRunner 1.0.9 preview (October 7):**

| Part of a Windows program | Path to your Mac |
| --- | --- |
| CPU instructions | Windows x86-64 (and, experimentally, 32-bit x86) → HyperBridge → ARM64 instructions on Apple Silicon |
| Windows system calls and APIs | Wine → macOS |
| Direct3D 10/11 graphics | DXMT → Metal → Apple GPU |
| DirectX 12 graphics development | MacRunner's DXMT-based DirectX 12 path → Metal → Apple GPU |

HyperBridge handles **CPU translation**; Wine and the graphics components perform different jobs. **Metal is the native graphics backend.** Windows APIs, CPU instructions, and shaders still need translation. The separate DirectX 12 development path is not included in the current preview bundle. [Engine boundaries and integration status →](HYPERBRIDGE.md)

## Availability

MacRunner is intended for **Macs with Apple Silicon**. The current [MacRunner 1.1.8](https://github.com/MacRunnerApp/macrunner-app/releases/tag/v1.1.8) release (build 130) declares **macOS 26.5** as its minimum; our checks ran on **macOS 27.0**, and a broader macOS range has not been validated. The app is notarized, so it opens on Macs with standard security settings.

**HyperBridge is licensed under MIT.** Source for the versions up to the one in MacRunner 1.1.5 is published at [t0b1kent/hyperbridge](https://github.com/t0b1kent/hyperbridge); later builds ship in binary form. This repository contains the project presentation, [engine license information](HYPERBRIDGE_LICENSE.md), progress reports and the app's [releases](https://github.com/MacRunnerApp/macrunner-app/releases); the application source is not published here. MacRunner 1.1.8 is Developer ID-signed and notarized by Apple. Source code of the GPL and LGPL components in MacRunner, such as Wine and DXMT, is available on request: [written offer](SOURCE_CODE.md).

Next: engine speed (calls and returns, ordinary arithmetic, a persistent translation cache), shorter startup, then title-by-title work and real update delivery. [HyperBridge →](https://github.com/t0b1kent/hyperbridge) · [App release status →](RELEASE_STATUS.md)

## Help choose what's next

Help choose which **games and apps to validate and optimize on HyperBridge next**: add a 👍 reaction to an existing title, or suggest one title per comment. Monster Hunter Wilds is the next development priority.

**[Vote or suggest a title →](https://github.com/MacRunnerApp/macrunner-app/issues/1)**

A vote guides priorities; it is not a promise of compatibility or a release date.

## Development Mac

The current primary development and test machine is:

| | |
| --- | --- |
| Mac | MacBook Pro |
| Chip | Apple M1 Pro |
| CPU | 8 cores · 6 performance + 2 efficiency |
| GPU | 14 cores |
| Unified memory | 32 GB |
| Operating system | macOS 27.0.1 · build 26A434 (October 2); September 29 benchmarks used 27.0 · 26A428 |

This is the machine used for current development, not a minimum specification or certification of other Macs.

## Built with a lot of help

MacRunner develops **HyperBridge**, built on **FEX-Emu**, alongside its integration with **Wine, DXMT and Metal**. Supporting libraries and earlier development foundations are acknowledged in the full credits. Development has been assisted by **Claude** and **Codex**. Special thanks to **Jev**.

We want the people and projects behind this work to be visible. [Meet the foundations and acknowledgements →](CREDITS.md)

---

<p align="center"><sub>HyperBridge engine (FEX-Emu based, MIT) · MacRunner 1.1.8, build 130 · Updated December 30, 2026</sub></p>
