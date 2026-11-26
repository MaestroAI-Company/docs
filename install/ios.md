---
title: iPhone and iPad
description: Install Opera on iPhone and iPad from the App Store or TestFlight, use Apple's built-in model and run models on-device.
---

Opera for iPhone and iPad runs Maestro with Apple's built-in model, on-device models, Ollama, a Sampler Hub or any OpenAI-compatible endpoint. It needs iOS or iPadOS 17 or newer.

## Install

Install Opera from the [App Store](https://apps.apple.com/app/id6838481351). Updates arrive through the store.

:::note
Opera is not on the App Store in France yet. See [Users in France](#users-in-france).
:::

### Join the beta with TestFlight

[TestFlight](https://developer.apple.com/testflight/) is Apple's app for testing apps before they are released. Use it if you are in France, or if you want new versions before everyone else.

1. Install **TestFlight** from the App Store.
2. Open [the public beta link](https://testflight.apple.com/join/dUG3QU2F) on your iPhone or iPad, tap **Accept**, then **Install**.
3. Open Opera from the home screen. TestFlight keeps the app up to date and tells you when a new build is ready.

Betas are tested less and can contain bugs. A TestFlight build expires after 90 days, so keep TestFlight's automatic updates on.

## Users in France

Opera is not available on the App Store in France yet, on iPhone, iPad or Mac. France requires an encryption declaration to the French State before an app can be offered there, and the answer is still pending.

Until then, the public TestFlight beta works in France for iPhone, iPad and Mac. Join it with [this link](https://testflight.apple.com/join/dUG3QU2F): on an iPhone or iPad, follow the steps above; on a Mac, open the link with the TestFlight app installed from the Mac App Store.

## Built-in model

On an iPhone or iPad that supports Apple Intelligence and runs iOS 26 or newer, Opera can use Apple's on-device foundation model. It needs no download and no API key, and the conversation never leaves the device.

- Turn on **Apple Intelligence** in the iOS **Settings → Apple Intelligence & Siri**. If it is off, Opera says so when you send a message.
- The first time, iOS may still be preparing the model. Opera asks you to try again in a moment.
- When the system model understands images, Opera can send it a picture too.

See [Models](/docs/guides/models/#built-in-models) for the other providers.

## On-device models

Like on Android, you can download a `.litertlm` model from the model picker and run it with LiteRT-LM, or import a compatible file. A larger model needs more memory; Opera asks for the extended virtual addressing entitlement so bigger models can load. See [Models](/docs/guides/models/#on-device-models).

## What works on iOS

- **Share to Opera.** Opera appears in the iOS share sheet for text, web links, images, videos and files.
- **Home screen widgets.** A quick-actions widget and a Maestro butterfly widget.
- **Quick action.** Press and hold the app icon to start a new chat.
- **Download progress.** Model downloads show their progress as a Live Activity.
- **Tools.** Web search, page fetch, math, clipboard, contacts and calendar. Alarms and settings panels are Android only.
- **Sampler Hub.** Pair the device with a [Sampler Hub](/docs/install/hub/) for sync and shared models.

Opera on iOS has no assistant overlay, no default assistant role and no Stand-by. See the [availability table](/docs/getting-started/#availability-by-platform) for every platform.

## Build it yourself

You need a Mac with Xcode, Node.js and npm.

```bash
npx expo prebuild --platform ios --clean
npm run ios
```

A free Apple account (Personal Team) cannot sign the extended virtual addressing entitlement or the share extension's App Group. Set `IOS_PERSONAL_TEAM=1` when you prebuild to drop both: the app runs, but the largest on-device models may run out of memory and sharing to Opera from other apps is off.

```bash
IOS_PERSONAL_TEAM=1 npx expo prebuild --platform ios --clean
npm run ios
```
