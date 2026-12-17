<div align="center">
  <img src="docs/assets/trimmeur-icon.svg" width="140" height="140" alt="Trimmeur scissor icon" />
  <h1>Trimmeur</h1>
  <p>A tiny macOS menu-bar agent for pasting clipboard text without indentation.</p>
</div>

<p align="center"><img src="docs/assets/preferences.png" width="480" alt="Trimmeur preferences window"></p>

The default global shortcut for **Paste Trimmed** is `Option-Command-T`. You can change it in `Preferences...` from the menu-bar icon. The app reads the current text clipboard, removes leading spaces and tabs from every line, temporarily places the trimmed text on the pasteboard, sends `Command-V`, and then restores the original pasteboard contents.

Use `Shift-Option-Command-T` or choose **Paste Without Line Breaks** from the menu-bar icon to remove all line breaks, including Windows and Unicode line endings. It joins the lines without inserting spaces and collapses ordinary spaces on both sides of a removed line break to a single space. It preserves other whitespace and restores the original clipboard after pasting. You can change the shortcut in `Preferences...`.

Choose **Paste Lowercase** to paste clipboard text in lowercase, preserving spaces, indentation, and line breaks. It restores the original clipboard after pasting. No shortcut is assigned by default; you can assign one in `Preferences...` and clear it again there.

The clipboard actions below the divider update the clipboard directly:

- **Trim Clipboard** removes leading spaces and tabs from every line.
- **Trim Clipboard and Remove Line Breaks** also joins the trimmed lines without inserting spaces.

Both leave the result on the clipboard as plain text for your next paste. They do not paste into the active app or require Accessibility permission.

`Preferences...` also includes a `Start on login` toggle.

## Permissions

Trimmeur needs macOS **Accessibility** permission to send the paste keystroke to the currently active app.

The first time you use a paste action, macOS will prompt for the permission. You can also open the prompt from the menu-bar icon: `Request Accessibility Permission...`.

## Development

Run tests:

```bash
./scripts/test.sh
```

Build a local debug app:

```bash
./scripts/build.sh debug
open "dist/debug/Trimmeur.app"
```

The build script always runs the test suite before building.

Debug builds start at `1.0` and always include the number of commits since the latest `v*` tag. For example, 15 commits after `v1.0` builds as `1.0-15`.

The app menu displays the bundle version in the quit item, for example `Quit Trimmeur 1.0` in production and `Quit Trimmeur 1.0-15` in debug builds.

## Production Build

Production builds use the Release configuration, build universal binaries by default, Developer ID sign the app, notarize it, staple the app, and produce a zip archive.

Before your first production build, use `xcrun notarytool store-credentials` to save your notarization credentials in Keychain. Set `NOTARY_PROFILE` to the profile name you chose and `CODESIGN_IDENTITY` to your Developer ID Application signing identity.

Keep your Apple Developer Program agreements current. The build script checks notarization access before building.

Run a signed and notarized production build:

```bash
VERSION=1.0 ./scripts/build.sh prod
```

Other build options:

- `BUNDLE_ID=com.example.trimmeur`
- `BUILD_ARCHS="arm64 x86_64"`

Artifacts:

- Debug app: `dist/debug/Trimmeur.app`
- Production app: `dist/prod/Trimmeur.app`
- Production zip: `dist/prod/trimmeur-<version>.zip`

## GitHub Release

Every release must create a matching git tag. Use the release script so the tag, production build, and GitHub release asset stay in sync:

```bash
scripts/release_github.sh 1.0
```

The script requires a clean worktree, builds `dist/prod/trimmeur-1.0.zip`, creates and pushes `v1.0`, and uploads the zip to GitHub Releases as the precompiled macOS app.

## Project Layout

- `Sources/TrimmeurCore`: testable text trimming logic
- `Sources/TrimmeurMacOS`: AppKit menu-bar agent, hotkey registration, paste behavior
- `Tests/TrimmeurCoreTests`: unit tests
- `scripts/test.sh`: test runner
- `scripts/build.sh`: debug/prod app build, signing, notarization
- `scripts/generate_icon.sh`: scissor app icon generation
