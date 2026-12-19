# Convoke Desktop · private remote preview

A Windows and macOS preview based on [maddoxbouldin/Convoke 1.0.22](https://github.com/maddoxbouldin/Convoke/tree/53453d48ad5bce7e9622035fd947cd54db6a453b). This source snapshot omits upstream CI workflows. [iPhone app and Xcode installation](https://github.com/pradvasishta/convoke-ios).

## Downloads

* [Windows x64 portable ZIP](https://github.com/pradvasishta/convoke-desktop/releases/download/windows-1.0.22-preview.1/Convoke-1.0.22-Windows-x64.zip)
* [Apple Silicon Mac DMG](https://github.com/pradvasishta/convoke-desktop/releases/tag/desktop-1.0.22-preview.1)

On Windows, right-click the ZIP and select **Extract All**. Choose a short writable path, open **Convoke-win32-x64** and run **Convoke.exe**. Keep the files together. The portable build stores chats and settings in **Data** beside the executable. Back up this folder before replacing the app. The executable is unsigned and has not been launch-tested on Windows. Verify the ZIP against the release checksum before running.

To build on Windows x64 using Node 24, run npm ci followed by npm run package:windows -- --portable. Cross-builds require matching npm platform dependencies and CONVOKE_WINDOWS_ARCH=x64.

## Run locally

Use Node 24 and npm. From the project root run:

    npm ci
    npm start

The development preview uses a separate data directory. A packaged build uses the regular Convoke data directory. Quit the existing app and back up your chats before switching builds. This preview is not notarized by Apple. Use the source build if macOS blocks the installer.

## Pair a phone

Open **Settings → Remote Control**. Leave desktop permissions off unless you want phone users to approve actions or use project tools. Anyone with the invitation and network access can use the shared workspace. Protect the QR code and link as passwords.

* **Local network** works on trusted Wi-Fi. The iPhone app reads chats only. Traffic is unencrypted. The browser client has different permissions.
* **Internet** creates a temporary Cloudflare Quick Tunnel. Cloudflare can see the HTTPS contents. Wait for the readiness check before scanning. If it fails, check DNS and network restrictions or use another network. The link can change.
* **Tailscale · Private** is optional and experimental. Requires both devices on the same tailnet, MagicDNS, HTTPS certificates, Serve access and an unused port 8443. The desktop uses foreground Tailscale Serve, never Funnel. No router port forwarding is needed. Use **Resume private access** before enabling access to store the session in encrypted OS storage. Convoke restores the link on relaunch with desktop permissions reset. Keep the computer awake, online and Convoke running. If the device name changes, scan again.

Turn on **Allow phone access**. On iPhone scan or paste the invitation, compare the host and confirm. For HTTPS, enable desktop controls during review if you want to send messages. To revoke the workspace link, switch phone access off or use **Disconnect all and replace link**. Per-chat links are separate.

## Verification

Run npm test. On macOS, use a canonical temporary directory (export TMPDIR="$(cd "$TMPDIR" && pwd -P)") and make the installed node-pty spawn-helper executable if npm stripped its executable bit. Build an ad hoc DMG with node scripts/package-macos-installer.cjs.

LAN and simulated private session tests passed. Tailscale was not tested live. Cloudflare failed its HTTPS readiness check on the test network. No push notifications, automatic OS login launch or hosted relay service are included.
