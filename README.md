# RGeode Launcher

RGeode is a custom Android launcher for **Rick GDPS**, built on the [Geode](https://geode-sdk.org) Android launcher.
It launches the Rick GDPS build of Geometry Dash with the Geode mod loader attached, and comes with the RGDPS
experience baked in.

## Features

- **RGeode branding** — custom app name, launcher icon and main-screen logo.
- **Rick GDPS target** — looks for the game with package id `com.gdpssxx.johnrickgdps`.
- **Rick GDPS download** — when the game isn't installed, the launcher shows a "Download Rick GDPS" button that
  opens <https://rickgdps.xyz/download/android/universal/> instead of the Play Store.
- **Bundled RGDPS index** — the `rgdps.index` mod is pinned and re-installed on every launch.
- **Pre-installed mods** — *Build Flow* (`d050.rgd.buildflow`) and *RGD Versus Mode*
  (`tip7.hutchingd.versusmodergd`) are pre-installed on first run and can then be updated or removed from the
  in-game Geode mod browser.

## Building

Requirements: JDK 17+, Android SDK with platform 37, NDK 30 and CMake.

```bash
./gradlew :app:assembleStandardDebug
```

The APKs are written to `app/build/outputs/apk/standard/debug/`:

- `app-standard-universal-debug.apk` — all ABIs (recommended)
- `app-standard-arm64-v8a-debug.apk` — 64-bit devices
- `app-standard-armeabi-v7a-debug.apk` — 32-bit devices

## Shortcut Links

The launcher supports these links as an escape hatch when the main functionality is impaired (for example,
to prevent an automatic launch after a crash). Open them from a browser URL bar or through ADB.

| Link                                        | Action                                                                   |
|---------------------------------------------|--------------------------------------------------------------------------|
| geode-launcher://main                       | Opens to the main activity, forces the user to explicitly confirm launch |
| geode-launcher://main/launch                | Opens to the game after the launcher is finished checking for updates    |
| geode-launcher://main/launch?safe-mode=true | Opens to the game like before, but with safe mode enabled                |
| geode-launcher://settings                   | Opens the main settings                                                  |
| geode-launcher://developer-settings         | Opens the developer settings                                             |
| geode-launcher://logs                       | Opens the application logs                                               |
| geode-launcher://crashes                    | Opens the crash dumps viewer                                             |

## Releasing

Releases are published with the **Release** workflow (Actions → Release → Run workflow). It builds a signed
release, renames the APKs for the in-app updater, and attaches them to a GitHub Release tagged with the
`versionName` from `app/build.gradle.kts`.

1. Bump `versionName` in `app/build.gradle.kts` and push.
2. Add these repository secrets (Settings → Secrets and variables → Actions):
   - `KEYSTORE_FILE` — base64 of your signing keystore: `base64 -w0 release.keystore`
   - `KEYSTORE_PASSWORD`
   - `KEY_ALIAS`
   - `KEY_PASSWORD`
3. Run the **Release** workflow.

The in-app updater expects these assets on the latest release:

- `RGeode-<version>.apk` — universal, used by 64-bit devices (name must not contain `android32`)
- `RGeode-<version>-android32.apk` — used by 32-bit devices (name must contain `android32`)

All releases must be signed with the **same key**, otherwise Android will reject the update.

## Credits

Based on the [Geode Android Launcher](https://github.com/geode-sdk/android-launcher) by the Geode SDK team.
Rick GDPS branding, index and mods by the RGDPS team. See [LICENSE.txt](LICENSE.txt) for license information.
