# Hermes Desktop for Intel macOS (Unofficial)

Community-built Intel (`x86_64`) macOS packages for
[Hermes Agent](https://github.com/NousResearch/hermes-agent).

> This repository is not affiliated with Nous Research. Packages are built
> from official stable Hermes Agent Release tags, but they are not signed or
> notarized by Apple.

## Download

Download the newest DMG or ZIP from the
[Latest Release](https://github.com/evencj11/hermes-agent-desktop-intel-mac-rebuild/releases/latest).

Each automated Release includes:

- `Hermes-<official-version>-mac-x64.dmg`
- `Hermes-<official-version>-mac-x64.zip`
- `SHA256SUMS.txt`

## Updating

**Use the x64 DMG from this repository's [Latest Release](https://github.com/evencj11/hermes-agent-desktop-intel-mac-rebuild/releases/latest) to update manually.** The in-app updater is not supported for these unsigned community builds.

1. Check the new release's minimum macOS version before replacing your working app.
   If your installed macOS is below that requirement, keep your current working version.
2. Download the x64 DMG and verify it against `SHA256SUMS.txt`.
3. Back up your Hermes data and settings separately, then quit Hermes Desktop.
4. Keep a copy of the previous `Hermes.app` and replace only the application with
   the one from the new DMG. Do not delete your agent data.
5. Confirm the new app opens and connects to your existing agent before removing
   the old app copy.

Updating a separately installed Hermes Agent backend is a different operation.

## Compatibility

- Intel Mac (`x86_64`).
- **Intel v1.0.0 requires macOS 13 (Ventura) or later.** macOS 12 (Monterey) is not supported by this build.

The minimum macOS version can vary by release. Check the upstream build
configuration for the matching release tag. For example, the
[v1.0.0 build configuration](https://github.com/NousResearch/hermes-agent/blob/v1.0.0/apps/desktop/electron-builder.config.cjs#L174-L175)
sets the minimum to macOS 13.0. Automated builds and validation run on GitHub's
macOS 15 Intel runner; this does not verify that the app launches on Ventura.

## Gatekeeper Notice

These community packages are **not signed or notarized by Apple**, so macOS may
block the first launch. Right-click `Hermes.app`, choose **Open**, and confirm
the prompt.

Only if you trust the downloaded package, you can alternatively run:

```bash
xattr -dr com.apple.quarantine /Applications/Hermes.app
```

Verify the download against `SHA256SUMS.txt` before bypassing Gatekeeper.

## How Releases Are Built

The GitHub Actions workflow checks every six hours for the latest stable
[official Hermes Agent Release](https://github.com/NousResearch/hermes-agent/releases).
When it finds a new version, it:

1. Checks out the exact official Release tag from `NousResearch/hermes-agent`.
2. Builds the Electron desktop app for `x86_64` on an Intel macOS runner.
3. Verifies the app and native Node modules are Intel binaries.
4. Verifies the DMG and publishes versioned assets with SHA-256 checksums.

This repository intentionally does not vendor the upstream Hermes Agent source
tree. Browse or audit the complete source in the
[official repository](https://github.com/NousResearch/hermes-agent).

## License

Hermes Agent is distributed under the MIT License. See [LICENSE](LICENSE).
