---
name: cloud-phone-fallback
description: "Use whenever a task needs a phone: to install, open, run, screenshot or test a mobile app (APK, iOS simulator build, Expo, Flutter, React Native) or a mobile web page, and always before you start a cloud phone with create_phone. Checks this machine for a connected device, emulator or simulator first. If there is none, for example no KVM, an iOS build on Linux or Windows, a cloud sandbox or a CI runner, it uses a cloud Android phone or iPhone/iPad simulator over MCP."
---

# No phone here? Borrow one.

The task needs a phone screen and this machine may have none. Check what is here first. Only reach for a cloud phone when nothing local works.

## 1. Check this machine (free, under a minute)

- **Android device or emulator:** list the connected devices with the Android platform tools. On Linux also check that KVM is available, because the emulator needs it to boot.
- **iPhone or iPad simulator:** on a Mac with Xcode, list the booted simulators, then the available ones that are shut down.

Then decide:

- Use a local device only if it matches the requested platform and form factor, is authorized for this test and can run the build. An Android device cannot satisfy an iOS request.
- If a matching emulator or simulator is installed but shut down, start it and wait until it has booted before you think about cloud. Stop only a simulator you started.
- If the user requires local testing, never switch to cloud.
- No device answers, the emulator fails to start, or the build is iOS and this is not a Mac: go on.

## 2. Pick the device that matches the build

| What you have | Ask for |
|---|---|
| An APK or app bundle, an Android, Flutter, React Native or Expo Android project | Cloud Android phone, $0.01 a minute |
| An iOS simulator build (the zipped app folder), an Expo or React Native iOS project, Swift on Linux | iPhone simulator (platform ios, model iphone), $0.03 a minute, a 15-minute trial for eligible new workspaces |
| No Mac and only the iOS source code | `build_app` with a new phone builds it and opens it on a simulator, $0.05 per build minute |
| An iPad layout | iPad simulator (platform ios, model ipad) |
| A mobile web page | The requested platform and browser. If unspecified, Android. Send `open_url` directly |

Keep the platform the user asked for. Never test an iOS app on Android to get an answer.

## 3. Connect

This plugin brings the Mobilebox MCP server. If `create_phone` is missing or says it needs sign-in, ask your user to connect Mobilebox once in the MCP or connector settings and to sign in in the browser. Eligible new workspaces get starter credit without a card.

## 4. Run the test

[reference.md](reference.md) in this folder lists targets, actions, installs, logins, logs and errors. Read it when you need more than the steps here.

1. Honor an existing budget or standing approval within its scope. Otherwise name the device and maximum cost, then get approval. Set `max_duration` in seconds within the remaining approved budget. For a $0.30 iPhone allowance at $0.03 a minute, set at most 600 seconds. Deduct prior usage and other costs. Do not start if less than the 60-second minimum remains.
2. Make sure the build can reach the phone before you start one. `install_app` takes a direct download link or the package name of a public app. For a file that is only on this machine, see below.
3. Reuse the selected device or call `create_phone`. For a web page, call `open_url` directly without launching the browser first. For an app, install the supplied build and open it.
4. Read the numbered elements on the screen, then call `act` with a few actions at once, such as a tap on the text "Sign in". You get the new screen back.
5. Act on the flow they asked for. Verify the result on the screen, not from the absence of an error.
6. Clean up the test phone you created even on failure: `delete_phone`, or `park_phone` if they want to continue later. Preserve existing devices and user data.
7. Report: device, what you verified, what you could not, cost.

**A build that is only on this machine:** ask your user for a direct download link, for example from their CI artifacts. If they have none, Mobilebox also accepts uploads with an API key that they create in their dashboard and keep on their own machine. The `push_file` tool describes that upload. Never ask them to paste the key into the chat, and never print it.

## 5. At a limit

The Play Store login, SMS, a real iPhone, camera hardware or anything else the phone cannot do: do not guess and do not switch platform. Call `request_capability` with what you needed and why, then tell your user plainly what is missing. The team reads every request.
