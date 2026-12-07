# MacRunner 1.1.6 (build 128)

December 7, 2026 · Apple Silicon · macOS 26.5 or later · signed and notarized by Apple · [download](https://github.com/MacRunnerApp/macrunner-app/releases/tag/v1.1.6)

## What's new

### Build 128 replaces build 126

- Build 126 was available for about an hour on December 7. Its 64-bit CPU translator was missing the speed optimizations added in MacRunner 1.1.5.
- Build 128 restores those optimizations, keeps the new Elden Ring code cache and fixes a Dark Souls III crash. If you installed build 126, update to build 128. MacRunner offers the update automatically.

### Steam integration (optional)

- New setting: **Settings → Play Windows-only Steam games with MacRunner**. Steam then installs the Windows version of games that have no Mac version and starts them through MacRunner. Games with a Mac version stay native. See **How to use** below.
- A small background helper restores the setting if a Steam update removes it. macOS shows a one-time "App Background Activity" notice for it.

### Elden Ring

- HDR: MacRunner presents an AMD GPU to the game, so its HDR option is available.
- Fewer stalls in the open world: HyperBridge now keeps a code cache for Elden Ring. In our warm-cache test, world stalls per session went from 21 to 8, and their total time went from 1.3 s to 0.54 s. Average frame rate did not change.
- Fixed a crash at `0x142120B19`: 4 of 4 test runs crashed before the fix, 0 of 8 after.
- Fixed a crash when quitting Elden Ring after changing the resolution.
- The in-game resolution list now includes the native resolution, half of native, and modes that fit below the notch.
- The numbers in this section were measured on build 126. Build 128 contains the same Elden Ring changes.

### Dark Souls III

- Fixed a crash when you open the game's settings while **High resolution (Retina)** is on. With the setting on, MacRunner offered the game more than 32 screen resolutions, and the game's resolution menu holds 32. MacRunner now offers a shorter list of 21 that keeps the native resolution, half of native, the modes below the notch, and the common 16:9 and 16:10 sizes.

### All games

- The mouse cursor keeps its normal size on Retina displays.
- Updated the Direct3D 12 and Metal translation layers.

## How to use

### Play a Windows game you already have

1. Open MacRunner and choose **Add game**.
2. Drop the game's Windows `.exe` file into the window, or browse to it.
3. Press **Play**. Turn on **High resolution (Retina)** for a game to play it at the full resolution of your display.

### Play Windows-only games from your Steam library

1. Install Steam for Mac. Open it once, sign in, let it finish loading, then quit Steam.
2. In MacRunner, open **Settings** and turn on **Play Windows-only Steam games with MacRunner**. If Steam is still open, MacRunner offers to quit it.
3. Open Steam. Games that have no Mac version can now be installed. Install one and press **Play**: Steam starts it through MacRunner. MacRunner does not need to be open.
4. Games that have a Mac version still install and run as Mac games.
5. To turn this off, quit Steam and turn the setting off. Windows-only games you installed this way stay on disk with their saves, but Steam cannot start them until you turn the setting back on.

## Release checks

- The maintainer played Dark Souls III on the build 128 engine with High resolution (Retina) on and opened its settings: no crash, the game ran at 3024 × 1964. Before the fix, the game crashed in 4 of 4 tries, also in MacRunner 1.1.5.
- The maintainer played Elden Ring on build 127 on an M1 Pro on December 7: no noticeable stalls in the open world, 30 to 41 fps at 3024 × 1964. The GPU is the limit. Build 128 differs from build 127 only in the screen resolution list. On the build 128 engine, the maintainer also started Elden Ring a second time with High resolution (Retina) on: it ran at 3024 × 1964 and quit normally, and 99.5% of the translated code came from the code cache (152,853 of 153,692 code blocks).
- We checked that the 64-bit translator still supports every option of the MacRunner 1.1.5 translator, and ran the code cache test suite on it.
- Steam integration was checked on build 126 on the real Steam client with Windows-only games and with games that have a Mac version. Builds 127 and 128 change only the 64-bit CPU translator and the screen resolution list.
- The published package differs from the tested one only in the build number and the signature. The engine is byte-identical.

## Known limitations

- In Elden Ring, where the code cache is on, three of the 1.1.5 translator optimizations are off for now because they do not yet work with cached code: indirect-call inlining, import binding and thunk skipping.
- Dark Souls III crashes when you quit it, so it can take minutes to close. MacRunner 1.1.5 has the same problem. We are working on a fix.
- If Steam first sees a game with a Mac version while Steam is open, quit and reopen Steam before you install it. Otherwise Steam installs the Windows version.
- If you move MacRunner after turning on the Steam setting, open **Settings** and choose **Update** in the Steam section.

## Source code

Source code for this release is being published under the tag `v1.1.6` in [macrunner-app](https://github.com/MacRunnerApp/macrunner-app), [hyperbridge](https://github.com/t0b1kent/hyperbridge) (based on FEX-Emu), [dxmt](https://github.com/t0b1kent/dxmt) and [macrunner-wine](https://github.com/t0b1kent/macrunner-wine). This section will be updated with direct links.
