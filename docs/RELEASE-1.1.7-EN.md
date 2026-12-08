# MacRunner 1.1.7 (build 129)

December 8, 2026 · Apple Silicon · macOS 26.5 or later · signed and notarized by Apple · [download](https://github.com/MacRunnerApp/macrunner-app/releases/tag/v1.1.7)

## What's new

### Steam integration fixes

- Fixed: Windows-only games started from Steam closed right after launch ([#8](https://github.com/MacRunnerApp/macrunner-app/issues/8)). When Steam passed the folder inside its app bundle, MacRunner looked for Steam's client library at a wrong path. Thanks to the user who reported it with a log.
- Games started from Steam now get **High resolution (Retina)** by the same rules as games started from the MacRunner library. On a Retina display it turns on automatically, and if the game is also in your MacRunner library, its setting there is used. Before, these games ran at a reduced resolution.

### Library

- **Total playtime** ([#5](https://github.com/MacRunnerApp/macrunner-app/issues/5)): MacRunner counts the time you spend in each game and shows it on the game's card and page.
- **Your own artwork** ([#6](https://github.com/MacRunnerApp/macrunner-app/issues/6)): choose a cover, banner and logo for a game (PNG or JPEG), or go back to the automatic artwork. You can also enter a Steam App ID by hand to load the game's official artwork.
- Automatic covers now use Steam's current store image addresses and also look up games in the GOG catalog.

### Dark Souls III

- MacRunner now keeps a code cache for Dark Souls III, as it does for Elden Ring. In the maintainer's December 7 tests at 3024 × 1964 the game ran at 32 to 37 fps instead of 15 to 20. The GPU is now the limit.

### 64-bit CPU translator

- Fixed a code cache error: code taken from the cache could give wrong results when a game module loaded at a different address than when the cache was built. The cache built by MacRunner 1.1.6 is discarded, so the first launch of a game after the update takes longer.

### Crashes

- When a game crashes, MacRunner no longer starts Wine's debugger.
- If a game crashes while you quit it, MacRunner no longer shows the "game crashed" message. The run log still records the crash.

### Languages

- The interface is fully translated again in all 12 languages: German, Spanish, French, Italian, Japanese, Korean, Polish, Portuguese (Brazil), Turkish and Chinese (Simplified) received the 45 strings added for Steam integration and the new library features.

## Release checks

- **The Steam fixes were checked by automated tests only**, not yet with the real Steam client on build 129. The tests reproduce Steam's folder layout, including the exact path from the report in #8, a trailing slash, a missing setting and a missing library, and check the Retina rules at 2× and 1× display scale and with the player's own choice.
- The maintainer played Elden Ring and Dark Souls III with the build 129 translator on December 7. Elden Ring: the cache built by 1.1.6 was discarded on the first launch; on the second launch 99.6% of the translated code came from the new cache (155,625 of 156,298 code blocks), and the game quit normally.
- The 64-bit translator keeps every option of the MacRunner 1.1.6 translator, and the processor test stand gives the same results as on 1.1.6.
- The published package differs from MacRunner 1.1.6 build 128 only in the app, its resources and the 64-bit translator. Wine, DXMT, the graphics libraries and the 32-bit translator are byte-identical to 1.1.6.

## Known limitations

- Dark Souls III crashes when you quit it, so it can take minutes to close. MacRunner 1.1.5 and 1.1.6 have the same problem.
- In our tests on MacRunner 1.1.6, Dark Souls III closed during startup in 9 of 110 starts. If this happens, start it again. We are working on a fix.
- In Elden Ring and Dark Souls III, where the code cache is on, three translator optimizations are off for now because they do not yet work with cached code: indirect-call inlining, import binding and thunk skipping.
- If Steam first sees a game with a Mac version while Steam is open, quit and reopen Steam before you install it. Otherwise Steam installs the Windows version.
- If you move MacRunner after turning on the Steam setting, open **Settings** and choose **Update** in the Steam section.

How to add games and how to set up Steam integration: [MacRunner 1.1.6 release notes](https://github.com/MacRunnerApp/macrunner-app/releases/tag/v1.1.6).

## Licenses

MacRunner includes third-party components under their own licenses, among them Wine and DXMT (LGPL-2.1) and FEX-Emu (MIT). Their license texts ship inside the app. We provide the source code of the GPL and LGPL components on request: [written offer](../SOURCE_CODE.md). [Credits and component provenance](../CREDITS.md).
