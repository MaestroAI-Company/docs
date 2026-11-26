---
title: iPhone and iPad
description: Install Opera on iPhone and iPad, use Apple's built-in model and run models on-device.
---

Opera for iPhone and iPad runs Maestro with Apple's built-in model, on-device models, Ollama, a Sampler Hub or any OpenAI-compatible endpoint. It needs iOS or iPadOS 17 or newer.

## Install

### From the App Store

Install Opera from the [App Store](https://apps.apple.com/app/id6838481351). Updates arrive through the store.

:::note
Opera is not on the App Store in France yet. See [Users in France](#users-in-france).
:::

### Join the beta with TestFlight

Install **TestFlight** from the App Store, then open the [public beta link](https://testflight.apple.com/join/dUG3QU2F) on your iPhone or iPad and tap **Accept**. TestFlight keeps Opera up to date.

A TestFlight build expires after 90 days, so keep automatic updates on. Betas are tested less and can contain bugs.

## Users in France

Opera is not on the App Store in France yet, on iPhone, iPad or Mac. France requires an encryption declaration to the French State, and the answer is still pending.

Until then, the public TestFlight beta works in France for iPhone, iPad and Mac. On a Mac, open the [beta link](https://testflight.apple.com/join/dUG3QU2F) with the TestFlight app from the Mac App Store.

## Built-in model

On an iPhone or iPad with Apple Intelligence and iOS 26 or newer, Opera can use Apple's on-device model. It needs no download and no API key, and the conversation stays on the device.

- Turn on Apple Intelligence in **Settings → Apple Intelligence & Siri**. If it is off, Opera tells you.
- Right after you turn it on, the model may still be preparing. Try again in a moment.

See [Models](/docs/guides/models/#built-in-models) for the other providers.

## On-device models

As on Android, download a `.litertlm` model from the model picker or import a compatible file. See [Models](/docs/guides/models/#on-device-models).

## Share to Opera

Opera appears in the iOS share sheet. Share text, a link, an image, a video or a file from another app and it lands in the message box, ready to send.

## Widgets and shortcuts

- **Widgets.** Add the quick-actions widget or the Maestro butterfly widget to your home screen.
- **Quick action.** Press and hold the app icon to start a new chat.
- **Downloads.** Model downloads show their progress as a Live Activity.

Opera on iPhone and iPad has no assistant overlay, no default assistant role and no Stand-by. See the [availability table](/docs/getting-started/#availability-by-platform).

## Build it yourself

You need a Mac with Xcode, Node.js and npm.

```bash
npx expo prebuild --platform ios --clean
npm run ios
```

A free Apple account (Personal Team) cannot sign the extended virtual addressing entitlement or the share extension's App Group. Set `IOS_PERSONAL_TEAM=1` when you prebuild to drop both: the app runs, but the largest on-device models may run out of memory and sharing to Opera is off.

```bash
IOS_PERSONAL_TEAM=1 npx expo prebuild --platform ios --clean
npm run ios
```
