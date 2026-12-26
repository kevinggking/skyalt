<p align="center">
  <a href="https://skydivealternative.com/desktop"><img src="assets/icon.png" width="120" alt="SkyAlt — Desktop companion for Skydive Alternative"></a>
</p>

# SkyAlt Desktop

**SkyAlt** is the free, open-source desktop companion to [Skydive Alternative](https://skydivealternative.com) for macOS, Windows, and Linux. Based on [Opensky](https://github.com/saadkamal/opensky) (MIT License) by Saad Kamal.

Tell SkyAlt what you want by voice or text. It sees your screen in real time, points to buttons, and can guide or act across your desktop apps. Sign in with ChatGPT, bring your own API key (OpenAI, Google Gemini, OpenRouter, DeepSeek, Vercel AI Gateway, or a custom server), or [run a private local model](docs/local.md).

**[Download SkyAlt](https://skydivealternative.com/desktop)** · [GitHub Releases](https://github.com/kevinggking/skyalt/releases) · [Web App (no download, no API key)](https://skydivealternative.com) · [Linux Setup](docs/linux.md) · [Local AI & Voice](docs/local.md)

## Download

Get the latest builds and SHA-256 checksums on [skydivealternative.com/desktop](https://skydivealternative.com/desktop) or [GitHub Releases](https://github.com/kevinggking/skyalt/releases/latest):

| Platform | Download |
| --- | --- |
| macOS (Apple Silicon) | `SkyAlt-<version>-mac-arm64.dmg` · `SkyAlt-<version>-mac-arm64.zip` |
| Windows (x64 & ARM64) | `SkyAlt-<version>-win-x64-Setup.exe` · `SkyAlt-<version>-win-x64.zip` |
| Linux (x64) | `SkyAlt-<version>-linux-x64.AppImage` · `SkyAlt-<version>-linux-x64.tar.gz` |

> **Already using Opensky?** SkyAlt uses its own Bundle ID (`com.skydivealternative.desktop`), data directory, and update feed (`kevinggking/skyalt`). Both apps can be installed side by side without interfering with each other.

## Build from source

Requires Node.js 22.13+ (24 recommended), Git, and a C++ toolchain + CMake if building the bundled local speech/vision servers.

```bash
git clone https://github.com/kevinggking/skyalt.git
cd skyalt
node scripts/check-lockfile.js
npm ci --ignore-scripts
npm start
```

Run formatting & tests:

```bash
npm run check
```

Package for your current platform:

```bash
npm run dist
```

## Automated Releases (GitHub Actions)

Pushing a `v*` tag (e.g. `v1.0.0`) or triggering the **Release SkyAlt** workflow builds macOS (arm64), Windows (x64 + ARM64 servers), and Linux (x64) packages, computes `SHA256SUMS`, and creates a draft GitHub Release.

Configure these repository secrets in **Settings → Secrets and variables → Actions** for macOS signing & notarization:

- `MAC_CERT_P12_BASE64`: Base64-encoded Developer ID Application `.p12` certificate
- `MAC_CERT_PASSWORD`: Password for the `.p12` certificate
- Notarization (choose **App Store Connect API Key** *or* **Apple ID**):
  - API Key (recommended): `APPLE_API_KEY_BASE64` (base64 `.p8`), `APPLE_API_KEY_ID`, `APPLE_API_ISSUER`
  - Or Apple ID: `APPLE_ID`, `APPLE_APP_SPECIFIC_PASSWORD`, `APPLE_TEAM_ID`

## License & Attribution

Licensed under the [MIT License](LICENSE).

Based on [Opensky](https://github.com/saadkamal/opensky) by Saad Kamal and Opensky contributors (MIT License). SkyAlt and Skydive Alternative are not affiliated with OpenAI.
