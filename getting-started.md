---
title: Getting started
description: Install Opera, choose a model and have your first private conversation.
---

Opera is a privacy-first AI assistant. You can run a model on the device itself, connect your own Ollama server, or use any OpenAI-compatible endpoint. There is no account, and nothing leaves your device unless you choose an online model, cloud sync or web search.

## What you need

- An Android phone or tablet, an iPhone or iPad, a desktop computer, or a modern browser.
- For on-device models: enough free storage and memory for the model file you want to run.
- For Ollama or another local server: the server running on a machine Opera can reach.
- For an online provider: an API key from that provider.

:::note
Opera is in beta. Features and screens may change between builds, especially around the hub and on-device models.
:::

## Install Opera

| Platform | Where to start |
| --- | --- |
| Android | [Join the beta or build a dev client](/docs/install/android/) |
| iPhone and iPad | [Get it on the App Store or join the TestFlight beta](/docs/install/ios/) (in France, [use TestFlight](/docs/install/ios/#users-in-france)) |
| Desktop (Windows, macOS, Linux) | [Download a release, get it on the Mac App Store or build from source](/docs/install/desktop/) (in France, [use TestFlight for the Mac App Store build](/docs/install/ios/#users-in-france)) |
| Browser | Open the web build from the Opera site, or run it locally with `npm run web` |
| Your own server | [Install Sampler Hub](/docs/install/hub/) for sync and shared models |

## First run

1. **Choose a provider.** Pick a built-in model, an on-device model, Ollama, or an OpenAI-compatible endpoint.
2. **Download a model if needed.** On-device models are stored locally and survive app updates. You can remove them later from settings.
3. **Grant only the permissions you want.** Camera, microphone, contacts, calendar and screen access are optional and can be toggled individually.
4. **Send a message.** Ask a question, attach a PDF, or use the microphone.

On Android, you can set Opera as the default assistant to replace Google Assistant. This is optional and can be reversed at any time.

## Make it yours

- **Personality.** In **Settings → Maestro**, the personality card describes how Maestro talks as one sentence: its mood, its tone (casual, natural or formal) and how detailed its answers are. Tap **Edit** to pick each word. The choice is added to Maestro's instructions.
- **Top bar.** The toggle in the top bar switches between your chat and the Sampler Hub page, and the incognito button starts a conversation that is never saved.
- **Share to Opera.** On Android and iOS, share text or files from any app straight into the message box.

## Availability by platform

Not every feature exists on every platform. Opera on the Mac App Store is sandboxed, so it differs from the `.dmg` build of the GitHub release.

| Feature | Android | iOS / iPadOS | macOS (App Store) | macOS (GitHub) | Windows | Linux | Web |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Built-in model | Yes (Gemini Nano) | Yes (Apple, iOS 26+) | Yes (Apple, macOS 26+) | Yes (Apple, macOS 26+) | No | No | Yes (Chrome) |
| On-device `.litertlm` models | Yes | Yes | No | No | No | No | No |
| Ollama, OpenAI-compatible endpoints | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| Pair with a Sampler Hub | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| Host a Sampler Hub in the app | No | No | Yes | Yes | Yes | Yes | No |
| Web search, page fetch, read image | Yes | Yes | Yes | Yes | Yes | Yes | No |
| Contacts and calendar tools | Yes | Yes | No | No | No | No | No |
| Alarms and settings panels | Yes | No | No | No | No | No | No |
| Assistant overlay | Yes | No | No | Yes | Yes | Yes | No |
| Default assistant role | Yes | No | No | No | No | No | No |
| [Stand-by](/docs/guides/standby/) | Yes | No | No | No | No | No | Yes |
| Wake word ("Say Maestro", in Stand-by only) | Yes | No | No | No | No | No | Yes |
| Share to Opera | Yes | Yes | No | No | No | No | No |
| Home screen widgets | Yes | Yes | No | No | No | No | No |
| Updates | Play Store or APK | App Store or TestFlight | App Store | In app | In app | In app (AppImage) | Always current |

:::note
The assistant overlay and its keyboard shortcut and screen selection need system access the Mac App Store sandbox does not allow. To use the overlay on a Mac, install the [GitHub release](/docs/install/desktop/#macos).
:::

## Keep it private

Opera's defaults are local-first:

- Conversations are stored in the app's private SQLite database.
- Incognito conversations are never written to history.
- Cloud providers only receive the messages you send while they are selected.
- Cloud backups are encrypted with a PIN; Sampler Hub sync is sealed with the profile key.
- Shared conversations use encrypted PrivateBin links, with the key kept in the URL fragment.

Read [Privacy](/docs/guides/privacy/) for the full data map.

## Where to go next

- [Choose a model](/docs/guides/models/)
- [Connect tools with MCP](/docs/guides/mcp/)
- [Use Opera as a voice assistant with Stand-by](/docs/guides/standby/)
- [Sync between devices with Sampler Hub](/docs/install/hub/)
- [Understand the architecture](/docs/reference/architecture/)
