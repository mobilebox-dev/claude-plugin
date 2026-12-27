---
name: cloud-phone-fallback
description: "Use when you need to install, run, screenshot or test a mobile app or a mobile web page and this machine has no working phone: no /dev/kvm, `adb devices` lists nothing, the Android emulator will not boot, an iOS build on Linux or Windows, or a cloud sandbox or CI runner. Checks for a local device first, then uses a cloud Android phone or iPhone/iPad simulator over MCP."
---

# No phone here? Borrow one.

You hit the wall every agent hits: the task needs a screen and this machine has none. Check what is here first. Only reach for a cloud phone when nothing local works.

## 1. Check this machine (free, under a minute)

```bash
adb devices 2>/dev/null | sed 1d | grep -w device   # a connected phone or a running emulator
ls -l /dev/kvm 2>/dev/null                           # Linux: the emulator needs this to boot
xcrun simctl list devices booted 2>/dev/null         # macOS with Xcode: a booted simulator
```

- Use a local device only if it matches the requested platform and form factor, is authorized for this test and can run the build. An Android device cannot satisfy an iOS request.
- On Android with `/dev/kvm`, run `emulator -list-avds` and start a matching available emulator before using cloud.
- On Mac, check `xcrun simctl list devices available` for a matching shut-down simulator. Boot it with `xcrun simctl boot <UDID>` and wait for `xcrun simctl bootstatus <UDID> -b`. Stop only a simulator you started. If the user requires local testing, never switch to cloud.
- Nothing answers, the emulator fails to start, or the build is iOS and this is not a Mac: go on.

## 2. Pick the device that matches the build

| What you have | Ask for |
|---|---|
| `.apk`, `.aab`, an Android, Flutter, React Native or Expo Android project | Cloud Android phone, $0.01 a minute |
| An iOS simulator build (`.app` zipped), an Expo or React Native iOS project, Swift on Linux | iPhone simulator (`platform: "ios", model: "iphone"`), $0.03 a minute, a 15-minute trial for eligible new workspaces |
| No Mac and only the iOS source code | `build_app` with `phone_id: "new"` builds it and opens it on a simulator, $0.05 per build minute |
| An iPad layout | iPad simulator (`model: "ipad"`) |
| A mobile web page | Use the requested platform and browser. If unspecified, use Android. Send `open_url` directly. |

Keep the platform the user asked for. Never test an iOS app on Android to get an answer.

## 3. Connect

This plugin brings the `mobilebox` MCP server. If `create_phone` is missing or says it needs sign-in, ask your user to connect it once: in Claude Code run `/mcp`, pick mobilebox and sign in in the browser; in the Claude apps press Connect on mobilebox. No key to paste. Eligible new workspaces get starter credit without a card.

## 4. Run the test

[reference.md](reference.md) in this folder lists targets, actions, installs, logins, logs and errors. Read it when you need more than the steps here.

1. Honor an existing budget or standing approval within its scope. Otherwise name the device and maximum cost, then get approval. Set `max_duration` in seconds within the remaining approved budget. For a $0.30 iPhone allowance at $0.03/min, set at most 600 seconds. Deduct prior usage and other costs. Do not start if less than the 60-second minimum remains.
2. Reuse the selected device or call `create_phone`. For a URL, call `open_url` directly without launching the browser first. For an app, install the supplied build and open it: a link or a public app goes through `install_app`, a file on this machine through the upload below.
3. Read the numbered elements on the screen, then `act` with a few actions at once, for example `[{"type":"tap","target":{"text":"Sign in"}}]`. You get the new screen back.
4. Act on the flow they asked for. Verify the result on the screen, not from the absence of an error.
5. Clean up the test phone you created even on failure: `delete_phone`, or `park_phone` if they want to continue later. Preserve existing devices and user data.
6. Report: device, what you verified, what you could not, cost.

A build on this machine is uploaded over REST, which needs an API key next to the browser sign-in:

```bash
curl -fsS -X POST -T app-debug.apk "https://mobilebox.dev/v1/phones/PHONE_ID/apps" -H "Authorization: Bearer $MOBILESANDBOX_API_KEY"
```

The same call takes `.apks`, `.xapk` and, on an iPhone or iPad simulator, a `.zip` of the `.app` folder. If `MOBILESANDBOX_API_KEY` is not set, check that before you start a phone. Ask your user to create a key in their Mobilebox dashboard and set the variable themselves. Never ask them to paste the key into the chat, and never print it.

## 5. At a limit

The Play Store login, SMS, a real iPhone, camera hardware or anything else the phone cannot do: do not guess and do not switch platform. Call `request_capability` with what you needed and why, then tell your user plainly what is missing. The team reads every request.
