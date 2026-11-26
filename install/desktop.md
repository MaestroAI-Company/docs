---
title: Desktop
description: Run Opera on the desktop, in the browser, or host a Sampler Hub from the desktop app.
---

Opera Desktop brings Maestro to your computer, on Windows, macOS and Linux. It can also host a Sampler Hub for your other devices, and keep your conversations, settings and providers in sync with them.

## Install a release

On a Mac, you can also install Opera from the Mac App Store, see [macOS](#macos). Otherwise, download your build from the [download page](https://maestroai.company/opera#download) or from the [latest Opera release](https://github.com/MaestroAI-Company/opera/releases/latest):

| Platform | File | Install |
|---|---|---|
| Windows x64 | `opera-windows-x86_64-setup.exe` | Run the installer. It installs for your user only, no administrator rights needed. |
| Windows ARM64 | `opera-windows-aarch64-setup.exe` | Same installer, built for Snapdragon and other ARM PCs. |
| macOS (Apple silicon) | `opera-macos-aarch64.dmg` | Open the disk image and drag Opera to **Applications**. |
| Linux x86_64 | `opera-linux-x86_64.AppImage` or `.deb` | Make the AppImage executable and run it, or install the package with `sudo apt install ./opera-linux-x86_64.deb`. |
| Linux arm64 | `opera-linux-aarch64.AppImage` or `.deb` | Same as x86_64. |

:::note
The builds are not signed yet. Windows SmartScreen may ask you to confirm with **More info → Run anyway**, and macOS may need a right-click → **Open** the first time.
:::

If a build is not available for your platform, run Opera in the browser or build it from source.

## macOS

Opera comes in two versions on the Mac, plus the TestFlight beta, which also has the Mac build. Both versions run on Apple silicon. Apple's built-in model needs macOS 26 or newer, see [Models](/docs/guides/models/#built-in-models).

| | Mac App Store | GitHub release (`.dmg`) |
| --- | --- | --- |
| Minimum macOS | 13 | 12 |
| Install | [Opera on the Mac App Store](https://apps.apple.com/app/id6838481351), not available in France yet, see [Users in France](/docs/install/ios/#users-in-france) | `opera-macos-aarch64.dmg` from the [latest release](https://github.com/MaestroAI-Company/opera/releases/latest) |
| Updates | Through the App Store | Opera updates itself, with the **Beta versions** option |
| Assistant overlay | **Not available** | Yes, with a keyboard shortcut and screen selection |
| Sandbox | Yes, as the App Store requires | No |
| Launch at startup and tray icon | Yes | Yes |

:::note
The Mac App Store version has no assistant overlay: it needs a global keyboard shortcut and screen capture, which the App Store sandbox does not allow. To use the overlay on a Mac, install the `.dmg` from GitHub instead.
:::

The two versions do not share their data, so switching from one to the other starts empty. Move your conversations with an encrypted backup or a Sampler Hub, see [Sync and sharing](/docs/guides/sharing/).

## Run from source

You need Node.js and npm. A Rust toolchain is only required for the Tauri desktop shell, which also builds against a [Sampler-Hub](https://github.com/MaestroAI-Company/Sampler-Hub) checkout placed next to the Opera repository.

```bash
npm install
npm start
```

From the Expo dev server you can:

- press `w` to open the web build;
- press `a` for Android.

```bash
npm run web
npm run desktop         # Opera Desktop against the dev server
npm run build:desktop   # installer for the current machine
```

The web build runs in any modern browser. On the web, Opera can use the browser's built-in model, a remote OpenAI-compatible endpoint, or Whisper for local speech recognition.

## Host Sampler Hub from desktop

The desktop app can run a Sampler Hub without a separate installation:

1. Open **Settings → Sampler Hub**.
2. Choose **Host Sampler Hub here**.
3. Pair your phone or browser with the code shown by the app (**Invite someone**).

The hosted hub runs inside Opera and shares its tray icon. Hosting stops with **Stop hosting**.

:::note
In the Mac App Store version, Opera runs in the App Store sandbox. Member MCP servers need an operating system sandbox of their own (see [Tools and MCP](/docs/guides/mcp/#hosted-mcp-servers-on-the-hub)), which the sandboxed app may not be able to provide. This has not been verified, so a hub hosted there may refuse member servers.
:::

This is the quickest way to try sync and shared models. For an always-on hub, install the standalone service instead: [Sampler Hub](/docs/install/hub/).

## Assistant overlay

Opera Desktop can open Maestro over any app, without leaving what you are doing.

:::caution
The assistant overlay is not part of the Mac App Store version. On a Mac, use the `.dmg` from the [GitHub release](#macos). It is available on Windows and Linux, and on Android as the [assistant](/docs/install/android/#set-opera-as-your-assistant).
:::

- **Keyboard shortcut.** Turn on **Keyboard shortcut** in **Settings → Assistant Overlay** and pick the shortcut you like.
- **Tray icon.** Open the assistant from the tray icon. With **Keep running in the background** (in **Settings → General**), closing the window keeps Opera in the tray so the shortcut still works.
- **Pin.** Pin the overlay to keep it on screen while you work.
- **Push to talk.** Talk to Maestro without typing. **Auto-start microphone** opens the microphone as soon as the assistant appears.
- **Screen selection.** Hold **Ctrl** in the overlay and select a part of your screen to send it to Maestro. Opera detects buttons, text and images under the cursor so your selection snaps to them.

:::note
On macOS, allow Opera under **System Settings → Privacy & Security**, in **Screen Recording** and **Input Monitoring**, then restart Opera. Without them, Maestro cannot see your screen or detect Ctrl.
:::

## Start with your computer

Turn on **Launch at startup** in **Settings → General** and Opera starts with your computer and waits in the tray.

## Desktop behaviour

- **Local storage.** The desktop shell uses the same SQLite-backed store as the app. Your data stays in the app's data directory.
- **Local providers.** Ollama and OpenAI-compatible servers are reached over the network you configure. A local server on the same machine is the lowest-latency option.
- **Local AI on your graphics card.** Voice transcription (Whisper), screen element detection and offline voices run natively on the computer's graphics card, up to several times faster than inside the app window. These models free their memory after 5 minutes without use. The Mac App Store version has no screen element detection or screen capture, since they are only built into the GitHub version.
- **Updates.** Opera updates itself from the latest GitHub release (the Mac App Store version updates through the App Store): it shows a notice at the top of **Settings** when a newer version is out, and installing it keeps your data. A `.deb` install cannot replace itself, so Opera opens the release page instead. On the first launch after an update, a **What's new** sheet shows the release notes. Source builds update with `git pull` and a rebuild.
- **Beta versions.** Turn on **Beta versions** in **Settings → General** (not shown in the Mac App Store version) to get new versions of Opera before they reach everyone. Betas are tested less and can contain bugs; back up your conversations first. Turning it off does not go back to a stable version, you stay on the beta until the next stable release.
- **Linux.** The AppImage installs itself on first launch, adds Opera to your applications menu and updates itself. Local AI uses your graphics card through Vulkan.

:::caution
If you use a cloud provider on desktop, the provider receives the conversation content needed to answer. Use a local model or incognito mode when that is not acceptable.
:::
